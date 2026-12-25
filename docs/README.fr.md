<div align="center">

# 🛡️ PCGuardControl

**Contrôle à distance d'un ordinateur Windows via Telegram**

![Windows](https://img.shields.io/badge/Windows-7%20%7C%208%20%7C%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![License](https://img.shields.io/badge/Licence-Propri%C3%A9taire-red?style=for-the-badge)

[Introduction](#-introduction) •
[Fonctionnalités](#-fonctionnalités-principales) •
[Systèmes](#️-systèmes-pris-en-charge) •
[Configuration](#️-configuration-du-script) •
[Proxy](#-configuration-du-proxy) •
[Lancement](#-comment-obtenir-les-données-de-lancement)

</div>

---

## 📝 Introduction

Bienvenue dans **PCGuardControl** — un outil de contrôle à distance de votre propre ordinateur Windows via Telegram.

Le bot permet d'effectuer les actions courantes sur le PC directement depuis une conversation : gérer l'alimentation et le son, travailler avec les fichiers et les applications, obtenir des captures d'écran, contrôler les processus, utiliser une souris et un clavier à distance, lancer la diffusion de l'écran et de la caméra, et bien plus encore.

**Un ou plusieurs administrateurs** sont pris en charge. Par exemple, il est possible de donner accès à plusieurs utilisateurs de confiance sur un même ordinateur.

Le projet reçoit des mises à jour avec des corrections, des améliorations et de nouvelles fonctionnalités.

---

## 🌟 Fonctionnalités principales

🔧 **Navigation pratique** — les fonctions principales sont regroupées en sections claires : système, diffusion, processus, multimédia, applications, plugins et autres outils.

> 👇 Cliquez sur une section pour déployer une mini-galerie et sa description.

<details open>
<summary><b>📡 Diffusion en direct</b></summary>

<br>

<p align="center">
  <img src="resource/image/primarymenuserver.png" width="275" align="top" alt="Choix du mode de diffusion">
  <img src="resource/image/livecamera.png" width="275" align="top" alt="Caméra">
  <img src="resource/image/livedesktop.png" width="275" align="top" alt="Bureau">
  <img src="resource/image/desktop-func.png" width="275" align="top" alt="Fonctions">
  <img src="resource/image/liveFileManager.png" width="275" align="top" alt="Gestionnaire de fichiers">
</p>

- **🖥️ Diffusion en direct** — regardez le bureau en temps réel, choisissez le moniteur, les FPS, la qualité et l'échelle. Une diffusion audio distincte est prise en charge : vous pouvez écouter le microphone et le son du système.
  - **📁 Gestionnaire de fichiers** — la diffusion inclut un gestionnaire de fichiers complet : parcourez les fichiers, utilisez l'aperçu, téléchargez-les et supprimez-les.
- **📸 Caméra** — recevez l'image des caméras connectées et utilisez la vidéosurveillance via Telegram. La diffusion du son est disponible : vous pouvez écouter le microphone et le son du système.

</details>

<details>
<summary><b>🤖 Bot et paramètres</b></summary>

<br>

<p align="center">
  <img src="resource/image/language.png" width="275" align="top" alt="Langue de l'interface">
  <img src="resource/image/botconfig.png" width="275" align="top" alt="Configuration du bot">
  <img src="resource/image/panelbot.png" width="275" align="top" alt="Panneau du bot">
  <img src="resource/image/preferences.png" width="275" align="top" alt="Préférences du bot">
</p>

- **🌍 8 langues d'interface** — anglais, ukrainien, russe, espagnol, italien, français, allemand et arabe.
- **🤖 Configuration du bot** — gérez les administrateurs, le jeton, le proxy, les utilisateurs et l'emplacement de la configuration. Pour chaque administrateur, l'accès aux fonctions et aux sections du bot peut être configuré séparément.
- **⚙️ Panneau du bot** — le panneau du bot donne accès à :
  - redémarrage du bot ;
  - redémarrage avec les droits d'administrateur ;
  - arrêt du bot ;
  - activation/désactivation des notifications ;
  - changement de langue ;
  - centre de mises à jour ;
  - gestion du démarrage automatique ;
  - paramètres ;
  - réinitialisation de la configuration ;
  - configuration du bot ;
  - choix du profil de performance du bot.

</details>

<details>
<summary><b>🧰 Système et alimentation</b></summary>

<br>

<p align="center">
  <img src="resource/image/panelsystem.png" width="275" align="top" alt="Panneau système">
  <img src="resource/image/systemSection.png" width="275" align="top" alt="Gestion de Windows">
  <img src="resource/image/PowerPC.png" width="275" align="top" alt="Gestion de l'alimentation">
</p>

- **🧰 Panneau système** — accès rapide au système, aux fonctions dangereuses, au nettoyage, à l'installateur de programmes, aux applications, à la diffusion en direct, aux processus, aux médias, aux modules et aux plugins.
- **🖥️ Gestion de Windows** — alimentation, verrouillage de l'écran, déconnexion, réseau, Wi‑Fi, redémarrage de l'Explorateur, luminosité, batterie, protection antivol et détecteur de mouvement.
- **🔋 Gestion de l'alimentation** — éteignez, redémarrez ou mettez le PC en veille prolongée immédiatement ou avec une minuterie. La saisie manuelle de l'heure et l'annulation de l'action planifiée sont disponibles.

</details>

<details>
<summary><b>🎵 Multimédia, souris et clavier</b></summary>

<br>

<p align="center">
  <img src="resource/image/playersettings.png" width="400" align="top" alt="Contrôle multimédia">
  <img src="resource/image/devicecontrol.png" width="359" align="top" alt="Clavier, souris et presse-papiers">
</p>

- **🎵 Contrôle multimédia** — gérez la lecture et le volume : pause/reprise, piste précédente/suivante, coupure du son et réglage du niveau de volume.
- **🖱️ Clavier, souris et presse-papiers** — contrôlez la souris et le clavier, saisissez du texte, envoyez des combinaisons de touches et travaillez avec le presse-papiers.

</details>

<details>
<summary><b>🖼️ Captures d'écran et enregistrement</b></summary>

<br>

<p align="center">
  <img src="resource/image/takescreenshot.png" width="480" align="top" alt="Captures d'écran">
  <img src="resource/image/recording.png" width="340" align="top" alt="Enregistrement">
  <img src="resource/image/recordingexample.png" width="340" align="top" alt="Exemple d'enregistrement d'écran">
</p>

- **🖼️ Captures d'écran** — obtenez une capture d'un ou de tous les moniteurs, activez l'affichage du curseur, choisissez le format d'image, la taille et le moniteur par défaut.
- **🎬 Enregistrement** — faites des captures d'écran et des photos avec la caméra, enregistrez la vidéo de la webcam, l'écran d'un ou de tous les moniteurs et le son d'un microphone choisi. Pour l'enregistrement, vous pouvez choisir l'appareil, le moniteur et la durée.

</details>

<details>
<summary><b>📊 Processus</b></summary>

<br>

<p align="center">
  <img src="resource/image/processmonitoring.png" width="400" align="top" alt="Surveillance des processus">
  <img src="resource/image/checkprocess.png" width="400" align="top" alt="Gestionnaire de processus">
</p>

- **📊 Surveillance des processus** — suivez le lancement des applications, utilisez une liste noire et recevez des notifications sur les processus détectés ou inconnus.
- **🗂️ Gestionnaire de processus** — consultez les processus en cours, les PID, la charge, les relations parent/enfant, utilisez la recherche et terminez le processus sélectionné.

</details>

<details>
<summary><b>🌐 Navigateur et applications</b></summary>

<br>

<p align="center">
  <img src="resource/image/browsercontrol.png" width="275" align="top" alt="Contrôle du navigateur">
  <img src="resource/image/installerapp.png" width="275" align="top" alt="Installation de programmes">
  <img src="resource/image/myaplication.png" width="275" align="top" alt="Mes applications">
</p>

- **🌐 Contrôle du navigateur** — changez de page, actualisez un onglet, effectuez des recherches, ouvrez de nouveaux onglets, faites défiler la page et fermez des onglets ou le navigateur.
- **🔧 Installation de programmes** — installez des applications via Chocolatey : choisissez des catégories, utilisez la recherche, l'installation multiple, mettez à jour les paquets obsolètes ou saisissez le nom du programme manuellement.
- **🈸 Mes applications** — ajoutez vos propres programmes avec un nom et un chemin de fichier, puis lancez-les, modifiez-les ou supprimez-les de la liste.

</details>

<details>
<summary><b>📂 Gestionnaire de fichiers</b></summary>

<br>

<p align="center">
  <img src="resource/image/filemanager.png" width="350" align="top" alt="Gestionnaire de fichiers">
  <img src="resource/image/Examplefilemanager.png" width="350" align="top" alt="Exemple d'affichage d'un fichier">
</p>

- **📂 Gestionnaire de fichiers** — consultez le répertoire actuel ainsi que le nombre de dossiers et de fichiers, passez d'un disque et d'un répertoire à l'autre, revenez en arrière et gérez les fichiers directement depuis Telegram.

</details>

<details>
<summary><b>🔘 Auto-clicker, blagues et fonctions dangereuses</b></summary>

<br>

<p align="center">
  <img src="resource/image/clicker.png" width="275" align="top" alt="Auto-clicker">
  <img src="resource/image/jokemenu.png" width="275" align="top" alt="Menu des blagues">
  <img src="resource/image/scaryfunc.png" width="275" align="top" alt="Fonctions dangereuses">
</p>

- **🔘 Auto-clicker** — lancez des clics automatiques de la souris ou du clavier et mettez-les en pause directement depuis Telegram.
- **🤡 Menu des blagues** — signal sonore, avertissements système, mouvements chaotiques de la souris, gel de l'écran, lecture audio, lecture vocale de texte et secousses de la fenêtre active.
- **⚠️ Fonctions dangereuses** — une section distincte pour les actions à risque élevé, notamment le déclenchement d'un BSOD et l'arrêt forcé d'un processus.

</details>

---

## 📂 Gestion des fichiers et des dossiers

PCGuardControl permet de travailler avec le système de fichiers de l'ordinateur sans accès direct au bureau.

| | Fonctionnalité | Description |
|:-:|:--|:--|
| 📁 | **Navigation dans les dossiers** | Passez d'un répertoire à l'autre et consultez leur contenu. |
| 📂 | **Création de dossiers** | Créez de nouveaux répertoires à l'emplacement choisi. |
| ✏️ | **Renommage** | Modifiez les noms des fichiers et des dossiers. |
| 🔍 | **Affichage du contenu** | Obtenez la liste des fichiers et dossiers du répertoire actuel. |
| 📥 | **Envoi vers le PC** | Envoyez des fichiers de Telegram vers l'ordinateur. |
| 📤 | **Téléchargement depuis le PC** | Recevez dans Telegram les fichiers dont vous avez besoin depuis l'ordinateur. |
| 🚀 | **Lancement de fichiers** | Ouvrez des fichiers et des programmes depuis le répertoire choisi. |
| 🗑️ | **Suppression** | Supprimez les fichiers et dossiers sélectionnés. |
| 🔗 | **Téléchargement par lien** | Téléchargez des fichiers sur le PC via un lien direct. |

---

## 🛠️ Fonctionnalités supplémentaires

| | Fonctionnalité | Description |
|:-:|:--|:--|
| 💻 | **Console** | Exécutez des commandes Windows à distance. |
| ✍️ | **Saisie de texte** | Saisissez du texte sur l'ordinateur via Telegram. |
| ⌨️ | **Combinaisons de touches** | Envoyez des raccourcis clavier personnalisés. |
| 📦 | **Presse-papiers** | Consultez et modifiez le contenu du presse-papiers. |
| 👀 | **Surveillance du presse-papiers** | Recevez des notifications en cas de modification. |
| 🗣️ | **Messages vocaux** | Envoyez de l'audio à lire sur l'ordinateur. |
| 🛡️ | **Pare-feu** | Gérez l'état du pare-feu Windows depuis le bot. |
| 🖥️ | **Gestion du moniteur** | Allumez ou éteignez le moniteur. |
| ⌨️ | **Verrouillage de la saisie** | Limitez l'utilisation de la souris et du clavier. |
| 🪫 | **Contrôle de la batterie** | Suivez la charge de l'ordinateur portable et recevez des notifications. |
| 🗂️ | **Redémarrage de l'Explorateur** | Redémarrez l'Explorateur Windows sans redémarrer le PC. |
| 🌐 | **Réseau et Wi‑Fi** | Gérez les fonctions réseau et les paramètres Wi‑Fi. |
| 👮 | **Protection antivol** | Activez un mode de protection pouvant verrouiller l'écran en cas de détection d'activité. |
| 🎥 | **Détecteur de mouvement** | Utilisez la caméra pour détecter un mouvement. |
| 🧩 | **Modules et plugins** | Étendez les capacités du bot grâce à des modules distincts et au gestionnaire de plugins. |
| 🧹 | **Panneau de nettoyage** | Accès rapide aux fonctions de nettoyage. |
| 🗓️ | **Planificateur de tâches** | Lancez des tâches à une heure donnée, quotidiennement ou selon un planning. |
| 💾 | **Sauvegardes de la configuration** | Créez une sauvegarde de la configuration et restaurez-la. |
| 🗃️ | **Import et sauvegardes de plugins** | Importez des plugins et créez-en des sauvegardes. |
| 🔌 | **Notifications USB** | Recevez des notifications lors de la connexion et de la déconnexion d'appareils USB. |
| 🔒 | **Blocage des périphériques de stockage USB** | Bloquez l'utilisation des périphériques de stockage USB et surveillez-la. |
| 📡 | **Surveillance en arrière-plan** | Surveillez le réseau et l'activité USB en arrière-plan. |
| 🔁 | **Redémarrage vers le BIOS/UEFI** | Redémarrez l'ordinateur directement dans le BIOS/UEFI. |
| ⚡ | **Mode d'alimentation** | Choisissez un mode d'alimentation Windows. |
| ℹ️ | **Informations sur l'ordinateur** | Consultez les informations sur l'ordinateur. |
| 🪟 | **Gestion des fenêtres** | Gérez les fenêtres actives. |
| 🚫 | **Blocage d'utilisateurs** | Bloquez des utilisateurs et définissez des messages individuels pour les utilisateurs bloqués. |
| 🎹 | **Enregistrement des frappes** | Enregistrez les frappes du clavier en plus de la saisie de texte habituelle. |

---

## 🖼️ Gestion du fond d'écran

| | Fonctionnalité | Description |
|:-:|:--|:--|
| 📥 | **Envoi d'une image** | Enregistrez l'image souhaitée sur l'ordinateur. |
| 🎨 | **Définition du fond d'écran** | Envoyez une image via Telegram et définissez-la comme fond du bureau. |

---

## 💬 Notifications

| | Fonctionnalité | Description |
|:-:|:--|:--|
| 📝 | **Notifications système** | Affichez des messages sur l'ordinateur. |
| 🔔 | **Notifications du bot** | Activez ou désactivez les notifications via le panneau. |
| 🚀 | **Notification au lancement** | Configurez la notification au lancement du bot : apparence, fréquence, niveau de détail et champs sélectionnables. |
| 📢 | **Notification de mises à jour** | Le bot peut signaler la sortie d'une nouvelle version. |
| 💡 | **Astuces** | Si nécessaire, vous pouvez activer des astuces pour certaines fonctions. |

---

## 🤖 Configuration du bot

Depuis Telegram, vous pouvez ouvrir un panneau de configuration distinct et gérer :

- **les administrateurs** — ajouter et supprimer des administrateurs, ainsi que configurer séparément pour chacun l'accès aux fonctions et sections du bot nécessaires ;
- le jeton du bot Telegram ;
- le proxy ;
- les utilisateurs ;
- le répertoire de configuration.

---

## 🖥️ Systèmes pris en charge

| Système | Prise en charge | Remarque |
|:--|:-:|:--|
| Linux | ❌ | Non pris en charge |
| macOS | ❌ | Non pris en charge |
| Windows 7 | ✔️ | Pour le démarrage automatique, une activation manuelle via `msconfig` peut être nécessaire |
| Windows 8 | ✔️ | Le démarrage automatique peut être vérifié via `Gestionnaire des tâches → Démarrage` |
| Windows 10 | ✔️ | Pris en charge |
| Windows 11 | ✔️ | Pris en charge |

---

## ⚠️ Informations importantes

> - Le projet est **propriétaire** et n'a pas de code source ouvert.
> - Les fonctions de contrôle à distance, de gestion des processus, de saisie, de fichiers et de système peuvent attirer l'attention des antivirus.
> - Ne téléchargez le programme que depuis une source de confiance.
> - N'utilisez pas le même jeton Telegram simultanément dans plusieurs instances du programme.
> - Avant d'utiliser les fonctions de la section **Fonctions dangereuses**, vérifiez attentivement l'action choisie.
> - Utilisez le programme uniquement sur votre propre ordinateur ou sur des appareils que vous avez le droit de contrôler.

### Qu'est-ce que `update.exe` ?

`update.exe` sert à mettre à jour PCGuardControl. Il permet de télécharger et d'installer une nouvelle version sans réinstallation manuelle complète.

### À propos des détections par les antivirus

Certains antivirus peuvent réagir aux programmes de contrôle à distance en raison de leurs fonctions de travail avec le système, les processus, les fichiers, la saisie et le réseau.

Si l'antivirus affiche un avertissement :

1. assurez-vous que le fichier provient d'une source officielle ou de confiance ;
2. vérifiez le fichier avec les moyens dont vous disposez ;
3. ne l'ajoutez aux exclusions que si vous êtes sûr de l'origine du fichier.

### 🚨 Avertissement

> **Les développeurs ne sont pas responsables d'une utilisation illégale ou non autorisée du programme.**
>
> N'utilisez pas PCGuardControl pour accéder à des appareils tiers sans autorisation, interférer avec les systèmes d'autrui ou effectuer des actions contraires à la loi et aux droits d'autrui.

---

## ⚙️ Configuration du script

Il existe deux façons d'effectuer la configuration initiale.

### Option 1 — automatique

1. Lancez le programme.
2. Si `settings.ini` est absent, il sera créé automatiquement.
3. Indiquez le jeton du bot Telegram et l'ID de l'administrateur.

### Option 2 — manuelle

Créez à côté du programme le fichier `settings.ini` :

```ini
[BotConfig]
token = YOUR_BOT_TOKEN
admin_list = 123456789, 987654321

[Proxy]
use_proxy = False
proxy_type = http
proxy_url = ip:port
proxy_user =
proxy_pass =
```

> 💡 La section `[Proxy]` est facultative. Si vous n'utilisez pas de proxy, laissez `use_proxy = False`. Si nécessaire, le programme peut créer automatiquement les paramètres manquants.

---

## 🌐 Configuration du proxy

Un proxy peut être utilisé si la connexion directe à Telegram est indisponible ou si un autre itinéraire de connexion est nécessaire.

<table>
<tr>
<td valign="top" width="50%">

**Avec identifiant et mot de passe**

```ini
[Proxy]
use_proxy = True
proxy_type = http
proxy_url = 45.67.89.10:3128
proxy_user = mylogin
proxy_pass = mypassword
```

</td>
<td valign="top" width="50%">

**Sans authentification**

```ini
[Proxy]
use_proxy = True
proxy_type = http
proxy_url = 45.67.89.10:3128
proxy_user =
proxy_pass =
```

</td>
</tr>
</table>

Types pris en charge : `http`, `https`, `socks5`.

> ⚠️ Les proxys publics gratuits sont souvent instables et peuvent cesser de fonctionner à tout moment.

Si le proxy est indisponible au lancement, le bot effectue jusqu'à **3 tentatives de connexion**, puis désactive le proxy et démarre avec une connexion directe. Si le proxy cesse de fonctionner pendant l'exécution du bot, celui-ci bascule également sur la connexion directe et envoie une notification dans Telegram.

Vous pouvez configurer ou changer le proxy directement dans le bot :

**Panneau du bot → Configuration du bot → Proxy**

---

## 🔑 Comment obtenir les données de lancement

### 1. Jeton du bot Telegram

1. Ouvrez [@BotFather](https://t.me/BotFather).
2. Envoyez la commande `/newbot`.
3. Suivez les instructions de Telegram.
4. Copiez le jeton reçu dans le paramètre `token` du fichier `settings.ini`.

Exemple de format :

```text
123456789:ABCDefghIJKLMNOPQRSTUVWXYZ
```

> 🔐 **Ne communiquez jamais le véritable jeton de votre bot.** Il permet d'accéder au contrôle du bot.

### 2. ID Telegram de l'administrateur

Vous pouvez obtenir votre ID Telegram via des bots d'information spécialisés, par exemple `@userinfobot`.

Ajoutez l'ID dans :

```ini
admin_list = 123456789
```

Pour plusieurs administrateurs, indiquez les ID séparés par des virgules :

```ini
admin_list = 123456789, 987654321
```

---

<div align="center">

⬆️ [Haut de page](#️-pcguardcontrol)

</div>