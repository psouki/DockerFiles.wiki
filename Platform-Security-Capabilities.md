See if php8.1 is available at all


mkdir ~/php81-install && cd ~/php81-install


wget https://packages.sury.org/php/pool/main/p/php8.1/php8.1_8.1.27-1+ubuntu20.04.1+deb.sury.org+1_amd64.deb
wget https://packages.sury.org/php/pool/main/p/php8.1/php8.1-cli_8.1.27-1+ubuntu20.04.1+deb.sury.org+1_amd64.deb
wget https://packages.sury.org/php/pool/main/p/php8.1/php8.1-common_8.1.27-1+ubuntu20.04.1+deb.sury.org+1_amd64.deb


sudo dpkg -i php8.1-common_*.deb
sudo dpkg -i php8.1-cli_*.deb
sudo dpkg -i php8.1_*.deb

sudo apt-get -f install

