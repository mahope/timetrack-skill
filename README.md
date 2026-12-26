<p>
  <a href="https://timetrack.dk">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/tt-maerke-moerk.svg">
      <img src="assets/tt-maerke.svg" alt="TimeTrack" width="64" height="64">
    </picture>
  </a>
</p>

# TimeTrack agent-skill

Et [agent-skill](https://agentskills.io), der lader en AI-agent bruge [TimeTrack](https://timetrack.dk) via det offentlige API. TimeTrack er dansk tidsregistrering med klippekort og fakturagrundlag. Med skillet kan din agent registrere tid, læse rapporter, håndtere fakturaer og klippekort og slå kunder og projekter op.

Det virker med Claude Code, Codex og andre agenter, der understøtter skills.

## Hvad det kan

- Registrere tid, minutpræcist, enkeltvis eller flere ad gangen
- Læse rapporter: ugeoverblik, ufakturerede timer og tid eller omsætning pr. kunde
- Håndtere fakturaer og klippekort
- Slå kunder, projekter og opgaver op
- Starte og stoppe timeren

Skillet har faste regler: det foreslår, før det skriver, det sletter aldrig noget, du ikke har bedt om, det rører kun den kunde, du peger på, og det skriver aldrig din API-nøgle ud.

## Installation

Du skal bruge en TimeTrack-konto og en API-nøgle.

**1. Opret en API-nøgle**
Log ind på timetrack.dk, gå til **Indstillinger > API-nøgler**, og opret en nøgle. Den starter med `tk_live_`.

**2. Gør nøglen tilgængelig**
Sæt miljøvariablen `TIMETRACK_API_KEY=tk_live_...`, eller gem linjen i `~/.timetrack-secret`. Commit den aldrig.

**3. Installér skillet**

| Agent | Sådan |
|---------|-------|
| **Claude Code** | Klon ind i `~/.claude/skills/timetrack/` (eller installér som plugin). Skillet bliver brugt af sig selv, når opgaven passer. |
| **Codex** | Klon ind i `~/.codex/skills/timetrack/` eller den fælles `~/.agents/skills/timetrack/`. |
| **Andre agenter** | Peg agenten på `SKILL.md`. Kernen er almindelige HTTP-kald (`curl`), så enhver agent, der kan køre shell eller HTTP, kan bruge det. |

```bash
git clone https://github.com/mahope/timetrack-skill ~/.claude/skills/timetrack
```

## Kom i gang

Når nøglen er sat, kan du skrive til din agent:

> "Registrér 35 minutter i dag på [kunde] for [opgave] i TimeTrack."

eller

> "Hvad har jeg registreret på [kunde] i denne uge?"

Agenten foreslår, du godkender, og så opretter den posten. Hele arbejdsgangen og indstillingerne står i `SKILL.md`.

## Indstillinger

Øverst i `SKILL.md` står en blok, du kan tilpasse: om agenten skal spørge før oprettelse, minutter eller decimaltimer, forsigtige estimater, automatisk forslag til opgaver og det højeste antal poster pr. kørsel.

## Uden hjælpescriptet

Hjælpescriptet `timetrack.py` (kun Pythons standardbibliotek) er valgfrit. Alt kan også klares med `curl`, se `SKILL.md`.

## API-dokumentation

API-referencen: **https://timetrack.dk/api/v1/docs**
OpenAPI: `https://timetrack.dk/api/v1/openapi.json`

## Support

Fejl eller forslag: [opret et issue](https://github.com/mahope/timetrack-skill/issues).

## Licens

[MIT](LICENSE). TimeTrack er lavet af Mahoje v/ Mads Holst Jensen.
