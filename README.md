# Installer l'extension dans Kodi

Extension vidéo pour Kodi : elle parcourt votre serveur Jellyfin sans copier sa bibliothèque et,
au clic sur Lecture, affiche la liste des liens (résolution, HDR, audio, taille).

**État de cette notice** : la doc officielle de Kodi (kodi.wiki) n'a pas pu être relue par
l'outil qui a écrit ce fichier (page protégée contre les robots). Les noms d'écrans ci-dessous
sont donc **non vérifiés** ; ils suivent la présentation habituelle de Kodi 19 et suivants.
Si un nom diffère chez vous, la doc officielle fait foi : https://kodi.wiki/

## 1. Autoriser les sources inconnues (non vérifié)

Réglages → Système → Extensions → activer « Sources inconnues », puis confirmer.

## 2. Ajouter la source web (non vérifié)

1. Réglages → Gestionnaire de fichiers → Ajouter une source.
2. Adresse : `https://epicureansailing.github.io/extension-kodi-public/`
3. Nommer la source, par exemple `extension`, puis valider.

## 3. Installer le dépôt, puis l'extension (non vérifié)

1. Réglages → Extensions → Installer depuis un fichier zip → choisir la source `extension`
   → `repository.extensionkodi-1.0.0.zip`.
2. Extensions → Installer depuis un dépôt → « Dépôt Extension Kodi » → Extensions vidéo
   → « Extension Kodi » → Installer.

## 4. Régler le serveur (non vérifié)

Extensions → Mes extensions → Extensions vidéo → « Extension Kodi » → Configurer :
adresse du serveur (avec `http://` et le port), compte, mot de passe. Ces informations restent
dans Kodi ; elles ne sont jamais dans le code de l'extension.

## 5. Utiliser

Ouvrir l'extension : Films, Séries, Reprendre, Recherche. Au clic sur Lecture, choisir un lien
dans la liste : le flux choisi est lu directement, sans conversion par le serveur. Si le serveur
refuse ou ne répond pas, Kodi affiche l'erreur du serveur avec son code ; l'extension continue.

## Version de Kodi visée

`xbmc.python` 3.0.0 (Kodi 19 « Matrix » et suivants). Version exacte de l'appareil : non vérifiée.
