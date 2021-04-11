Welcome to the Projet_Admin2 wiki!

# Analyse du services DNS:

## Besoins techniques
Il faut une solution permettant à chaque poste de l'entreprise 

## Identification et comparaison des solutions possibles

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

### sources

* BIND DNS: Pros, Cons and Alternatives, NS1 
https://ns1.com/resources/bind-dns-pros-cons-and-alternatives

* How OpenDNS, PowerDNS and MaraDNS remained unaffected by the DNS cache poisoning vulnerability , Zdnet (Dancho Danchev - 25 Juillet 2008) https://www.zdnet.com/article/how-opendns-powerdns-and-maradns-remained-unaffected-by-the-dns-cache-poisoning-vulnerability/

* Comparison of DNS server software (Wikipédia - 15 Mai 2021) 
https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software

## Choix, descriptif et justification de la solution

### NOTRE CHOIX

Nous avons choisis d'utiliser Bind comme résolveur et SOA

* Malgré que ce soit le plus ancien, ca reste le plus utilisé au monde à l'heure actuelle. Le fait qu'il soit plus ancien veut aussi dire que les forums ainsi que la documentation est plus extensive.
* Il s'agit également du serveur que nous avons déjà configuré lors de nos séances du premier quadri.



## éléments de configuration

* faire un `docker pull resystit/bind9` afin d'obtenir l'image
* ensuite il faut faire tourner le contenaire avec un `docker run`
* finalement il faut rentrer dans le contenaire et cree la configuration dans `/etc/bind/named.conf`
