# MISINTERPRETED

You said one thing. AI saw another.

Een interactieve ervaring over hoe AI menselijke zinnen interpreteert en soms verkeerd begrijpt. Je typt een zin, AI maakt er een abstract beeld van, jij corrigeert en vergelijkt.

Menno Coolen, Interaction Essentials, PLAY / REACT, 2026–2027

## Opbouw

- `public/index.html`: de volledige website
- `netlify/functions/interpret.mjs`: vraagt de interpretatie aan Claude
- `../netlify.toml`: instellingen voor Netlify, in de hoofdmap van de repository

## Online zetten

1. Kies in Netlify "Import from Git" en selecteer deze repository.
2. Laat de instellingen staan en publiceer.

De AI werkt via Netlify AI Gateway, zonder eigen API-sleutel. Is die niet beschikbaar, zet dan `ANTHROPIC_API_KEY` als omgevingsvariabele in Netlify. Zet nooit een sleutel in de code. Zonder AI toont de site ingebouwde interpretaties.

## AI-hulp

Claude (Anthropic) ontwierp en programmeerde deze website op basis van een concepttekst. De site gebruikt ook AI om zinnen te interpreteren.
