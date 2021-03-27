Welcome to the Projet_Admin2 wiki!

# Analyse des divers services:

## DNS

### Dnsmasq
* **Avantages**
1. simplicité de configuration
2. un seul fichier pour toutes les configurations
3. open source
4. beaucoup de documentation
* **Inconvénients**
1. Pas possible de l'utiliser comme SOA
2. Crée en 2001 (ancien)
3. Ne fonctionne pas sur Windows

### MaraDns
* **Avantages**
1. Bonne sécurité
2. open source
3. facile à utiliser
* **Inconvénients**
1. Nécessite un redémarrage quand on fait des changements
2. Ne fonctionne que partiellement sur Windows

### Bind (9) [CHOIX]
* **Avantages**
1. Documentation extensive
2. Compatible avec tous les OS
3. Énormément utilisé
4. Très stable
5. Facile à implémenter
6. Permet d'être un résolveur ou un SOA
7. open source
8. supporte IPV6
9. Couvre toutes les fonctionnalités DNS basic
* **Inconvénients**
1. Ancien (2000)
2. Nécessite un redémarrage après un changement de configuration
3. Pas d'APIs
4. Pas d'intégration CI/CD
5. Fonctionnalités de routage de trafic pas optimal
### NOTRE CHOIX
Nous avons choisis d'utiliser Bind comme résolveur et SOA
* Malgré que ce soit le plus ancien, ca reste le plus utilisé au monde à l'heure actuelle.
* Il s'agit également du serveur que nous avons déjà configuré lors de nos séances du premier quadri.

## WEB
### Apache [CHOIX]
* **Avantages**
1. gratuit et open-source
2. très puissant 
3. facilement configurable même pour des configuration complexe
4. très bonne documentation
* **Inconvénients**
1. gestion des requêtes sur base de processus : 1 thread par requête  
2. grosse utilisation des ressources système 

### Nginx [CHOIX]
* **Avantages**
1. gratuit et open-source
2. faible utilisation des ressource système (ram/cpu)
3. facilement configurable
4. rapide et évolutif
5. cache et load-balancing
6. gestion des requêtes sur base d’événements 
7. bonne documentation
* **Inconvénients**
1. nécessite des modules supplémentaires pour certaines fonctionnalités plus complexes

### Lighttpd
* **avantages ** *
1. gratuit et open-source
2. très simple  à  configurer  pour  des pages statique
3. rapide et évolutif
* ** Inconvénients ** *
1. documentation moyenne 
2. problème de stabilité

### Notre Choix
Nous avons choisis d'utiliser Apache comme serveur Web 
* Il s'agit également du serveur Web le plus utilisé bien que en concurrence avec Nginx
* Nous l'avons également configurer lors des TP du Q1.
 
## Mail
### [SMTP] Exim [CHOIX]
* **Avantages**
1. Très bonnes performances
2. Grande documentation
3. Le plus utilisé
4. Supporte MySQL de base
5. 3 systèmes de logs pour prévenir le spam
6. open source
* **Inconvénients**
1. plus complexe

### [SMTP] Postfix
* **Avantages**
1. Junk mail control
2. support DB
3. Bonne documentation
4. Bonne performances
* **Inconvénients**
1. très complexe (surtout installer et configurer la base)

### [IMAP/POP] Dovecot [CHOIX]
* **Avantages**
1. Documentation extensive
2. permet d'indexer les mails
3. Bonne compatibilité avec postfix

* **Inconvénients**
1. Pas de support pour STMPUTF8 (mais inutile dans notre cas)

### [IMAP] UW IMAP
* **Avantages**

* **Inconvénients**

### Notre Choix
Nous avons choisi comme SMTP Postfix et comme IMAP Dovecot.
* Ils ont tous les 2 été présentés en classe.
* Pour Postfix, malgré la modernité de "emix4", plus de ressources en lignes sont disponible pour postfix car beaucoup de personne l'utilisent.
* Dovecot est relativement simple a mettre en place et fonctionne très bien.

## VOIP

### Asterisk [CHOIX]
numéro un mondial, énorme documentation, facile à implémenter, stable et rapide 

###Notre Choix
Nous avons opté pour asterisk parce qu'il regroupe SIP et RTP.
* Nous avons facilement configurer notre service VOip grace a Asterisk.
* nous avons démarré d'une image d'Ubuntu où on y a installé Asterisk afin d'obtenir un controle totale sur nos configurations.
