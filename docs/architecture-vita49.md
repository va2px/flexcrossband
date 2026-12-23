# Architecture VITA-49

Ce document décrit le répéteur crossband visé : le programme devient un client SmartSDR, lit lui-même le niveau de chaque tranche, et fait passer l’audio par des flux VITA-49. FRStack et l’application DAX Windows sortent de la chaîne.

`crossband.py` reste la version actuelle. Elle dépend encore de FRStack, de DAX et de SoundCard. Rien ici n’a été essayé sur une radio.

## Pourquoi changer

Le script de 2022 utilise FRStack parce que le firmware n’avait pas de squelch SSB. Il s’en sert comme COR : quand le « Meter Level Mute » ouvre une tranche, FRStack passe MUTE à OFF, et le script recopie l’audio DAX vers l’autre tranche.

Depuis SmartSDR 3.8.19, le firmware a un squelch voix pour USB, LSB, AM et SAM. L’API permet de l’activer :

```text
slice set <n> squelch=1 squelch_level=<0-100>
```

Ce squelch règle l’écoute locale. Il ne fournit pas, dans l’API publiée, un état « squelch ouvert ». Les champs `squelch` et `squelch_level` indiquent seulement si le squelch est actif et à quel seuil. Le flux DAX continue en général même lorsque la tranche est muette ou squelchée. Le répéteur a donc toujours besoin de son propre COR.

DAX Windows n’est qu’un client. Il reçoit les paquets VITA-49 de la radio, les présente comme des cartes son à 48 kHz, puis renvoie l’audio TX. Le répéteur peut faire ce travail directement.

## Vue d’ensemble

```mermaid
flowchart LR
  radio["Radio Flex"]
  client["Client flexcrossband"]
  cor["COR mètres LEVEL"]
  rxA["Flux dax_rx canal 1"]
  rxB["Flux dax_rx canal 2"]
  tx["Flux dax_tx"]

  radio -->|"TCP 4992 états et commandes"| client
  radio -->|"UDP VITA-49 mètres et audio"| client
  client --> cor
  client --> rxA
  client --> rxB
  cor -->|"tranche ouverte"| tx
  rxA -->|"A vers B"| tx
  rxB -->|"B vers A"| tx
  tx -->|"UDP 4991"| radio
  client -->|"slice TX, FDX, xmit"| radio
```

Deux tranches, deux antennes, FDX activé. La tranche A est liée au canal DAX 1, la tranche B au canal DAX 2. Quand A est ouverte, son audio part sur `dax_tx` et la radio émet sur B. L’inverse vaut pour B.

## Session radio

Le client se connecte en TCP au port 4992, après la découverte UDP habituelle.

1. Déclarer un port UDP libre avec `client udpport <port>`. Ce port reçoit les flux VITA-49. Le changer après le début du streaming a un comportement indéfini.
2. S’abonner aux tranches (`sub slice all`) et aux mètres (`sub meter all`).
3. Créer les flux :
   - `stream create type=dax_rx dax_channel=1`
   - `stream create type=dax_rx dax_channel=2`
   - `stream create type=dax_tx`
4. Associer chaque tranche à son canal : `slice set <n> dax=1` et `dax=2`.
5. Activer FDX, choisir la source TX DAX avec `transmit set dax=1`, et se déclarer source TX du canal utilisé.
6. À l’arrêt, ou en cas d’erreur, couper l’émission, retirer les flux, puis fermer la session.

Les réponses `R<seq>|<hex>|...` doivent être vérifiées. Une tranche absente ou un flux refusé arrête le démarrage.

`client bind` peut rattacher ce client non graphique au client SmartSDR déjà ouvert, pour suivre les mêmes tranches. Le répéteur ne crée pas une seconde paire de tranches si l’opérateur les a déjà ouvertes.

## Paquet VITA-49

Chaque datagramme commence par un en-tête de 28 octets. La charge utile commence à l’octet 28.

| Zone | Contenu utile |
| --- | --- |
| Octets 0 à 3 | Type de paquet, compteur, taille en mots de 32 bits |
| Octets 4 à 7 | Identifiant de flux, propre à chaque flux créé |
| Octets 8 à 15 | Identifiant de classe Flex |
| À partir de l’octet 28 | Échantillons ou mètres |

Pour l’audio DAX, le code de classe observé est `0x03E3`. L’identifiant de classe complet utilisé par la radio est `0x00001C2D 534C03E3`. Un paquet TX dont la classe ou les sélecteurs d’horodatage ne correspondent pas peut être ignoré par la radio, même si le PTT est engagé.

L’audio natif est un flux stéréo float 32 bits à 24 kHz, pleine échelle autour de ±1,0. DAX Windows le remonte à 48 kHz. Le répéteur travaille à 24 kHz et évite ce rééchantillonnage.

L’ordre des octets de la charge audio n’est pas documenté de façon unique. Une mesure Hamlib de 2026 sur un FLEX-8400M décrit des float big-endian. Un essai communautaire plus ancien a conclu l’inverse. DAX-IQ, lui, est little-endian et ne doit pas être traité comme l’audio. Avant d’écrire le décodeur, il faut capturer un paquet réel et vérifier l’ordre sur la radio visée.

Les paquets RX arrivent sur le port déclaré par `client udpport`. Les paquets TX partent vers le port UDP 4991 de la radio. Le rythme d’émission doit suivre la durée des échantillons. La radio a aussi un tampon TX DAX d’environ 100 ms : la fin d’une salve arrive un peu après le dernier paquet.

## COR

Le COR ne lit plus MUTE dans FRStack. Il s’abonne aux mètres de tranche `LEVEL`, en dBm, mis à jour environ 10 fois par seconde.

Pour chaque tranche :

1. Le canal s’ouvre quand `LEVEL` dépasse le seuil d’ouverture.
2. Il reste ouvert tant que `LEVEL` reste au-dessus d’un seuil de fermeture plus bas. Cet écart est l’hystérésis.
3. Après le passage sous le seuil de fermeture, le hang time garde l’émission encore un court moment.
4. Un délai maximal d’émission coupe le PTT si le niveau reste haut trop longtemps.

Le squelch natif peut rester actif pour l’opérateur. Il ne remplace pas ce COR, parce que l’audio VITA-49 n’est pas coupé par le squelch du haut-parleur.

Les seuils, l’hystérésis, le hang time et le délai maximal sont des réglages du programme. Les valeurs par défaut seront choisies lors de l’essai radio.

## Machine à états

```mermaid
stateDiagram-v2
  [*] --> Ecoute
  Ecoute --> EmissionAB: A ouverte et B fermée
  Ecoute --> EmissionBA: B ouverte et A fermée
  Ecoute --> Ecoute: les deux fermées ou les deux ouvertes
  EmissionAB --> HangAB: A passe sous le seuil
  EmissionBA --> HangBA: B passe sous le seuil
  HangAB --> EmissionAB: A se rouvre
  HangBA --> EmissionBA: B se rouvre
  HangAB --> Ecoute: hang time écoulé
  HangBA --> Ecoute: hang time écoulé
  EmissionAB --> Ecoute: délai maximal
  EmissionBA --> Ecoute: délai maximal
```

Si les deux tranches s’ouvrent en même temps, le répéteur reste en écoute.

Pendant `EmissionAB`, le client :

1. sélectionne la tranche B comme tranche TX ;
2. envoie `xmit 1` ;
3. recopie les échantillons du canal DAX 1 vers `dax_tx` ;
4. surveille le COR de A, le délai maximal, et l’état interlock.

`EmissionBA` fait la même chose dans l’autre sens.

À la sortie, le client envoie `xmit 0`, attend le retour en réception, puis revient à l’écoute. Une perte de session, un interlock `TX_FAULT`, `TIMEOUT` ou `STUCK_INPUT` force aussi `xmit 0`.

La radio a son propre `interlock timeout=<ms>`. Le programme doit quand même garder son délai maximal, et lire l’état interlock plutôt que de supposer que le PTT a réussi.

## Ce que le programme ne fait plus

| Avant | Ensuite |
| --- | --- |
| FRStack REST sur le port 13522 | Client SmartSDR sur le port 4992 |
| MUTE FRStack comme COR | Mètres `LEVEL` |
| Cartes son DAX et SoundCard | Paquets VITA-49 |
| Audio 48 kHz | Audio 24 kHz |
| Windows seulement, à cause de DAX | Tout système qui joint la radio en TCP et UDP |

SmartSDR peut rester ouvert pour régler fréquences, modes, antennes et squelch d’écoute. Le répéteur n’en a pas besoin pour transporter l’audio.

## Limites de cette esquisse

- Aucun essai sur radio.
- L’ordre des octets audio reste à confirmer par capture.
- Le lien entre squelch natif et `audio_mute` n’est pas vérifié. Le COR prévu ne s’appuie pas dessus.
- L’identification de station, la tonalité de courtoisie et le réglage fin du hang time restent à ajouter avec le code.
- Le modèle doit avoir deux SCU et deux antennes suffisamment isolées. FDX est obligatoire.

## Ordre de réalisation

1. Client TCP : connexion, `udpport`, abonnements, lecture des mètres `LEVEL`.
2. Réception VITA-49 des deux canaux `dax_rx`, sans émission.
3. COR et machine à états, journalisés, toujours sans émission.
4. Émission `dax_tx` à faible puissance, avec délai maximal et `xmit 0` sur toute erreur.
5. Retrait de `crossband.py` seulement après un essai croisé A vers B et B vers A.
