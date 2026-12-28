# AgentBridge (Română)

🌐 **Languages:** 🇺🇸 [English](../../../../frameworks/AGENTBRIDGE.md) · 🇪🇹 [am](../../../am/docs/frameworks/AGENTBRIDGE.md) · 🇸🇦 [ar](../../../ar/docs/frameworks/AGENTBRIDGE.md) · 🇦🇿 [az](../../../az/docs/frameworks/AGENTBRIDGE.md) · 🇧🇬 [bg](../../../bg/docs/frameworks/AGENTBRIDGE.md) · 🇧🇩 [bn](../../../bn/docs/frameworks/AGENTBRIDGE.md) · 🇧🇦 [bs](../../../bs/docs/frameworks/AGENTBRIDGE.md) · 🇨🇿 [cs](../../../cs/docs/frameworks/AGENTBRIDGE.md) · 🇩🇰 [da](../../../da/docs/frameworks/AGENTBRIDGE.md) · 🇩🇪 [de](../../../de/docs/frameworks/AGENTBRIDGE.md) · 🇬🇷 [el](../../../el/docs/frameworks/AGENTBRIDGE.md) · 🇪🇸 [es](../../../es/docs/frameworks/AGENTBRIDGE.md) · 🇪🇪 [et](../../../et/docs/frameworks/AGENTBRIDGE.md) · 🇮🇷 [fa](../../../fa/docs/frameworks/AGENTBRIDGE.md) · 🇫🇮 [fi](../../../fi/docs/frameworks/AGENTBRIDGE.md) · 🇫🇷 [fr](../../../fr/docs/frameworks/AGENTBRIDGE.md) · 🇮🇪 [ga](../../../ga/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [gu](../../../gu/docs/frameworks/AGENTBRIDGE.md) · 🇳🇬 [ha](../../../ha/docs/frameworks/AGENTBRIDGE.md) · 🇮🇱 [he](../../../he/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [hi](../../../hi/docs/frameworks/AGENTBRIDGE.md) · 🇭🇷 [hr](../../../hr/docs/frameworks/AGENTBRIDGE.md) · 🇭🇺 [hu](../../../hu/docs/frameworks/AGENTBRIDGE.md) · 🇦🇲 [hy](../../../hy/docs/frameworks/AGENTBRIDGE.md) · 🇮🇩 [id](../../../id/docs/frameworks/AGENTBRIDGE.md) · 🇳🇬 [ig](../../../ig/docs/frameworks/AGENTBRIDGE.md) · 🇮🇹 [it](../../../it/docs/frameworks/AGENTBRIDGE.md) · 🇯🇵 [ja](../../../ja/docs/frameworks/AGENTBRIDGE.md) · 🇬🇪 [ka](../../../ka/docs/frameworks/AGENTBRIDGE.md) · 🇰🇭 [km](../../../km/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [kn](../../../kn/docs/frameworks/AGENTBRIDGE.md) · 🇰🇷 [ko](../../../ko/docs/frameworks/AGENTBRIDGE.md) · 🇱🇹 [lt](../../../lt/docs/frameworks/AGENTBRIDGE.md) · 🇱🇻 [lv](../../../lv/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [ml](../../../ml/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [mr](../../../mr/docs/frameworks/AGENTBRIDGE.md) · 🇲🇾 [ms](../../../ms/docs/frameworks/AGENTBRIDGE.md) · 🇲🇹 [mt](../../../mt/docs/frameworks/AGENTBRIDGE.md) · 🇲🇲 [my](../../../my/docs/frameworks/AGENTBRIDGE.md) · 🇳🇵 [ne](../../../ne/docs/frameworks/AGENTBRIDGE.md) · 🇳🇱 [nl](../../../nl/docs/frameworks/AGENTBRIDGE.md) · 🇳🇴 [no](../../../no/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [or](../../../or/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [pa](../../../pa/docs/frameworks/AGENTBRIDGE.md) · 🇵🇭 [phi](../../../phi/docs/frameworks/AGENTBRIDGE.md) · 🇵🇱 [pl](../../../pl/docs/frameworks/AGENTBRIDGE.md) · 🇵🇹 [pt](../../../pt/docs/frameworks/AGENTBRIDGE.md) · 🇧🇷 [pt-BR](../../../pt-BR/docs/frameworks/AGENTBRIDGE.md) · 🇷🇺 [ru](../../../ru/docs/frameworks/AGENTBRIDGE.md) · 🇱🇰 [si](../../../si/docs/frameworks/AGENTBRIDGE.md) · 🇸🇰 [sk](../../../sk/docs/frameworks/AGENTBRIDGE.md) · 🇸🇮 [sl](../../../sl/docs/frameworks/AGENTBRIDGE.md) · 🇷🇸 [sr](../../../sr/docs/frameworks/AGENTBRIDGE.md) · 🇸🇪 [sv](../../../sv/docs/frameworks/AGENTBRIDGE.md) · 🇰🇪 [sw](../../../sw/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [ta](../../../ta/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [te](../../../te/docs/frameworks/AGENTBRIDGE.md) · 🇹🇭 [th](../../../th/docs/frameworks/AGENTBRIDGE.md) · 🇹🇷 [tr](../../../tr/docs/frameworks/AGENTBRIDGE.md) · 🇺🇦 [uk-UA](../../../uk-UA/docs/frameworks/AGENTBRIDGE.md) · 🇵🇰 [ur](../../../ur/docs/frameworks/AGENTBRIDGE.md) · 🇺🇿 [uz](../../../uz/docs/frameworks/AGENTBRIDGE.md) · 🇻🇳 [vi](../../../vi/docs/frameworks/AGENTBRIDGE.md) · 🇳🇬 [yo](../../../yo/docs/frameworks/AGENTBRIDGE.md) · 🇨🇳 [zh-CN](../../../zh-CN/docs/frameworks/AGENTBRIDGE.md) · 🇹🇼 [zh-TW](../../../zh-TW/docs/frameworks/AGENTBRIDGE.md)

---

AgentBridge este proxy-ul MITM (Man-in-the-Middle) OmniRoute. Interceptează traficul HTTPS de la agenții IDE AI, îl înregistrează în Traffic Inspector și trimite cererile care au o mapare a modelului prin motorul de rutare al OmniRoute. Maparea modelului funcționează pentru Antigravity, GitHub Copilot, GHE Copilot, OpenAI Codex, Claude Code și Open Code. Pentru Kiro, AgentBridge interceptează numai `api.anthropic.com`, nu gazdele pe care le publică Kiro. Cursor și Zed sunt doar captură, iar Trae este încă sub investigație. §4 are detaliile pentru fiecare agent.

**Locația tabloului de bord:** `/dashboard/tools/agent-bridge`** Grup de bară laterală:** Instrumente (după Cloud Agents)** Vezi și:** [`TRAFFIC_INSPECTOR.md`](./TRAFFIC_INSPECTOR.md) — monitorizează tot traficul interceptat în timp real; `docs/security/MITM-TPROXY-DECRYPT.md` (git; necompilat în `/docs`) — modul de captură Linux TPROXY transparent-decrypt condus de ruta `/api/tools/agent-bridge/tproxy`.

---

## §1 Prezentare generală

### Ce este AgentBridge?

Când un agent IDE (de exemplu, GitHub Copilot, Cursor, Claude Code) efectuează un apel API, se conectează direct la furnizorul AI din amonte (OpenAI, Anthropic, etc.). AgentBridge interceptează acea conexiune în mod transparent la nivelul TLS — fără a necesita nicio modificare a configurației agentului. O cerere al cărei model are o mapare salvată merge la OmniRoute; orice altă solicitare continuă către furnizorul inițial neschimbată.

Aceasta înseamnă că puteți:

- **Redirecționați un agent către alt furnizor** (pentru agenții care acceptă maparea, vezi §4): Copilot cere un model OpenAI ? Trimiteți-l la Anthropic Claude, Gemini sau la oricare dintre cei 541 de furnizori ai OmniRoute.
- **Aplicați mapările modelului** : `gemini-3-flash` → `claude-sonnet-4.7`, fără a schimba agentul.
- **Observați tot traficul de agenți** : fiecare cerere interceptată este publicată la [Inspectorul de Trafic](./TRAFFIC_INSPECTOR.md).
- **Aplicați rezistența OmniRoute** : rutarea combinată, întreruptoarele de circuit, alternativele și urmărirea costurilor funcționează și pentru cererile mapate.

### Poziționare față de piață

| Caracteristică              | 9router | anti-api | llm-interceptor | **OmniRoute AgentBridge** |
| --------------------------- | :-----: | :------: | :-------------: | :-----------------------: |
| Antigravity                 |    ✓    |    ✓     |        —        |             ✓             |
| GitHub Copilot              |    ✓    |    ✓     |        —        |             ✓             |
| Kiro (AWS)                  |    ✓    |    ✓     |        —        |     Limitat (vezi §4)     |
| OpenAI Codex                |    —    |    ✓     |        —        |             ✓             |
| Cursor IDE                  |    ✓    |    ✓     |        —        |       Numai captură       |
| Zed Industries              |    —    |    ✓     |        —        |       Numai captură       |
| Codul Claude                |    —    |    —     |        ✓        |             ✓             |
| Deschide codul              |    —    |    —     |        ✓        |             ✓             |
| Trae                        |    —    |    —     |        —        |      🔍 Investigarea      |
| Tabloul de bord UI          |    ✓    |    ✗     |        ✗        |             ✓             |
| Inspector de trafic         |    ✗    |    ✗     |        ✓        |             ✓             |
| rutare OmniRoute            |    ✗    |    ✗     |        ✗        |             ✓             |
| Cartografierea modelului UI |    ✗    |    ✗     |        ✗        |             ✓             |
| Lista de ocolire            |    ✗    |    ✗     |        ✓        |             ✓             |
| Upstream CA cert            |    ✗    |    ✗     |        ✓        |             ✓             |

---

## §2 Arhitectura

### 2.1 Prezentare generală a componentelor

```
IDE Agent (VS Code / Cursor / etc.)
    │  HTTPS (port 443)
    ▼
/etc/hosts — 127.0.0.1 api.githubcopilot.com   ← DNS redirect
    │
    ▼
src/mitm/server.cjs  (port 443, CJS child process)
    │  resolves target by Host header SNI
    │  generates per-SNI TLS cert signed by AgentBridge CA
    ├── Bypass list match? → TCP passthrough (no decrypt)
    ├── Target match, no saved mapping? → original provider, unchanged
    ├── Target match and saved mapping? → fetch → OmniRoute router (port 20128)
    │       └── handler.intercept() — TypeScript
    │               ├── maskSecrets() on request body/headers
    │               ├── TrafficBuffer.push() — publishes to Traffic Inspector
    │               └── fetchRouter() → /v1/chat/completions
    └── No match? → TCP passthrough (no decrypt)
```

### Server 2.2 MITM (`src/mitm/server.cjs`)

Serverul de bază MITM rulează ca un proces copil Node.js CJS (pentru a evita rescrierea bazei de cod CJS existente). Acesta:

- Ascultă pe portul 443 (necesită privilegii sau `authbind`/`setcap`)
- Primește tuneluri CONNECT de la OS (prin redirecționare `/etc/hosts` DNS )
- Generează certificate TLS per-SNI semnate de CA AgentBridge `DATA_DIR/mitm/ca.crt`)
- Rezolvă agentul țintă prin antetul gazdei prin intermediul registrului `targets/index.ts`
- Se trimite la stratul de gestionare TypeScript prin HTTP către `http://127.0.0.1:20128`

`TARGET_HOSTS` este încărcat din `DATA_DIR/mitm/targets.json` (scris de `targets/index.ts` la pornire), permițând actualizări dinamice fără a reporni serverul CJS.

> **Modelul Root-CA (#6684).** Descrierea per-SNI-cert-signed-by-a-CA de mai sus este modelul rădăcină-CA persistent adăugat în #6684 (`src/mitm/cert/rootCa.ts` + `src/mitm/_internal/rootCaShim.cjs`, reutilizand cripto-ul CA/leaf deja dovedit pentru TPROXY în `src/mitm/tproxy/dynamicCert.ts`) — înlocuiește vechea frunză auto-semnată statică unică (`src/mitm/cert/generate.ts`) care este încă găzduită de antipatie pentru a/grave `server.key` `server.crt` disc indică.** Comportamentul de migrare** : o instalare nouă (fără `server.crt` anterioară) primește automat modelul root-CA; o instalare care avea deja încredere în vechea frunză statică continuă să o folosească până când operatorul setează `MITM_ROOT_CA_ENABLED=true` și repornește puntea (`src/mitm/cert/migration.ts` este funcția de decizie pură — un MITM CA de încredere care poate semna o frunză pentru** orice** gazda este material mai puternică decât vechea frunză SAN fixă, astfel încât comutatorul nu este niciodată silențios pentru o instalare deja de încredere). Cert-ul CA instalează în același slot `omniroute-mitm.crt` trust-store vechiul leaf folosit (`cert/install.ts::installCaCert`) — nu este nevoie de curățare dual-trust.

### 2.3 Baza manipulatorului (`src/mitm/handlers/base.ts`)

Toți operatorii de agenți extind `MitmHandlerBase`:

```ts
export abstract class MitmHandlerBase {
  abstract readonly agentId: AgentId;

  abstract intercept(
    req: IncomingMessage,
    res: ServerResponse,
    body: Buffer,
    mappedModel: string
  ): Promise<void>;

  // Protected helpers: fetchRouter, pipeSSE, hookBufferStart, hookBufferUpdate
}
```

Fiecare handler apelează `hookBufferStart()` înainte de proxy și `hookBufferUpdate()` când este complet. Acestea împing intrările `InterceptedRequest` în `globalTrafficBuffer` (vezi [Inspectorul de trafic](./TRAFFIC_INSPECTOR.md) §4).

### 2.4 Registrul țintelor (`src/mitm/targets/`)

Fiecare agent are un fișier țintă declarativ:

```ts
// src/mitm/targets/copilot.ts
export const COPILOT_TARGET: MitmTarget = {
  id: "copilot",
  name: "GitHub Copilot",
  hosts: ["api.githubcopilot.com", "copilot-proxy.githubusercontent.com"],
  port: 443,
  endpointPatterns: ["/chat/completions", "/v1/chat/completions"],
  defaultModels: [{ id: "gpt-4o", name: "GPT-4o", alias: "gpt-4o" }],
  handler: () => import("../handlers/copilot"),
  riskNoticeKey: "providers.riskNotice.oauth",
};
```

Registrul (`targets/index.ts`) exportă `ALL_TARGETS` și emite `DATA_DIR/mitm/targets.json` la pornire.

### 2.5 Lista de trecere și ocolire (`src/mitm/passthrough.ts`)

**Lista de ocolire** (bifat mai întâi, cu prioritate față de potrivirea țintă):

- Modele implicite: gazde bancare, `.gov.`, furnizori OAuth/SSO (Okta, Auth0), etc.
- Modele de utilizator: stocate în tabelul DB `agent_bridge_bypass`
- Gazdele ocolite primesc un tunel TCP transparent — TLS is** niciodată decriptat**

**Implicit de trecere** (fără potrivire țintă și nu în bypass):

- De asemenea, primește un tunel TCP, conexiunile — nu sunt niciodată întrerupte
- Împiedică AgentBridge să perturbe traficul general al sistemului HTTPS

Prioritate de rutare:

```
bypass list → target match → passthrough
```

### 2.6 Cert CA în amonte (`src/mitm/upstreamTrust.ts`)

Pentru medii de rețea corporative cu un CA personalizat:

```bash
AGENTBRIDGE_UPSTREAM_CA_CERT=/path/to/corporate-ca.pem
```

Când este setat, configurează dispeceratul global al lui `undici` cu certificatul CA suplimentar, permițând AgentBridge să ajungă la furnizorii din amonte prin proxy-uri de terminare TLS corporative.

### 2.7 Mascare secretă (`src/mitm/maskSecrets.ts`)

Scanerul independent de cameră curată este aplicat pentru corpurile de solicitare și anteturile de acreditări** înainte** ei intră în buffer-ul Traffic Inspector sau în orice jurnal. Efectuează o singură trecere liniară:

- jetoane prefixate `sk-` / `ak-` / `pk-` (OpenAI/Anthropic-style)
- acreditări RFC 6750 `Authorization: Bearer <token>`, cu prioritate pentru token complet
- Jetoane opace lungi generice (≥ 40 de caractere), inclusiv forme punctate și căptușite

`sanitizeHeaders()` a păstrat numele cu minuscule, alătură valorile matricei în mod determinist, renunță la lista de respingere hop-by-hop/framing partajată (inclusiv autentificarea proxy), elimină complet `cookie` și `set-cookie` și delegă valorile de acreditări către scaner.

---

## §3 Configurare

### 3.1 Start/stop serverul MITM

Utilizați cardul server AgentBridge la `/dashboard/tools/agent-bridge`:

| Acţiune            | Descriere                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Porniți serverul   | Afișează `src/mitm/server.cjs` pe portul 443. Sub modelul root-CA creează `ca.crt` la prima pornire și are încredere în certificatul activ atunci când este disponibilă o parolă sudo                                                                                                                                                                                                                               |
| Opriți serverul    | Închide grațios procesul copil                                                                                                                                                                                                                                                                                                                                                                                      |
| Reporniți serverul | Stop + start (preia modificările țintei și un certificat regenerat)                                                                                                                                                                                                                                                                                                                                                 |
| Cert de încredere  | Instalează certificatul activ în magazinul de încredere OS : `DATA_DIR/mitm/ca.crt` sub modelul root-CA, `DATA_DIR/mitm/server.crt` pe o instalare moștenită                                                                                                                                                                                                                                                        |
| Descărcați Cert    | Descarcă certificatul activ pentru instalarea manuală (`omniroute-mitm-ca.crt` = `ca.crt`, sau `omniroute-mitm.crt` = `server.crt` pe o instalare moștenită)                                                                                                                                                                                                                                                        |
| Regenerare Cert    | Nu schimbă niciodată modelul de certificat. Instalare Legacy-leaf: creează un nou `server.crt`/`server.key` (reporniți serverul pentru a-l servi). Modelul Root-CA: rotește `ca.crt`/`ca.key`, refuzat în timp ce serverul rulează; un vechi CA de încredere nu este mai întâi de încredere (are nevoie de parola sudo) sau rotația este întreruptă. Clienții trebuie să aibă încredere din nou în noul CA ulterior |

### 3.2 Aveți încredere în certificat

Certificatul AgentBridge CA trebuie să fie de încredere de către OS înainte ca IDEs să accepte conexiunea MITM.

**Linux (NSS — Chrome/Firefox):**

```bash
certutil -A -d sql:$HOME/.pki/nssdb -n "OmniRoute AgentBridge" -t CT,, -i ~/.omniroute/mitm/ca.crt
```

**macOS (Bloc de chei):**

```bash
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain ~/.omniroute/mitm/ca.crt
```

**Windows (certmgr):**

```powershell
certutil -addstore -f Root $env:USERPROFILE\.omniroute\mitm\ca.crt
```

Sau utilizați butonul „Trust Cert” din tabloul de bord (execută comanda corespunzătoare pentru OS dvs., cu promptul sudo dacă este necesar).

#### IDEs bazat pe electroni ignoră magazinul de încredere OS (`NODE_EXTRA_CA_CERTS`)

Unele IDEs — în special**Antigravity IDE** , și alte aplicații Electron / VS derivate din cod — își grupează propriul timp de rulare Node.js care** nu consultă magazinul de încredere OS** pentru ieșire `fetch` /HTTPS. A avea încredere în CA la nivelul OS/NSS este suficient pentru nativul lui IDE** backend** (de exemplu, un server de limbă Go care utilizează pachetul OS CA. Cel din Antigravity 2.25.0 pe macOS a fost raportat că respinge un CA de încredere pentru sistemul de operare, vezi Limitări cunoscute în §5), dar**Electron frontend** va eșua în continuare TLS — apare ca aplicația fiind _deconectată_ sau afișând o _"eroare de conectare"_, chiar dacă jurnalul MITM arată apelurile de bootstrap ale backend-ului care returnează `200`. Sunt necesari doi pași și ambii contează:

1. Indicați timpul de execuție către CA în mod explicit:
   ```bash
   export NODE_EXTRA_CA_CERTS=/path/to/omniroute-agentbridge-ca.crt
   ```
2. **Lansați IDE din acel shell.** Pornirea acestuia de pe pictograma de pe desktop / Dock / meniul Start nu** nu** moștenește exporturile shell, iar `~/.config/environment.d/*.conf` se aplică numai după o nouă conectare grafică. Ieșiți complet din blocarea singleton IDE first — Electron înseamnă că o a doua lansare concentrează doar procesul existent și noul mediu este ignorat.

Pasul OS-trust + NSS de mai sus rămâne necesar (stiva de rețea Chromium utilizată de unele fluxuri de autentificare citește magazinul NSS per utilizator și are propriile pin-uri statice pentru `*.googleapis.com` pe care un CA de încredere local îi înlocuiește). `NODE_EXTRA_CA_CERTS` acoperă calea Node `fetch` deasupra acestuia.

### 3.3 rutare DNS

Pentru fiecare agent pe care doriți să-l interceptați, gazda(ele) API trebuie să se rezolve în `127.0.0.1`. AgentBridge gestionează automat intrările `/etc/hosts` atunci când comutați DNS pentru un agent în Expertul de configurare.

Exemple de intrări `/etc/hosts` pentru GitHub Copilot:

```
127.0.0.1 api.githubcopilot.com
127.0.0.1 copilot-proxy.githubusercontent.com
```

### 3.4 Maparea modelului

Utilizați tabelul de mapare model din fiecare card de agent pentru a defini mapările țintă → sursă:

| Model sursă (agent nativ) | Model țintă (OmniRoute) |
| ------------------------- | ----------------------- |
| `gpt-4o`                  | `claude-sonnet-4.7`     |
| `*` (wildcard)            | `claude-haiku-4.7`      |

Wildcard `*` mapează orice model nerecunoscut la ținta specificată. A persistat în tabelul `agent_bridge_mappings`.

Proxy-ul aplică mapări numai căilor enumerate în `src/mitm/_internal/standaloneRouting.cjs` (`AGENT_ROUTE_CONFIG`), în comparație cu căi întregi. Antigravity este excepția: orice cale care conține potriviri `:generateContent` sau `:streamGenerateContent`. Orice altă solicitare ajunge la furnizorul propriu al agentului neschimbată. Agenții marcați** Numai captură** în §4 nu au o astfel de cale: solicitările lor apar în Inspectorul de trafic, dar o mapare nu are efect asupra lor.

Pentru Antigravity, o mapare salvată aici are prioritate față de cea pe care pagina de cod CLI sau sincronizarea modelului o stochează pentru același model și un `*` salvat aici față de oricare dintre al lor. Efortul de raționament stabilit pe pagina de cod CLI încă se aplică, până când mapările cardului Antigravity sunt salvate din nou.

> **Sfat — descoperi modelul real al agentului IDs.** Un IDE poate trimite nume de model care diferă de etichetele sale UI și care se schimbă între versiunile majore. De exemplu**Antigravity 2** trimite `gemini-3.1-pro-low`, `gemini-pro-agent` și `gemini-3.1-flash-lite` peste firul — nu `gemini-2.5-pro` afișat în documentele mai vechi. Trimiteți o singură conversație de chat fără o mapare corespunzătoare: MITM înregistrează exact `model:` primit și trece cererea. Cartografiați acea valoare literală, apoi următoarea solicitare este interceptată și direcționată către ținta dvs.

### 3.5 Notificare de risc

AgentBridge interceptează acreditările (tokens OAuth, chei API ) pe care IDE le folosește pentru a se autentifica cu furnizorii din amonte. Acestea sunt** mascat înainte de logare** (vezi §2.7) dar sunt vizibile pentru stratul MITM al lui OmniRoute. Prima activare a fiecărui agent arată un mod de notificare de risc care poate fi respins.

### 3.6 Întreținere și diagnosticare

Tabloul de bord expune a** Întreținere și diagnosticare** card (`AgentBridgeMaintenanceCard`, în `src/app/(dashboard)/dashboard/tools/agent-bridge/components/`) care afișează rute operaționale MITM care anterior nu aveau UI. Subtitlul său: _"Testează automat conducta de captură, anulează starea rămasă a sistemului și mută-ți configurația între mașini."_ Ajutoarele clientului cardului locuiesc în `src/lib/inspector/agentBridgeMaintenanceApi.ts`.

| Buton             | Traseu                                 | Ce face                                                                                                                                                                                                        |
| ----------------- | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Diagnostica**   | `GET /api/tools/agent-bridge/diagnose` | Executează autotestarea conductei de captură și afișează un raport de verificare (sfat de remediere ✓/✗ + ).                                                                                                   |
| **Repara**        | `POST /api/tools/agent-bridge/repair`  | Anulează starea orfană a sistemului MITM ( intrări falsificate DNS, rădăcină CA, proxy de sistem) lăsată în urmă de o blocare sau SIGKILL. Idempotent — raportează „Nimic de reparat” când starea este curată. |
| **Eliminați CA**  | `DELETE /api/tools/agent-bridge/cert`  | Anulează încrederea și elimină rădăcina MITM CA din magazinul de încredere OS (explicit, idempotent). Afișat numai când CA este în prezent de încredere; necesită un inline „Eliminați CA?” confirmare.        |
| **Export config** | `GET /api/tools/agent-bridge/config`   | Descarcă configurația portabilă JSON (vezi §3.7).                                                                                                                                                              |
| **Import config** | `POST /api/tools/agent-bridge/config`  | Încarcă o configurație JSON exportată anterior (vezi §3.7).                                                                                                                                                    |

Fiecare card de agent are și propria sa** Restabiliți valoarea implicită** butonul (`POST /api/tools/agent-bridge/agents/{id}/reset`) — o anulare cu un singur clic, per agent, care anulează falsificarea doar gazdele acelui agent, șterge mapările modelului salvat și resetează starea `dns_enabled`/`setup_completed`, astfel încât IDE vorbește din nou cu realul din amonte odată repornit complet. Da** nu** atingeți serverul MITM partajat sau CA rădăcină (alți agenți pot depinde în continuare de ei) — aceștia rămân accesibile prin cardul serverului și prin** Eliminați CA** acțiunea de mai sus. Pe Windows de asemenea, cel mai bun efort rulează `ipconfig /flushdns`, deoarece clientul Windows DNS memorează în cache intrările fișierelor hosts și nu va arunca o falsificare tocmai eliminată altfel.

**Verificări de diagnosticare** (`summarizeDiagnostics()` în `src/mitm/inspector/diagnostics.ts`). Ruta rulează sonda eficientă pentru fiecare și alimentează valorile booleene în rezumatorul pur; este returnat un singur verdict `healthy` plus un indiciu per eșec:

| Verificați numele  | Ceea ce verifică                                           | Indiciu despre eșec                                                                                                                                                 |
| ------------------ | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `server-running`   | Procesul serverului MITM este activ                        | "Serverul MITM nu rulează. Porniți-l din fila AgentBridge."                                                                                                         |
| `server-reachable` | Serverul MITM acceptă conexiuni pe portul său (sonda TCP ) | "Serverul MITM nu acceptă conexiuni pe portul său. Verificați dacă portul este liber și că aveți privilegii de a-l lega."                                           |
| `cert-exists`      | Certificatul MITM a fost generat pe disc                   | „Nu a fost generat încă niciun certificat MITM. Generați unul din fila AgentBridge.”                                                                                |
| `cert-trusted`     | Rădăcina MITM CA se află în magazinul de încredere OS      | „Rădăcina CA MITM nu este de încredere de către magazinul OS, așa că interceptarea TLS va eșua. Aveți încredere în certificatul din fila AgentBridge.”              |
| `dns-configured`   | Numele de gazdă țintă sunt falsificate în `/etc/hosts`     | „Numele de gazdă țintă nu sunt falsificate în /etc/hosts, așa că traficul nu ajunge niciodată la proxy. Activați DNS pentru agenții pe care doriți să-l capturați.” |

**Banner de stat orfan:** când pagina detectează starea lăsată în urmă de o blocare (DNS spoof / CA / proxy de sistem), cardul afișează un banner chihlimbar — _"O sesiune anterioară a lăsat starea sistemului în urmă (DNS spoof, CA, sau proxy de sistem). Rulați Reparație pentru a o curăța."_ — și evidențiază** Repara** buton. `Repair` este analogul stratului de aplicație al steagului `--cleanup` al lui ProxyBridge(delegă la `repairMitm()` în `src/mitm/manager.ts`).

> Rădăcina MITM CA este păstrată instalată peste stop/start pentru a evita solicitările repetate de sudo (același comportament ca și mitmproxy/Charles), deci eliminarea acesteia este explicită** Eliminați CA** acțiune mai degrabă decât ceva care se întâmplă automat la oprire.

### 3.7 Configurare portabilă import/export

AgentBridge poate serializa** reglabil de operator** stare într-un blob JSON versionat, astfel încât o configurare să poată fi replicată pe mașini. Serializatorul este `src/lib/inspector/configPortability.ts` (`exportConfig()` / `importConfig()`), validat de `AgentBridgeConfigSchema`.

Exportul include exact trei piese (valorile implicite încorporate sunt în mod intenționat**NOT** exportate, deci importul nu se dublează niciodată sau le combate):

| Domeniu          | Sursă                                                            | Note                                                                       |
| ---------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `bypassPatterns` | modele de ocolire definite de utilizator (`agent_bridge_bypass`) | modelele bank/gov/okta implicite sunt excluse                              |
| `customHosts`    | Gazde personalizate Traffic Inspector (`inspector_custom_hosts`) | fiecare: `{ host, kind: "llm"\|"app"\|"custom", label? }`                  |
| `agentMappings`  | mapări de model per agent (`agent_bridge_mappings`)              | `{ [agentId]: [{ source, target }] }` pentru fiecare agent care are mapări |

```jsonc
// GET /api/tools/agent-bridge/config
{
  "version": 1,
  "bypassPatterns": ["*.internal.example.com"],
  "customHosts": [{ "host": "api.example.com", "kind": "llm", "label": null }],
  "agentMappings": { "copilot": [{ "source": "gpt-4o", "target": "claude-sonnet-4.7" }] },
}
```

**Comportamentul de import** (`POST /api/tools/agent-bridge/config`): tipare de ocolire și mapări per agent** înlocuiți cu ridicata** ; sunt adăugate gazde personalizate** idempotent** (`INSERT OR IGNORE`). Un fișier care mapează același model de mai multe ori pentru un agent este refuzat cu `400` și nu este stocat nimic. Răspunsul raportează câte din fiecare au fost aplicate:

```jsonc
{ "ok": true, "bypassPatterns": 1, "customHosts": 1, "agents": 1 }
```

Ce este**NOT** în configurație: starea de rulare a serverului, căile de certificare, starea DNS per agent, calea CA în amonte și setările TPROXY — acestea sunt starea host/runtime, nu preferințe portabile.

---

## §4 Referință per agent

| #   | Agent              | Stare             | Gazdele interceptate                                               | Maparea modelului se aplică la                                               | Tip de autentificare |
| --- | ------------------ | ----------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------- | -------------------- |
| 1   | **Antigravity**    | ✅ Suportat       | `daily-cloudcode-pa.googleapis.com`, `cloudcode-pa.googleapis.com` | `:generateContent`, `:streamGenerateContent`                                 | Firebase OAuth       |
| 2   | **Kiro (AWS)**     | Limitat (1)       | `api.anthropic.com`                                                | `/v1/messages`                                                               | AWS SigV4            |
| 3   | **GitHub Copilot** | ✅ Suportat       | `api.githubcopilot.com`, `copilot-proxy.githubusercontent.com`     | `/chat/completions`, `/responses`, `/v1/messages`                            | GitHub OAuth         |
| 4   | **OpenAI Codex**   | ✅ acceptat (2)   | `chatgpt.com`                                                      | `/backend-api/codex/responses`, `/backend-api/codex/chat/completions`        | OpenAI               |
| 5   | **Cursor IDE**     | Numai captură (3) | `api2.cursor.sh`                                                   | —                                                                            | Cursor OAuth         |
| 6   | **Zed Industries** | Numai captură (4) | `api.zed.dev`                                                      | —                                                                            | Zed OAuth            |
| 7   | **Codul Claude**   | ✅ acceptat (1)   | `api.anthropic.com` (înscriere)                                    | `/v1/messages`                                                               | Anthropic            |
| 8   | **Deschide codul** | ✅ Suportat       | `opencode.ai`                                                      | `/chat/completions`, `/responses`, `/messages` sub `/zen/v1` și `/zen/go/v1` | API                  |
| 9   | **Trae**           | 🔍 Investigarea   | TBD — vezi §8                                                      | —                                                                            | TBD                  |
| 10  | **GHE Copilot**    | ✅ acceptat (5)   | gazdele conexiunii dvs. GHE Copilot                                | aceleași căi ca GitHub Copilot                                               | GitHub OAuth         |

Coloana de mapare a fost verificată prin trimiterea fiecărei căi prin proxy cu servere false, nu cu aplicațiile proprii ale agenților.

1. Kiro și Claude Cod share `api.anthropic.com`. O cerere al cărei `User-Agent` începe cu `claude-cli/` sau `claude-code/` aparține Claude Code; orice altă cerere către gazda respectivă aparține Kiro. În timp ce cardul Claude Code nu are mapare cu o țintă, Claude Code utilizează mapările cardului Kiro, așa că oprirea lor pentru Claude Code necesită ștergerea ambelor cărți. [Documentația proprie a paravanului de protecție](https://kiro.dev/docs/privacy-and-security/firewalls/) Kiro nu listează `api.anthropic.com`; listează `runtime.<region>.kiro.dev` și `q.<region>.amazonaws.com`, pe care AgentBridge nu le interceptează.
2. numai cereri HTTP. Codex încearcă mai întâi un WebSocket ; proxy-ul îl refuză cu `426`, iar Codex folosește apoi HTTP pentru sesiune (a se citi în sursa Codex 0.180.0). Un corp zstd care se extinde dincolo de 16 MiB nu este mapat.
3. Cursor IDE vorbește cu `api2.cursor.sh` peste Connect/gRPC protobuf, pe care proxy-ul nu îl citește.
4. Propriul furnizor Zed al lui OmniRoute apelează `cloud.zed.dev`, pe care AgentBridge nu îl interceptează.
5. **Începeți DNS** nu adaugă aceste gazde la `/etc/hosts`, deoarece agentul nu are o gazdă fixă. Adăugați singuri intrările.

### Pașii asistentului de configurare (per agent)

Fiecare card de agent are un asistent de configurare în 3 pași:

1. **Verificați cerințele preliminare** Serverul — rulează? Cert de încredere? IDE instalat (detectat automat)?
2. **Activați DNS** — Adaugă intrări `/etc/hosts` (necesită sudo). Afișează exact ce linii vor fi adăugate.
3. **Modele de hărți** — Tabel opțional de mapare a modelului. Se acceptă wildcards.

### Detectarea agentului

Pentru agenții 1–8, AgentBridge încearcă să detecteze automat instalarea IDE :

```ts
export async function detectAgent(agentId: AgentId): Promise<DetectionResult>;
// Returns: { installed: boolean, version?: string, path?: string }
```

Detectarea folosește căi specifice sistemului de operare și verificări binare (de exemplu, `code --list-extensions | grep github.copilot` pentru Copilot, `~/.config/antigravity/` pentru Antigravity).

---

## §5 Securitate

### Reguli dure aplicate

| Regulă                            | Aplicație                                                                                              |
| --------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **#12** `sanitizeErrorMessage`    | Toate erorile de gestionare sunt dezinfectate înainte de răspuns sau de intrare în tampon              |
| **#13** Shell env-trecere         | editările `/etc/hosts` folosesc opțiunea `env` — fără interpolare de șir de căi                        |
| **#15 + #17** `isLocalOnlyPath()` | `/api/tools/agent-bridge/` este LOCAL_ONLY + SPAWN_CAPABLE — loopback aplicat înainte de autentificare |

### Ocoliți lista pentru gazde sensibile

Lista de ocolire asigură că instituțiile financiare, furnizorii OAuth/SSO și alte gazde sensibile sunt** niciodată decriptat** . Traficul lor TLS trece ca un tunel TCP transparent — OmniRoute nu vede niciodată textul simplu.

Modelele de ocolire implicite includ:

- `*.bank.*`, `*.gov.*` (financial/government)
- `*.okta.com`, `*.auth0.com`, `*.microsoft.com` (SSO/identity)
- `*.apple.com`, `*.icloud.com` (servicii de sistem Apple)

Modelele de ocolire adăugate de utilizator sunt stocate în tabelul `agent_bridge_bypass` și au prioritate asupra tuturor.

### Mascare secretă

`maskSecrets()` din `src/mitm/maskSecrets.ts` se aplică:

- Pe fiecare corp de cerere înainte de `TrafficBuffer.push()`
- Pe fiecare antet înainte de înregistrare sau difuzare

Modele: jetoane de prefix `sk-`/`ak-`/`pk-`, jetoane `Bearer` și jetoane generice ≥ 40 de caractere.

### Upstream CA cert

Când `AGENTBRIDGE_UPSTREAM_CA_CERT` este setat, fișierul este citit la pornire. Dacă calea există, dar fișierul nu poate fi citit, AgentBridge înregistrează o eroare clară și refuză să pornească (previne eșecurile TLS silențioase în mediile corporative).

### Limitări cunoscute

- **Portul 443 necesită privilegii** : Pe Linux, AgentBridge are nevoie `setcap 'cap_net_bind_service=+ep'` pe binarul Node sau rulează prin `authbind`. Asistentul de configurare afișează instrucțiuni specifice sistemului de operare.
- **este necesară repornirea IDE** : După redirecționarea DNS, IDE trebuie repornit pentru ca noua rezoluție gazdă să intre în vigoare.
- **Jetoane OAuth codificate** : Unii agenți (Kiro, Antigravity) stochează local jetoane de reîmprospătare OAuth. Acestea sunt transparente pentru AgentBridge — vede simbolul Bearer în fiecare cerere, care este mascat înainte de înregistrare.
- **frontend-urile Electron au nevoie `NODE_EXTRA_CA_CERTS`** : IDEs a cărui interfață rulează pe un runtime Node/Electron grupat ignoră magazinul de încredere OS/NSS și trebuie lansat dintr-un shell cu `NODE_EXTRA_CA_CERTS` setat (vezi §3.2). Simptom când lipsește: backend-ul IDE se autentifică (MITM arată `200` s), dar UI rămâne deconectat.
- **Antigravity 2.25.0 pe macOS: serverul de limbă nu acceptă bridge-ul CA** : într-un raport despre Antigravity 2.25.0 (#18016), Go `language_server` eșuează cu `x509: certificate signed by unknown authority` în timp ce `security verify-cert` și `curl` acceptă certificatul bridge pe aceeași mașină. Binarul poartă o listă de rădăcină Google încorporată și nu are niciun semnal pentru rădăcini personalizate. Șirurile sale numesc un câmp `ca_cert_path`, dar nu a fost găsit nimic care să-l stabilească. Nu se cunoaște nicio modalitate acceptată de a face acea construcție să accepte podul CA, așa că AgentBridge nu o poate intercepta. Alte versiuni Antigravity și alte platforme nu au fost verificate.
- **O mapare nu poate viza un furnizor la care OmniRoute ajunge la propria gazdă a agentului** : de exemplu Codex mapat la un model `codex/` (`chatgpt.com`), când OmniRoute rulează pe mașina al cărei DNS este redirecționat. Solicitarea proprie a lui OmniRoute revine apoi la proxy. Eșuează pe certificat. Dacă OmniRoute a fost început cu `NODE_EXTRA_CA_CERTS` îndreptat către puntea CA, cererea trece sau se repetă fără sfârșit atunci când modelul pe care OmniRoute îl solicită este mapat și el. Hartă către un furnizor de la o altă gazdă.
- **Mai multe instalări ale aceluiași IDE sunt independente** : o instalare de sistem (de ex. `/usr/share/antigravity/antigravity`) și o instalare „Completă” locală de utilizator (de ex. `~/AntigravityIDE_Full/antigravity-ide`) sunt procese separate cu propriile lor timpi de execuție — fiecare trebuie relansat cu CA injectat. Identificați care dintre ele rulează după calea sa binară înainte de relansare.
- **Identitatea este setată de promptul de sistem al agentului, nu de modelul direcționat** : când remapați modelul unui agent la un alt furnizor, răspunsul pretinde în continuare identitatea nativă a agentului (de exemplu Antigravity răspunde „Sunt alimentat de Gemini”) deoarece IDE o injectează în promptul de sistem. Confirmați backend-ul real în `call_logs` / `proxy_logs` (`provider`, `model`, `target_format`), nu întrebând modelul cine este.

---

## §6 Depanare

### Conflictul portului 443

Dacă un alt proces ascultă deja pe portul 443 (server web, VPN etc.):

```bash
lsof -i :443          # find the process
sudo fuser -k 443/tcp  # force-kill (use with care)
```

Ca alternativă, configurați un port neprivilegiat în setările AgentBridge și configurați regulile de redirecționare `iptables` / `pf`.

### Certificatul nu este de încredere

Dacă IDE arată erori TLS după pornirea AgentBridge:

1. Verificați că certificatul a fost instalat: `security find-certificate -c "OmniRoute AgentBridge"` (macOS) sau `certutil -L -d sql:$HOME/.pki/nssdb` (Linux/NSS)
2. Unele aplicații își păstrează propriul magazin de încredere (Firefox, Chrome pe Linux). Rulați „Trust Cert” din nou și verificați magazinul de certificate NSS/Firefox-specific.
3. Reporniți IDE după TLS — timpul zborului au încredere în vechea stare de încredere.

### IDE sa deconectat / „eroare de conectare” în ciuda unui CA de încredere

Simptom: după redirecționarea DNS și încrederea în CA, se deschide un IDE bazat pe electroni (de ex. Antigravity)** deconectat** sau arată o eroare authentication/connection, totuși jurnalul MITM arată apelurile bootstrap (`loadCodeAssist`, `fetchAvailableModels`, …) care returnează `200`.

Cauza: IDE-urile** runtime Node/Electron inclus ignoră depozitul de încredere OS** . Backend-ul nativ (un server de limbă Go) are încredere în OS CA și se autentifică, dar frontend-ul Electron nu — așa că UI crede că este offline.

Dacă jurnalul serverului de limbă (`~/Library/Logs/Antigravity/language_server.log` pe macOS) arată `x509: certificate signed by unknown authority`, backend-ul în sine respinge CA și soluția de mai jos nu se aplică. Vezi Limitări cunoscute în §5.

Remediere (ambele pași): export `NODE_EXTRA_CA_CERTS=<ca.crt>`** și relansați IDE din acel shell** , nu din pictograma de pe desktop. Ieșiți complet din blocarea singleton IDE first — Electron înseamnă că o a doua lansare concentrează doar procesul existent și noul mediu este ignorat. Vezi §3.2. Acest lucru reflectă un raport deschis în amonte în care un agent autonom lucrează printr-un MITM, dar varianta IDE eșuează în aceeași configurare.

### DNS nu este propagat

Verificați dacă `/etc/hosts` a fost actualizat:

```bash
grep "omniroute\|127.0.0.1.*github\|127.0.0.1.*cursor" /etc/hosts
```

Spălați memoria cache DNS :

```bash
# macOS
sudo dscacheutil -flushcache && sudo killall -HUP mDNSResponder
# Linux (systemd-resolved)
sudo systemctl restart systemd-resolved
# Windows
ipconfig /flushdns
```

### IDE nu a fost detectat

Detectarea automată folosește căi comune de instalare. Dacă detectarea eșuează, dar IDE este instalat:

- Verificați dacă binarul IDE este într-o locație non-standard
- Asistentul de configurare încă funcționează eșecul de detectare — înseamnă doar că insigna nu va afișa calea de instalare

### Erori de gestionare (preluare în amonte eșuează)

Dacă AgentBridge interceptează, dar toate solicitările eșuează:

1. Verificați că cel puțin un furnizor este conectat la `/dashboard/providers`
2. Verificați jurnalele serverului OmniRoute : `APP_LOG_LEVEL=debug` în `.env`
3. Verificați punctele `OMNIROUTE_BASE_URL` către punctul final corect al routerului (implicit: `http://127.0.0.1:20128`)

---

## §7 referinta API

Toate rutele sunt `LOCAL_ONLY` (doar loopback, aplicate înainte de auth) și `SPAWN_CAPABLE`. Vezi `src/server/authz/routeGuard.ts`.

Calea de bază: `/api/tools/agent-bridge/`

| Metodă              | Cale                                           | Descriere                                                                                                                  |
| ------------------- | ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| GET                 | `/api/tools/agent-bridge/state`                | Stare globală a serverului + per agent detection/status                                                                    |
| GET                 | `/api/tools/agent-bridge/agents`               | Listați agenți înregistrați (id, nume, gazde, viabilitate, stat)                                                           |
| GET                 | `/api/tools/agent-bridge/agents/{id}`          | Starea unui agent (configurație țintă detecție + stare stocată + )                                                         |
| PATCH               | `/api/tools/agent-bridge/agents/{id}`          | Actualizați `setup_completed` pentru agent                                                                                 |
| GET                 | `/api/tools/agent-bridge/agents/{id}/detect`   | Rulați sonda de detectare pentru agent (`installed`, `version?`, `path?`)                                                  |
| POST                | `/api/tools/agent-bridge/agents/{id}/dns`      | Enable/disable DNS pentru agent (`{enabled: boolean}`)                                                                     |
| GET                 | `/api/tools/agent-bridge/agents/{id}/mappings` | Mapări de model pentru agent                                                                                               |
| PUT                 | `/api/tools/agent-bridge/agents/{id}/mappings` | Înlocuiți mapările modelului                                                                                               |
| POST                | `/api/tools/agent-bridge/agents/{id}/reset`    | Restabiliți valoarea implicită: anulați DNS al acestui agent, ștergeți mapările acestuia, resetați-i starea (vezi §3.6)    |
| POST                | `/api/tools/agent-bridge/server`               | server Start/stop/restart (`action: "start"\|"stop"\|"restart"\|"trust-cert"\|"regenerate-cert"`)                          |
| GET                 | `/api/tools/agent-bridge/cert`                 | Stare certificat (`exists`, `trusted`, `path`)                                                                             |
| POST                | `/api/tools/agent-bridge/cert`                 | Aveți încredere (instalați) în rădăcina MITM CA                                                                            |
| DELETE              | `/api/tools/agent-bridge/cert`                 | Nu aveți încredere (eliminați) rădăcina MITM CA — idempotent (vezi §3.6)                                                   |
| POST                | `/api/tools/agent-bridge/cert/regenerate`      | Regenerați certificatul activ fără a schimba modelul de certificat (leaf moștenit sau rotația rădăcină-CA — vezi §3.1)     |
| GET                 | `/api/tools/agent-bridge/cert/download`        | Transmiteți certificatul PEM activ pentru descărcare (`ca.crt` sub modelul root-CA, `server.crt` pe o instalare moștenită) |
| GET                 | `/api/tools/agent-bridge/bypass`               | Listează modele de ocolire (`default` + `user`)                                                                            |
| PUT / POST          | `/api/tools/agent-bridge/bypass`               | Înlocuiți modelele de bypass definite de utilizator en gros; serverul le citește când pornește                             |
| DELETE              | `/api/tools/agent-bridge/bypass?pattern=...`   | Eliminați un singur model de ocolire definit de utilizator                                                                 |
| GET                 | `/api/tools/agent-bridge/diagnose`             | Autotestarea conductei de captare (vezi §3.6)                                                                              |
| POST                | `/api/tools/agent-bridge/repair`               | Anulați starea sistemului MITM orfan (vezi §3.6)                                                                           |
| GET                 | `/api/tools/agent-bridge/config`               | Exportați configurația portabilă JSON (vezi §3.7)                                                                          |
| POST                | `/api/tools/agent-bridge/config`               | Importați configurația portabilă JSON (vezi §3.7)                                                                          |
| GET                 | `/api/tools/agent-bridge/upstream-ca`          | Configurați calea CA în amonte                                                                                             |
| POST                | `/api/tools/agent-bridge/upstream-ca`          | Validați + persistă în amonte calea CA                                                                                     |
| POST                | `/api/tools/agent-bridge/upstream-ca/test`     | Numai pentru validare (funcționare uscată) o cale CA din amonte — nu persistă                                              |
| GET / POST / DELETE | `/api/tools/agent-bridge/tproxy`               | TPROXY transparent-decrypt capture mode — vezi `docs/security/MITM-TPROXY-DECRYPT.md` (git; necompilat in `/docs`)         |

Scheme OpenAPI complete: `docs/openapi.yaml` → tag `AgentBridge`.

---

## §8 Foaia de parcurs

### Ancheta Trae

Trae este un asistent de codare AI relativ nou. Înainte de a implementa un handler:

1. Identificați binary/extension în piețele VS Code / JetBrains sau ca aplicație independentă
2. Capturați trafic cu mitmproxy pentru a descoperi gazdele API și formele punctelor finale
3. Determinați mecanismul de autentificare
4. Evaluați go/no-go pe baza descoperirii TOS și API

Până la finalizarea investigației, cardul Trae din tabloul de bord arată o insignă „Investigare” cu un link „Raportați viabilitatea”. Stub-ul de gestionare de la `src/mitm/handlers/trae.ts` aruncă o eroare `Not yet implemented` structurată.

### Agenți de backlog (MITM necesar — fără suport personalizat URL )

Următoarele instrumente nu acceptă baza personalizată URLs în versiunile lor actuale, făcând MITM singura cale de interceptare. Evaluarea viabilității este în așteptare:

- **Windsurf** (Codeium/Cognition)
- **Amp** (Sourcegraph)
- **Amazon Q / Kiro CLI** (AWS Bedrock — separat de Kiro IDE)
- **Cowork** ( desktop Anthropic )

Notă: GitHub Copilot CLI ≥ v1.0.19 acceptă `COPILOT_PROVIDER_BASE_URL` — use direct config în loc de MITM pentru acel instrument.
