sudo apt update
sudo apt install -y software-properties-common

# Add the PHP PPA
sudo add-apt-repository ppa:ondrej/php -y

# Update again after adding the PPA
sudo apt update

# Install PHP 8.1 and desired modules
sudo apt install -y php8.1 php8.1-cli php8.1-common php8.1-fpm php8.1-mbstring php8.1-xml php8.1-mysql php8.1-curl php8.1-zip
