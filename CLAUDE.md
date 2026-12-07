# fashionspyder

## npm-pakketten (7-12-2026, Pascal)

Een gekaapte pakketversie (zoals de Shai-Hulud-worm in 2025) draait bij het installeren en kan sleutels stelen.
Daarom:
- geen nieuw pakket en geen `npm update` zonder het eerst aan Pascal te vragen;
- altijd een vaste versie die minstens 7 dagen oud is: `npm install naam@x.y.z --save-exact`, nooit `@latest`. Kijk
  de leeftijd na met `npm view naam time --json`;
- updates komen elke maandag via Dependabot (`.github/dependabot.yml`, wachttijd 7 dagen) als pull request; niets gaat
  vanzelf naar de hoofdtak.
