![Schéma réseau](https://github.com/MauricioF-cpnv/LIN3_BAER_MAURICIO/raw/master/Sch%C3%A9ma%20R%C3%A9seau%20AWS.png)

## NTP Linux


```
sudo iptables -A INPUT -p udp --dport 123 -j ACCEPT
sudo iptables-save > iptables.dat
```

* check the current date
```
date
```
![Result](https://bitbucket.org/NGY_CPNV/lin3/wiki/img/date.PNG)

* find the appropriate timezone (use "space" to display next page)
```
timedatectl list-timezones | grep "Europe"
```
![Result](https://bitbucket.org/NGY_CPNV/lin3/wiki/img/timedatectlGrepEurope.PNG)

* set time zone
```
sudo timedatectl set-timezone Europe/Zurich
```
![Result](https://bitbucket.org/NGY_CPNV/lin3/wiki/img/setTimeZone.PNG)


* add NTP package
```
sudo apt-get install ntp -y
```
![Result](https://bitbucket.org/NGY_CPNV/lin3/wiki/img/aptgetInstallNTPResult.PNG)

* check NTP status
```
systemctl status ntp
```
![Result](https://bitbucket.org/NGY_CPNV/lin3/wiki/img/ntpq-pJustAfterInstall.PNG)

* backup current ntp config file
```
sudo cp /etc/ntp.conf /etc/ntp.conf.bak
```
* stop and check ntp status
```
sudo systemctl stop ntp
sudo systemctl status ntp
```
![Result](https://bitbucket.org/NGY_CPNV/lin3/wiki/img/systemctlstatusntpafterstop.PNG)

* set ntp sources server (initial config and final config)
```
sudo nano /etc/ntp.conf
```
![Result](https://bitbucket.org/NGY_CPNV/lin3/wiki/img/ntpOriginalSources.PNG)
![Result](https://bitbucket.org/NGY_CPNV/lin3/wiki/img/ntpFinalSources.PNG)

* check that the new config was correctly saved
```
ntpq -p
host [ipAdresses]
```
![Result](https://bitbucket.org/NGY_CPNV/lin3/wiki/img/ntpValidateCommunicationWithNewSources.PNG)

* observe the package sent and receive from/to ntp serveur
```
sudo tcpdump -i any udp port 123 -v
```
![Result](https://bitbucket.org/NGY_CPNV/lin3/wiki/img/dcpdumpOn123.PNG)

* set ntp log
  * create the log path and directory (if not exists)
  ![Result](https://bitbucket.org/NGY_CPNV/lin3/wiki/img/checkLogPath.PNG)
```
sudo mkdir -p /opt/ntp/
```
  * set log in ntp.conf
    * add "logfile /opt/ntp/ntp.log"
  ![Result](https://bitbucket.org/NGY_CPNV/lin3/wiki/img/setLogNTP.PNG)
  * restart service
  * read the log
```
tail -f /opt/ntp/ntp.log
```
![Result](https://bitbucket.org/NGY_CPNV/lin3/wiki/img/readNTPLog.PNG)

## Client NTP Windows

```
powershell
tzutil /s "Central Europe Standard Time"
stop-service w32time
w32tm /config /manualpeerlist:"10.3.1.5, 10.3.1.6" /syncfromflags:MANUAL
w32tm /debug /enable /file:C:\temp\log\w32tm.log /size:10000000 /entries:0-300
start-service w32time
w32tm /resync
w32tm /query /status
```