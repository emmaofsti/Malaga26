# 🌞 Málaga Guide — Oppsettsinstruksjoner

## Steg 1 — Upstash (delt sjekkliste, 2 minutter)

Upstash er en gratis database-tjeneste. Du logger inn med GitHub — ingen ny e-post eller passord.

### 1.1 Opprett Upstash-konto
1. Gå til [upstash.com](https://upstash.com)
2. Klikk **"Sign up"** → velg **"Continue with GitHub"**
3. Godkjenn tilgang — du er inne!

### 1.2 Opprett database
1. Klikk **"Create database"**
2. Navn: `malaga2026`
3. Type: **Redis**
4. Region: **EU-West-1** (Ireland — nærmest Norge)
5. Plan: **Free** ✓
6. Klikk **"Create"**

### 1.3 Kopier nøklene dine
Etter at databasen er opprettet:
1. Klikk på databasen → fanen **"REST API"**
2. Du ser to verdier — kopier begge:
   - `UPSTASH_REDIS_REST_URL` → ser ut som `https://xxx-xxx.upstash.io`
   - `UPSTASH_REDIS_REST_TOKEN` → lang streng med bokstaver og tall

### 1.4 Lim inn i HTML-filen
1. Åpne `malaga-guide.html` i en teksteditor (Notisblokk / TextEdit / VS Code)
2. Finn disse linjene (søk etter `PASTE_UPSTASH`):
```js
var UPSTASH_URL   = "PASTE_UPSTASH_REST_URL";
var UPSTASH_TOKEN = "PASTE_UPSTASH_REST_TOKEN";
```
3. Erstatt `PASTE_UPSTASH_REST_URL` med URL-en din (behold anførselstegnene!)
4. Erstatt `PASTE_UPSTASH_REST_TOKEN` med token-en din
5. Lagre filen

Eksempel på hvordan det skal se ut:
```js
var UPSTASH_URL   = "https://lucky-elk-29073.upstash.io";
var UPSTASH_TOKEN = "AaaBBccDDeeff112233...";
```

---

## Steg 2 — Deploy til Vercel (2 minutter)

### 2.1 Opprett GitHub-repo
1. Gå til [github.com/new](https://github.com/new)
2. Navn: `malaga-guide`
3. Velg **Private** (så ikke hvem som helst finner guiden)
4. Klikk **"Create repository"**

### 2.2 Last opp filer
1. På repo-siden: klikk **"uploading an existing file"**
2. Dra disse **to filene** inn:
   - `malaga-guide.html`
   - `vercel.json`
3. Skriv en commit-melding (f.eks. "Inicial") → klikk **"Commit changes"**

### 2.3 Koble til Vercel
1. Gå til [vercel.com](https://vercel.com) → opprett gratis konto (eller logg inn med GitHub)
2. Klikk **"Add New Project"**
3. Velg repoet ditt (`malaga-guide`)
4. Klikk **"Deploy"** — ingen innstillinger å endre!
5. Etter ~30 sek er guiden live på `malaga-guide.vercel.app` (eller lignende)

### 2.4 Del lenken
Send lenken til alle 5 jenter. Sjekklisten oppdateres automatisk for alle! 🎉

---

## Fremtidige oppdateringer

Bare last opp ny versjon av `malaga-guide.html` til GitHub — Vercel re-deployer automatisk.

---

## Hva som fungerer på Vercel (men ikke lokalt)

| Funksjon | Lokal fil | Vercel (https://) |
|---|---|---|
| 🇫🇮 Google Translate til finsk | ❌ Begrenset | ✅ Fullt |
| ✅ Delt sjekkliste | Kun lokal | ✅ Sync for alle |
| 🖼️ Bilder og fonter | ✅ | ✅ |

---

*Laget med Claude Cowork · emma@m51.no · Mai 2026*
