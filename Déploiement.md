## Création d'une image bootable

- Utiliser [Raspberry pi imager](https://www.raspberrypi.com/software/)

## Connexion internet

### IUT :

La configuration est gérée par DHCP. Il faut en revanche prendre la peine d'installer htpdate pour la mise à l'heure, le NTP n'étant pas autorisé.

### Reseau WIFI personnel (Pour de la configuration) :

- Creer un fichier ssh dans la carte sd bootable.
- Creer un fichier `wpa_supplicant.conf` dans la carte sd :
  - Ajouter les information du reseau WIFI:
```
  country=FR
  ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
  network={
      ssid="YOUR_NETWORK_NAME"
      psk="YOUR_PASSWORD"
  }
```

- Lancer la raspberry et se connecter en ssh dessus.

## Setup raspbery

Une fois la raspberry lancée et connectée à internet :

1. Mettre à jour la raspberry : `sudo apt update` et `sudo apt upgrade`
2. Installer les librairies graphiques : `sudo apt-get install --no-install-recommends xserver-xorg x11-xserver-utils xinit openbox`
3. Installer chromium : `sudo apt-get install --no-install-recommends chromium-browser`
4. Installer htpdate: `sudo apt install htpdate`
5. [Installer cockpit](https://cockpit-project.org/running#debian) (Interface de management web)
6. Sécuriser SSH
7. Mettre la configuration de démarrage openbox suivante :

TO DO

## Securiser SSH

Pour sécuriser le ssh, il faut créer le groupe _ssh (s'il n'existe pas déjà).
Ensuite, il faut ajouter à la fin du fichier `/etc/ssh/sshd_config` la ligne suivante :
```
AllowGroups _ssh
```

Et enfin, ajoutez les utilisateurs au groupe avec `sudo usermod -aG _ssh utilisateur`
