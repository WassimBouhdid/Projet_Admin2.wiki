Welcome to the Projet_Admin2 wiki!

# Analyse des divers services:

## DNS

### Dnsmasq
* **Avantages**
1. simplicité de configuration
2. un seul fichier pour toute les config
3. open source
4. beaucoup de documentation
* **Inconvenients**
1. Pas possible de l'utiliser comme SOA
2. Crée en 2001 (ancien)
3. Ne fonctionne pas sur windows

### MaraDns
* **Avantages**
1. Bonne securitée
2. open source
3. facile a utiliser
* **Inconvenients**
1. Nessecite un redemarage quand on fait des changements
2. Ne fonctionne que partiallement sur windows

### Bind (9) [CHOIX]
* **Avantages**
1. Documentation extensive
2. Compatible avec tout les OS
3. Enormement utiliser
4. Tres stable
5. Facile a implementer
6. Permet d'etre un resolver ou un SOA
7. open source
8. supporte IPV6
9. Couvre toutes les fonctionalites DNS basic
* **Inconvenients**
1. Ancien (2000)
2. Nessecite un redemarage apres un changement de config
3. Pas d'APIs
4. Pas d'integration CI/CD
5. Functionnalites de routage de traffic pas optimal


## WEB
### Apache [CHOIX]
* **Avantages**

* **Inconvenients**

### Nginx [CHOIX]
* **Avantages**

* **Inconvenients**


## Mail
### [SMTP] Exim [CHOIX]
* **Avantages**
1. Tres bonnes performances
2. Grande documentation
3. Le plus utilisé
4. Supporte MySQL de base
5. 3 systemes de logs pour prevenir le spam
6. open source
* **Inconvenients**

### [SMTP] Postfix
* **Avantages**
1. Junk mail control
2. support DB
3. Bonne documentation
4. Bonne performances
* **Inconvenients**

### [IMAP/POP] Dovecot
* **Avantages**

* **Inconvenients**

### [IMAP] UW IMAP
* **Avantages**

* **Inconvenients**

## VOIP

Asterisk

