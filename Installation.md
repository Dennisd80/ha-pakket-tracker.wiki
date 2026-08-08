# Installatie en configuratie

## Installatie via HACS

1. Open HACS → Integraties.
2. Zoek naar **Pakket Tracker NL**.
3. Installeer de nieuwste release.
4. Herstart Home Assistant.
5. Voeg de integratie toe via Instellingen → Apparaten & diensten → Integratie toevoegen.

Gebruik voor Gmail of Outlook een app-wachtwoord of een andere IMAP-methode die jouw provider ondersteunt. Zet nooit een normaal accountwachtwoord in een issue, automation of dashboard.

## Eerste controle

- Controleer server, poort, SSL, gebruikersnaam en map (`INBOX`).
- Test de verbinding in de config flow.
- Kies alleen relevante vervoerders om onnodige scans te beperken.
- Vul optioneel een notify-service in voor de dagelijkse bevestiging.

Na een wijziging is een integratieherlaadactie of Core-herstart nodig voordat nieuwe code/configuratie actief is.
