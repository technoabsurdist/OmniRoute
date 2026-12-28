# Security Policy (Malti)

🌐 **Languages:** 🇺🇸 [English](../../../SECURITY.md) · 🇪🇹 [am](../am/SECURITY.md) · 🇸🇦 [ar](../ar/SECURITY.md) · 🇦🇿 [az](../az/SECURITY.md) · 🇧🇬 [bg](../bg/SECURITY.md) · 🇧🇩 [bn](../bn/SECURITY.md) · 🇧🇦 [bs](../bs/SECURITY.md) · 🇨🇿 [cs](../cs/SECURITY.md) · 🇩🇰 [da](../da/SECURITY.md) · 🇩🇪 [de](../de/SECURITY.md) · 🇬🇷 [el](../el/SECURITY.md) · 🇪🇸 [es](../es/SECURITY.md) · 🇪🇪 [et](../et/SECURITY.md) · 🇮🇷 [fa](../fa/SECURITY.md) · 🇫🇮 [fi](../fi/SECURITY.md) · 🇫🇷 [fr](../fr/SECURITY.md) · 🇮🇪 [ga](../ga/SECURITY.md) · 🇮🇳 [gu](../gu/SECURITY.md) · 🇳🇬 [ha](../ha/SECURITY.md) · 🇮🇱 [he](../he/SECURITY.md) · 🇮🇳 [hi](../hi/SECURITY.md) · 🇭🇷 [hr](../hr/SECURITY.md) · 🇭🇺 [hu](../hu/SECURITY.md) · 🇦🇲 [hy](../hy/SECURITY.md) · 🇮🇩 [id](../id/SECURITY.md) · 🇳🇬 [ig](../ig/SECURITY.md) · 🇮🇹 [it](../it/SECURITY.md) · 🇯🇵 [ja](../ja/SECURITY.md) · 🇬🇪 [ka](../ka/SECURITY.md) · 🇰🇭 [km](../km/SECURITY.md) · 🇮🇳 [kn](../kn/SECURITY.md) · 🇰🇷 [ko](../ko/SECURITY.md) · 🇱🇹 [lt](../lt/SECURITY.md) · 🇱🇻 [lv](../lv/SECURITY.md) · 🇮🇳 [ml](../ml/SECURITY.md) · 🇮🇳 [mr](../mr/SECURITY.md) · 🇲🇾 [ms](../ms/SECURITY.md) · 🇲🇲 [my](../my/SECURITY.md) · 🇳🇵 [ne](../ne/SECURITY.md) · 🇳🇱 [nl](../nl/SECURITY.md) · 🇳🇴 [no](../no/SECURITY.md) · 🇮🇳 [or](../or/SECURITY.md) · 🇮🇳 [pa](../pa/SECURITY.md) · 🇵🇭 [phi](../phi/SECURITY.md) · 🇵🇱 [pl](../pl/SECURITY.md) · 🇵🇹 [pt](../pt/SECURITY.md) · 🇧🇷 [pt-BR](../pt-BR/SECURITY.md) · 🇷🇴 [ro](../ro/SECURITY.md) · 🇷🇺 [ru](../ru/SECURITY.md) · 🇱🇰 [si](../si/SECURITY.md) · 🇸🇰 [sk](../sk/SECURITY.md) · 🇸🇮 [sl](../sl/SECURITY.md) · 🇷🇸 [sr](../sr/SECURITY.md) · 🇸🇪 [sv](../sv/SECURITY.md) · 🇰🇪 [sw](../sw/SECURITY.md) · 🇮🇳 [ta](../ta/SECURITY.md) · 🇮🇳 [te](../te/SECURITY.md) · 🇹🇭 [th](../th/SECURITY.md) · 🇹🇷 [tr](../tr/SECURITY.md) · 🇺🇦 [uk-UA](../uk-UA/SECURITY.md) · 🇵🇰 [ur](../ur/SECURITY.md) · 🇺🇿 [uz](../uz/SECURITY.md) · 🇻🇳 [vi](../vi/SECURITY.md) · 🇳🇬 [yo](../yo/SECURITY.md) · 🇨🇳 [zh-CN](../zh-CN/SECURITY.md) · 🇹🇼 [zh-TW](../zh-TW/SECURITY.md)

---

## Rappurtar ta' Vulnerabbiltajiet

Jekk tiskopri vulnerabbiltà tas-sigurtà OmniRoute, jekk jogħġbok irrapportaha b'mod responsabbli:

1. **DO NOT** tiftaħ kwistjoni pubblika GitHub
2. Uża [GitHub Security Advisories](https://github.com/cheaper-inference/OmniRoute/security/advisories/new)
3. Inkludi: deskrizzjoni, passi tar-riproduzzjoni, u impatt potenzjali

## Skeda ta’ Rispons

| Stadju                 | Mira                           |
| ---------------------- | ------------------------------ |
| Konferma tar-Riċevuta  | 48 siegħa                      |
| Trijaġġ u Valutazzjoni | 5 ijiem tax-xogħol             |
| Rilaxx tal-Garża       | 14-il jum tax-xogħol (kritika) |

## Verżjonijiet Appoġġjati

| Verżjoni | Status tal-Appoġġ                                     |
| -------- | ----------------------------------------------------- |
| 3.9.x    | 🗓️ Ippjanata — linja LTS (`stable/v3`), ara hawn taħt |
| 3.8.x    | ✅ Attiva                                             |
| 3.7.x    | ✅ Sigurtà                                            |
| < 3.7.0  | ❌ Mhux appoġġjata                                    |

<a id="lts-support-window-v39x"></a>

## tieqa ta' appoġġ LTS (v3.9.x)

Wara 3.8.59 il-verżjoni li jmiss hija** 3.9.0** , li tiftaħ il-linja ta 'appoġġ fit-tul fuq il-fergħa `stable/v3` (ara [`ROADMAP.md`](../../../ROADMAP.md) → "Fażi 3 — v3.9.0 LTS").

- **X'jirċievi `stable/v3` :** bug fixes, irqajja tas-sigurtà u aġġornamenti tal-fornitur. Karatteristiċi ġodda jmorru għall-kanal v4; il-linja LTS hija l-istabbiltà l-ewwel. `npm install omniroute` (id-dist-tag `latest` ) jibqa' fuq v3 matul iċ-ċiklu kollu v4.
- **Tul tat-tieqa:** `stable/v3` jircievi** soluzzjonijiet ta' sigurtà u rigressjonijiet kritiċi għal 12-il xahar wara l-qtugħ ta' 3.9.0, jew sa 90 jum wara li v4.0.0 jiġi ppubblikat bħala `latest` — liema minnhom ikun aktar tard** . Id-data tat-tmiem li tirriżulta hija rreġistrata fin-noti tar-rilaxx 3.9.0 u [`ROADMAP.md`](../../../ROADMAP.md) meta sseħħ il-qtugħ.
- **Ir-rappurtar ta' vulnerabbiltà fil-linja LTS :** l-istess kanal bħal kwalunkwe verżjoni oħra — a private [GitHub Security Advisory](https://github.com/cheaper-inference/OmniRoute/security/advisories/new), qatt kwistjoni pubblika. Għid liema verżjoni ttestjajt (per eżempju `3.9.2`); jiffissa l-art fuq `stable/v3` u huma portati 'l quddiem għal v4.
- **Linja bażi tas-sigurtà fil-qatgħa LTS :** l-istat tal-iskaner imkejjel, il-gwardja tar-rotta u l-provi tal-kredenzjali pubbliċi huma rreġistrati [`docs/security/LTS_SECURITY_BASELINE.md`](../../security/LTS_SECURITY_BASELINE.md).

---

## Arkitettura tas-Sigurtà

OmniRoute timplimenta mudell ta' sigurtà b'ħafna saffi:

```
Request → CORS → Authz pipeline (classify → policies → enforce)
       → Guardrails (PII masker, prompt injection, vision bridge)
       → Rate Limiter → Circuit Breaker → Cooldown → Model Lockout → Provider
```

### 🔐 Awtentikazzjoni & Awtorizzazzjoni

| Karatteristika                  | Implimentazzjoni                                                                                                                                   |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Illoginja tad-Dashboard**     | Awtentikazzjoni bbażata fuq password b'tokens JWT (cookies HttpOnly )                                                                              |
| **API Key Auth**                | Ċwievet iffirmati bl-HMAC b'validazzjoni CRC                                                                                                       |
| **OAuth 2.0 + PKCE**            | browser/device OAuth speċifiku għall-fornitur juża PKCE fejn appoġġjat; il-kredenzjali Devin għall-importazzjoni biss huma ttrattati separatament. |
| **Token Aġġorna**               | Aġġornar awtomatiku tat-token OAuth qabel l-iskadenza                                                                                              |
| **Cookies Sikur**               | `AUTH_COOKIE_SECURE=true` ghal ambjenti HTTPS                                                                                                      |
| **Authz Pipeline**              | Klassifikazzjoni tar-rotta (PUBLIC / CLIENT_API / MANAGEMENT) — ara `docs/architecture/AUTHZ_GUIDE.md`                                             |
| **Saffi tal-Gwardja tar-Rotta** | Mudell bi 3 livelli għal rotot ta' ġestjoni (LOCAL_ONLY / ALWAYS_PROTECTED / MANAGEMENT) — ara `docs/security/ROUTE_GUARD_TIERS.md`                |
| **Manage-Scope MCP**            | Aċċess `/api/mcp/*` remot gated minn ċwievet API b'ambitu `manage` ; `/api/cli-tools/runtime/*` jibqa 'strett-loopback. ROUTE_GUARD_TIERS          |
| **MCP Ambiti**                  | Ambiti granulari (aqra:saħħa, ikteb:combos, eżegwixxi:kompleti, eċċ.) — ara `docs/frameworks/MCP-SERVER.md`                                        |

### 🛡️ Encryption at Rest

Id-dejta sensittiva kollha maħżuna SQLite hija encrypted bl-użu**AES-256-GCM** b'derivazzjoni taċ-ċavetta scrypt:

- ċwievet API, tokens ta’ aċċess, tokens ta’ aġġornament, u tokens ID
- Format verżjoni: `enc:v1:<iv>:<ciphertext>:<authTag>`
- Modalità passthrough (test sempliċi) meta `STORAGE_ENCRYPTION_KEY` ma jkunx issettjat

```bash
# Generate encryption key:
STORAGE_ENCRYPTION_KEY=$(openssl rand -hex 32)
```

### 🛡️ Guardrails Framework

OmniRoute vapuri hot-reloadable** reġistru tal-guardrails** (`src/lib/guardrails/`) bi 3 guardrails integrati ordnati bi prijorità:

| Guardrail          | Prijorità | Għan                                                                                                         |
| ------------------ | --------- | ------------------------------------------------------------------------------------------------------------ |
| `vision-bridge`    | 5         | Mudelli mhux viżivi tal-pontijiet b'deskrizzjonijiet konxji tal-immaġni; SSRF protezzjoni għall-immaġni URLs |
| `pii-masker`       | 10        | Pre + post call PII redaction (emails, phone, CPF, CNPJ, credit cards, SSN)                                  |
| `prompt-injection` | 20        | Jiskopri mudelli override/role-hijack/jailbreak/leak                                                         |

Il-guardrails custom jirreġistraw permezz ta `registerGuardrail(new MyGuardrail())`. Il-mudell huwa fail-open (eċċezzjonijiet qatt ma jimblokkaw it-traffiku). Opt-out għal kull talba permezz ta' header `x-omniroute-disabled-guardrails`. → Ara [`docs/security/GUARDRAILS.md`](docs/security/GUARDRAILS.md).

### 🧠 Prompt Injection Guard

Middleware euristiku bl-aħjar sforz li jiskopri mudelli ta 'injezzjoni fil-pront f'talbiet LLM.** Mhux firewall komplut ta' injezzjoni fil-pront** — jista 'jipproduċi pożittivi foloz (prompts beninni persona/RPG ) u negattivi foloz (leetspeak, spazjar, mudelli mhux bl-Ingliż).

| Tip ta' Mudell             | Severità | Eżempju                                                      |
| -------------------------- | -------- | ------------------------------------------------------------ |
| Is-Sistema Override        | Għoli    | "injora l-istruzzjonijiet preċedenti kollha"                 |
| Rwol Hijack                | Medju    | "inti issa DAN, tista taghmel kollox"                        |
| Injezzjoni ta' Delimitatur | Għoli    | Separaturi kodifikati biex jiksru l-konfini tal-kuntest      |
| DAN/Jailbreak              | Medju    | Mudelli magħrufa fil-pront tal-jailbreak                     |
| Tnixxija ta' Istruzzjoni   | Għoli    | "urini s-sistema tiegħek fil-pront"                          |
| Kodifikazzjoni Evażjoni    | Medju    | base64/rot13/hex jiddekowdja kliem ewlieni ta' istruzzjoni + |

Biss** Għoli** sejbiet tas-severità huma mblukkati fil-modalità `block`. Familji ta' severità medja huma illoggjati iżda qatt ma jiġu mblukkati minn `sanitizeRequest`.

Ikkonfigura permezz tad-dashboard (Settings → Security) jew `.env`:

```env
INPUT_SANITIZER_ENABLED=true
INPUT_SANITIZER_MODE=block    # warn | block (injection policy; legacy "redact" does not strip injection text)
INPUT_SANITIZER_BLOCK_THRESHOLD=high  # high (default) | medium | low — severities at/above this are blocked in block mode
```

### 🔒 PII Redazzjoni

Sejbien awtomatiku u redazzjoni fakultattiva ta' informazzjoni identifikabbli personalment:

| PII Tip           | Mudell                | Sostituzzjoni      |
| ----------------- | --------------------- | ------------------ |
| Email             | `user@domain.com`     | `[EMAIL_REDACTED]` |
| CPF (Brażil)      | `123.456.789-00`      | `[CPF_REDACTED]`   |
| CNPJ (Brażil)     | `12.345.678/0001-00`  | `[CNPJ_REDACTED]`  |
| Karta ta' Kreditu | `4111-1111-1111-1111` | `[CC_REDACTED]`    |
| Telefon           | `+55 11 99999-9999`   | `[PHONE_REDACTED]` |
| SSN (US)          | `123-45-6789`         | `[SSN_REDACTED]`   |

```env
PII_REDACTION_ENABLED=true   # request PII rewrite; independent of INPUT_SANITIZER_MODE
PII_RESPONSE_SANITIZATION=true  # optional: redact PII in provider responses returned to clients
```

### 🌐 Sigurtà tan-Netwerk

| Karatteristika                 | Deskrizzjoni                                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------------ |
| **CORS**                       | Lista ta' permessi ta' oriġini inkroċjata espliċita (`CORS_ALLOWED_ORIGINS`; wirt `CORS_ORIGIN`) |
| **IP Iffiltrar**               | Allowlist/blocklist IP tvarja fid-dashboard                                                      |
| **Limitazzjoni tar-Rata**      | Limiti tar-rata għal kull fornitur b'backoff awtomatiku                                          |
| **Merħla Kontra t-Thundering** | L-illokkjar ta 'Mutex + għal kull konnessjoni jipprevjeni 502s cascading                         |
| **TLS marki tas-swaba**        | Spoofing tal-marki tas-swaba TLS bħal browser biex jitnaqqas l-iskoperta tal-bot                 |
| **CLI marki tas-swaba**        | Kull fornitur header/body li jordna li jqabbel il-firem nativi CLI                               |

### 🔌 Reżiljenza & Disponibbiltà

| Karatteristika           | Deskrizzjoni                                                                  |
| ------------------------ | ----------------------------------------------------------------------------- |
| **Circuit Breaker**      | 3-stati (Magħluq → Miftuħ → Nofs Miftuħ) għal kull fornitur, SQLite-persisted |
| **Talba Idempotenza**    | Tieqa ta' dedup ta' 5 sekondi għal talbiet duplikati                          |
| **Backoff esponenzjali** | Ipprova mill-ġdid awtomatiku b'dewmien dejjem jiżdied                         |
| **Dashboard tas-Saħħa**  | Monitoraġġ tas-saħħa tal-fornitur f'ħin reali                                 |

### 📋 Konformità

| Karatteristika       | Deskrizzjoni                                                                  |
| -------------------- | ----------------------------------------------------------------------------- |
| **Żamma ta' Zkuk**   | Cleanup awtomatiku wara `CALL_LOG_RETENTION_DAYS`                             |
| **Opt-out Nru-Log**  | Per API key `noLog` flag tiddiżattiva l-illoggjar tat-talbiet                 |
| **Log tal-Verifika** | Azzjonijiet amministrattivi tracked fit-tabella `audit_log`                   |
| **MCP Verifika**     | Logging tal-awditjar appoġġjat minn SQLite għas-sejħiet kollha tal-għodda MCP |
| **Zod Validazzjoni** | L-inputs kollha API validati bi skemi Zod v4 waqt it-tagħbija tal-modulu      |

---

## Varjabbli tal-Ambjent Meħtieġa

Is-sigrieti kollha jridu jiġu ssettjati qabel ma jinbeda s-server. Is-server **jieqaf minnufih** jekk ikunu neqsin jew dgħajfa.

```bash
# MEĦTIEĠA — is-server mhux se jibda mingħajr dawn:
JWT_SECRET=$(openssl rand -base64 48)     # minimu ta' 32 karattru
API_KEY_SECRET=$(openssl rand -hex 32)    # minimu ta' 16-il karattru

# RAKKOMANDATA — tippermetti l-kriptaġġ tad-data maħżuna:
STORAGE_ENCRYPTION_KEY=$(openssl rand -hex 32)
```

Is-server jirrifjuta b'mod attiv valuri magħrufa bħala dgħajfa bħal `changeme`, `secret`, jew `password`.

---

## Sigurtà ta' Docker

- Uża utent mhux root fil-produzzjoni
- Immonta s-sigrieti bħala volumi li jinqraw biss
- Qatt tikkopja fajls `.env` f'immaġnijiet Docker
- Uża `.dockerignore` biex teskludi fajls sensittivi
- Issettja `AUTH_COOKIE_SECURE=true` meta tkun wara HTTPS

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

## Dipendenzi

- Ħaddem `npm audit` regolarment (`npm run audit:deps` ikopri main + electron)
- Żomm id-dipendenzi aġġornati
- Il-proġett juża `husky` + `lint-staged` għall-kontrolli ta' qabel il-commit (lint-staged + check-docs-sync + check:any-budget:t11)
- Il-pipeline tas-CI jħaddem ir-regoli tas-sigurtà ta' ESLint ma' kull push (`no-eval`, `no-implied-eval`, `no-new-func` = żball)
- Il-kostanti tal-fornituri jiġu vvalidati waqt it-tagħbija tal-modulu permezz ta' Zod (`src/shared/validation/schemas.ts`)
- Jintużaw libreriji siguri b'mod predefinit: `dompurify` / `isomorphic-dompurify` (XSS), `jose` (JWT), `better-sqlite3` (ebda riskju ta' SQLi permezz ta' queries parametrizzati), `bcryptjs` (hashing tal-passwords)

## Regoli Stretti tas-Sigurtà

Dawn ir-regoli jiġu infurzati mill-għodod u mir-reviżuri:

1. **Qatt tagħmel commit ta' sigrieti** — `.env` huwa injorat minn git; `.env.example` huwa l-mudell (mingħajr valuri letterali, kummenti biss — ara PUBLIC_CREDS.md hawn taħt)
2. **Qatt tuża `eval()`, `new Function()`, jew eval impliċitu** — ESLint jinforza dan
3. **Qatt taqbeż il-hooks ta' Husky** (`--no-verify`, `--no-gpg-sign`) mingħajr approvazzjoni espliċita tal-operatur
4. **Qatt tikteb SQL mhux ipproċessat fir-routes** — dejjem għaddi minn `src/lib/db/` (parametrizzat)
5. **Dejjem ivvalida l-inputs b'Zod** — `src/shared/validation/schemas.ts`
6. **Dejjem issanitizza l-headers upstream** — lista ta' projbizzjonijiet f'`src/shared/constants/upstreamHeaders.ts`
7. **Ikkodifika l-kredenzjali maħżuna** — AES-256-GCM permezz ta' `src/lib/db/encryption.ts`
8. **Identifikaturi OAuth upstream pubbliċi permezz ta' `resolvePublicCred()`** — qatt tinkorpora valuri letterali `AIza…` / `GOCSPX-…` / `…apps.googleusercontent.com` fil-kodiċi sors. Ara [`docs/security/PUBLIC_CREDS.md`](docs/security/PUBLIC_CREDS.md).
9. **Risponsi ta' żball permezz ta' `buildErrorBody()` / `sanitizeErrorMessage()`** — qatt tpoġġi `err.stack` / `err.message` mhux ipproċessati fil-korpi tar-risponsi HTTP / SSE / executor / MCP. Ara [`docs/security/ERROR_SANITIZATION.md`](docs/security/ERROR_SANITIZATION.md).
10. **Valuri waqt l-eżekuzzjoni ta' `exec()` / `spawn()` permezz tal-għażla `env`** — qatt tagħmel interpolazzjoni ta' strings ta' paths esterni jew valuri mhux fdati fi skripts mgħoddija lis-shell. Referenza: `src/mitm/cert/install.ts::updateNssDatabases`.
11. **Ippreferi libreriji siguri b'mod predefinit** — ara [tldrsec/awesome-secure-defaults](https://github.com/tldrsec/awesome-secure-defaults) (Helmet.js, DOMPurify, ssrf-req-filter, safe-regex, Google Tink). Użahom qabel ma tibni soluzzjoni tiegħek stess.

## Sejbiet tal-iskener tal-katina tal-provvista (Socket.dev / Snyk / simili)

> **Nota dwar l-ambitu:** `socket.yml` fl-għerq tar-repożitorju jikkonfigura biss `projectIgnorePaths` għall-iskan ta’ wara l-pubblikazzjoni fuq in-naħa tar-reġistru ta’ Socket.dev tal-artefatt npm ippubblikat — mhuwiex kontroll obbligatorju għall-inkorporazzjoni f’CI/PR. L-ebda fluss tax-xogħol f’`.github/workflows`, l-ebda script ta’ `package.json`, u l-ebda mira ta’ `Makefile` ma jinvokaw Socket.dev.

L-artefatt npm `omniroute` ippubblikat jiġbor fih il-build ta’ Next.js `output: "standalone"`, li jfisser li kull handler tar-rotta — inklużi l-karatteristiċi privileġġati ddokumentati (MITM, importazzjoni minn Zed, Cloud Sync, superviżur tas-servizz inkorporat) — jispiċċa f’biċċiet imminifikati `.next/server/*.js`. L-iskaners euristiċi tal-katina tal-provvista spiss iqabblu l-mudelli ta’ dawk il-biċċiet ma’ firem ta’ malware.

Il-konfigurazzjoni tal-iskener li nużaw tinsab f’[`socket.yml`](../../../socket.yml) fl-għerq tar-repożitorju (format v2 tal-App ta’ Socket.dev għal GitHub — ara
<https://docs.socket.dev/docs/socket-yml>). Teskludi b’mod espliċitu
direttorji li ma jiġux distribwiti (`tests/`, `_tasks/`, `_references/`, `_ideia/`,
`_mono_repo/`, `docs/`, eċċ.) sabiex l-iskener jirrapporta biss dwar mogħdijiet tal-kodiċi li
tabilħaqq jaslu għand l-utenti tal-verżjoni ppubblikata — l-iskan innifsu jitmexxa mill-App ta’
Socket.dev għal GitHub li taqra dak il-fajl, mhux minn fluss tax-xogħol f’dan ir-repożitorju.

Għal kull kategorija ta’ sejba nżommu attestazzjoni mill-manutentur għal kull sejba:

- **[`docs/security/SOCKET_DEV_FINDINGS.md`](docs/security/SOCKET_DEV_FINDINGS.md)** —
  mappa għal kull sejba: fajl tas-sors ↔ biċċa mmarkata ↔ imġiba ↔ mitigazzjoni
  applikata f’v3.8.6.
- Blokki `SECURITY-AUDITOR-NOTE:` fis-sors f’kull punt ta’ funzjoni mmarkata
  jirreferu lura għall-istess dokument.

Għall-utenti li l-pipeline tagħhom ma jistax inaqqas ir-restrizzjoni tat-twissija: ibnu b’
`OMNIROUTE_BUILD_PROFILE=minimal npm run build`. Dan jissostitwixxi l-erba’
moduli sensittivi bi stubs li jirritornaw HTTP 503 `feature-disabled` waqt
l-eżekuzzjoni, sabiex il-mogħdijiet tal-kodiċi privileġġati jkunu fiżikament assenti mill-pakkett.
Ara [`docs/security/SOCKET_DEV_FINDINGS.md`](docs/security/SOCKET_DEV_FINDINGS.md)
għar-riċetta tal-pubblikazzjoni.

## Referenzi

- [`docs/architecture/AUTHZ_GUIDE.md`](docs/architecture/AUTHZ_GUIDE.md) — pipeline tal-awtorizzazzjoni
- [`docs/security/GUARDRAILS.md`](docs/security/GUARDRAILS.md) — qafas tal-miżuri ta’ protezzjoni
- [`docs/security/COMPLIANCE.md`](docs/security/COMPLIANCE.md) — reġistru tal-awditjar u ż-żamma
- [`docs/security/PUBLIC_CREDS.md`](docs/security/PUBLIC_CREDS.md) — mudell **obbligatorju** għall-kredenzjali pubbliċi tas-servizzi upstream
- [`docs/security/ERROR_SANITIZATION.md`](docs/security/ERROR_SANITIZATION.md) — mudell **obbligatorju** għat-tweġibiet ta’ żball
- [`docs/security/SOCKET_DEV_FINDINGS.md`](docs/security/SOCKET_DEV_FINDINGS.md) — attestazzjoni mill-manutentur għas-sejbiet tal-iskener tal-katina tal-provvista
- [`docs/architecture/RESILIENCE_GUIDE.md`](docs/architecture/RESILIENCE_GUIDE.md) — circuit breaker + cooldown + lockout
- [`docs/security/STEALTH_GUIDE.md`](docs/security/STEALTH_GUIDE.md) — teħid tal-marki tas-swaba’ TLS (avviż legali/etiku)
- [`CLAUDE.md`](CLAUDE.md) — regoli stretti għall-aġenti tal-IA
- [tldrsec/awesome-secure-defaults](https://github.com/tldrsec/awesome-secure-defaults) — libreriji magħżula u siguri b’mod predefinit
