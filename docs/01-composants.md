# Étape 1 – Liste des composants (prototype 6 touches, 3x2)

## Choix d'architecture
- Un écran LCD couleur par touche (pas d'OLED SSD1306 : monochrome + conflit d'adresse I2C).
- Bus SPI partagé (SCK, MOSI, DC, RST) + une broche CS par écran.
- Le PC envoie les icônes via USB (app Python), le microcontrôleur renvoie les appuis.

## Électronique
| Qté | Composant | Remarque |
|---|---|---|
| 1 (+1 spare) | ESP32-S3 DevKitC (N8R8 ou N16R8) | USB natif, PSRAM pour les icônes, Arduino/C++ |
| 6 (+2 spare) | Écran IPS 1.3" 240x240 ST7789 (SPI) | Version sans CS ou avec CS |
| 6 (+6 spare) | Boutons tactiles (6x6 ou 12x12 mm) | Un par touche, entrée directe sur GPIO |
| 1 | Câble USB-C data | Pas un câble charge seule |

## Prototypage
- 1-2 breadboards, fils Dupont (M-M / M-F)
- Barrettes de broches mâles/femelles
- Plaque à trous (perfboard) pour la version soudée

## Mécanique (étape 5)
- Imprimante 3D (PLA/PETG) : boîtier + plaque avant
- Plaque/pastilles transparentes (acrylique ou PETG clair 1–2 mm) sur les écrans
- Vis M2/M3, inserts filetés, entretoises

## Outils
- Fer à souder + étain, multimètre, pince/dénudeur

## Plus tard
- PCB sur mesure (JLCPCB), plus de touches, luminosité PWM, USB HID natif.

## Références proposées (vérifiées le 2026-12-04)

| Composant | Référence | Où |
|---|---|---|
| Microcontrôleur | Espressif ESP32-S3-DevKitC-1-N8R8 (8 Mo flash, 8 Mo PSRAM, 3.3 V) | Mouser, Digi-Key |
| Alternative MCU | Waveshare ESP32-S3-DEV-KIT-N16R8 (SKU 28409) | Waveshare |
| Écran | Waveshare 1.3inch LCD Module (ST7789, 240x240, 8 broches avec CS, PH2.0) | Waveshare / The Pihut (WAV-15867) |
| Écran (alternative) | Adafruit 1.3" 240x240 TFT ST7789 (réf. 4313, avec CS) | Adafruit, Pimoroni (ADA4313) |
| Bouton tactile | Omron B3F-1000 (6x6x4.3 mm) | Digi-Key SW400-ND, RS 686-6847, JLCPCB C93157 |

### Points d'attention
- **Chaque écran doit avoir une broche CS**. Les modules 7 broches sans CS ne peuvent pas partager un bus SPI : à éviter pour 6 écrans.
- **Éviter les ESP32-S3-DevKitC-1 en WROOM-2 (suffixe V)** : leur PSRAM/flash fonctionne en 1.8 V, inutile ici.
- **Dimensions des modules écran** : le module Waveshare mesure 45 x 31 mm (zone active 23.4 x 23.4 mm). Le pas de 34 mm du concept 3D devra être ajusté une fois le module choisi (étape 5).
