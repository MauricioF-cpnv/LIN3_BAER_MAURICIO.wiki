# Prérequis
## Configuration NTP
Voir [chapitre précédent [NTP]](https://github.com/MauricioF-cpnv/LIN3_BAER_MAURICIO/wiki/Protocole-NTP)
## Configuration DNS
### Configuration sous Windows
#### Changement du nom de la machine Windows
Avant de commencer il faudra changer le nom de la machine Windows. Pour cela, il faudra nous munir du nom actuel de la machine:
````
hostname
````

Cette valeur devra ensuite être utilisé dans le champ _current_name_
````
WMIC computersystem where caption='current_name' rename new_name
````
Pour notre machine Windows Amazon cela donne:
````
WMIC computersystem where caption='EC2AMAZ-4D42EES' rename db
````
Le serveur devra être redémarré afin d'obtenir son nouveau nom
#### Edition du fichier hosts
````
echo 10.3.1.5 ssh.lin3.cpnv.ch >> %WINDIR%\system32\drivers\etc\hosts
echo 10.3.1.6 fs.lin3.cpnv.ch >> %WINDIR%\system32\drivers\etc\hosts
echo 10.3.1.7 db.lin3.cpnv.ch >> %WINDIR%\system32\drivers\etc\hosts
````
### Configuration sous Linux
Afin que le nom d'hôte soit persistant, il faut taper la commande suivante pour changer le nom d'hôte :
#### Serveur SSH :
````
sudo hostnamectl set-hostname ssh.lin3.cpnv.ch
sudo reboot now
````
#### Serveur FS :
````
sudo hostnamectl set-hostname fs.lin3.cpnv.ch
sudo reboot now
````
#### Edition du fichier hosts
##### Linux
Pour que le contenu du fichier hosts soit persistent, il faut commenter la ligne _update_etc_hosts_ du fichier _/etc/cloud/cloud.cfg_

Ensuite, on peut ajouter les lignes suivantes dans le fichier _/etc/hosts_ :
````
10.3.1.5 ssh.lin3.cpnv.ch
10.3.1.6 fs.lin3.cpnv.ch
10.3.1.7 db.lin3.cpnv.ch
````


## Configuration pare-feu
Kerberos utilise les ports 88 et 749 qu'il faudra donc ouvrir:
````
sudo iptables -I INPUT -m state --state NEW -m tcp -p tcp --dport 88 -j ACCEPT
sudo iptables -I INPUT -m state --state NEW -m udp -p udp --dport 88 -j ACCEPT
sudo iptables -I INPUT -m state --state NEW -m tcp -p tcp --dport 749 -j ACCEPT
sudo iptables-save > iptables.dat
````
## Installation Kerberos

Pour utiliser Kerberos, les paquets suivants sont nécessaires:
````
sudo apt-get install krb5-{admin-server,kdc}
````
Kerberos aura besoin de certains paramètres pour pouvoir commencer:

````
Realm: lin3.cpnv.ch
kerb serv: fs.lin3.cpnv.ch
admin serv: fs.lin3.cpnv.ch
````

````
sudo krb5_newrealm
````

````
Cpnv123.
````

````
nano /etc/krb5.conf
````

````
[domain-realm]
.lin3.cpnv.ch= lin3.cpnv.ch
lin3.cpnv.ch= lin3.cpnv.ch
````

````
[logging]
	kdc = FILE:/var/log/kerberos/krb5kdc.log
	admin_server = FILE:/var/log/kerberos/kadmin.log
	default = FILE:/var/log/kerberos/krb5lib.log

````
````
sudo mkdir /var/log/kerberos
sudo touch /var/log/kerberos/{krb5kdc,kadmin,krb5lib}.log
sudo chmod -R 750  /var/log/kerberos
````

````
sudo invoke-rc.d krb5-admin-server restart
sudo invoke-rc.d krb5-kdc restart
````

````
nano /etc/krb5kdc/kadm5.acl
````
Enlever commentaire */admin *

````
sudo invoke-rc.d krb5-admin-server restart
````

````
sudo kadmin.local
kadmin.local:  add_policy -minlength 8 -minclasses 3 admin
kadmin.local:  add_policy -minlength 8 -minclasses 4 host
kadmin.local:  add_policy -minlength 8 -minclasses 4 service
kadmin.local:  add_policy -minlength 8 -minclasses 2 user
````

Création d'un user admin
````
addprinc -policy admin admin/admin
Cpnv123.
Cpnv123.
quit
````
Création d'un user normal

````
sudo kadmin -p admin/admin
addprinc -policy user db
Cpnv123.
Cpnv123.
quit
````

### Connexion depuis client
#### Client Linux
````
sudo apt install krb5-config krb5-clients krb5-user
````
Une fois le royaume configuré, il suffira de rentrer les commandes suivantes pour s'y connecter:
````
kinit -p USERNAME
````
Si la connexion se passe sans problème, il est possible d'afficher les informations de ticket:
````
admin@ssh:~$ klist
Ticket cache: FILE:/tmp/krb5cc_1000
Default principal: db@LIN3.CPNV.CH

Valid starting       Expires              Service principal
01/14/2019 13:41:20  01/14/2019 23:41:20  krbtgt/LIN3.CPNV.CH@LIN3.CPNV.CH
        renew until 01/15/2019 13:41:18
````