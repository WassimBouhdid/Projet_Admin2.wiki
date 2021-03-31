## Besoin techniques
L'entreprise dois avoir 3 types d'adresse mails:
1. un adresse mail pour chacun de ses employés
2. une adresse mail de contact qui est automatiquement redirigée vers l'adresse mail de la secrétaire
3. une adresse mail commerciale redirigée vers les commerciaux

Les employé doivent pouvoir consulter leurs mails ainsi que d'en envoyé à l'aide d'un client mail classique peux importe ou ils se trouvent. que ce soit a domicile, en déplacement ou au travail.

## Identification et comparaison des solutions possibles
## descriptif des solutions
## comparatif
### [SMTP] Exim 
* **Avantages**
1. Très bonnes performances
2. Grande documentation
3. Le plus utilisé
4. Supporte MySQL de base
5. 3 systèmes de logs pour prévenir le spam
6. open source
* **Inconvénients**
1. plus complexe

### [SMTP] Postfix [CHOIX]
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

## Choix, descriptif précis et justification de la solution

### Notre Choix
Nous avons choisi comme SMTP Postfix et comme IMAP Dovecot. Concernant Postfix, nous le choisissons au lieu d'emix4 parce que plus de ressources sont disponible en ligne pour Postfix étant donné que beaucoup de personne l'utilise. Par rapport a Dovecot, il s'agit d'un service facile a mettre en place et qui fonctionne ptrès bien.
* Ils ont tous les 2 été présentés en classe.
* Pour Postfix, malgré la modernité de "emix4", plus de ressources en lignes sont disponible pour postfix car beaucoup de personne l'utilisent.
* Dovecot est relativement simple a mettre en place et fonctionne très bien.

## élément de configuration