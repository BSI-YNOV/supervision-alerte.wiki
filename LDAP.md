# Configuration de LDAP

La configuration de LDAP permet aux utilisateurs/administrateur d'utiliser leur compte Active Directory pour pouvoir se connecter au serveur.  

## Zabbix 

Pour zabbix, les informations nécessaires sont: 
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

## Grafana

Sur Grafana, la configuration LDAP se fait dans le fichier `/etc/grafana/ldap.toml`  

En premier lieu, on configure le server LDAP (ici l'AD) sur le port 389. 
```ini
[[servers]]
# Ldap server host (specify multiple hosts space separated)
host = "127.0.0.1"
# Default port is 389 or 636 if use_ssl = true
port = 389
# Set to true if LDAP server should use an encrypted TLS connection (either with STARTTLS or LDAPS)
use_ssl = false
# If set to true, use LDAP with STARTTLS instead of LDAPS
start_tls = false
# set to true if you want to skip SSL cert validation
ssl_skip_verify = false
# set to the path to your root CA certificate or leave unset to use system defaults
# root_ca_cert = "/path/to/certificate.crt"
# Authentication against LDAP servers requiring client certificates
# client_cert = "/path/to/client.crt"
# client_key = "/path/to/client.key"
```
On renseigne ensuite les creds de notre compte de service de supervision.
```ini
# Search user bind dn 
bind_dn = "CN=my_service_account,DC=foo,DC=bar"
bind_password = "p@ssw0rd"

# User search filter. As we use LDAP, it should be samaccountname
search_filter = "(sAMAccountName=%s)"

# An array of base dns to search through
search_base_dns = ["dc=foo,dc=bar"]
```
Pour finir, on configure la création automatique des comptes à la première connection ainsi que l'attribution des droits en fonction des groupes de l'utilisateur. Ici, les membres du groupes "groupe-admin" seront automatiquement admin dans Grafana. 
```ini
# Specify names of the ldap attributes your ldap uses
[servers.attributes]
name = "givenName"
surname = "sn"
username = "cn"
member_of = "memberOf"
email =  "email"

# Map ldap groups to grafana org roles
[[servers.group_mappings]]
group_dn = "CN=groupe-admin,DC=foo,DC=bar"
org_role = "Admin"
grafana_admin = true
```
  
Afin que nos modifications soient prises en compte, il faut spécifier le fichier `/etc/gafana/ldap.toml` dans le fichier `/etc/grafana/grafana.ini` comme cela.
```ini
[auth.ldap]
enabled = true
config_file = /etc/grafana/ldap.toml

# Allow new Grafana users to be created
allow_sign_up = true
```
  
**Ne pas oublier de redémarrer les services pour que les changements soient pris en compte. **

### P'tit tips
Afin d'avoir les dn correct du premier coup, il est possible de les copier/coller en tapant la commande suivante dans une fenêtre powershell sur l'AD. 
```powershell
Get-ADUser {{ username }} -Property Name,MemberOf,DistinguishedName | fl
```