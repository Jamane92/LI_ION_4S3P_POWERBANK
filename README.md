# LI_ION_4S3P_POWERBANK

Power bank USB-C conçue de A à Z autour d'un pack **Li-ion 4S3P** de cellules 18650 de récupération, capable de recharger **deux téléphones en 45 W simultanément**.

> 🚧 **Projet en cours** : ce dépôt présente pour l'instant l'introduction et l'avancement mécanique du pack. Le schéma, le PCB (KiCad) et le boîtier final seront ajoutés au fil du projet.

<p align="center">
  <img src="docs/images/pack_4s3p_holder.jpg" alt="Pack 4S3P assemblé dans ses holders imprimés en 3D" width="480">
</p>

---

## 🎯 Objectif

Les power banks du commerce capables de sortir 2 × 45 W en USB-C sont chères, et je disposais d'un stock de cellules 18650 récupérées. L'idée est de concevoir une batterie portable complète — pack, protection, électronique de puissance, PCB et boîtier — à partir de ces cellules, avec une approche « produit fini » et une sécurité maximale.

## 📋 Spécifications visées

| Paramètre | Cible |
|---|---|
| Ports | **2 × USB-C** (aucun USB-A) |
| Port 1 | **IN/OUT** — recharge de la power bank + sortie |
| Port 2 | **OUT** — sortie seule |
| Puissance de sortie | **45 W par port, 2 × 45 W simultanés** (USB Power Delivery) |
| Configuration du pack | **4S3P** — 12 cellules 18650 |
| Cellules | 18650 Li-ion 3,6 V / 3200 mAh (INR18650-32HE), récupérées et triées |
| Protection | BMS 4S : surtension, sous-tension, surintensité, court-circuit, température |
| Affichage | Niveau de charge sans microcontrôleur (à l'appui d'un bouton) |
| Boîtier | Imprimé en 3D |

### Caractéristiques du pack (calculées)

Valeurs déduites des données nominales des cellules (3,6 V, 3200 mAh) et de la configuration 4S3P :

| Grandeur | Calcul | Valeur |
|---|---|---|
| Tension nominale | 4 × 3,6 V | **14,4 V** |
| Tension pleine charge | 4 × 4,2 V | **16,8 V** |
| Capacité | 3 × 3,2 Ah | **9,6 Ah** |
| Énergie nominale | 14,4 V × 9,6 Ah | **≈ 138 Wh** |
| Courant pack à 2 × 45 W | 90 W / (0,9 × 14,4 V), rendement de 90 % supposé | **≈ 7 A** (≈ 2,3 A par cellule) |

> ✈️ À 138 Wh, le pack dépasse le seuil de 100 Wh : en avion, une batterie entre 100 et 160 Wh nécessite l'accord de la compagnie aérienne.

> ⚡ Le profil 45 W de l'USB PD peut passer par 15 V / 3 A ou 20 V / 2,25 A. Comme la tension du pack varie autour de 15 V selon son état de charge (et reste sous 20 V), l'étage de sortie doit être un **buck-boost**.

## 🧩 Architecture (vue d'ensemble)

```mermaid
flowchart LR
    P1["USB-C #1<br/>IN/OUT"] <--> CH["Contrôleur PD<br/>bidirectionnel<br/>(charge + décharge)"]
    CH <--> BMS["BMS 4S<br/>protection"]
    BMS <--> PACK["Pack Li-ion 4S3P<br/>14,4 V nominal · 9,6 Ah"]
    BMS --> OUT2["Contrôleur PD<br/>buck-boost 45 W"]
    OUT2 --> P2["USB-C #2<br/>OUT"]
    BMS --> LVL["Indicateur<br/>de niveau"]
```

Le choix exact des circuits intégrés (contrôleur bidirectionnel, contrôleur de sortie, BMS) est en cours et sera documenté ici avec sa justification.

## 🔋 Avancement

### 1. Récupération et tri des cellules

Les cellules proviennent de packs de récupération. Chaque cellule est testée (tension à vide, capacité réelle, résistance interne) avec un chargeur/analyseur afin d'appairer les cellules entre elles : dans un pack série-parallèle, les groupes parallèles doivent avoir des capacités aussi proches que possible.

<p align="center">
  <img src="docs/images/cellules_18650_tri.jpg" alt="Stock de cellules 18650 en cours de tri" width="380">
</p>

### 2. Holders 18650 imprimés en 3D

Les cellules sont maintenues par des holders hexagonaux imprimés en **ABS** (meilleure tenue en température que le PLA), découpés sous Bambu Studio (couches de 0,2 mm).

<p align="center">
  <img src="docs/images/slicer_holder_18650.png" alt="Découpe des holders 18650 sous Bambu Studio" width="720">
</p>

### 3. Assemblage du pack 4S3P

Les 12 cellules sont montées en 2 rangées de 6 dans les holders, avec rondelles isolantes sur les pôles positifs. Les connexions série/parallèle seront réalisées en **bandes de nickel** soudées par points.

## 🗺️ Feuille de route

- [x] Récupération des cellules 18650
- [x] Conception et impression des holders
- [x] Mise en place des cellules dans les holders (4S3P)
- [ ] Tri complet et appairage des cellules par capacité
- [ ] Soudure des bandes de nickel et équilibrage
- [ ] Choix définitif des IC (contrôleurs PD, BMS)
- [ ] Schéma électrique (KiCad)
- [ ] Routage du PCB
- [ ] Boîtier imprimé en 3D
- [ ] Tests : charge/décharge, 2 × 45 W simultanés, thermique, protections

## 📁 Organisation du dépôt

```
LI_ION_4S3P_POWERBANK/
├── README.md
└── docs/
    └── images/        # Photos et captures du projet
```

Les dossiers `hardware/` (KiCad) et `mechanical/` (modèles 3D) seront ajoutés au fil du projet.

## ⚠️ Avertissement

Les batteries lithium-ion peuvent être dangereuses (emballement thermique, incendie) en cas de court-circuit, de surcharge ou de cellule endommagée. Ce projet est un projet personnel ; le reproduire se fait à vos propres risques.

---

*Projet personnel — Nicolas Chaudemanche, élève ingénieur en systèmes embarqués (ECE Paris).*
