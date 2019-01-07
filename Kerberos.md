# Prérequis
## Configuration NTP
Voir chapitre précédent
## Configuration DNS
### Configuration sous Linux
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
#### Changement du nom des machines Linux
Afin que le nom d'hôte soit persistant, il faut taper la commande suivante pour changer le nom d'hôte :
##### Serveur SSH :
````
sudo hostnamectl set-hostname ssh.lin3.cpnv.ch
sudo reboot now
````
##### Serveur FS :
````
sudo hostnamectl set-hostname fs.lin3.cpnv.ch
sudo reboot now
````

#### Edition du fichier hosts
echo 10.3.1.5 ssh.lin3.cpnv.ch >> %WINDIR%\system32\drivers\etc\hosts
echo 10.3.1.6 fs.lin3.cpnv.ch >> %WINDIR%\system32\drivers\etc\hosts
echo 10.3.1.7 db.lin3.cpnv.ch >> %WINDIR%\system32\drivers\etc\hosts

## Configuration pare-feu
### Configuration sous Linux
### Configuration sous Windows