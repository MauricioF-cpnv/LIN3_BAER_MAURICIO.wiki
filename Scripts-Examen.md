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
Function Rename-Computer([string]$newComputerName)
{
    $computer = Get-WmiObject -Class Win32_ComputerSystem
    $computer.rename($newComputerName)
}
Rename-Computer("db")
notepad

````
## Kerberos

# Linux
## NTP
### Server SSH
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
## Kerberos Server
## Kerberos Client