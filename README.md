# PixelDeck

DIY Stream Deck-style macro pad with a mini LCD under each key (ESP32-S3, ST7789).

6 keys (3x2), one 1.3" 240x240 IPS screen per key, dynamic icons sent from the PC over USB.

## Plan par étapes

| # | Étape | Statut |
|---|-------|--------|
| 1 | Liste des composants | ✅ fait |
| 2 | Câblage + test d'affichage sur 1 écran | à venir |
| 3 | 6 écrans sur bus SPI partagé + 6 boutons | à venir |
| 4 | Application Python PC (envoi d'icônes, réception des appuis) | à venir |
| 5 | Boîtier imprimé en 3D | à venir |
| 6 | Finitions (luminosité, profils, PCB) | à venir |

## Architecture

- MCU : ESP32-S3 (USB natif, PSRAM)
- Écrans : ST7789 en SPI, bus partagé, une broche CS par écran
- Boutons : tactiles, un GPIO par touche
- PC : application Python (icônes via USB, retour des appuis)

## Documentation

- [Étape 1 – Composants](docs/01-composants.md)
- [Concept 3D interactif](docs/concept-3d.html) (à ouvrir dans un navigateur)

## Licence

MIT
