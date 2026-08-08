# Voorbeeldautomatiseringen

Vervang entiteiten door jouw eigen entity-id's. Gebruik een notify-service die op jouw telefoon bestaat.

## Melding bij een probleemstatus

```yaml
alias: Pakket probleem melden
triggers:
  - trigger: state
    entity_id: sensor.pakket_tracker_problemen
    from: "0"
conditions:
  - condition: numeric_state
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

```yaml
alias: Pakketten bevestigen aan het einde van de dag
triggers:
  - trigger: time
    at: "22:00:00"
conditions:
  - condition: numeric_state
    entity_id: sensor.pakket_tracker_totaal_open
    above: 0
actions:
  - action: pakket_tracker.send_confirmation_notification
mode: single
```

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

## Veiligheidsregels

- Gebruik `mode: single` voor meldingen die niet mogen stapelen.
- Voeg een voorwaarde toe zodat een melding niet bij iedere scan opnieuw wordt verstuurd.
- Zet geen trackingcode of afleveradres in een lockscreen-notificatie.
