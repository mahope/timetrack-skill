---
name: timetrack
description: "Use when logging time, reviewing tracked hours, managing invoices/prepaid packages, or looking up customers/projects in TimeTrack (timetrack.dk) via its public API. Triggers: \"registrer tid\", \"log timer\", \"før tid på [kunde]\", \"før tid på [klient]\", \"start timer\", \"ufakturerede timer\", \"tid pr. kunde\", \"ugeoverblik\", \"opret faktura\", \"klippekort\", \"TimeTrack\"."
---

# TimeTrack

Brug [TimeTrack](https://timetrack.dk) fra din agent via det offentlige API. TimeTrack er dansk tidsregistrering med klippekort og fakturagrundlag. Skillet registrerer tid, læser rapporter, håndterer fakturaer og klippekort og slår kunder og projekter op.

> Sprog: dansk. Den officielle API-reference er **https://timetrack.dk/api/v1/docs** (OpenAPI: `https://timetrack.dk/api/v1/openapi.json`). Den er sandheden og gentages ikke her. Henvis dertil for felter ud over kernen nedenfor.
>
> I API'et hedder en kunde `client` (`/clients`, `clientId`). Brug feltnavnene præcis som de står, men skriv "kunde" til brugeren.

## Indstillinger: ret dem efter behov

```
bekræft_før_oprettelse: ja      # ja = foreslå og vent på OK før skrivning. nej = opret direkte.
tids_præcision: minutter        # minutter (fx 43 min) eller decimaltimer (fx 0,75 t)
konservative_estimater: nej     # ja = estimér lavt når du selv gætter tid
auto_opdag_opgaver: nej         # ja = scan git/samtale/noter for udført arbejde og foreslå poster
maks_entries_pr_kørsel: 20      # hård grænse pr. kørsel (guardrail)
```

## Kom i gang (engangsopsætning)

1. Log ind på timetrack.dk, gå til **Indstillinger > API-nøgler** (`/dashboard/settings/api`), og opret en nøgle. Den starter med `tk_live_`.
2. Gør nøglen tilgængelig for agenten på **én** af disse måder:
   - **Miljøvariabel** (anbefalet): sæt `TIMETRACK_API_KEY=tk_live_...`
   - **Lokal fil**: gem linjen `TIMETRACK_API_KEY=tk_live_...` i `~/.timetrack-secret` (eller `./.timetrack-secret`). Læg den i `.gitignore`, og commit den aldrig.
3. Test: `GET /me` skal svare med din bruger.

**Mangler nøglen, eller er den ugyldig?** Stop pænt og vis denne vejledning. Gæt aldrig en nøgle, og fortsæt ikke uden.

## Auth

Send nøglen som Bearer-token. Alle kald går mod `https://timetrack.dk/api/v1`.

```bash
TT="${TIMETRACK_API_KEY:-$(grep -hoE 'tk_live_[A-Za-z0-9]+' ~/.timetrack-secret ./.timetrack-secret 2>/dev/null | head -1)}"
curl -s https://timetrack.dk/api/v1/me -H "Authorization: Bearer $TT"
```

## Kerne-endpoints

| Handling | Kald |
|-----------|------|
| Hvem er jeg | `GET /me` |
| Find kunde | `GET /clients?q=navn` |
| Projekter | `GET /projects?clientId=…`, opret: `POST /projects` |
| Opgaver | `GET /tasks?clientId=…&status=…` |
| Liste tid | `GET /time-entries?clientId=…&from=YYYY-MM-DD&to=YYYY-MM-DD&limit=100` |
| **Opret tid** | `POST /time-entries` |
| Opret flere | `POST /time-entries/batch` |
| Timer | `GET /timer` (kører nu), `POST /timer` (start), `DELETE /timer` (stop) |
| Rapporter | `GET /reports/time-summary?clientId=…&from=…&to=…`, `GET /reports/revenue?…&groupBy=…` |
| Fakturaer | `GET /invoices`, `POST /invoices`, `POST /invoices/{id}/send`, `POST /invoices/{id}/mark-paid` |
| Klippekort | `GET /prepaid-packages`, `POST /prepaid-packages` |

**POST /time-entries body:** `clientId` (eller `projectId`), `date` (YYYY-MM-DD, påkrævet), `hours` (positivt tal, påkrævet), `description`, valgfrit `notes`, `startTime`, `endTime`, `isBillable`, `isBilled`, `taskId`, `billableRate`, `prepaidPackageId`.
Ret: `PATCH /time-entries/{id}`. Slet: `DELETE /time-entries/{id}`.
Øvrige felter og endpoints: se `/api/v1/docs`.

## Minutter og hours

`hours` er `decimal(5,2)`. Omregn med **`hours = round(minutter / 60, 2)`** (43 min bliver 0,72). Læs tilbage med `round(hours * 60)`.

## Klokkeslæt, så posten lander i kalenderen

Uden `startTime`/`endTime` findes posten kun i listen, ikke i TimeTracks kalendervisning. Sæt dem altid, medmindre brugeren kun kender et samlet antal timer.

- **Format: UTC med `Z`**, fx `2026-09-10T05:00:00.000Z`. Offset-formen (`…+02:00`) afvises med `422 Invalid ISO datetime`, selvom den er gyldig ISO 8601. Omregn fra lokal tid først:

  ```python
  from datetime import datetime, timedelta, timezone
  local = timezone(timedelta(hours=2))            # dansk sommertid
  start = datetime(2026, 9, 10, 7, 0, tzinfo=local)
  start.astimezone(timezone.utc).strftime("%Y-%m-%dT%H:%M:%S.000Z")   # 05:00Z
  ```

- **`endTime` skal ligge efter `startTime`**, og blokken bør svare til `hours`.
- **Læg dagens blokke efter hinanden uden overlap.** Overlappende blokke ser rodede ud i kalenderen, også når arbejdet reelt kørte parallelt.

## Faldgruber (verificeret mod produktion)

- **`PATCH` virker som en delvis erstatning med bivirkninger.** Udelader du `clientId`, mister posten sin kunde, og `billableRate` regnes igen ud fra din standardsats. Send derfor **altid** `clientId`, `date`, `hours`, `description` og `billableRate` med, også når du kun vil rette ét felt, og **læs posten tilbage bagefter**.
- **Svar på `PATCH` og `POST` folder ikke `client`-objektet ud.** Feltet ser tomt ud, selvom `clientId` er sat korrekt. Verificér med et `GET` i stedet for at stole på svaret.
- **`billableRate` skal sendes som streng** (`"900"`, ikke `900`). Tal kasseres uden fejl, og posten får kundens sats i stedet. Tjek kundens sats først, og send kun feltet, når du bevidst vil afvige.
- **`limit` skæres uden fejl ned til 100.** Beder du om 500, får du 100. Læs `pagination.totalPages`, og hent side 2 og frem med `page=`, ellers mister du poster uden at opdage det.
- **Danske tegn på Windows:** send bodyen som `json.dumps(body, ensure_ascii=True)` fra Python. Både inline `curl -d` og `--data-binary @fil` ødelægger æ, ø og å. Verificér efter skrivning: `sorted(set(hex(ord(c)) for c in desc if ord(c) > 127))` skal give `0xe5/0xe6/0xf8`, aldrig `0xc3`-par eller `0xef/0xbf/0xbd`.

## Find ud af, hvad der faktisk blev lavet

Det svære ved tidsregistrering er sjældent API-kaldet, men at huske, hvad dagen gik med. `scripts/aktivitet.py` (kun standardbiblioteket) samler evidensen:

```bash
python scripts/aktivitet.py --from 2026-09-10 --to 2026-09-15 --repos ~/Projects
```

Scriptet finder git-repos under de angivne mapper, slår worktrees og kloner sammen (samme commits tælles én gang) og læser agent-transskripter fra `~/.claude/projects` for aktiv tid pr. arbejdsmappe pr. dag.

**Sådan læses tallene:**

- Aktiv tid er *et signal om, hvad der blev arbejdet på*, ikke en stempelurmåling. Parallelle sessioner tælles hver for sig, så en dag kan komme over 24 timer.
- Sessioner markeret `[LOOP]` er startet af automatik (stop-hook, natteloop). **De er ikke hands-on-arbejde.** Tæl dem lavt eller slet ikke.
- Mange commits betyder ikke mange timer. En agent-drevet oprydning i ti repos kan være 200 commits og halvanden times tilsyn.
- Brugeren beder ofte selv om et bestemt antal minutter undervejs ("registrér 15 minutter på det"). Søg efter den slags i transskriptet, før du gætter, og tjek, om posten allerede findes.

## Arbejdsgang: registrér tid

1. `GET /clients?q=…` for at finde `clientId` (gæt aldrig id'er). Notér kundens sats.
2. `GET /time-entries?clientId=…&from=…&to=…` for at se eksisterende poster og undgå dubletter. Husk loftet på 100 i `limit`.
3. Saml det udførte arbejde (kun med `auto_opdag_opgaver: ja`, via `scripts/aktivitet.py`, se ovenfor).
4. Med `bekræft_før_oprettelse: ja`: **foreslå** en tabel med kolonnerne dato, klokkeslæt, opgave og tid, og **vent på OK**. Ellers opret direkte.
5. `POST /time-entries` (eller `/batch`) med `startTime`/`endTime` i UTC. Overhold `maks_entries_pr_kørsel`. Er der flere poster end grænsen, køres de i flere omgange efter aftale.
6. **Verificér**: hent perioden igen, og vis brugeren tiden med kunde, sats og klokkeslæt.

`timetrack.py` (valgfri, kun Pythons standardbibliotek) har `list` og `create` klar. `curl` virker også uden afhængigheder.

## Faste regler (gælder altid)

- **Slet eller overskriv aldrig** poster, medmindre brugeren udtrykkeligt beder om netop det.
- **Kun den kunde, brugeren peger på.** Rør aldrig andre kunders data.
- **Højst `maks_entries_pr_kørsel`** skrivninger pr. kørsel. Over det: stop og få det bekræftet.
- **Foreslå, før du skriver**, medmindre `bekræft_før_oprettelse: nej`.
- **Skriv aldrig API-nøglen ud**, hverken i output, i kommandoer der vises, eller i fejlbeskeder.

## Fejlhåndtering

| Status | Betyder | Gør |
|--------|---------|-----|
| 401 | Nøglen mangler eller er ugyldig | Stop, og vis vejledningen under "Kom i gang" |
| 403 | Nøglen har ikke adgang til handlingen | Forklar, hvilken adgang der kræves |
| 429 | For mange kald | Vent som angivet i `Retry-After`, og forklar det på dansk |
| 4xx/5xx | Andet | Vis API'ets fejlbesked oversat til dansk, og gæt ikke videre |

## Stop op, hvis

- du er ved at `POST`/`DELETE` uden bekræftelse (når `bekræft_før_oprettelse: ja`). Foreslå først.
- du sætter runde, hele timer, hvor `tids_præcision: minutter`. Brug minutter.
- du opretter uden at have tjekket eksisterende poster. Det giver risiko for dubletter.
- du er på vej til at slette noget. Stop, det er aldrig standard.
- du `PATCH`'er uden at sende `clientId` med. Posten mister sin kunde og sats.
- du udleder timer direkte af antal commits eller af en `[LOOP]`-session. Det er ikke hands-on-tid.
- du fik færre poster tilbage end ventet. Tjek `pagination.totalPages`, før du konkluderer, at der ikke er flere.

## Support

Fejl eller forslag: opret et issue på skillets GitHub-repo. Spørgsmål om API'et: `https://timetrack.dk/api/v1/docs`.
