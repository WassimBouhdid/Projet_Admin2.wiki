## Besoins techniques
L'entreprise souhaite utiliser leur ERP Web pour la gestion des contacts clients, les commandes, les stocks et l'organisation de production. Cet outils ne peux être accessible que depuis le réseau interne.

Un portail Web doit être disponible publiquement, il doit présenter les produits fourni par l'entreprise. il doit également y avoir un site de vente en ligne qui est accessible uniquement aux revendeurs B2B.

Il faut donc un serveur Web capable d'héberger les différentes pages des différents site. Il doit aussi contenir le client ERP de l'entreprise. Ce serveur doit etre capable de comprendre le protocole HTTP

## Identification et comparaison des solutions possibles
## Comparatif

## Choix, descriptif et justification de la solution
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

## éléments de configuration
