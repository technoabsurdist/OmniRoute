# Security Policy (Magyar)

🌐 **Languages:** 🇺🇸 [English](../../../SECURITY.md) · 🇪🇹 [am](../am/SECURITY.md) · 🇸🇦 [ar](../ar/SECURITY.md) · 🇦🇿 [az](../az/SECURITY.md) · 🇧🇬 [bg](../bg/SECURITY.md) · 🇧🇩 [bn](../bn/SECURITY.md) · 🇧🇦 [bs](../bs/SECURITY.md) · 🇨🇿 [cs](../cs/SECURITY.md) · 🇩🇰 [da](../da/SECURITY.md) · 🇩🇪 [de](../de/SECURITY.md) · 🇬🇷 [el](../el/SECURITY.md) · 🇪🇸 [es](../es/SECURITY.md) · 🇪🇪 [et](../et/SECURITY.md) · 🇮🇷 [fa](../fa/SECURITY.md) · 🇫🇮 [fi](../fi/SECURITY.md) · 🇫🇷 [fr](../fr/SECURITY.md) · 🇮🇪 [ga](../ga/SECURITY.md) · 🇮🇳 [gu](../gu/SECURITY.md) · 🇳🇬 [ha](../ha/SECURITY.md) · 🇮🇱 [he](../he/SECURITY.md) · 🇮🇳 [hi](../hi/SECURITY.md) · 🇭🇷 [hr](../hr/SECURITY.md) · 🇦🇲 [hy](../hy/SECURITY.md) · 🇮🇩 [id](../id/SECURITY.md) · 🇳🇬 [ig](../ig/SECURITY.md) · 🇮🇹 [it](../it/SECURITY.md) · 🇯🇵 [ja](../ja/SECURITY.md) · 🇬🇪 [ka](../ka/SECURITY.md) · 🇰🇭 [km](../km/SECURITY.md) · 🇮🇳 [kn](../kn/SECURITY.md) · 🇰🇷 [ko](../ko/SECURITY.md) · 🇱🇹 [lt](../lt/SECURITY.md) · 🇱🇻 [lv](../lv/SECURITY.md) · 🇮🇳 [ml](../ml/SECURITY.md) · 🇮🇳 [mr](../mr/SECURITY.md) · 🇲🇾 [ms](../ms/SECURITY.md) · 🇲🇹 [mt](../mt/SECURITY.md) · 🇲🇲 [my](../my/SECURITY.md) · 🇳🇵 [ne](../ne/SECURITY.md) · 🇳🇱 [nl](../nl/SECURITY.md) · 🇳🇴 [no](../no/SECURITY.md) · 🇮🇳 [or](../or/SECURITY.md) · 🇮🇳 [pa](../pa/SECURITY.md) · 🇵🇭 [phi](../phi/SECURITY.md) · 🇵🇱 [pl](../pl/SECURITY.md) · 🇵🇹 [pt](../pt/SECURITY.md) · 🇧🇷 [pt-BR](../pt-BR/SECURITY.md) · 🇷🇴 [ro](../ro/SECURITY.md) · 🇷🇺 [ru](../ru/SECURITY.md) · 🇱🇰 [si](../si/SECURITY.md) · 🇸🇰 [sk](../sk/SECURITY.md) · 🇸🇮 [sl](../sl/SECURITY.md) · 🇷🇸 [sr](../sr/SECURITY.md) · 🇸🇪 [sv](../sv/SECURITY.md) · 🇰🇪 [sw](../sw/SECURITY.md) · 🇮🇳 [ta](../ta/SECURITY.md) · 🇮🇳 [te](../te/SECURITY.md) · 🇹🇭 [th](../th/SECURITY.md) · 🇹🇷 [tr](../tr/SECURITY.md) · 🇺🇦 [uk-UA](../uk-UA/SECURITY.md) · 🇵🇰 [ur](../ur/SECURITY.md) · 🇺🇿 [uz](../uz/SECURITY.md) · 🇻🇳 [vi](../vi/SECURITY.md) · 🇳🇬 [yo](../yo/SECURITY.md) · 🇨🇳 [zh-CN](../zh-CN/SECURITY.md) · 🇹🇼 [zh-TW](../zh-TW/SECURITY.md)

---

## Sebezhetőségek jelentése

Ha a OmniRoute biztonsági rését fedezi fel, kérjük, felelősségteljesen jelentse:

1. **DO NOT** nyisson meg egy nyilvános GitHub kiadást
2. Használja [GitHub biztonsági figyelmeztetéseket](https://github.com/cheaper-inference/OmniRoute/security/advisories/new)
3. Tartalmazza: leírás, reprodukálási lépések és lehetséges hatás

## Válaszadási ütemezés

| Szakasz                  | Célérték                    |
| ------------------------ | --------------------------- |
| Visszaigazolás           | 48 óra                      |
| Osztályozás és értékelés | 5 munkanap                  |
| Javítás kiadása          | 14 munkanap (kritikus hiba) |

## Támogatott verziók

| Verzió  | Támogatási állapot                              |
| ------- | ----------------------------------------------- |
| 3.9.x   | 🗓️ Tervezett — LTS ág (`stable/v3`), lásd alább |
| 3.8.x   | ✅ Aktív                                        |
| 3.7.x   | ✅ Biztonsági támogatás                         |
| < 3.7.0 | ❌ Nem támogatott                               |

<a id="lts-support-window-v39x"></a>

## LTS támogatási ablak (v3.9.x)

3.8.59 után a következő verzió** 3.9.0** , amely megnyitja a hosszú távú támogatási vonalat a `stable/v3` ágon (lásd [`ROADMAP.md`](../../../ROADMAP.md) → "Phase 3 — v3.9.0 LTS").

- **Amit `stable/v3` kap:** hibajavítások, biztonsági javítások és szolgáltatói frissítések. Az új funkciók a v4 csatornához kerülnek; a LTS sor a stabilitás az első. `npm install omniroute` (a `latest` dist-tag) a v3-on marad a teljes v4 ciklus alatt.
- **Ablak időtartama:** `stable/v3` kap** biztonsági javítások és kritikus regressziók 12 hónapig a 3.9.0 vágás után, vagy a v4.0.0 `latest` — néven történő közzététele után 90 napig, attól függően, hogy melyik a későbbi** . Az eredményül kapott befejezési dátum a 3.9.0 kiadási megjegyzésekben és [`ROADMAP.md`](../../../ROADMAP.md) ben rögzítésre kerül, amikor a vágás megtörténik.
- **A LTS sor sérülékenységének jelentése:** ugyanaz a csatorna, mint bármely más verzió — privát [GitHub biztonsági tanácsadó](https://github.com/cheaper-inference/OmniRoute/security/advisories/new), soha nem nyilvános probléma. Mondja meg, melyik verziót tesztelte (például `3.9.2`); javítások landolnak `stable/v3`, és előre portolják a v4-re.
- **Biztonsági alapvonal a LTS vágásnál:** A mért szkenner állapot, az útvonal-őrzés és a nyilvános hitelesítő adatok [`docs/security/LTS_SECURITY_BASELINE.md`](../../security/LTS_SECURITY_BASELINE.md) -ben vannak rögzítve.

---

## Biztonsági architektúra

A OmniRoute többrétegű biztonsági modellt valósít meg:

```
Request → CORS → Authz pipeline (classify → policies → enforce)
       → Guardrails (PII masker, prompt injection, vision bridge)
       → Rate Limiter → Circuit Breaker → Cooldown → Model Lockout → Provider
```

### 🔐 hitelesítés és engedélyezés

| Funkció                   | Végrehajtás                                                                                                                                          |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Belépés a műszerfalra** | Jelszó alapú hitelesítés JWT tokenekkel (HttpOnly cookie-k)                                                                                          |
| **API Key Auth**          | HMAC aláírt kulcsok CRC érvényesítéssel                                                                                                              |
| **OAuth 2.0 + PKCE**      | Szolgáltató-specifikus browser/device OAuth PKCE használja, ahol támogatott; a csak importálható Devin hitelesítő adatokat külön kezeljük.           |
| **Token frissítése**      | OAuth token automatikus frissítése a lejárat előtt                                                                                                   |
| **Biztonságos cookie-k**  | `AUTH_COOKIE_SECURE=true` HTTPS környezetekhez                                                                                                       |
| **Authz Pipeline**        | Útvonal osztályozás (PUBLIC / CLIENT_API / MANAGEMENT) — lásd `docs/architecture/AUTHZ_GUIDE.md`                                                     |
| **Útvonalőrségi szintek** | 3-szintű modell a kezelési útvonalakhoz (LOCAL_ONLY / ALWAYS_PROTECTED / MANAGEMENT) — lásd `docs/security/ROUTE_GUARD_TIERS.md`                     |
| **Manage-Scope MCP**      | Távoli `/api/mcp/*` hozzáférés API kulcsokkal, `manage` hatókörrel; `/api/cli-tools/runtime/*` szigorú visszacsatolású marad. Lásd ROUTE_GUARD_TIERS |
| **MCP Scopes**            | Granuláris hatókörök (read:health, write:combos, execute:completions stb.) — lásd `docs/frameworks/MCP-SERVER.md`                                    |

### 🛡️ titkosítás nyugalmi állapotban

SQLite ban tárolt összes érzékeny adat titkosítva van**AES-256-GCM** scrypt kulcs származtatással:

- API kulcsok, hozzáférési tokenek, frissítési tokenek és ID tokenek
- Verziós formátum: `enc:v1:<iv>:<ciphertext>:<authTag>`
- Passthrough mód (sima szöveg), ha `STORAGE_ENCRYPTION_KEY` nincs beállítva

```bash
# Generate encryption key:
STORAGE_ENCRYPTION_KEY=$(openssl rand -hex 32)
```

### 🛡️ Guardrails Framework

A OmniRoute melegen újratölthetőt szállít** védőkorlátok nyilvántartása** (`src/lib/guardrails/`) 3 beépített védőkorláttal, prioritás szerint rendezve:

| Védőkorlát         | Prioritás | Cél                                                                               |
| ------------------ | --------- | --------------------------------------------------------------------------------- |
| `vision-bridge`    | 5         | Képérzékeny leírásokkal áthidalja a nem látásmodelleket; SSRF védelem URLs képhez |
| `pii-masker`       | 10        | + hívás előtti PII szerkesztés (e-mailek, telefon, CPF, CNPJ, hitelkártyák, SSN)  |
| `prompt-injection` | 20        | Érzékeli override/role-hijack/jailbreak/leak mintákat                             |

Egyedi védőkorlátok regisztrálása `registerGuardrail(new MyGuardrail())` keresztül. A modell hibamentes (a kivételek soha nem blokkolják a forgalmat). Kérelemenkénti leiratkozás `x-omniroute-disabled-guardrails` fejlécen keresztül. → Lásd [`docs/security/GUARDRAILS.md`](docs/security/GUARDRAILS.md).

### 🧠 Prompt Injection Guard

A legjobb heurisztikus köztes szoftver, amely észleli LLM kérések azonnali befecskendezési mintáit.** Nem egy teljes azonnali befecskendezési tűzfal** — téves pozitív (jóindulatú persona/RPG prompt) és hamis negatív (leetspeak, térköz, nem angol minták) produkálására képes.

| Minta típusa            | Súlyosság | Példa                                                |
| ----------------------- | --------- | ---------------------------------------------------- |
| Rendszer felülbírálása  | Magas     | "figyelmen kívül hagyja az összes korábbi utasítást" |
| Eltérítő szerep         | Közepes   | "Most DAN vagy, bármit megtehetsz"                   |
| Határoló befecskendezés | Magas     | Kódolt elválasztók a kontextushatárok áttörésére     |
| DAN/Jailbreak           | Közepes   | Ismert jailbreak prompt minták                       |
| Utasítás Szivárgás      | Magas     | "mutasd meg a rendszerkérőd"                         |
| Evasion kódolása        | Közepes   | base64/rot13/hex dekódolja + utasítás kulcsszavait   |

Csak** Magas** a súlyossági észlelések blokkolva vannak `block` módban. A közepes súlyosságú családokat `sanitizeRequest` naplózza, de soha nem blokkolja.

Konfigurálás az irányítópulton (Settings → Security) vagy `.env` keresztül:

```env
INPUT_SANITIZER_ENABLED=true
INPUT_SANITIZER_MODE=block    # warn | block (injection policy; legacy "redact" does not strip injection text)
INPUT_SANITIZER_BLOCK_THRESHOLD=high  # high (default) | medium | low — severities at/above this are blocked in block mode
```

### 🔒 PII szerkesztés

A személyazonosításra alkalmas adatok automatikus felismerése és opcionális szerkesztése:

| PII típus       | Minta                 | Csere              |
| --------------- | --------------------- | ------------------ |
| Email           | `user@domain.com`     | `[EMAIL_REDACTED]` |
| CPF (Brazília)  | `123.456.789-00`      | `[CPF_REDACTED]`   |
| CNPJ (Brazília) | `12.345.678/0001-00`  | `[CNPJ_REDACTED]`  |
| Hitelkártya     | `4111-1111-1111-1111` | `[CC_REDACTED]`    |
| Telefon         | `+55 11 99999-9999`   | `[PHONE_REDACTED]` |
| SSN (US)        | `123-45-6789`         | `[SSN_REDACTED]`   |

```env
PII_REDACTION_ENABLED=true   # request PII rewrite; independent of INPUT_SANITIZER_MODE
PII_RESPONSE_SANITIZATION=true  # optional: redact PII in provider responses returned to clients
```

### 🌐 Network Security

| Funkció                       | Leírás                                                                                     |
| ----------------------------- | ------------------------------------------------------------------------------------------ |
| **CORS**                      | Explicit, több eredetű engedélyezési lista (`CORS_ALLOWED_ORIGINS`; örökölt `CORS_ORIGIN`) |
| **IP szűrés**                 | Allowlist/blocklist IP tartományok a műszerfalon                                           |
| **Rate Limiting**             | Szolgáltatónkénti díjkorlátok automatikus visszalépéssel                                   |
| **Mennydörgésellenes csorda** | A Mutex + csatlakozásonkénti reteszelés megakadályozza az 502-es kaszkádolást              |
| **TLS ujjlenyomat**           | Böngészőszerű TLS ujjlenyomat-hamisítás a botfelismerés csökkentése érdekében              |
| **CLI ujjlenyomat**           | Szolgáltatónkénti header/body rendezés a natív CLI aláírásoknak megfelelően                |

### 🔌 rugalmasság és elérhetőség

| Funkció                       | Leírás                                                                           |
| ----------------------------- | -------------------------------------------------------------------------------- |
| **Áramköri megszakító**       | 3-állapotú (Zárt → Nyitott → Félig Nyitott) szolgáltatónként, SQLite-perzisztált |
| **Idempotencia kérése**       | 5 másodperces dedup ablak a duplikált kérésekhez                                 |
| **Exponenciális visszalépés** | Automatikus újrapróbálkozás növekvő késleltetéssel                               |
| **Egészségügyi irányítópult** | Valós idejű szolgáltatói állapotfigyelés                                         |

### 📋 megfelelőség

| Funkció               | Leírás                                                               |
| --------------------- | -------------------------------------------------------------------- |
| **Napló megtartása**  | Automatikus tisztítás `CALL_LOG_RETENTION_DAYS` után                 |
| **No-Log Opt-out**    | API kulcsonkénti `noLog` jelző letiltja a kérések naplózását         |
| **Ellenőrzési napló** | `audit_log` táblázatban nyomon követett adminisztratív műveletek     |
| **MCP Audit**         | SQLite által támogatott naplózás minden MCP eszközhíváshoz           |
| **Zod Érvényesítés**  | Minden API bemenet Zod v4 sémákkal érvényesítve a modul betöltésekor |

---

## Kötelező környezeti változók

A kiszolgáló elindítása előtt minden titkos értéket be kell állítani. A kiszolgáló **azonnal hibával leáll**, ha ezek hiányoznak vagy gyengék.

```bash
# KÖTELEZŐ — ezek nélkül a kiszolgáló nem indul el:
JWT_SECRET=$(openssl rand -base64 48)     # legalább 32 karakter
API_KEY_SECRET=$(openssl rand -hex 32)    # legalább 16 karakter

# AJÁNLOTT — lehetővé teszi a tárolt adatok titkosítását:
STORAGE_ENCRYPTION_KEY=$(openssl rand -hex 32)
```

A kiszolgáló aktívan elutasítja az ismerten gyenge értékeket, például a `changeme`, `secret` vagy `password` értéket.

---

## Docker-biztonság

- Éles környezetben használjon nem root felhasználót
- A titkos értékeket csak olvasható kötetekként csatolja
- Soha ne másoljon `.env` fájlokat Docker-lemezképekbe
- Használja a `.dockerignore` fájlt az érzékeny fájlok kizárására
- HTTPS mögötti használat esetén állítsa be az `AUTH_COOKIE_SECURE=true` értéket

```bash
docker run -d \
  --name omniroute \
  --restart unless-stopped \
  --read-only \
  -p 20128:20128 \
  -v omniroute-data:/app/data \
  -e JWT_SECRET="$(openssl rand -base64 48)" \
  -e API_KEY_SECRET="$(openssl rand -hex 32)" \
  -e STORAGE_ENCRYPTION_KEY="$(openssl rand -hex 32)" \
  cheaperinference/omniroute:latest
```

---

## Függőségek

- Rendszeresen futtassa az `npm audit` parancsot (az `npm run audit:deps` a fő és az electron részt is lefedi)
- Tartsa naprakészen a függőségeket
- A projekt a `husky` + `lint-staged` eszközöket használja a commit előtti ellenőrzésekhez (lint-staged + check-docs-sync + check:any-budget:t11)
- A CI-folyamat minden push alkalmával futtatja az ESLint biztonsági szabályait (`no-eval`, `no-implied-eval`, `no-new-func` = hiba)
- A szolgáltatói konstansokat a modul betöltésekor a Zod ellenőrzi (`src/shared/validation/schemas.ts`)
- Használt, alapértelmezés szerint biztonságos könyvtárak: `dompurify` / `isomorphic-dompurify` (XSS), `jose` (JWT), `better-sqlite3` (paraméterezett lekérdezések miatt nincs SQLi-kockázat), `bcryptjs` (jelszavak hashelése)

## Szigorú biztonsági szabályok

Ezeket a szabályokat az eszközök és az ellenőrzők kényszerítik ki:

1. **Soha ne commitoljon titkos értékeket** — a `.env` szerepel a gitignore-ban; a `.env.example` a sablon (nem tartalmaz literális értékeket, csak megjegyzéseket — lásd alább: PUBLIC_CREDS.md)
2. **Soha ne használja az `eval()`, `new Function()` vagy implicit eval megoldásokat** — ezt az ESLint kényszeríti ki
3. **Soha ne kerülje meg a Husky hookokat** (`--no-verify`, `--no-gpg-sign`) az operátor kifejezett jóváhagyása nélkül
4. **Soha ne írjon nyers SQL-t az útvonalakban** — mindig a `src/lib/db/` rétegen keresztül végezze a műveleteket (paraméterezetten)
5. **A bemeneteket mindig Zod használatával ellenőrizze** — `src/shared/validation/schemas.ts`
6. **Mindig tisztítsa meg az upstream fejléceket** — tiltólista: `src/shared/constants/upstreamHeaders.ts`
7. **Titkosítsa a tárolt hitelesítő adatokat** — AES-256-GCM a `src/lib/db/encryption.ts` használatával
8. **Nyilvános upstream OAuth-azonosítók a `resolvePublicCred()` használatával** — soha ne ágyazzon `AIza…` / `GOCSPX-…` / `…apps.googleusercontent.com` literális értékeket a forráskódba. Lásd: [`docs/security/PUBLIC_CREDS.md`](docs/security/PUBLIC_CREDS.md).
9. **A hibaválaszokat a `buildErrorBody()` / `sanitizeErrorMessage()` használatával hozza létre** — soha ne helyezzen nyers `err.stack` / `err.message` értékeket HTTP- / SSE- / executor- / MCP-választörzsekbe. Lásd: [`docs/security/ERROR_SANITIZATION.md`](docs/security/ERROR_SANITIZATION.md).
10. **Az `exec()` / `spawn()` futásidejű értékeit az `env` opción keresztül adja át** — soha ne interpoláljon külső elérési utakat vagy nem megbízható értékeket shellen keresztül átadott szkriptekbe. Hivatkozás: `src/mitm/cert/install.ts::updateNssDatabases`.
11. **Részesítse előnyben az alapértelmezés szerint biztonságos könyvtárakat** — lásd: [tldrsec/awesome-secure-defaults](https://github.com/tldrsec/awesome-secure-defaults) (Helmet.js, DOMPurify, ssrf-req-filter, safe-regex, Google Tink). Saját megoldás készítése előtt először ezeket vegye fontolóra.

## Ellátásilánc-ellenőrzők megállapításai (Socket.dev / Snyk / hasonlók)

> **Hatókörre vonatkozó megjegyzés:** A tároló gyökerében található `socket.yml` kizárólag a `projectIgnorePaths` beállítást szabályozza a Socket.dev által a közzétett npm-összetevőn végzett, beállításjegyzék-oldali, közzététel utáni ellenőrzéshez — nem kikényszerített CI-/PR-egyesítési feltétel. A `.github/workflows` egyetlen munkafolyamata, egyetlen `package.json`-szkript és egyetlen `Makefile`-cél sem hívja meg a Socket.dev szolgáltatást.

A közzétett `omniroute` npm-összetevő tartalmazza a Next.js `output: "standalone"`
buildjét, ami azt jelenti, hogy minden útvonalkezelő — beleértve a dokumentált,
emelt jogosultságú funkciókat (MITM, Zed-importálás, Cloud Sync, beágyazott
szolgáltatásfelügyelő) — bekerül a `.next/server/*.js` kicsinyített darabjaiba.
A heurisztikus ellátásilánc-ellenőrzők gyakran kártevő-aláírásokkal vetik össze
e darabok mintáit.

Az általunk használt ellenőrzőkonfiguráció a tároló gyökerében található
[`socket.yml`](../../../socket.yml) fájlban van (Socket.dev GitHub App v2 formátum — lásd:
<https://docs.socket.dev/docs/socket-yml>). Kifejezetten kizárja a nem szállított
könyvtárakat (`tests/`, `_tasks/`, `_references/`, `_ideia/`, `_mono_repo/`,
`docs/` stb.), így az ellenőrző csak azokról a kódútvonalakról készít jelentést,
amelyek ténylegesen eljutnak a közzétett csomag felhasználóihoz — magát az
ellenőrzést a fájlt beolvasó Socket GitHub App végzi, nem pedig a tároló
valamelyik munkafolyamata.

Minden megállapítási kategóriához megállapításonként karbantartói tanúsítást
tartunk fenn:

- **[`docs/security/SOCKET_DEV_FINDINGS.md`](docs/security/SOCKET_DEV_FINDINGS.md)** —
  megállapításonkénti megfeleltetés: forrásfájl ↔ megjelölt darab ↔ viselkedés ↔
  a v3.8.6 verzióban alkalmazott kockázatcsökkentés.
- A forráskódban minden megjelölt függvénynél található `SECURITY-AUDITOR-NOTE:`
  blokk ugyanerre a dokumentumra hivatkozik.

Azoknak a felhasználóknak, akiknek a folyamatában nem enyhíthető a riasztás:
a buildet az `OMNIROUTE_BUILD_PROFILE=minimal npm run build` paranccsal kell
elkészíteni. Ez a négy érzékeny modult olyan csonkokra cseréli, amelyek futásidőben
HTTP 503 `feature-disabled` választ adnak, így az emelt jogosultságú kódútvonalak
fizikailag sem kerülnek be a csomagba. A közzétételi eljárást lásd a
[`docs/security/SOCKET_DEV_FINDINGS.md`](docs/security/SOCKET_DEV_FINDINGS.md)
dokumentumban.

## Hivatkozások

- [`docs/architecture/AUTHZ_GUIDE.md`](docs/architecture/AUTHZ_GUIDE.md) — engedélyezési folyamat
- [`docs/security/GUARDRAILS.md`](docs/security/GUARDRAILS.md) — védőkorlát-keretrendszer
- [`docs/security/COMPLIANCE.md`](docs/security/COMPLIANCE.md) — auditnapló és megőrzés
- [`docs/security/PUBLIC_CREDS.md`](docs/security/PUBLIC_CREDS.md) — **kötelező** minta a nyilvános upstream hitelesítő adatokhoz
- [`docs/security/ERROR_SANITIZATION.md`](docs/security/ERROR_SANITIZATION.md) — **kötelező** minta a hibaválaszokhoz
- [`docs/security/SOCKET_DEV_FINDINGS.md`](docs/security/SOCKET_DEV_FINDINGS.md) — karbantartói tanúsítás az ellátásilánc-ellenőrzők megállapításaihoz
- [`docs/architecture/RESILIENCE_GUIDE.md`](docs/architecture/RESILIENCE_GUIDE.md) — áramkör-megszakító + várakozási idő + kizárás
- [`docs/security/STEALTH_GUIDE.md`](docs/security/STEALTH_GUIDE.md) — TLS-ujjlenyomat-készítés (jogi/etikai figyelmeztetés)
- [`CLAUDE.md`](CLAUDE.md) — szigorú szabályok MI-ügynökök számára
- [tldrsec/awesome-secure-defaults](https://github.com/tldrsec/awesome-secure-defaults) — válogatott, alapértelmezetten biztonságos könyvtárak
