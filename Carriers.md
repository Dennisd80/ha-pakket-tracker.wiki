# Vervoerders en aangepaste regels

De presets bevatten onder andere PostNL, DHL Parcel NL, DPD, Amazon, bol.com, AliExpress, USPS, UPS, FedEx, Trunkrs en Budbee.

## Aangepaste vervoerder

Gebruik de options flow om een vervoerder toe te voegen. Vul minimaal in:

- een herkenbare naam;
- de exacte afzender of een domeinregel zoals `@voorbeeld.nl`;
- unieke onderwerpteksten voor geregistreerd, onderweg, bezorging en afgeleverd;
- alleen een trackingregex als de code betrouwbaar herkenbaar is.

Voor numerieke codes: vereis altijd een label in de regex, bijvoorbeeld:

```regex
(?:tracking|barcode|zending)[^0-9]{0,24}(\\d{9})
```

Test een nieuwe regel eerst met een echte, geanonimiseerde mail. Een te brede regel kan ordernummers of datums als pakket herkennen.
