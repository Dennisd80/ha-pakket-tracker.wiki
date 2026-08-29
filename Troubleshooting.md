# Problemen oplossen

## `invalid_auth` of IMAP-scanfout

Controleer app-wachtwoord, IMAP-server, SSL/poort en de mapnaam. Bij tijdelijke netwerkproblemen blijft de laatst bekende data kort zichtbaar. Na drie opeenvolgende scanfouten markeert de coordinator de update als mislukt. Bekijk de sensorattributen `scan_error` en `consecutive_scan_failures`.

## Pakket telt dubbel

Controleer of de vervoerder een trackingcode in de mail zet. Statusmails in dezelfde thread met precies één code worden samengevoegd. Threads met meerdere codes worden bewust niet samengevoegd om verschillende pakketten niet kwijt te raken.

### Amazon en DHL worden nog afzonderlijk getoond

De automatische samenvoeging werkt alleen wanneer beide mails exact dezelfde
DHL-trackingcode bevatten. Controleer of de Amazon-mail een code begint met
`JJD` of `JVGL` bevat en of DHL diezelfde code in de eigen mail zet. Een
Amazon-bestelnummer is geen DHL-trackingcode en wordt niet gebruikt voor
deduplicatie, om verschillende zendingen niet onterecht samen te voegen.

## Een nummer wordt ten onrechte als trackingcode gezien

Gebruik bij een aangepaste numerieke regex altijd context zoals `tracking`, `barcode`, `zending` of `shipment`. Losse ordernummers, telefoonnummers en datums worden door de ingebouwde guard geweerd.

## Oude sensor blijft zichtbaar na verwijderen vervoerder

Herlaad de Pakket Tracker-integratie of herstart Home Assistant. Sinds 0.4.2 worden wees-sensoren bij het opzetten van de sensorplatform automatisch opgeruimd.

## `template_migration` importfout

Deze oude migratiehulp is alleen nodig voor legacy-templateconfiguratie. Gebruik de actuele versie van de integratie; controleer na een HA-update of interne template-constantnamen zijn gewijzigd. Verwijder de integratie als de migratie al voltooid is.

## `alert` configuratiefout

Controleer de YAML-inspringing en Jinja-blokken. Elk `{% for %}` moet exact één `{% endfor %}` hebben; een losse `{% endif %}` veroorzaakt een setup-fout.

## Diagnostiek delen

De diagnostics-uitvoer bevat geen mailboxinhoud of wachtwoord. Deel toch geen volledige e-mailheaders, adressen of trackingcodes publiek; anonimiseer ze eerst.

## Track & Trace-link ontbreekt

Controleer of de mail een herkenbare trackingcode bevat en of de vervoerder een
`tracking_url`-template heeft. Een aangepaste vervoerder kan in de options flow
een template gebruiken met `{code}` en optioneel `{postal_code}`.

## Statistieken lijken te laag

De bezorgteller telt alleen unieke pakketten wanneer ze via de ontvangstactie
worden bevestigd. Controleer daarom de bevestigingsmelding en gebruik geen
zichtbare pakketstand als cumulatieve teller.

## Barcode-loze dubbele bron

Een pakket zonder barcode kan niet veilig tussen e-mail en Parcel Aggregator
worden samengevoegd zonder risico op het samenvoegen van twee verschillende
pakketten. De integratie houdt daarom bewust beide bronnen apart. Gebruik een
carrier-regel die de trackingcode betrouwbaar extraheert als je dit wilt
voorkomen.

## Privacy bij postcode in een trackinglink

Een custom URL-template met `{postal_code}` kan de postcode in het
`tracking_url`-attribuut zetten. Home Assistant Recorder kan dat attribuut
opslaan. Gebruik daarom bij voorkeur alleen `{code}`, of sluit de betreffende
summary-sensor uit in Recorder, bijvoorbeeld:

```yaml
recorder:
  exclude:
    entities:
      - sensor.pakket_tracker_totaal_open
```
