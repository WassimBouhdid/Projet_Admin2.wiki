Welcome to the Projet_Admin2 wiki!

# Analyse des divers services:

## DNS

### Dnsmasq
* **Avantages**
1. simplicité de configuration
2. un seul fichier pour toute les config
3. open source
4. beaucoup de documentation
* **Inconvénients**
1. Pas possible de l'utiliser comme SOA
2. Crée en 2001 (ancien)
3. Ne fonctionne pas sur windows

### MaraDns
* **Avantages**
1. Bonne sécurité
2. open source
3. facile a utiliser
* **Inconvénients**
1. Nécessite un redémarrage quand on fait des changements
2. Ne fonctionne que partiellement sur windows

### Bind (9) [CHOIX]
* **Avantages**
1. Documentation extensive
2. Compatible avec tout les OS
3. Énormément utiliser
4. Très stable
5. Facile à implémenter
6. Permet d'être un résolveur ou un SOA
7. open source
8. supporte IPV6
9. Couvre toutes les fonctionnalités DNS basic
* **Inconvénients**
1. Ancien (2000)
2. Nécessite un redémarrage après un changement de config
3. Pas d'APIs
4. Pas d'intégration CI/CD
5. Fonctionnalités de routage de trafic pas optimal


## WEB
### Apache [CHOIX]
* **Avantages**
1. gratuit et open-source
2. très puissant 
3. facilement    configurable    même pour des configuration complexe
4. très bonne documentation
* **Inconvénients**
1. gestion  des  requêtes  sur base   de   processus   :   1 thread par requête  
2. grosse utilisation des ressources système 

### Nginx [CHOIX]
* **Avantages**
1. gratuit et open-source
2. faible   utilisation   des   ressource système (ram/cpu)
3. facilement configurable
4. rapide et évolutif
5. cache et load-balancing
6. gestion   des   requêtes   sur   base d’événements ●bonne documentation
* **Inconvénients**
1. nécessite    des    modules supplémentaire pour certaines    fonctionnalités plus complexe

### Lighttpd
* **avantages ** *
1. gratuit et open-source
2. très simple  à  configurer  pour  des pages statique
3. rapide et évolutif
* ** Inconvénients ** *
1. documentation moyenne 
2. problème de stabilité

 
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
1. plus complex

### [SMTP] Postfix
* **Avantages**
1. Junk mail control
2. support DB
3. Bonne documentation
4. Bonne performances
* **Inconvénients**
1. tres complex (surtout installer et configurer la base)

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

## VOIP

### Asterisk [CHOIX]
numero un mondial, enorme documentation, facile a implementer, stable et rapide 
