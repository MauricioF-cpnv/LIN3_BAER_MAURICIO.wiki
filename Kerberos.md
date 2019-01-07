# Prérequis
## Configuration NTP
Voir chapitre précédent
## Configuration DNS
### Configuration sous Linux
### Configuration sous Windows
#### Changement du nom de la machine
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

## Configuration pare-feu
### Configuration sous Linux
### Configuration sous Windows