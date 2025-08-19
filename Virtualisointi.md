# Virtualisojntiympäristö

Työasemiin asennetiin virtualisointi varten Microsoft Hyper-V ja VMWare Workstation Pro

## Hyper-V

Hyper-V otettiin kättöön lisäämällä siihen liittyen Windows ominaisuudet (features) ohjauspaneelin avulla.

<img width="1123" height="547" alt="KU946xH7Rk" src="https://github.com/user-attachments/assets/dc02e42b-de86-4721-bddc-ae27157fffcf" />

Paina Programs

<img width="1123" height="547" alt="TwiSxJMGQF" src="https://github.com/user-attachments/assets/02784249-7c0b-413b-b602-02105976c5e6" />

Paina Turn Windows features on or off

<img width="413" height="336" alt="3YLmP0hiQN" src="https://github.com/user-attachments/assets/de9fc375-0068-4d23-a3cc-4447bb63f271" />

Clikkaa Hyper-V ja sitten ok

### Hyper-V-hallinta oikeudet
Jotta teitokoneen käyttäjä pääsevät luomaa uusia Hyper-V-järjestelmiä, heillä on annettava oikeudet käyttää Hyper-V Manager- sovellusta. Se tehdään lisäämällä käyttäjä `Hyper-V Administrators`-käyttäjäryhmään. Jos halutaan, että kaikki toimialueen käyttäjät saavat luoda ja konfiduroida virtuaalikoneita, lisätään toimialueen `Domain Users`-ryhmä paikalliseen `Hyper-V Administators`-ryhmän jäseneksi. Asetus tehdään seuraavasti:

Avaa `Control Panel` ja sieltä `User Accounts`. 
<img width="1125" height="634" alt="explorer_BEYK6xfRD2" src="https://github.com/user-attachments/assets/2494ec89-e11f-472f-a799-c18d5eba256a" />

Paina `Manage User Accounts`, siirry `Advanced`- välilehdelle ja paina `Advanced`-painiketta. Avautuvasta ikkunasta valitaan `Hyper-V Manager`-ryhmä.
 
<img width="463" height="510" alt="image" src="https://github.com/user-attachments/assets/f6c0ca6f-ca58-411a-8154-23e90d4937ce" />


<img width="463" height="510" alt="image" src="https://github.com/user-attachments/assets/35d9342f-da09-47f4-8bf3-21e712eb15cd" />

Ryhmän avaamisen jälkeen painetaan `Add`-painiketta ja lisätään toimialueesta (Location starasoft.intra) `Domain Users` -ryhmä. Lisäksi lisätään paikallinen asennuksessa käytetty tunnus rymään. 
