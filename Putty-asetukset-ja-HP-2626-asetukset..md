## HP Procurve 2626 konfigurointi PUTTY-sovelluksella.

### Ennen aloitusta, tarkista Windows:ta käytössä olevan COM-portin numero.

Avaa Putty ja valitse "Serial" (1).
## 
![](https://github.com/IlkkaNieminen/VLAN/blob/master/putty_HvYJTEBnPW.png)

Valitse Serial-välilehti (1).

Aseta COM-portin numero (2).

Aseta "Flow Control" tilaan None (3).

![](https://github.com/IlkkaNieminen/VLAN/blob/master/putty_lbKa3X9ReQ.png)

Putty avaa yhteyden HP-kytkimen terminaaliin, joka avataan kahdella Enter-näppäimen painaluksella. Terminaaliin kirjoitetaan ``menu``, jolla päästään asetuksiin.

![](https://github.com/IlkkaNieminen/VLAN/blob/master/putty_cHSnPQ608Y.png)

Valitse 2: Switch configuration...

![](https://github.com/IlkkaNieminen/VLAN/blob/master/putty_Qs1JvFP6hy.png)

Valitse 8: VLAN menu...

![](https://github.com/IlkkaNieminen/VLAN/blob/master/putty_d4pMDR08Gd.png)

Luo uudet VLAN:t...

VLAN 10: Hallinto.

VLAN 20: Tuotanto.

VLAN 30: Logistiikka.

... ja anna niille IP-osoitteet sekä aliverkon maski...

![](https://github.com/IlkkaNieminen/VLAN/blob/master/putty_ukgpp5FLrV.png)

Määritä portit eri käyttäjäryhmille:

Hallinto, portit 1-5 untagged.

Tuotanto, portit 10-15 untagged.

Logistiikka, portit 20-24 untagged.

Lisäksi portit 25 & 26 (Uplink ja Downlink) kaikkiin kohtiin Tagged...

![](https://github.com/IlkkaNieminen/VLAN/blob/master/putty_KKAo0TKoMW.png)




