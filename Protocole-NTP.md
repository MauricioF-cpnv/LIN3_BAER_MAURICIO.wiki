![Schéma réseau](https://github.com/MauricioF-cpnv/LIN3_BAER_MAURICIO/raw/master/Sch%C3%A9ma%20R%C3%A9seau%20AWS.png)

## Serveur NTP Linux


`sudo iptables -A OUTPUT -p udp --sport 123 -j ACCEPT`
`sudo iptables-save > iptables.dat`
## Client NTP Linux

* check the current date
```
date
```
![Result](./img/date.PNG)

* find the appropriate timezone (use "space" to display next page)
```
timedatectl list-timezones | grep "Europe"
```
![Result](./img/timedatectlGrepEurope.PNG)

* set time zone
```
sudo timedatectl set-timezone Europe/Zurich
```
![Result](./img/setTimeZone.PNG)


* add NTP package
```
sudo apt-get install ntp -y
```
![Result](./img/aptgetInstallNTPResult.PNG)

* check NTP status
```
systemctl status ntp
```
![Result](./img/ntpq-pJustAfterInstall.PNG)

* backup current ntp config file
```
sudo cp /etc/ntp.conf /etc/ntp.conf.bak
```
* stop and check ntp status
```
sudo systemctl stop ntp
sudo systemctl status ntp
```
![Result](./img/systemctlstatusntpafterstop.PNG)

* set ntp sources server (initial config and final config)
```
sudo vi /etc/ntp.conf
```
![Result](./img/ntpOriginalSources.PNG)
![Result](./img/ntpFinalSources.PNG)

* check that the new config was correctly saved
```
ntpq -p
host [ipAdresses]
```
![Result](./img/ntpValidateCommunicationWithNewSources.PNG)

* observe the package sent and receive from/to ntp serveur
```
sudo tcpdump -i any udp port 123 -v
```
![Result](./img/dcpdumpOn123.PNG)

## Client NTP Windows


`Stop-Service w32time`

`w32tm /config /manualpeerlist:10.3.1.5;10.3.1.6 /syncfromflags:MANUAL`

`Start-Service w32time`

`w32tm /resync`

`w32tm /query /status`