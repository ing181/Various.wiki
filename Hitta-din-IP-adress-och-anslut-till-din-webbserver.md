Du måste vara ansluten till samma nätverk som din webbserver för att kunna ansluta. Du behöver ansluta till WiFi nätverket GAIS.<br>
SSID: `GAIS`<br>
Lösenord: `Password1`<br> 

**För att hitta din server i nätverket tar du reda på dess IP-adress**<br>
`ifconfig` (LXTerminal, finns under "System Tools")<br>
Leta upp raden (Finns i början)<br>
`inet 192.168.1.100  netmask 255.255.255.0  broadcast 192.168.1.255`<br>
// 192.168.1.100 stämmer inte, men<br>
// din IP-adress startar med 192.168.1.<br>
Anslut till din webbserver, skriv i din webbläsare:<br>
`http://192.168.1.X`