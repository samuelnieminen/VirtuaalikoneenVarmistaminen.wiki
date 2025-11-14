# Virtuaalikoneiden hallinta **PowerShell**-skriptien avulla

VMWare-pohjaisten virtuaalkoneiden hallintaan voi käyttää Powershell-moduulia `vmx-toolkit`. Sen tiedot selviävät [Gitgubista]
(https://github.com/bottkars/vmxtoolkit).

Moduuli ladataan seuraavalla komennolla:

```powershell
Install-Module vmxtoolkit
```
Latauksen jälkeen moduuli otetaan käyttöön komennolla:

```powershell
Import-Module vmxtoolkit
```
>:bulb: Työasemissa allekirjoittamattomie Powershell-skriptien suoritusta ei ole oletuksena sallittu. Jos asennus valittaa suoritusoikeuksista, ne voi muuttaa komennolla `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`ja kuitata muutoksen graafisesta käyttöliittymästä `Yes`-painikkeella.

Asennuksen jälkeen ISE-editorin moduulit pitää päivittää `Refresh`-painikkeella. Tämän jälkeen voi valita `vmxtoolkit`-moduulin ja tarkastella sen sisältämiä komentosovelmia (commandlet)