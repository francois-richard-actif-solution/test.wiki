# Installer Ubuntu :
Vérifier que l’ordinateur acheter est dans cette [liste](https://doc.ubuntu-fr.org/liste_portables_asus).
Télécharger la version d’Ubuntu correspondant (fichier.iso).
Si l’installation se fait via clé USB :
+ Formater la clef USB en « FAT32 ».
+ Télécharger « Universal Usb Installer » et transformer le fichier.iso en installateur sur la clé. 
Suivre l’installation d’Ubuntu.

Problème pouvant arriver avec l’installation Ubuntu :
- manager for UID 121 : le driver de la carte graphique n’est pas à jour. Peut être contourner en écrivant « apci=off » dans le grub à la fin de la ligne commençant par « linux ».
- ## # Écran noir ou freeze au démarrage : carte graphique pas compatible. La désactiver en écrivant « nomodeset » ou bien « nouveau,modeset=0 » dans le grub à la fin de la ligne commençant par « linux ».*
## Astuce ubuntu :
+ pour accéder au grub : l’acces au grub est automatique si il y a plusieur option de démarage (notamment sur un clef USB). Sinon, appuyer sur Shift au démarrage, si cela ne fonctionne pas, appuyer sur échappe APRÈS être sorti du bios. 
+ La commande « uname -r » donne la version actuelle du kernel.
+ La commande « ubuntu-drivers devices » donne la version de la carte graphique.

# Installation des programme sur l’ordinateur :
Toute l’installation peut ce faire dans un terminal.
## création d’un dossier projet :
Créer le dossier projet :
```
mkdir Projet
cd Projet/
```
## installer git :
Installer git et importer les projets :
```
sudo apt-get install git
git status
git clone https://github.com/xtuc/escale-app.git
git clone https://github.com/xtuc/rh-escale.com.git
git clone https://github.com/xtuc/escale-admin.git
```
## Installer curl :
```
sudo apt install curl
```
## installer pip et ansible :
```
sudo apt install python-pip
```
Si pip fait cette erreur : AttributeError: 'module' object has no attribute 'SSL_ST_INIT' 
alors faire :
```
sudo python -m easy_install --upgrade pyOpenSSL
sudo pip install --upgrade pip 
sudo pip install --upgrade virtualenv
```
## installer npm et composer :
vérifier sa version de php et la réinstaller si trop ancienne ( < 7.1) :
```
php -v
```
si la version n'est pas bonne : 
```
sudo apt-get purge 'php7*'
sudo apt-get install php-7.1
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
```
ou
```
sudo apt install --no-install-recommends php7.1 php7.1-fpm php7.1-mysql php7.1-curl php7.1-json php7.1-gd php7.1-mcrypt php7.1-msgpack php7.1-memcached php7.1-intl php7.1-sqlite3 php7.1-gmp php7.1-geoip php7.1-mbstring php7.1-redis php7.1-xml php7.1-zip
```
puis installer npm et composer.
```
sudo apt-get install npm
sudo apt-get install composer
```
## installer MongoDB :
Installer mongo avec la une clef de sécurtité.
```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 –recv 0C49F3730359A14518585931BC711F9BA15703C6
echo "deb [ arch=amd64,arm64 ] http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list
sudo apt update 
sudo apt install mongodb-org -y
sudo sed -i 's/127\.0\.0\.1/0\.0\.0\.0/g' /etc/mongod.conf
```
puis exécuter la commande suivante pour lancer mongo :
```
service mongod start
```
## Installer MySQL :
Installer MySQL, penser a mettre un mot de passe (« password » si vous n’avez pas d’inspiration, mais mettez un mot de pas quoi qu’il arrive)
```
sudo apt install mysql-server
```
la commande suivante peut également sécuriser MySQL :
```
sudo mysql_secure_installation
```
autre commande :
+ Build les container avec `sudo docker-compose -f docker-compose.dev.yml up`
+ Création d'un url avec `php app/console --env=dev provider:server:run --provider sergic`
+ Dump le fichier Mysql à l'adresse localhost:8080 dans l'interface graphique mysql.
## Installer react :
```
sudo apt-get install -y nodejs
sudo gedit /etc/apt/sources.list.d/nodesource.list
```
ajouter les ligne suivante dans ce fichier
```
deb https://deb.nodesource.com/node_8.x xenial main
deb-src https://deb.nodesource.com/node_8.x xenial main
```
executer les commande suivante :
```
curl -s https://deb.nodesource.com/gpgkey/nodesource.gpg.key | sudo apt-key add -
sudo apt-get update
sudo apt-get install nodejs
sudo npm install --global create-react-app
```
## Installer escale-app-dev-server
aller à : https://github.com/xtuc/escale-app-dev-server/releases/tag/v0.0.1
Télécharger escale-app-dev-server
Faite la commande : 
```
sudo mv ~/Téléchargements/escale-app-dev-server /usr/bin && chmod +x /usr/bin/escale-app-dev-server
```
Vous pouvez utiliser la commande : escale-app-dev-server
## Importation DB dans phpmyadmin
Lors de l’importation des dump d’eScale dans phpmyadmin il faut penser à aussi importer les user et leurs droits suivant :
- Carton
- Central
- Sergic_EAA
- actifsolution
## installer neovim
```
sudo apt-get install neovim
```
créer le fichier « ~/.config/nvim/ » et écrire ceci pour valider les plugins de neoVim :
```
source /etc/vim/vimrc
```
changer le fichier de configuration situé "/etc/vim/vimrc" par un fichier contenant toutes les bonnes options