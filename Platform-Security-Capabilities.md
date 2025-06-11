sudo apt update
sudo apt install -y software-properties-common ca-certificates lsb-release apt-transport-https

# Clean any previous incomplete setup
sudo add-apt-repository --remove ppa:ondrej/php || true

# Re-add the PHP PPA
sudo add-apt-repository ppa:ondrej/php -y

# Refresh repo data
sudo apt update

