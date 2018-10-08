# Acs-ControlPanel

## Installation

_**This guide has been written under the pretence that it will be installed on an Ubuntu18 server although this can be done on other systems**_

    sudo apt update
    sudo apt install mysql-server
    sudo mysql_secure_installation
    sudo apt install apache2
    sudo ufw allow 'Apache'
    sudo apt install php libapache2-mod-php php-mysql
    sudo nano /etc/apache2/mods-enabled/dir.conf

move the index.php to the first position like so:

    <IfModule mod_dir.c>
        DirectoryIndex index.php index.html index.cgi index.pl index.xhtml index.htm
    </IfModule>

    sudo systemctl restart apache2
    sudo apt install php-json php-curl
