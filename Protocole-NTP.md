![Schéma réseau](https://github.com/MauricioF-cpnv/LIN3_BAER_MAURICIO/raw/master/Sch%C3%A9ma%20R%C3%A9seau%20AWS.png)

## Serveur NTP Linux


`sudo iptables -A OUTPUT -p udp --sport 123 -j ACCEPT`
`sudo iptables-save > iptables.dat`
## Client NTP Linux

## Client NTP Windows


`Stop-Service w32time`

`w32tm /config /manualpeerlist:10.3.1.5;10.3.1.6 /syncfromflags:MANUAL`

`Start-Service w32time`

`w32tm /resync`

`w32tm /query /status`