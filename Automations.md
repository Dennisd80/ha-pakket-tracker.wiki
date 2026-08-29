# Voorbeeldautomatiseringen

Vervang entiteiten door jouw eigen entity-id's. Gebruik een notify-service die op jouw telefoon bestaat.

## Melding bij een probleemstatus

```yaml
alias: Pakket probleem melden
triggers:
  - trigger: numeric_state
    entity_id: sensor.pakket_tracker_problemen
    above: 0
actions:
  - action: notify.mobile_app_telefoon
    data:
      title: "📦 Pakketprobleem"
      message: "Er is een pakket met een probleemstatus. Controleer Pakket Tracker."
mode: single
```

## Dagelijkse bevestiging

De dagelijkse ontvangstbevestiging wordt niet via een automation-service
gestuurd. Schakel in de configuratie-opties van Pakket Tracker
`Dagelijkse ontvangstbevestiging` in, kies het gewenste tijdstip en vul een
notify-service in. De integratie verstuurt dan zelf de actionable melding.
Gebruik de service `pakket_tracker.confirm_received` alleen wanneer je vanuit
een eigen automation alle zichtbare pakketten wilt bevestigen. De knop
**Bezorging bevestigen** in de dagelijkse melding bevestigt sinds v0.6.2
alleen zendingen met status `delivered`; pakketten onderweg blijven openstaan.

## Dashboard openen na een melding

Gebruik op mobiele notificaties een platform-specifieke URL in `data.url`, bijvoorbeeld `/lovelace/pakketten`. Controleer de slug van jouw dashboard; URLs zijn niet op elk notify-platform hetzelfde.

## Melding bij langdurig ongewijzigd pakket

```yaml
alias: Pakket staat te lang stil
triggers:
  - trigger: numeric_state
    entity_id: sensor.pakket_tracker_lang_ongewijzigd
    above: 0
actions:
  - action: notify.mobile_app_telefoon
    data:
      title: "📦 Pakketcontrole"
      message: "Er staat al langer dan 48 uur een pakket zonder nieuwe status."
mode: single
```

De integratie levert ook `pakket_tracker_afhaalpunten` en per vervoerder
sensoren zoals `bezorgd deze maand` en `bezorgd dit jaar`.

## Melding wanneer een pakket bezorgd is

```yaml
alias: Bezorgd pakket melden
triggers:
  - trigger: numeric_state
    entity_id: sensor.pakket_tracker_bezorgd_onbevestigd
    above: 0
actions:
  - action: notify.mobile_app_telefoon
    data:
      title: "📦 Pakket bezorgd"
      message: "Er is een pakket bezorgd. Controleer het Pakket Tracker-dashboard."
      data:
        url: "/lovelace/pakketten"
mode: single
```

## Maandoverzicht

De integratie levert per vervoerder én voor alle vervoerders sensoren zoals
`Bezorgd deze maand` en `Bezorgd dit jaar`. Gebruik die sensoren rechtstreeks
in een dashboard of maak er een maandelijkse melding mee:

```yaml
alias: Maandoverzicht pakketten
triggers:
  - trigger: time
    at: "20:00:00"
conditions:
  - condition: template
    value_template: "{{ now().day == 1 }}"
actions:
  - action: notify.mobile_app_telefoon
    data:
      title: "📦 Pakketten vorige maand"
      message: "Bekijk de bezorgstatistieken in het Pakket Tracker-dashboard."
      data:
        url: "/lovelace/pakketten"
mode: single
```

## Veiligheidsregels

- Gebruik `mode: single` voor meldingen die niet mogen stapelen.
- Voeg een voorwaarde toe zodat een melding niet bij iedere scan opnieuw wordt verstuurd.
- Zet geen trackingcode of afleveradres in een lockscreen-notificatie.
- Entity-id's kunnen per installatie verschillen; controleer ze in **Instellingen → Apparaten & diensten → Entiteiten**.
