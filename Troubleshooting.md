# Problemen oplossen

## `invalid_auth` of IMAP-scanfout

Controleer app-wachtwoord, IMAP-server, SSL/poort en de mapnaam. Bij tijdelijke netwerkproblemen blijft de laatst bekende data kort zichtbaar. Na drie opeenvolgende scanfouten markeert de coordinator de update als mislukt. Bekijk de sensorattributen `scan_error` en `consecutive_scan_failures`.

## Pakket telt dubbel

Controleer of de vervoerder een trackingcode in de mail zet. Statusmails in dezelfde thread met precies één code worden samengevoegd. Threads met meerdere codes worden bewust niet samengevoegd om verschillende pakketten niet kwijt te raken.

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
