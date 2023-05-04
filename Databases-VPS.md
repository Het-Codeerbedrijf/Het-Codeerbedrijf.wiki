# Nieuwe database toevoegen

1. SSH naar de server: 
```bash
ssh dbadmin@databases.hetcodeerbedrijf.nl
```
(Voeg je ssh key toe in TransIP als je dat nog niet gedaan hebt.)

2. Open de mariadb CLI: 

```bash
sudo mariadb
```

3. Voer de volgende commando’s uit:

```mysql
CREATE USER '<username>'@'%' IDENTIFIED BY '<password>';
CREATE DATABASE '<db_name>';
GRANT CREATE ON '<db_name>'.* TO '<username>'@'%';
GRANT ALL PRIVILEGES ON '<db_name>'.* TO '<username>'@'%';
```

In plaats van `%` kan ook een specifiek IP-adres gebruikt worden als vanaf waar de verbinding met de database gemaakt zal worden.

4. Verbinden met de database kan op de volgende manier: `mysql://<username>:<password>@85.10.132.41:3306/<db_name>`

# Webhooks

Voor een ORM als prisma worden de tabellen van de database bepaald door het ORM zelf. Hiervoor moet de code die gepusht wordt naar github gebruikt worden op de server om het schema van de database te updaten. Hiervoor kan een webhook aangemaakt worden:

1. Voeg een webhook toe aan het `/home/dbadmin/webhook/hooks.json` bestand. Het makkelijkste is om een bestaande webhook te kopiëren en vanuit daar aan te passen. Let ook op welke branch gebruikt wordt voor de webhook (als het goed is zie je iets als `"value": "refs/heads/stable"` in de json staan). Pas ook het sha1 secret aan, zodat de webhooks niet hetzelfde secret hebben.

2. Voeg een script toe in de `/home/dbadmin/webhook/scripts` map. Ook hierbij is het handig om een bestaand script te kopiëren en dan aan te passen. Let goed op dat het path van dit script goed noteert in het `hooks.json` bestand. Dit script is bedoelt om de database te updaten aan de hand van de geüpdatete code van het ORM. Het is dus handig om eerst die code te pullen en dan de database te laten updaten aan de hand van de nieuwe code.
3. De webhook server runt op poort `9000`. Een webhook url ziet er dus ongeveer als volgt uit: `85.10.132.41:9000/hooks/<webhook_name>`
4. Deze webhook url kan nu toegevoegd worden aan github. Ga naar je repo en dan bij settings naar webhooks. Hier kan je de webhook toevoegen met de url van stap 3 en het secret van stap 1. Kies `application/json` als `Content type` en laat voor de rest de instellingen op de standaardwaarden staan.
