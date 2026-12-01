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
