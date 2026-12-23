# Crossband repeater software for Flex radio

Author: Martin Berube VA2PX  
email: ve2nmb@gmail.com  
version: 0.3

## Version actuelle

`crossband.py` est le programme actuel. Il transforme une radio Flex à deux SCU en répéteur crossband : ce qui est reçu sur la tranche A est retransmis sur la tranche B, et inversement.

Prérequis de cette version :

- FlexRadio à deux SCU
- Python
- FRStack, pour l’API REST et le « Meter Level Mute »
- SmartSDR DAX
- module Python SoundCard : https://pypi.org/project/SoundCard/

Lancement :

```text
python crossband.py [adresse_frstack]
```

Le programme lit l’état MUTE de FRStack. Quand une tranche s’ouvre, il recopie l’audio DAX de cette tranche vers l’autre. Le crossband VHF/UHF est possible avec des transverters.

## Architecture visée

La suite prévue retire FRStack et DAX. Le programme devient un client SmartSDR, utilise les mètres de tranche comme COR, et transporte l’audio par VITA-49.

Cette architecture est décrite dans [docs/architecture-vita49.md](docs/architecture-vita49.md). Elle n’est pas encore implémentée, et elle n’a pas été essayée sur une radio.
