# Windows
## NTP
````
powershell
tzutil /s "Central Europe Standard Time"
stop-service w32time
w32tm /config /manualpeerlist:"10.3.1.5,10.3.1.6" /syncfromflags:MANUAL
w32tm /debug /enable /file:C:\temp\log\w32tm.log /size:10000000 /entries:0-300
start-service w32time
w32tm /resync
w32tm /query /status
w32tm /query /configuration
````
## DNS
````
powershell
Rename-Computer -NewName "db"
notepad %WINDIR%\system32\drivers\etc\hosts
10.2.1.5 ssh.lin3.cpnv.ch
10.2.1.6 fs.lin3.cpnv.ch
10.2.1.7 db.lin3.cpnv.ch

````
## Kerberos
````
powershell
Invoke-WebRequest -OutFile install_krb_client.msi http://web.mit.edu/kerberos/dist/kfw/4.0/kfw-4.0.1-amd64.msi
Start-Process install_krb_client.msi
               
ksetup /setrealm LIN3.CPNV.CH
ksetup /addkdc LIN3.CPNV.CH fs.lin3.cpnv.ch
ksetup /addkpasswd LIN3.CPNV.CH fs.lin3.cpnv.ch
powershell
setx KRB5CCNAME "%USERPROFILE%\krb5cache" /M
notepad C:\ProgramFiles\MIT\Kerberos5\kdc.ini
[libdefaults]
     default_ccache_name = FILE:%USERPROFILE%\krb5cache
 
kinit -p admin/admin
````

# Linux
## Serveur SSH
### NTP
````
sudo timedatectl set-timezone Europe/Zurich
sudo apt-get install ntp -y
sudo cp /etc/ntp.conf /etc/ntp.conf.bak
sudo systemctl stop ntp
sudo nano /etc/ntp.conf
sudo systemctl start ntp
sudo systemctl status ntp
ntpq -p
sudo mkdir -p /opt/ntp/
````
* add in /etc/ntp.conf :
````
logfile /opt/ntp/ntp.log
````
````
sudo systemctl start ntp
````
````
tail -f /opt/ntp/ntp.log
````
### DNS
````
sudo nano /etc/hosts
10.3.1.5 ssh.lin3.cpnv.ch
10.3.1.6 fs.lin3.cpnv.ch
10.3.1.7 db.lin3.cpnv.ch
sudo nano /etc/cloud/cloud.cfg
````
Supprimer update_etc_hosts
````
sudo hostnamectl set-hostname ssh.lin3.cpnv.ch
sudo reboot now
````
### Kerberos Client
````
sudo apt install krb5-config krb5-clients krb5-user
kinit -p admin/admin
klist
````
## Serveur FS
### NTP
sudo timedatectl set-timezone Europe/Zurich
sudo apt-get install ntp -y
sudo cp /etc/ntp.conf /etc/ntp.conf.bak
sudo systemctl stop ntp
sudo nano /etc/ntp.conf
sudo systemctl start ntp
sudo systemctl status ntp
ntpq -p
sudo mkdir -p /opt/ntp/
### DNS
````
sudo nano /etc/hosts
10.3.1.5 ssh.lin3.cpnv.ch
10.3.1.6 fs.lin3.cpnv.ch
10.3.1.7 db.lin3.cpnv.ch
sudo nano /etc/cloud/cloud.cfg
````
Supprimer update_etc_hosts
````
sudo hostnamectl set-hostname ssh.lin3.cpnv.ch
sudo reboot now
````
### Kerberos Serveur
````
sudo apt-get install krb5-{admin-server,kdc}
Realm: lin3.cpnv.ch
kerb serv: fs.lin3.cpnv.ch
admin serv: fs.lin3.cpnv.ch
sudo krb5_newrealm
nano /etc/krb5.conf

[libdefaults]
	default_realm = LIN3.CPNV.CH
	dns_lookup_realm = false
	dns_lookup_kdc = true

[realms]
	LIN3.CPNV.CH = {
		kdc = FS.LIN3.CPNV.CH
		admin_server = FS.LIN3.CPNV.CH
	}

[domain_realm]
	.LIN3.CPNV.CH = LIN3.CPNV.CH
	LIN3.CPNV.CH = LIN3.CPNV.CH
[logging]
	kdc = FILE:/var/log/kerberos/krb5kdc.log
	admin_server = FILE:/var/log/kerberos/kadmin.log
	default = FILE:/var/log/kerberos/krb5lib.logsudo mkdir /var/log/kerberos

sudo touch /var/log/kerberos/{krb5kdc,kadmin,krb5lib}.log
sudo chmod -R 750  /var/log/kerberos
sudo invoke-rc.d krb5-admin-server restart
sudo invoke-rc.d krb5-kdc restart
nano /etc/krb5kdc/kadm5.acl
````
Supprimer commentaire */admin *
````
sudo invoke-rc.d krb5-admin-server restart
sudo kadmin.local
add_policy -minlength 8 -minclasses 3 admin
add_policy -minlength 8 -minclasses 4 host
add_policy -minlength 8 -minclasses 4 service
add_policy -minlength 8 -minclasses 2 user
addprinc -policy admin admin/admin
Cpnv123.
Cpnv123.
quit
sudo kadmin -p admin/admin
addprinc -policy user db
Cpnv123.
Cpnv123.
quit
````