# Toimialueen ryhmäkäytäntö (Default Domain Policy)

Toimialuetta koskevaan ryhmäkäytäntöön tehtiin seuraavat muutokset:

* Tili lukittuu kolmesta virheellisestä salasanasta
* Ainoastaan järjestelmänvalvoja voi avata lukituksen
* Virheellisten salasanojen laskuri nollataan 24 tunnissa
* Pakotettu uloskirjautuminen sallittujen kirjautumisaikojen ulkopuolella

##Skripti ryhmäkäytäntöjen dokumentointiin

```powershell

$Tiedosto = Read-Host -Prompt " Anna tiedoston polku ja nimi"
Get-GPOReport -All -ReportType Html -Path C:\Users\jakke.jayna.adm\Documents\GPO-raportti.html```