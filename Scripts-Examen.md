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
### Kerberos Client
## Serveur FS
### NTP

### DNS

### Kerberos Serveur
