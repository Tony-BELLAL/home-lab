# Homelab — Auto-Hébergement, VPN, NAS & Domotique Centralisée

![Environnement](https://img.shields.io/badge/Environnement-Homelab%20%2F%20Self--Hosted-blue)
![Services](https://img.shields.io/badge/Stack-VPN%20%7C%20Nextcloud%20%7C%20Plex%20%7C%20Home%20Assistant-green)
![Statut](https://img.shields.io/badge/Statut-Op%C3%A9rationnel-brightgreen)

## 1. Présentation du Projet

Ce projet consiste en la conception, le déploiement et la sécurisation d'une infrastructure **Homelab** complète pour un particulier, visant à reprendre le contrôle sur ses données personnelles (cloud privé, multimédia) et à centraliser l'ensemble de sa maison connectée sans dépendre exclusivement de clouds tiers.

L'architecture met l'accent sur la **simplicité d'utilisation au quotidien**, la **centralisation domotique** et la **sécurisation des accès distants**.

## 2. Architecture Globale

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 45, 'rankSpacing': 55, 'curve': 'basis'}}}%%
flowchart TB
    %% ACCÈS EXTERNE
    EXT["📱 Accès Distant (Mobile / PC)<br/>Connexion chiffrée depuis l'extérieur"]

    %% PASSERELLE VPN
    VPN["🔐 Serveur VPN (WireGuard / OpenVPN)<br/>Point d'entrée unique & chiffré"]

    EXT -->|Tunnel VPN chiffré| VPN

    %% RÉSEAU LOCAL / HOMELAB
    subgraph LAN["RÉSEAU LOCAL & SERVICES AUTO-HÉBERGÉS"]
        direction LR
        NAS["🗄️ Serveur NAS<br/>Stockage centralisé & Sauvegardes"]
        NC["☁️ Nextcloud<br/>Cloud privé (Fichiers, Photos, Contacts)"]
        PLEX["🎬 Plex Media Server<br/>Streaming multimédia local & distant"]
        HA["🏠 Home Assistant<br/>Supervision & Scénarios Domotiques"]
    end

    VPN -->|Accès sécurisé LAN| LAN
    NC --- NAS
    PLEX --- NAS

    %% ÉQUIPEMENTS DOMOTIQUES
    subgraph IOT["ÉCOSYSTÈME DOMOTIQUE & OBJETS CONNECTÉS"]
        direction LR
        LIGHT["💡 Éclairage<br/>Ampoules & Interrupteurs"]
        GATE["🚪 Accès<br/>Portail motorisé"]
        CAM["📹 Sécurité<br/>Caméras de vidéosurveillance"]
        CAR["🚗 Mobilité<br/>Intégration véhicule connecté"]
    end

    HA <-->|Contrôle & États| LIGHT
    HA <-->|Ouverture / Capteurs| GATE
    HA <-->|Flux vidéo & Détection| CAM
    HA <-->|Télémétrie & État| CAR

    %% STYLES CONTRASTÉS
    style EXT fill:#334155,stroke:#cbd5e1,stroke-width:1.5px,color:#ffffff
    style VPN fill:#b45309,stroke:#fef3c7,stroke-width:2px,color:#ffffff
    style LAN fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style IOT fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#f8fafc

    style NAS fill:#0369a1,stroke:#e0f2fe,stroke-width:1.5px,color:#ffffff
    style NC fill:#0284c7,stroke:#e0f2fe,stroke-width:1.5px,color:#ffffff
    style PLEX fill:#0284c7,stroke:#e0f2fe,stroke-width:1.5px,color:#ffffff
    style HA fill:#0f766e,stroke:#ccfbf1,stroke-width:1.5px,color:#ffffff

    style LIGHT fill:#047857,stroke:#d1fae5,stroke-width:1.5px,color:#ffffff
    style GATE fill:#047857,stroke:#d1fae5,stroke-width:1.5px,color:#ffffff
    style CAM fill:#065f46,stroke:#d1fae5,stroke-width:1.5px,color:#ffffff
    style CAR fill:#065f46,stroke:#d1fae5,stroke-width:1.5px,color:#ffffff
```

## 3. Services Déployés & Fonctionnalités

| Brique | Rôle & Usage | Détails techniques |
|---|---|---|
| VPN | Accès distant sécurisé | Tunnel chiffré permettant d'accéder au réseau local, aux caméras, au NAS et à Home Assistant depuis l'extérieur sans exposer les ports d'administration |
| NAS | Stockage centralisé | Hébergement des volumes de données, partage réseau local (SMB/NFS) et sauvegarde des configurations critiques |
| Nextcloud | Cloud privé souverain | Hébergé sur le NAS : synchronisation automatique des fichiers et photos mobiles, partage sécurisé et remplacement des solutions cloud publiques |
| Plex | Serveur multimédia | Centralisation et diffusion des contenus multimédias (films, séries, musique) sur TV, ordinateurs et mobiles |
| Home Assistant | Cœur domotique | Interface unique regroupant tous les équipements connectés, tableaux de bord personnalisés (mobile/tablette) et moteur d'automatisation |

## 4. Domotique & Scénarios d'Automatisation (Home Assistant)

L'ensemble des équipements hétérogènes de la maison a été unifié sous Home Assistant afin de créer des interactions intelligentes entre la présence, la sécurité, les accès et le confort :
Équipements intégrés
 * Éclairage connecté : Gestion des ampoules et ambiances lumineuses par pièce ou par zone.
 * Accès & Ouvertures : Pilotage et retour d'état du portail motorisé.
 * Vidéosurveillance : Centralisation des flux caméras, détection de mouvement et notifications instantanées avec aperçu.
 * Véhicule connecté : Remontée des informations du véhicule (localisation / présence, niveau de batterie ou carburant, état de verrouillage).
Exemples de scénarios mis en place
 * Arrivée / Départ automatique (Géolocalisation & Véhicule) : Détection de l'approche du véhicule ou du smartphone pour déclencher l'ouverture du portail et l'allumage de l'éclairage extérieur à la tombée de la nuit.
 * Mode Absence / Sécurité : Extinction automatique des éclairages intérieurs lors du départ, activation des alertes de détection sur les caméras de vidéosurveillance et notification mobile en cas d'intrusion ou d'ouverture anormale.
 * Simulation de présence & Confort : Gestion horaire et selon la luminosité extérieure (lever/coucher du soleil) des éclairages de la maison.

## 5. Sécurité & Bonnes Pratiques Appliquées

 * Surface d'exposition minimale : Aucune exposition directe des interfaces sensibles (NAS, caméras, administration) sur Internet ; passage obligatoire par le VPN avec authentification par clés.
 * Sauvegardes des configurations : Export régulier des sauvegardes Home Assistant et des données critiques sur le NAS pour garantir une restauration rapide en cas de panne matérielle.
 * Mises à jour & Maintenance : Suivi régulier des mises à jour des conteneurs/services (Nextcloud, Plex, Home Assistant) et surveillance de l'état des disques du NAS.
