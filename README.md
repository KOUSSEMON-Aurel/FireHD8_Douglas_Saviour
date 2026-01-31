# Sauv sauvetage Fire HD 8 (2017) "Douglas"

**Objectif :** Faire revivre une tablette au bootloader verrouillé et à l'écran tactile HS.
**Résultat :** Succès total (Root + LineageOS + Contrôle PC).

---

## 🛠️ Matériel & Outils

* **Tablette** : Amazon Fire HD 8 (7ème génération - 2017)
* **Codename** : `douglas`
* **Chipset** : MediaTek MT8163
* **Exploit** : Amonet (Kamakiri) - Hardware Short (TP28)

## 🚨 Les Défis

1. **Bootloader Verrouillé** : Amazon ne permet pas le déverrouillage officiel.
2. **Soft-Brick** : Tablette bloquée en bootloop après une tentative ratée.
3. **Écran Tactile HS** : Impossible de configurer Android ou d'autoriser ADB.

## ⚔️ La Solution (Walkthrough)

### 1. L'Exploit Hardware (Amonet)

Nous avons utilisé l'exploit "bootrom" qui nécessite un **court-circuit matériel** (Test Point 28 à la masse) pour injecter un code non signé avant le démarrage du système.

* *Script* : `bootrom-step-minimal.sh`
* *Modification* : Ajustement du timing dans `load_payload.py` (3.0s delay) pour stabiliser l'injection.

### 2. Le Flash de TWRP & LineageOS

Une fois le bootloader déverrouillé ("Hacked Fastboot"), nous avons :

1. Flashé **TWRP Recovery** (v3.x).
2. Effacé la partition `userdata` pour supprimer le PIN bloquant.
3. Installé **LineageOS 14.1** (Android 7.1.2) pour remplacer Fire OS.

### 3. Le "Hack" du Tactile (No-Touch Bypass)

L'écran étant inutilisable, nous étions bloqués sur le "Setup Wizard" et l'autorisation ADB ("Unauthorized").

* **Solution** : Injection manuelle de la clé publique RSA (`adbkey.pub`) du PC directement dans `/data/misc/adb/adb_keys` via TWRP.
* **Résultat** : ADB autorisé automatiquement au démarrage.
* **Bypass Setup** : Commandes ADB pour marquer le setup comme terminé :

    ```bash
    adb shell settings put global device_provisioned 1
    adb shell settings put secure user_setup_complete 1
    ```

## 🎮 État Final

* **OS** : LineageOS 14.1 (Clean Android)
* **Contrôle** : Via **Scrcpy** sur le PC (Clavier/Souris) ou Souris Bluetooth.
* **Root** : Prêt pour Magisk (si besoin).

---
*Généré par ton Assistant AI - 2026*
