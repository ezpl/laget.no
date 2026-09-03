# CLAUDE.md — laget.no

Personlig nettsted, «informasjon & nyttige ting». Startsiden er en **Blazor
WebAssembly**-app (C#) i kode-editor-stil («Grafitt»-tema); hvert tema er
enten en statisk undermappe eller en Blazor-side. Live på
https://www.laget.no via GitHub Pages (push til `main` →
`.github/workflows/deploy.yml`).

## Arkitektur

- `src/laget-web/` — Blazor WASM-app, .NET 10. `Program.cs` initialiserer
  `LangService` før første render.
- `Models/Tema.cs` — **én kilde** for alt innhold: `Temaer.Alle` (tema-kort,
  intern eller ekstern lenke) og `Apper.Alle` (0z0/ZeroZero-appene). Nytt
  tema eller ny app = én linje her; forsiden, `_tema` og terminalen leser
  fra samme liste.
- `Services/LangService.cs` + `LocalizedComponentBase` — i18n uten
  `.resx`/kulturer (appen kjører `InvariantGlobalization` for kort
  lastetid). Tekst skrives inline med `Lang.T("nb", "en")` eller
  `Lang.L(enLsVerdi)` for data fra `Tema.cs`. Valgt språk lagres i
  `localStorage` (`laget-lang`); standard fra nettleserspråk.
- `Components/Konsoll.razor` + `KonsollBus.cs` + `wwwroot/js/laget.js` —
  skjult terminal (påskeegg), åpnes med **Ctrl+\** (ikke backtick — den
  fungerte dårlig på norsk tastaturoppsett; se commit `cb3b2da`). JS lytter
  globalt og kaller en `[JSInvokable]` statisk metode via `KonsollBus`.
- `Components/Snake.razor` — spillet, ren C# (`System.Timers.Timer` +
  `@onkeydown`), ingen JS.
- `static/bantu-expansion/` — selvstendig, forhåndsbygd tema (opprinnelig
  eksportert fra et React-basert design-verktøy). Redigeres via
  `static/bantu-expansion/source/` og bygges på nytt i det verktøyet —
  ikke hondrediger `index.html` der utover små tekstrettelser (se dens
  egen README).

## Faste regler / fallgruver

- **Repo-stien er `src/laget-web/`** (små bokstaver, bindestrek) — ikke
  `src/LagetWeb/` som en tidlig plan skisserte.
- **`cd ..` fra `src/laget-web` havner i `src/`, ikke repo-roten.** Bruk
  alltid full sti eller `cd` til repo-roten eksplisitt før git-kommandoer.
- **Nytt tema/app:** legg til i `Models/Tema.cs`. `Ekstern: true` +
  `NavigationManager.NavigateTo(url, forceLoad: true)` for alt som ikke er
  en Blazor-rute (statiske mapper, eksterne URL-er som wirute-gikuyu-appen).
- **i18n-paritet:** hver `Lang.T(nb, en)`/`Lang.L(ls)` trenger begge
  språkene — det finnes ingen build-sjekk for manglende oversettelse, så
  søk etter `Lang.T(` ved språkvask.
- **GitHub Pages + custom domain:** domenet `www.laget.no` var tidligere
  claimet av et annet repo på samme GitHub-konto (`ezpl.github.io`, en
  gammel testside). `gh api ... pages -f cname=` feiler med «domain already
  taken by another repository» i den situasjonen — domenet må frigis fra
  det andre repoet (fjern dets `CNAME`-fil) før det kan settes her. Løste
  seg i praksis ved at en senere Pages-deploy her overtok domenet automatisk
  via `CNAME`-fila i deploy-outputen — ikke stol blindt på at det skjer,
  sjekk `gh api repos/ezpl/laget.no/pages --jq '.cname'`.
- **DNS:** Cloudflare, `CNAME www → ezpl.github.io`, **DNS only** (grå sky)
  — påkrevd for at GitHub skal kunne utstede SSL-sertifikat.
- **Offentlig GitHub-repo krever eksplisitt bekreftelse** fra brukeren før
  `gh repo create --public` — en automatisk klassifiserer blokkerer det
  uten forutgående «ja».

## Kjøre og deploye

```bash
dotnet run --project src/laget-web        # dev, http://localhost:5175
dotnet publish src/laget-web -c Release -o publish
cp -r static/. publish/wwwroot/           # speiler deploy-outputen lokalt
```

Push til `main` bygger og deployer automatisk. Se README.md for full
struktur, i18n-detaljer og domenedokumentasjon.

## Status (2026-07-11)

Nettstedet er ferdig bygget og live. Backloggen fra tidligere økter er
tømt: kontakt-teksten er «Kontakt meg» på norsk, «Flere tema kommer …»-
plassholderne er fjernet, terminal-hurtigtasten er Ctrl+\, og all synlig
tekst (norsk og engelsk) er språkvasket. `_tema` lister i dag Bantu &
kikuyu, Wĩrute Gĩkũyũ (eget repo/app) og tre ZeroZero Software-apper.
