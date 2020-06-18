## Servereiden ja työasemien IP- ja AD-asetukset.

Ensimmäiseksi nimeä koneet uudelleen. Mene ``Ohjauspaneeli`` --> ``Järjestelmä ja suojaus`` --> ``Järjestelmä``.

Valitse "Tietokoneen nimen, toimialueen ja työryhmän asetukset"- kohdasta ``Muuta asetuksia``.

Vaihda koneen nimi (esim. TWS1), ja käynnistä kone uudelleen.

### AD-roolien lisääminen servereille.

Käytä Server managerissa ``Add roles and features``-toimintoa. Lisää servereihin seuraavat roolit:

Lisää AD-serverille (YSRV) 1 ja 3.

Lisää varaAD-serverille TSRV1 1, 2 ja 3.

Muille servereille (HSRV1 ja LSRV1) 1 & 2.

![](https://github.com/IlkkaNieminen/VLAN/blob/master/ServerManager_bLsGWJLVgl.png)

Näiden asennukseen ei tarvita muuta, joten etene vain loppuun asennuksessa painamalla ``next`` ja ``install``

### AD:n (YSRV) ja varaAD:n luonti.
 
AD:n luonnissa, käytä ``Add new forest``, ja varaAD:n (TSRV1) luonnissa ``Add a domain controller to an existing domain``. Lisää "Domain" (firma.intra).

![](https://github.com/IlkkaNieminen/VLAN/blob/master/ServerManager_HZfcYjCHSg.png)

### DHCP:n asetukset (Scope).

Jokaiselle DHCP-serverille asennetaan oma ``Scope``. Käytä Server Managerin ``Tools`` valikkoa ja valitse ``DHCP``

Luo serverille oma ``Scope`` toimialueen mukaan (Esim. Tuotanto) ``tsrv.firma.intra`` alle...

![](https://github.com/IlkkaNieminen/VLAN/blob/master/mmc_XgEa5FSXPC.png)

### Ota työasemien verkko-asetuksista automaattinen IP-haku käyttöön, jotta AD voi jakaa IP-osoitteet DHCP:n kautta.

Valitse verkkokortin asetuksista IPv4 ja Properties...

![](https://github.com/IlkkaNieminen/VLAN/blob/master/dllhost_agn6IKqwaa.png)

Valitse automaattinen IP-osoite ja DNS:aan AD:n IP-osoite...

![](https://github.com/IlkkaNieminen/VLAN/blob/master/dllhost_Sx5jretsOm.png)

Mene työasemilla ohjauspaneelista samaan paikkaan, josta koneen nimi muutettiin.

Vaihda toimialueeksi ``firma.intra``.

Työasemat hakevat nyt servereiltä IP-osoitteet.



