# Connexion à Linux (SSH) avec PuttY
1. Télécharger le certificat fourni (.pem)
2. Ouvrir PuttYgen
3. Cliquer sur "Load" et choisir le certificat (.pem)
4. Cliquer sur "Save private key"
5. Enregistrer le nouveau certificat au format .ppk
6. Ouvrir PuttY et aller dans "Connection -> SSH -> Auth"
7. Charger le certificat au format .ppk
8. Retourner dans l'onglet "Session", entrer l'IP et cliquer sur "Open"

# Connexion à Linux (FS) depuis Linux (SSH)
1. Importer la clé .pem sur la machine SSH avec WinSCP
2. Modifier les droits de la clé: `chmod 600 key.pem`
3. Se connecter à la machine FS :
`ssh -i LIN3_GROUPE3.pem admin@10.3.1.6`
4. Pour éviter de taper la commande, on peut faire un alias : 
* Éditer le fichier .bashrc
`nano .bashrc`
* Ajouter l'alias
`alias ssh2='ssh -i LIN3_GROUPE3.pem admin@10.3.1.6'`
* Recharger la config
`source ~/.bashrc`

# Connexion à Windows (DB)
1. Avant de pouvoir se connecter au serveur Windows, il faut effectuer la connexion à Linux avec PuttY
2. Dans PuttY, sous "SSH", puis "Tunnels", il faut ajouter les informations suivantes:
   * Source Port: Port source qui permettra d'ouvrir la connexion nous allons prendre _2860_
   * Destination: IP du serveur de destination. Ne pas oublier de préciser le port sous la forme suivante: XXX.XXX.XXX.XXX:3389 (3389 étant le port du bureau à distance de Windows)
   * Le bouton "Add" permet de valider la configuration du tunnel
3. Pour activer le tunnel, il faut en premier lieu se connecter sur le _shell_ Linux
4. Une fois connecté sur Linux, nous pouvons lancer l'utilitaire de connexion à distance de Windows et utiliser l'adresse suivante pour se connecter: _127.0.0.1:2830_
