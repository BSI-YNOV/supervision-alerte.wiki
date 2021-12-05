# Configuration de LDAP

## Zabbix 

La configuration de LDAP permet aux utilisateurs/administrateur d'utiliser leur compte Active Directory pour pouvoir se connecter au serveur.  
Les informations nécessaires sont: 
- Compte de service sur l'active directory (droit d'utilisateur lambda)
- Ouverture du port 389 sur le(s) firewall
- Le DN du domaine
- L'attribut qui permet d'identifier les comptes utilisateurs dans l'AD (*samaccountname* en général)

Voici un exemple de configuration (Administration -> Authentification -> Paramètres LDAP)  
  
![Exemple de configuration](img/ldap-config.png)  
Il est possible de renseigner un compte utilisateur pour tester la validité des paramètre précédemment renseignés. Cela devrait marcher avec votre compte BSI ynov.  
Ensuite, une fois la connection LDAP validée, un compte utilisateur doit être créé pour autorisé les connections. LDAP va **unquiement chercher les mots de passes dans l'Active Directory**, rien d'autre. Cet utilisateur doit être rajouté à un groupe auquel on aura spécifiquement autorisé la connection LDAP  
![Groupe de connection LDAP](img/LDAP-group.png)  
Le nom d'utilisateur doit coïncider avec celui dans l'AD. Lors de la création du compte sur zabbix, il est demandé de renseigner un mot de passe: un simple *123* peut faire l'affaire. Ce n'est pas grave car une fois rajouté au groupe d'authentification LDAP, zabbix ira intéroger l'AD.  
![User LDAP](img/ldap-user.png)    