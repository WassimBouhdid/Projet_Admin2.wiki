sudo apt update
sudo apt upgrade

Next, install a few prerequisite packages which let apt use packages over HTTPS:
`sudo apt install apt-transport-https ca-certificates curl gnupg2 software-properties-common`