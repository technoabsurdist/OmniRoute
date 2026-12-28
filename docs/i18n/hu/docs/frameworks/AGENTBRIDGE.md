# AgentBridge (Magyar)

🌐 **Languages:** 🇺🇸 [English](../../../../frameworks/AGENTBRIDGE.md) · 🇪🇹 [am](../../../am/docs/frameworks/AGENTBRIDGE.md) · 🇸🇦 [ar](../../../ar/docs/frameworks/AGENTBRIDGE.md) · 🇦🇿 [az](../../../az/docs/frameworks/AGENTBRIDGE.md) · 🇧🇬 [bg](../../../bg/docs/frameworks/AGENTBRIDGE.md) · 🇧🇩 [bn](../../../bn/docs/frameworks/AGENTBRIDGE.md) · 🇧🇦 [bs](../../../bs/docs/frameworks/AGENTBRIDGE.md) · 🇨🇿 [cs](../../../cs/docs/frameworks/AGENTBRIDGE.md) · 🇩🇰 [da](../../../da/docs/frameworks/AGENTBRIDGE.md) · 🇩🇪 [de](../../../de/docs/frameworks/AGENTBRIDGE.md) · 🇬🇷 [el](../../../el/docs/frameworks/AGENTBRIDGE.md) · 🇪🇸 [es](../../../es/docs/frameworks/AGENTBRIDGE.md) · 🇪🇪 [et](../../../et/docs/frameworks/AGENTBRIDGE.md) · 🇮🇷 [fa](../../../fa/docs/frameworks/AGENTBRIDGE.md) · 🇫🇮 [fi](../../../fi/docs/frameworks/AGENTBRIDGE.md) · 🇫🇷 [fr](../../../fr/docs/frameworks/AGENTBRIDGE.md) · 🇮🇪 [ga](../../../ga/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [gu](../../../gu/docs/frameworks/AGENTBRIDGE.md) · 🇳🇬 [ha](../../../ha/docs/frameworks/AGENTBRIDGE.md) · 🇮🇱 [he](../../../he/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [hi](../../../hi/docs/frameworks/AGENTBRIDGE.md) · 🇭🇷 [hr](../../../hr/docs/frameworks/AGENTBRIDGE.md) · 🇦🇲 [hy](../../../hy/docs/frameworks/AGENTBRIDGE.md) · 🇮🇩 [id](../../../id/docs/frameworks/AGENTBRIDGE.md) · 🇳🇬 [ig](../../../ig/docs/frameworks/AGENTBRIDGE.md) · 🇮🇹 [it](../../../it/docs/frameworks/AGENTBRIDGE.md) · 🇯🇵 [ja](../../../ja/docs/frameworks/AGENTBRIDGE.md) · 🇬🇪 [ka](../../../ka/docs/frameworks/AGENTBRIDGE.md) · 🇰🇭 [km](../../../km/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [kn](../../../kn/docs/frameworks/AGENTBRIDGE.md) · 🇰🇷 [ko](../../../ko/docs/frameworks/AGENTBRIDGE.md) · 🇱🇹 [lt](../../../lt/docs/frameworks/AGENTBRIDGE.md) · 🇱🇻 [lv](../../../lv/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [ml](../../../ml/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [mr](../../../mr/docs/frameworks/AGENTBRIDGE.md) · 🇲🇾 [ms](../../../ms/docs/frameworks/AGENTBRIDGE.md) · 🇲🇹 [mt](../../../mt/docs/frameworks/AGENTBRIDGE.md) · 🇲🇲 [my](../../../my/docs/frameworks/AGENTBRIDGE.md) · 🇳🇵 [ne](../../../ne/docs/frameworks/AGENTBRIDGE.md) · 🇳🇱 [nl](../../../nl/docs/frameworks/AGENTBRIDGE.md) · 🇳🇴 [no](../../../no/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [or](../../../or/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [pa](../../../pa/docs/frameworks/AGENTBRIDGE.md) · 🇵🇭 [phi](../../../phi/docs/frameworks/AGENTBRIDGE.md) · 🇵🇱 [pl](../../../pl/docs/frameworks/AGENTBRIDGE.md) · 🇵🇹 [pt](../../../pt/docs/frameworks/AGENTBRIDGE.md) · 🇧🇷 [pt-BR](../../../pt-BR/docs/frameworks/AGENTBRIDGE.md) · 🇷🇴 [ro](../../../ro/docs/frameworks/AGENTBRIDGE.md) · 🇷🇺 [ru](../../../ru/docs/frameworks/AGENTBRIDGE.md) · 🇱🇰 [si](../../../si/docs/frameworks/AGENTBRIDGE.md) · 🇸🇰 [sk](../../../sk/docs/frameworks/AGENTBRIDGE.md) · 🇸🇮 [sl](../../../sl/docs/frameworks/AGENTBRIDGE.md) · 🇷🇸 [sr](../../../sr/docs/frameworks/AGENTBRIDGE.md) · 🇸🇪 [sv](../../../sv/docs/frameworks/AGENTBRIDGE.md) · 🇰🇪 [sw](../../../sw/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [ta](../../../ta/docs/frameworks/AGENTBRIDGE.md) · 🇮🇳 [te](../../../te/docs/frameworks/AGENTBRIDGE.md) · 🇹🇭 [th](../../../th/docs/frameworks/AGENTBRIDGE.md) · 🇹🇷 [tr](../../../tr/docs/frameworks/AGENTBRIDGE.md) · 🇺🇦 [uk-UA](../../../uk-UA/docs/frameworks/AGENTBRIDGE.md) · 🇵🇰 [ur](../../../ur/docs/frameworks/AGENTBRIDGE.md) · 🇺🇿 [uz](../../../uz/docs/frameworks/AGENTBRIDGE.md) · 🇻🇳 [vi](../../../vi/docs/frameworks/AGENTBRIDGE.md) · 🇳🇬 [yo](../../../yo/docs/frameworks/AGENTBRIDGE.md) · 🇨🇳 [zh-CN](../../../zh-CN/docs/frameworks/AGENTBRIDGE.md) · 🇹🇼 [zh-TW](../../../zh-TW/docs/frameworks/AGENTBRIDGE.md)

---

AgentBridge a OmniRouteMITM (Man-in-the-Middle) proxyja. Elfogja HTTPS forgalmat IDE AI ügynököktől, rögzíti a Traffic Inspectorban, és elküldi a modellleképezéssel rendelkező kéréseket OmniRoute útválasztó motorján keresztül. A modellleképezés működik Antigravity, GitHub Copilot, GHE Copilot, OpenAI Codex, Claude Code és Open Code esetén. Kiro esetén AgentBridge csak `api.anthropic.com` fogja el, Kiro által közzétett gazdagépeket nem. Cursor és Zed csak rögzítés, és Trae továbbra is vizsgálat alatt áll. A 4. § tartalmazza az egyes ügynökök adatait.

**A műszerfal helye:** `/dashboard/tools/agent-bridge`** Oldalsáv csoport:** Eszközök (a Cloud Agents után)** Lásd még:** [`TRAFFIC_INSPECTOR.md`](./TRAFFIC_INSPECTOR.md) — az összes elfogott forgalmat valós időben figyeli; `docs/security/MITM-TPROXY-DECRYPT.md` (git; nincs `/docs`-be fordítva) — a Linux TPROXY átlátszó-dekódolási rögzítési mód, amelyet a `/api/tools/agent-bridge/tproxy` útvonal vezérel.

---

## §1 Áttekintés

### Mi AgentBridge?

Amikor egy IDE ügynök (pl. GitHub Copilot, Cursor, Claude Code) API hívást kezdeményez, közvetlenül csatlakozik az upstream AI szolgáltatóhoz (OpenAI, Anthropic stb.). AgentBridge transzparensen elfogja ezt a kapcsolatot a TLS szinten — anélkül, hogy az ügynök konfigurációját módosítani kellene. Az a kérés, amelynek modellje elmentett leképezéssel rendelkezik, OmniRoute be kerül; minden egyéb kérés változatlanul az eredeti szolgáltatóhoz érkezik.

Ez azt jelenti, hogy:

- **Egy ügynök átirányítása másik szolgáltatóhoz** (a leképezést támogató ügynökökről lásd §4): Copilot kér egy OpenAI modellt? Küldje el Anthropic Claude, Gemini vagy OmniRoute 541 szolgáltatójának bármelyikére.
- **Alkalmazzon modellleképezéseket** : `gemini-3-flash` → `claude-sonnet-4.7`, az ügynök megváltoztatása nélkül.
- **Figyelje meg az összes ügynökforgalmat** : minden elfogott kérést közzétesznek a [Közlekedési Felügyelőnek](./TRAFFIC_INSPECTOR.md).
- **Alkalmazza OmniRoute rugalmasságot** : kombinált útválasztás, megszakítók, tartalékok és költségkövetési munka a leképezett kérésekhez is.

### Pozicionálás kontra piac

| Funkció                 | 9router | anti-api | llm-elfogó | **OmniRoute AgentBridge** |
| ----------------------- | :-----: | :------: | :--------: | :-----------------------: |
| Antigravity             |    ✓    |    ✓     |     —      |             ✓             |
| GitHub Copilot          |    ✓    |    ✓     |     —      |             ✓             |
| Kiro (AWS)              |    ✓    |    ✓     |     —      |  Korlátozott (lásd 4. §)  |
| OpenAI Codex            |    —    |    ✓     |     —      |             ✓             |
| Cursor IDE              |    ✓    |    ✓     |     —      |       Csak rögzítés       |
| Zed Industries          |    —    |    ✓     |     —      |       Csak rögzítés       |
| Claude kód              |    —    |    —     |     ✓      |             ✓             |
| Nyissa meg a kódot      |    —    |    —     |     ✓      |             ✓             |
| Trae                    |    —    |    —     |     —      |        🔍 Nyomozás        |
| Műszerfal UI            |    ✓    |    ✗     |     ✗      |             ✓             |
| Közlekedési felügyelő   |    ✗    |    ✗     |     ✓      |             ✓             |
| OmniRoute routing       |    ✗    |    ✗     |     ✗      |             ✓             |
| Modelleképezés UI       |    ✗    |    ✗     |     ✗      |             ✓             |
| Kikerülési lista        |    ✗    |    ✗     |     ✓      |             ✓             |
| Upstream CA tanúsítvány |    ✗    |    ✗     |     ✓      |             ✓             |

---

## §2 Építészet

### 2.1 Összetevők áttekintése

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

### 2.2 MITM szerver (`src/mitm/server.cjs`)

A központi MITM szerver Node.js CJS gyermekfolyamatként fut (a meglévő CJS kódbázis átírásának elkerülése érdekében). Azt:

- A 443-as porton hallgat (jogosultság vagy `authbind`/`setcap` szükséges)
- CONNECT alagutak fogadása a OS től ( `/etc/hosts` DNS átirányításon keresztül)
- SNI-nkénti TLS tanúsítványokat hoz létre, amelyeket a AgentBridge CA (`DATA_DIR/mitm/ca.crt`) ír alá.
- Feloldja a célügynököt Host fejléc szerint `targets/index.ts` beállításjegyzéken keresztül
- Elküldések a TypeScript kezelő rétegbe HTTP keresztül `http://127.0.0.1:20128`

`TARGET_HOSTS` `DATA_DIR/mitm/targets.json` ből töltődik be ( `targets/index.ts` írja rendszerindításkor), lehetővé téve a dinamikus frissítéseket a CJS szerver újraindítása nélkül.

> **Root-CA modell (#6684).** A fenti, a CA által aláírt SNI-tanúsítványonkénti leírás a #6684 -ben hozzáadott, megmaradt gyökér-CA modell (`src/mitm/cert/rootCa.ts` + `src/mitm/_internal/rootCaShim.cjs`, a CA/leaf kriptográfia újrafelhasználása, amely már bevált TPROXY ben `src/mitm/tproxy/dynamicCert.ts`) — lecseréli a régebbi egyetlen statikus önaláírt levelet, még mindig csak a `src/mitm/cert/generate.ts`. A lemezen lévő `server.crt`/`server.key` pár jelzi.** Migrációs viselkedés** : egy friss telepítés (nincs előzetes `server.crt`) automatikusan megkapja a root-CA modellt; egy telepítés, amely már megbízott a régi statikus levélben, addig használja, amíg az operátor be nem állítja `MITM_ROOT_CA_ENABLED=true` és újraindítja a hidat (`src/mitm/cert/migration.ts` a tiszta döntési függvény — megbízható MITM CA amely aláírhat egy levelet** bármilyen** A gazdagép lényegesen erősebb, mint a régi fix-SAN levél, így a kapcsoló soha nem csendes egy már megbízható telepítés esetén). A CA tanúsítvány ugyanabba a `omniroute-mitm.crt` megbízhatósági tárolóhelyre telepíti a régi lapot, amelyet használt (`cert/install.ts::installCaCert`) — nincs szükség kettős megbízhatósági tisztításra.

### 2.3 Kezelő alap (`src/mitm/handlers/base.ts`)

Minden ügynökkezelő kiterjeszti `MitmHandlerBase`:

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

Mindegyik kezelő meghívja `hookBufferStart()` a proxyzás előtt, és `hookBufferUpdate()` amikor befejeződött. Ezek a `InterceptedRequest` bejegyzéseket `globalTrafficBuffer` tolják (lásd [Traffic Inspector](./TRAFFIC_INSPECTOR.md) §4).

### 2.4 Célok nyilvántartása (`src/mitm/targets/`)

Minden ügynöknek van egy deklaratív célfájlja:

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

A rendszerleíró adatbázis (`targets/index.ts`) exportálja `ALL_TARGETS`, és rendszerindításkor `DATA_DIR/mitm/targets.json` bocsát ki.

### 2.5 Áthaladási és megkerülési lista (`src/mitm/passthrough.ts`)

**Kikerülési lista** (először bejelölve, elsőbbséggel a célegyezéssel szemben):

- Alapértelmezett minták: banki gazdagépek, `.gov.`, OAuth/SSO szolgáltatók (Okta, Auth0) stb.
- Felhasználói minták: DB `agent_bridge_bypass` táblában tárolva
- A megkerült gazdagépek átlátszó TCP alagutat kapnak — TLS is** soha nem dekódolva**

**Átmenő alapértelmezett** (nincs célegyezés és nincs bypassban):

- Is kap egy TCP alagút — kapcsolatok soha nem törik
- Megakadályozza, hogy a AgentBridge megzavarja a rendszer általános HTTPS forgalmát

Útválasztás elsőbbsége:

```
bypass list → target match → passthrough
```

### 2.6 Upstream CA tanúsítvány (`src/mitm/upstreamTrust.ts`)

Vállalati hálózati környezetekhez egyéni CA val:

```bash
AGENTBRIDGE_UPSTREAM_CA_CERT=/path/to/corporate-ca.pem
```

Ha be van állítva, konfigurálja `undici` globális diszpécserét az extra CA tanúsítvánnyal, lehetővé téve AgentBridge, hogy vállalati TLS lezáró proxykon keresztül érje el az upstream szolgáltatókat.

### 2.7 Titkos maszkolás (`src/mitm/maskSecrets.ts`)

A független tisztatéri szkenner a kéréstörzsekre és a hitelesítő adatok fejlécére vonatkozik** előtt** belépnek a Traffic Inspector pufferébe vagy bármely naplóba. Egyetlen lineáris lépést hajt végre:

- `sk-` / `ak-` / `pk-` előtaggal ellátott tokenek (OpenAI/Anthropic-style)
- RFC 6750 `Authorization: Bearer <token>` hitelesítő adatok, teljes jogkivonat elsőbbséggel
- Általános hosszú átlátszatlan tokenek (≥ 40 karakter), beleértve a pontozott és párnázott formákat

`sanitizeHeaders()` kisbetűs megtartott neveket ír, determinisztikusan egyesíti a tömbértékeket, eldobja a megosztott hop-by-hop/framing tiltólistát (beleértve a proxy-hitelesítést is), teljesen szerkeszti `cookie` és `set-cookie`, és átadja a hitelesítő adatok értékét a szkennernek.

---

## §3 Beállítás

### 3.1 Start/stop a MITM szerver

Használja a AgentBridge szerverkártyát a `/dashboard/tools/agent-bridge`:

| Akció                    | Leírás                                                                                                                                                                                                                                                                                                                                                                                                |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Indítsa el a szervert    | `src/mitm/server.cjs` a 443-as porton jelenik meg. A root-CA modellben az első indításkor létrehozza `ca.crt`, és megbízik az aktív tanúsítványban, ha elérhető sudo jelszó                                                                                                                                                                                                                           |
| Szerver leállítása       | Kecsesen leállítja a gyermekfolyamatot                                                                                                                                                                                                                                                                                                                                                                |
| Indítsa újra a szervert  | + start leállítása (felveszi a célmódosításokat és egy újragenerált tanúsítványt)                                                                                                                                                                                                                                                                                                                     |
| Trust Cert               | Telepíti az aktív tanúsítványt a OS megbízhatósági tárolóba: `DATA_DIR/mitm/ca.crt` a root-CA modell alatt, `DATA_DIR/mitm/server.crt` örökölt telepítés esetén                                                                                                                                                                                                                                       |
| Töltse le a tanúsítványt | Letölti az aktív tanúsítványt kézi telepítéshez (`omniroute-mitm-ca.crt` = `ca.crt` vagy `omniroute-mitm.crt` = `server.crt` örökölt telepítés esetén)                                                                                                                                                                                                                                                |
| Cert újragenerálása      | Soha ne változtassa meg a tanúsítvány modelljét. Legacy-leaf telepítés: új `server.crt`/`server.key` létrehozása (újraindítsa a kiszolgálót a kiszolgálásához). Root-CA modell: elforgatja `ca.crt`/`ca.key` fájlt, elutasítva, amíg a szerver fut; egy megbízható régi CA először nem megbízható (sudo jelszó kell), vagy a forgatás megszakad. Az ügyfeleknek ezután újra meg kell bízniuk az új CA |

### 3.2 Bízzon a tanúsítványban

A AgentBridge CA tanúsítványban a OS megbízhatónak kell lennie, mielőtt IDEs elfogadná a MITM kapcsolatot.

**Linux (NSS — Chrome/Firefox):**

```bash
certutil -A -d sql:$HOME/.pki/nssdb -n "OmniRoute AgentBridge" -t CT,, -i ~/.omniroute/mitm/ca.crt
```

**macOS (kulcstartó):**

```bash
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain ~/.omniroute/mitm/ca.crt
```

**Windows (certmgr):**

```powershell
certutil -addstore -f Root $env:USERPROFILE\.omniroute\mitm\ca.crt
```

Vagy használja a „Trust Cert” gombot az irányítópulton (futtatja a megfelelő parancsot OS számára, szükség esetén sudo prompttal).

#### Az elektronalapú IDEs figyelmen kívül hagyja a OS bizalmi tárolót (`NODE_EXTRA_CA_CERTS`)

Néhány IDEs — különösen**Antigravity IDE** és más Electron / VS kódból Node.js alkalmazások —** nem konzultál a OS bizalmi üzlettel** kimenő `fetch` /HTTPS. Ha megbízunk a CA ben OS/NSS szinten, elég a IDE natívjának** backend** (pl. egy Go nyelvi kiszolgáló, amely a OS CA csomagot használja. A Antigravity 2.25.0-s macOS ben lévő szervere a jelentések szerint elutasítja az operációs rendszer által megbízható CA, lásd: Ismert korlátozások az 5. §-ban), de a**Electron frontend** továbbra is meghiúsul TLS — akkor is megjelenik, amikor az alkalmazás _kijelentkezett_ vagy _"kapcsolati hibát"_ mutat, annak ellenére, hogy a MITM napló a háttérrendszer `200` visszaadó bootstrap hívásait mutatja. Két lépésre van szükség, és mindkettő számít:

1. A futásidőt kifejezetten a CA ra irányítsa:
   ```bash
   export NODE_EXTRA_CA_CERTS=/path/to/omniroute-agentbridge-ca.crt
   ```
2. **Indítsa el a IDE a héjból.** Indítása az asztali ikon / Dokk / Start menüből történik** nem** örökli a shell exportot, és `~/.config/environment.d/*.conf` csak friss grafikus bejelentkezés után érvényes. Teljesen lépjen ki a IDE first-ből. A — Electron egytagú zárolása azt jelenti, hogy a második indítás csak a meglévő folyamatra fókuszál, és figyelmen kívül hagyja az új környezetet.

A fenti OS-trust + NSS lépés továbbra is szükséges (az egyes hitelesítési folyamatok által használt Chromium hálózati verem beolvassa a felhasználónkénti NSS tárolót, és saját statikus érintkezői vannak `*.googleapis.com` hez, amelyeket a helyileg megbízható CA felülír). `NODE_EXTRA_CA_CERTS` lefedi a tetején lévő Node `fetch` útvonalat.

### 3.3 DNS routing

Minden egyes elfogni kívánt ügynök esetében API gazdagép(ek)nek `127.0.0.1`-re kell feloldódniuk. AgentBridge automatikusan kezeli `/etc/hosts` bejegyzéseket, amikor a Telepítő varázslóban átkapcsolja DNS egy ügynöknél.

Példa `/etc/hosts` bejegyzésekre GitHub Copilot számára:

```
127.0.0.1 api.githubcopilot.com
127.0.0.1 copilot-proxy.githubusercontent.com
```

### 3.4 Modell leképezés

Használja az egyes ügynökkártyák Modell-leképezési táblázatát a forrás- → célleképezések meghatározásához:

| Forrásmodell (natív ügynök) | Célmodell (OmniRoute) |
| --------------------------- | --------------------- |
| `gpt-4o`                    | `claude-sonnet-4.7`   |
| `*` (helyettesítő karakter) | `claude-haiku-4.7`    |

A `*` helyettesítő karakter minden fel nem ismert modellt leképez a megadott célpontra. `agent_bridge_mappings` táblázatban megmaradt.

A proxy csak a `src/mitm/_internal/standaloneRouting.cjs` ban (`AGENT_ROUTE_CONFIG`) felsorolt útvonalakra alkalmazza a leképezéseket, összehasonlítva teljes útvonalakkal. Antigravity a kivétel: bármely elérési út, amely `:generateContent` vagy `:streamGenerateContent` egyezik. Minden egyéb kérés változatlanul az ügynök saját szolgáltatójához érkezik. Megjelölt ügynökök** Csak rögzítés** A 4. §-ban nincs ilyen elérési út: kéréseik megjelennek a Közlekedési Felügyelőben, de a leképezés nincs rájuk hatással.

Antigravity esetében az ide mentett leképezés elsőbbséget élvez azzal szemben, amelyet a CLI kódlap vagy a modellszinkronizálás tárol ugyanahhoz a modellhez, és az ide mentett `*` a sajátjukkal szemben. A CLI kód oldalon beállított okfejtés továbbra is érvényben marad, amíg a Antigravity kártya leképezéseit újra el nem menti.

> **Tipp — fedezze fel az ügynök valódi modelljét IDs.** A IDE olyan modellneveket küldhet, amelyek eltérnek UI címkéitől, és a fő verziók között változnak. Például**Antigravity 2** `gemini-3.1-pro-low`, `gemini-pro-agent` és `gemini-3.1-flash-lite` a — vezetéken keresztül küldi, nem a régebbi dokumentumokban látható `gemini-2.5-pro`. Egy csevegés küldése megfelelő leképezés nélkül: a MITM naplózza a pontos bejövő `model:`, és továbbítja a kérést. Térképezze fel ezt a literális értéket, majd a következő kérést elfogja és a célponthoz irányítja.

### 3.5 Kockázati figyelmeztetés

AgentBridge elfogja azokat a hitelesítő adatokat (OAuth tokenek, API kulcsok), amelyeket a IDE az upstream szolgáltatókkal történő hitelesítéshez használ. Ezek azok** naplózás előtt maszkolva** (lásd §2.7), de láthatóak OmniRouteMITM rétegében. Az egyes ügynökök első aktiválása során megjelenik egy elutasítható kockázati figyelmeztetés.

### 3.6 Karbantartás és diagnosztika

A műszerfalon látható a** Karbantartás és diagnosztika** kártya (`AgentBridgeMaintenanceCard`, `src/app/(dashboard)/dashboard/tools/agent-bridge/components/`- ben ) , amely olyan működő MITM útvonalakat jelenít meg , amelyekben korábban nem volt UI. Az alcíme: _"Tesztelje le a rögzítési folyamatot, vonja vissza a megmaradt rendszerállapotot, és helyezze át a beállításokat a gépek között."_ A kártyakliens-segítők `src/lib/inspector/agentBridgeMaintenanceApi.ts`-ben élnek.

| Gomb                         | Útvonal                                | Mit csinál                                                                                                                                                                                                         |
| ---------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Diagnózis**                | `GET /api/tools/agent-bridge/diagnose` | Futtatja a rögzítési folyamat öntesztjét, és ellenőrzésenkénti jelentést jelenít meg (✓/✗ + javítási tipp).                                                                                                        |
| **Javítás**                  | `POST /api/tools/agent-bridge/repair`  | Visszavonja az összeomlás vagy SIGKILL által hátrahagyott árva MITM rendszerállapotokat (DNS hamis bejegyzések, CA gyökér, rendszerproxy). Az Idempotent — „Nincs javítanivaló” üzenetet ír, ha az állapot tiszta. |
| **Távolítsa CA**             | `DELETE /api/tools/agent-bridge/cert`  | Nem bízik meg, és eltávolítja a MITM gyökér CA a OS megbízhatósági tárolóból (explicit, idempotens). Csak akkor jelenik meg, ha a CA jelenleg megbízható; szükséges egy soron belüli "Remove CA?" megerősítés.     |
| **Konfiguráció exportálása** | `GET /api/tools/agent-bridge/config`   | Letölti a hordozható JSON konfigurációt (lásd §3.7).                                                                                                                                                               |
| **Konfiguráció importálása** | `POST /api/tools/agent-bridge/config`  | Feltölt egy korábban exportált JSON konfigurációt (lásd §3.7).                                                                                                                                                     |

Minden ügynökkártyának megvan a sajátja** Alapértelmezés visszaállítása** gomb (`POST /api/tools/agent-bridge/agents/{id}/reset`) — egy kattintással, ügynökönkénti visszavonás, amely csak az adott ügynök gazdagépeit szünteti meg, törli a mentett modellleképezéseket, és visszaállítja `dns_enabled`/`setup_completed` állapotát, így a IDE a teljes újraindítás után újra beszél a valódi upstream-el. Ez igen** nem** érintse meg a megosztott MITM szervert vagy a root CA (más ügynökök továbbra is függhetnek tőlük) — ezek elérhetők maradnak a szerverkártyán és a** Távolítsa el CA** fenti művelet. Windows n a legjobb `ipconfig /flushdns` futtatása is, mivel a Windows DNS kliens gyorsítótárazza a hosts-file bejegyzéseket, és különben nem dob el egy éppen eltávolított hamisat.

**Diagnosztikai ellenőrzések** (`summarizeDiagnostics()` a `src/mitm/inspector/diagnostics.ts`). Az útvonal mindegyik esetében lefuttatja a hatékony szondát, és betáplálja a logikai értékeket a tiszta összegzőbe; egyetlen `healthy` ítélet, valamint egy kudarcra vonatkozó tipp ad vissza:

| Ellenőrizze a nevet | Mit igazol                                                   | Tipp a kudarcra                                                                                                                                |
| ------------------- | ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `server-running`    | A MITM szerver folyamat aktív                                | "A MITM szerver nem fut. Indítsa el a AgentBridge lapról."                                                                                     |
| `server-reachable`  | A MITM szerver fogadja a kapcsolatokat a portján (TCP probe) | "A MITM szerver nem fogad kapcsolatokat a portján. Ellenőrizze, hogy a port szabad-e, és van-e jogosultsága hozzárendelni."                    |
| `cert-exists`       | A MITM tanúsítványt lemezen generáltuk                       | "Még nem jött létre MITM tanúsítvány. Generáljon egyet a AgentBridge lapról."                                                                  |
| `cert-trusted`      | A MITM gyökér CA a OS bizalmi tárolóban található            | "A MITM gyökér CA nem bízza meg a OS tároló, ezért TLS elfogás meghiúsul. Bízzon a AgentBridge lap tanúsítványában."                           |
| `dns-configured`    | A célgépnevek `/etc/hosts` hamisak                           | "A célgépnevek nincsenek hamisítva /etc/hosts, így a forgalom soha nem éri el a proxyt. Engedélyezze DNS rögzíteni kívánt ügynök(ek) számára." |

**Árva állam szalaghirdetése:** amikor az oldal összeomlás miatti állapotot észlel (DNS spoof / CA / rendszerproxy), a kártya borostyánsárga szalagot mutat — _"Egy előző munkamenet rendszerállapotot hagyott hátra (DNS spoof, CA vagy rendszerproxy). A javításhoz futtassa a javítást."_ — és kiemeli a** Javítás** gomb. `Repair` a ProxyBridge `--cleanup` jelzőjének alkalmazási rétegbeli analógja (ez delegálja a `repairMitm()` t a `src/mitm/manager.ts`-ban).

> A MITM gyökér CA stop/start keresztül telepítve marad, hogy elkerülje az ismétlődő sudo promptokat (ugyanaz a viselkedés, mint mitmproxy/Charles), ezért az eltávolítása explicit** Távolítsa CA** cselekvés helyett valami, ami a leálláskor automatikusan megtörténik.

### 3.7 Hordozható konfig import/export

AgentBridge szerializálhatja a** operátorral hangolható** állapotát egy verziózott JSON blobba, így a beállítás replikálható a gépeken. A szerializáló a `src/lib/inspector/configPortability.ts` (`exportConfig()` / `importConfig()`), `AgentBridgeConfigSchema` által érvényesített.

Az export pontosan három darabot tartalmaz (a beépített alapértelmezett értékek szándékosan**NOT** exportálják, így az importálás soha nem duplikálja és nem küzd ellenük):

| Mező             | Forrás                                                                | Megjegyzések                                                                   |
| ---------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `bypassPatterns` | felhasználó által meghatározott bypass minták (`agent_bridge_bypass`) | az alapértelmezett bank/gov/okta minták ki vannak zárva                        |
| `customHosts`    | Traffic Inspector egyéni gazdagépek (`inspector_custom_hosts`)        | mindegyik: `{ host, kind: "llm"\|"app"\|"custom", label? }`                    |
| `agentMappings`  | ügynökönkénti modellleképezések (`agent_bridge_mappings`)             | `{ [agentId]: [{ source, target }] }` minden leképezéssel rendelkező ügynökhöz |

```jsonc
// GET /api/tools/agent-bridge/config
{
  "version": 1,
  "bypassPatterns": ["*.internal.example.com"],
  "customHosts": [{ "host": "api.example.com", "kind": "llm", "label": null }],
  "agentMappings": { "copilot": [{ "source": "gpt-4o", "target": "claude-sonnet-4.7" }] },
}
```

**Importálási viselkedés** (`POST /api/tools/agent-bridge/config`): bypass minták és ügynökönkénti leképezések** cserélje ki a nagykereskedelmet** ; egyéni gazdagépek kerülnek hozzáadásra** idempotensen** (`INSERT OR IGNORE`). Az ugyanazt a modellt egynél többször egy ügynökhöz leképező fájlt `400` visszautasítja, és semmi sem kerül tárolásra. A válasz azt jelenti, hogy mindegyikből hányat alkalmaztak:

```jsonc
{ "ok": true, "bypassPatterns": 1, "customHosts": 1, "agents": 1 }
```

Mi az**NOT** a konfigurációban: kiszolgáló futó állapota, tanúsítvány elérési utak, ügynökönkénti DNS állapot, upstream CA elérési út és TPROXY beállítások — ezek a host/runtime állapot, nem a hordozható beállítások.

---

## §4 Ügynökönkénti hivatkozás

| #   | Ügynök                 | Állapot           | A házigazdák elfogták                                              | A modellleképezés vonatkozik                                                   | Auth type       |
| --- | ---------------------- | ----------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------ | --------------- |
| 1   | **Antigravity**        | ✅ Támogatott     | `daily-cloudcode-pa.googleapis.com`, `cloudcode-pa.googleapis.com` | `:generateContent`, `:streamGenerateContent`                                   | Firebase OAuth  |
| 2   | **Kiro (AWS)**         | Korlátozott (1)   | `api.anthropic.com`                                                | `/v1/messages`                                                                 | AWS SigV4       |
| 3   | **GitHub Copilot**     | ✅ Támogatott     | `api.githubcopilot.com`, `copilot-proxy.githubusercontent.com`     | `/chat/completions`, `/responses`, `/v1/messages`                              | GitHub OAuth    |
| 4   | **OpenAI Codex**       | ✅ támogatott (2) | `chatgpt.com`                                                      | `/backend-api/codex/responses`, `/backend-api/codex/chat/completions`          | OpenAI kulcs    |
| 5   | **Cursor IDE**         | Csak rögzítés (3) | `api2.cursor.sh`                                                   | —                                                                              | Cursor OAuth    |
| 6   | **Zed Industries**     | Csak rögzítés (4) | `api.zed.dev`                                                      | —                                                                              | Zed OAuth       |
| 7   | **Claude kód**         | ✅ támogatott (1) | `api.anthropic.com` (feliratkozás)                                 | `/v1/messages`                                                                 | Anthropic kulcs |
| 8   | **Nyissa meg a kódot** | ✅ Támogatott     | `opencode.ai`                                                      | `/chat/completions`, `/responses`, `/messages` `/zen/v1` és `/zen/go/v1` alatt | API kulcs       |
| 9   | **Trae**               | 🔍 Nyomozás       | TBD — lásd a 8. §-t                                                | —                                                                              | TBD             |
| 10  | **GHE Copilot**        | ✅ támogatott (5) | GHE Copilot kapcsolat gazdagépei                                   | ugyanazok az utak, mint GitHub Copilot                                         | GitHub OAuth    |

A leképezési oszlop ellenőrzése úgy történt, hogy minden elérési utat a proxyn keresztül hamis szerverekkel küldtek el, nem pedig az ügynökök saját alkalmazásaival.

1. Kiro és Claude Kódmegosztás `api.anthropic.com`. Az a kérés, amelynek `User-Agent` `claude-cli/` vel vagy `claude-code/` vel kezdődik, Claude kódhoz tartozik; az adott gazdagéphez intézett bármely más kérés Kiro hoz tartozik. Míg a Claude Code kártyán nincs leképezés a céllal, Claude Code a Kiro kártya leképezéseit használja, így Claude kód leállításához mindkét kártya törlését igényli. Kiro saját [tűzfaldokumentációjában](https://kiro.dev/docs/privacy-and-security/firewalls/) nem szerepel `api.anthropic.com`; felsorolja `runtime.<region>.kiro.dev` és `q.<region>.amazonaws.com`, amelyeket AgentBridge nem vág el.
2. HTTP kérések csak. Codex először egy WebSocket próbálkozik; a proxy visszautasítja `426` paranccsal, majd Codex HTTP használja a munkamenethez (lásd a Codex 0.180.0 forrásában). A 16 MiB nál nagyobbra bővülő zstd törzs nincs leképezve.
3. A Cursor IDE `api2.cursor.sh` -vel beszél a Connect/gRPC protobuf-on keresztül, amit a proxy nem olvas be.
4. OmniRoute saját Zed szolgáltatója `cloud.zed.dev` hívja, amit AgentBridge nem fog le.
5. **Indítsa el DNS** nem adja hozzá ezeket a gazdagépeket `/etc/hosts`-hez, mert az ügynöknek nincs rögzített gazdagépe. Adja hozzá a bejegyzéseket saját maga.

### A telepítővarázsló lépései (ügynökönként)

Minden ügynökkártya rendelkezik egy 3 lépésből álló beállítási varázslóval:

1. **Ellenőrizze az előfeltételeket** — szerver fut? Megbízható? IDE telepítve (automatikusan észlelve)?
2. **DNS engedélyezése** — `/etc/hosts` bejegyzéseket ad hozzá (sudo szükséges). Pontosan megmutatja, mely sorok kerülnek hozzáadásra.
3. **Térképmodellek** — Opcionális modellleképezési táblázat. Helyettesítő karakterek elfogadva.

### Ügynök észlelése

Az 1–8. ügynökök esetében AgentBridge megpróbálja automatikusan észlelni IDE telepítését:

```ts
export async function detectAgent(agentId: AgentId): Promise<DetectionResult>;
// Returns: { installed: boolean, version?: string, path?: string }
```

Az észlelés operációs rendszer-specifikus útvonalakat és bináris ellenőrzéseket használ (pl. `code --list-extensions | grep github.copilot` Copilot esetén, `~/.config/antigravity/` Antigravity esetén).

---

## §5 Biztonság

### Kemény szabályokat alkalmaztak

| Szabály                           | Alkalmazás                                                                                             |
| --------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **#12** `sanitizeErrorMessage`    | A válasz vagy a pufferbelépés előtt minden kezelői hibát megtisztítanak                                |
| **#13** Shell env-passing         | `/etc/hosts` szerkesztések `env` opciót használják — nincs karakterlánc-interpolációja az útvonalaknak |
| **#15 + #17** `isLocalOnlyPath()` | `/api/tools/agent-bridge/` LOCAL_ONLY + SPAWN_CAPABLE — visszacsatolás érvényesítve hitelesítés előtt  |

### Kikerülési lista érzékeny gazdagépekhez

A bypass lista biztosítja, hogy a pénzintézetek, OAuth/SSO -szolgáltatók és más érzékeny gazdagépek legyenek** soha nem dekódolva** . A TLS forgalmuk átlátszó TCP alagútként halad át, — OmniRoute nem látja a sima szöveget.

Az alapértelmezett kihagyási minták a következők:

- `*.bank.*`, `*.gov.*` (financial/government)
- `*.okta.com`, `*.auth0.com`, `*.microsoft.com` (SSO/identity)
- `*.apple.com`, `*.icloud.com` (Apple rendszerszolgáltatások)

A felhasználó által hozzáadott bypass mintákat `agent_bridge_bypass` táblázat tárolja, és mindennel szemben elsőbbséget élveznek.

### Titkos maszkolás

`src/mitm/maskSecrets.ts` ből származó `maskSecrets()` kerül alkalmazásra:

- Minden kérésre szerv `TrafficBuffer.push()` előtt
- Minden fejlécben naplózás vagy sugárzás előtt

Minták: `sk-`/`ak-`/`pk-` előtag tokenek, `Bearer` tokenek és általános tokenek ≥ 40 karakter.

### Upstream CA tanúsítvány

Ha `AGENTBRIDGE_UPSTREAM_CA_CERT` be van állítva, a fájl beolvasásra kerül indításkor. Ha az elérési út létezik, de a fájl olvashatatlan, AgentBridge egyértelmű hibát naplóz, és nem hajlandó elindulni (megakadályozza a csendes TLS hibákat vállalati környezetben).

### Ismert korlátozások

- **A 443-as porthoz jogosultság szükséges** : Linux n AgentBridge szüksége van `setcap 'cap_net_bind_service=+ep'` a Node binárison, vagy futtassa `authbind` keresztül. A Telepítő varázsló megjeleníti az operációs rendszerre vonatkozó utasításokat.
- **IDE újraindítás szükséges** : DNS átirányítás után a IDE újra kell indítani, hogy az új gazdagépfelbontás életbe lépjen.
- **Hardcoded OAuth tokenek** : Egyes ügynökök (Kiro, Antigravity) helyben tárolják OAuth frissítési tokeneket. Ezek átlátszóak AgentBridge — számára, amely minden kérésben látja a Bearer tokent, amelyet a naplózás előtt maszkol.
- **Electron frontendekhez `NODE_EXTRA_CA_CERTS` kell** : IDEs, amelynek frontendje egy kötegelt Node/Electron futtatókörnyezeten fut, figyelmen kívül hagyja a OS/NSS bizalmi tárolót, és `NODE_EXTRA_CA_CERTS` készlettel rendelkező shellből kell elindítani (lásd §3.2). Hiányzási jelenség: a IDE háttérprogram hitelesít (MITM `200` s-t mutatja), de a UI kijelentkezve marad.
- **Antigravity 2.25.0 a macOS: a nyelvi szerver nem fogadja el a CA hidat** : Antigravity 2.25.0 (#18016) jelentésében a Go `language_server` meghibásodik `x509: certificate signed by unknown authority` -vel, míg `security verify-cert` és `curl` elfogadja a hídtanúsítványt ugyanazon a gépen. A bináris fájl beágyazott Google gyökérlistát tartalmaz, és nincs jelzője az egyéni gyökerekhez. A karakterláncai egy `ca_cert_path` mezőt neveznek el, de nem találtunk semmit, ami beállítaná. Nem ismert, hogy ez a build elfogadja a híd CA, így AgentBridge nem tudja elfogni azt. A többi Antigravity verziót és más platformokat nem ellenőrizték.
- **A leképezés nem célozhat meg olyan szolgáltatót, amelyet OmniRoute az ügynök saját gazdagépén ér el** : például Codex leképezve egy `codex/` modellre (`chatgpt.com`), amikor OmniRoute azon a gépen fut, amelynek DNS át van irányítva. OmniRoute saját kérése ezután visszajön a proxyhoz. Nem sikerül a tanúsítványon. Ha OmniRoute úgy indult, hogy `NODE_EXTRA_CA_CERTS` a CA hídra mutat, a kérés átmegy, vagy vég nélkül megismétlődik, amikor a OmniRoute által kért modell is le van képezve. Leképezés egy másik gazdagép szolgáltatójához.
- **Ugyanazon IDE többszöri telepítése független** : a rendszertelepítés (pl. `/usr/share/antigravity/antigravity`) és a felhasználói helyi "Teljes" telepítés (pl. `~/AntigravityIDE_Full/antigravity-ide`) külön folyamatok, saját futásidejű — mindegyiket újra kell indítani a CA beillesztése mellett. Az újraindítás előtt azonosítsa, melyik fut a bináris útvonala alapján.
- **Az identitást az ügynök rendszerpromptja állítja be, nem az irányított modell** : amikor egy ügynök modelljét egy másik szolgáltatóra leképezi, a válasz továbbra is követeli az ügynök natív identitását (pl. Antigravity azt válaszolja, hogy " Gemini táplálja"), mert a IDE ezt beszúrja a rendszer promptjába. Erősítse meg a valódi háttérprogramot `call_logs` / `proxy_logs` (`provider`, `model`, `target_format`) fájlban, ne pedig a modell megkérdezésével, hogy ki az.

---

## §6 Hibaelhárítás

### A 443-as port ütközése

Ha egy másik folyamat már figyel a 443-as porton (webszerver, VPN stb.):

```bash
lsof -i :443          # find the process
sudo fuser -k 443/tcp  # force-kill (use with care)
```

Alternatív megoldásként konfiguráljon egy nem privilegizált portot AgentBridge beállításokban, és állítson be `iptables` / `pf` átirányítási szabályokat.

### A tanúsítvány nem megbízható

Ha a IDE TLS hibákat mutat AgentBridge elindítása után:

1. Ellenőrizze, hogy a tanúsítvány telepítve van-e: `security find-certificate -c "OmniRoute AgentBridge"` (macOS) vagy `certutil -L -d sql:$HOME/.pki/nssdb` (Linux/NSS)
2. Egyes alkalmazások saját megbízhatósági tárolót tartanak fenn (Firefox, Chrome on Linux). Futtassa újra a „Trust Cert” parancsot, és ellenőrizze a NSS/Firefox-specific tanúsítványtárat.
3. Indítsa újra a IDE miután a megbízható — repülés közbeni TLS munkamenetei a régi megbízhatósági állapotot használják.

### IDE kijelentkezett / "kapcsolati hiba" a megbízható CA ellenére

Tünet: DNS átirányítása és a CA való megbízás után megnyílik egy elektron alapú IDE (pl. Antigravity)** kijelentkezett** vagy authentication/connection hibát mutat, de a MITM napló a bootstrap hívásokat (`loadCodeAssist`, `fetchAvailableModels`, … ) `200` adja vissza.

Oka: a IDE** a kötegelt Node/Electron futtatókörnyezet figyelmen kívül hagyja a OS megbízhatósági tárolót** . A natív háttérrendszer (egy Go nyelvi kiszolgáló) megbízik a OS CA, és hitelesíti, de a Electron frontend nem —, így a UI úgy véli, hogy offline állapotban van.

Ha a nyelvi szerver naplójában (`~/Library/Logs/Antigravity/language_server.log` on macOS) `x509: certificate signed by unknown authority` szerepel, a háttérrendszer maga elutasítja a CA, és az alábbi javítás nem érvényesül. Lásd: Ismert korlátozások az 5. szakaszban.

Fix (both steps): export `NODE_EXTRA_CA_CERTS=<ca.crt>`** and relaunch the IDE from that shell** , not from the desktop icon. Teljesen lépjen ki a IDE first-ből. A — Electron egytagú zárolása azt jelenti, hogy a második indítás csak a meglévő folyamatra fókuszál, és figyelmen kívül hagyja az új környezetet. Lásd a 3.2. Ez egy nyílt upstream jelentést tükröz, ahol egy önálló ügynök a MITM keresztül működik, de a IDE változat ugyanazon beállítás mellett meghiúsul.

### DNS nem szaporított

Ellenőrizze, hogy `/etc/hosts` frissítve lett-e:

```bash
grep "omniroute\|127.0.0.1.*github\|127.0.0.1.*cursor" /etc/hosts
```

DNS gyorsítótár kiürítése:

```bash
# macOS
sudo dscacheutil -flushcache && sudo killall -HUP mDNSResponder
# Linux (systemd-resolved)
sudo systemctl restart systemd-resolved
# Windows
ipconfig /flushdns
```

### IDE nem észlelhető

Az automatikus felismerés általános telepítési útvonalakat használ. Ha az észlelés sikertelen, de a IDE telepítve van:

- Ellenőrizze, hogy a IDE bináris nem szabványos helyen van-e
- A Telepítővarázsló továbbra is működik, — észlelési hiba csak azt jelenti, hogy a jelvény nem mutatja a telepítési útvonalat

### Handler errors (upstream fetch fails)

Ha AgentBridge elfog, de minden kérés sikertelen:

1. Ellenőrizze, hogy legalább egy szolgáltató csatlakozik-e `/dashboard/providers` hoz
2. Ellenőrizze OmniRoute szerver naplóit: `APP_LOG_LEVEL=debug` `.env`-ben
3. Ellenőrizze, hogy `OMNIROUTE_BASE_URL` a megfelelő útválasztó végpontra mutat-e (alapértelmezett: `http://127.0.0.1:20128`)

---

## §7 API hivatkozás

Minden útvonal `LOCAL_ONLY` (csak hurok, hitelesítés előtt kényszerítve) és `SPAWN_CAPABLE`. Lásd: `src/server/authz/routeGuard.ts`.

Alapútvonal: `/api/tools/agent-bridge/`

| Módszer             | Útvonal                                        | Leírás                                                                                                                                   |
| ------------------- | ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| GET                 | `/api/tools/agent-bridge/state`                | Globális szerverállapot + ügynökönként detection/status                                                                                  |
| GET                 | `/api/tools/agent-bridge/agents`               | A regisztrált ügynökök listája (azonosító, név, gazdagépek, életképesség, állapot)                                                       |
| GET                 | `/api/tools/agent-bridge/agents/{id}`          | Egy ügynök állapota (cél konfig + észlelés + tárolt állapot)                                                                             |
| PATCH               | `/api/tools/agent-bridge/agents/{id}`          | Frissítse `setup_completed` az ügynökhöz                                                                                                 |
| GET                 | `/api/tools/agent-bridge/agents/{id}/detect`   | Érzékelő szonda futtatása ügynökhöz (`installed`, `version?`, `path?`)                                                                   |
| POST                | `/api/tools/agent-bridge/agents/{id}/dns`      | Enable/disable DNS ügynöknek (`{enabled: boolean}`)                                                                                      |
| GET                 | `/api/tools/agent-bridge/agents/{id}/mappings` | Modelleképezések ügynökhöz                                                                                                               |
| PUT                 | `/api/tools/agent-bridge/agents/{id}/mappings` | Cserélje le a modellleképezéseket                                                                                                        |
| POST                | `/api/tools/agent-bridge/agents/{id}/reset`    | Alapértelmezés visszaállítása: távolítsa el az ügynök DNS hamisítását, törölje leképezéseit, állítsa vissza az állapotát (lásd: 3.6.)    |
| POST                | `/api/tools/agent-bridge/server`               | Start/stop/restart szerver (`action: "start"\|"stop"\|"restart"\|"trust-cert"\|"regenerate-cert"`)                                       |
| GET                 | `/api/tools/agent-bridge/cert`                 | Tanúsítvány állapota (`exists`, `trusted`, `path`)                                                                                       |
| POST                | `/api/tools/agent-bridge/cert`                 | Bízzon (telepítse) a MITM root CA                                                                                                        |
| DELETE              | `/api/tools/agent-bridge/cert`                 | Nem bízik meg (eltávolítja) a MITM gyökér CA — idempotenst (lásd 3.6.)                                                                   |
| POST                | `/api/tools/agent-bridge/cert/regenerate`      | Az aktív tanúsítvány újragenerálása a tanúsítványmodell megváltoztatása nélkül (örökölt levél vagy gyökér-CA elforgatás, lásd a 3.1. — ) |
| GET                 | `/api/tools/agent-bridge/cert/download`        | Az aktív PEM tanúsítvány streamelése letöltéshez (`ca.crt` a gyökér-CA-modell alatt, `server.crt` a legacy-leaf-es telepítésnél)         |
| GET                 | `/api/tools/agent-bridge/bypass`               | Kikerülési minták listázása (`default` + `user`)                                                                                         |
| PUT / POST          | `/api/tools/agent-bridge/bypass`               | Cserélje ki a felhasználó által meghatározott bypass mintákat nagykereskedelemben; a szerver beolvassa őket, amikor elindul              |
| DELETE              | `/api/tools/agent-bridge/bypass?pattern=...`   | Távolítson el egyetlen, felhasználó által meghatározott megkerülési mintát                                                               |
| GET                 | `/api/tools/agent-bridge/diagnose`             | Capture-pipeline önteszt (lásd: 3.6.)                                                                                                    |
| POST                | `/api/tools/agent-bridge/repair`               | Árva MITM rendszerállapot visszavonása (lásd: 3.6.)                                                                                      |
| GET                 | `/api/tools/agent-bridge/config`               | JSON hordozható konfiguráció exportálása (lásd: 3.7.)                                                                                    |
| POST                | `/api/tools/agent-bridge/config`               | Hordozható JSON konfiguráció importálása (lásd: 3.7.)                                                                                    |
| GET                 | `/api/tools/agent-bridge/upstream-ca`          | Állítsa be az upstream CA útvonalat                                                                                                      |
| POST                | `/api/tools/agent-bridge/upstream-ca`          | Érvényesítse + persist upstream CA útvonalat                                                                                             |
| POST                | `/api/tools/agent-bridge/upstream-ca/test`     | Csak érvényesítés (száraz futás) egy upstream CA útvonal — nem marad fenn                                                                |
| GET / POST / DELETE | `/api/tools/agent-bridge/tproxy`               | TPROXY transzparens-dekódolás rögzítési mód — lásd `docs/security/MITM-TPROXY-DECRYPT.md` (git; nincs `/docs`-be fordítva)               |

Teljes OpenAPI -sémák: `docs/openapi.yaml` → tag `AgentBridge`.

---

## 8. § Útiterv

### Trae vizsgálat

A Trae egy viszonylag új AI kódolási asszisztens. A kezelő bevezetése előtt:

1. A binary/extension azonosítása VS Code / JetBrains piactereken vagy önálló alkalmazásként
2. Rögzítse a forgalmat a mitmproxy segítségével API gazdagépek és végpont alakzatok felfedezéséhez
3. Határozza meg a hitelesítési mechanizmust
4. Értékelje go/no-go TOS és API felfedezhetősége alapján

Amíg a vizsgálat be nem fejeződik, az irányítópulton lévő Trae kártyán egy „Vizsgálat” jelvény látható, és egy „Életképesség bejelentése” link. A `src/mitm/handlers/trae.ts` kezelő csonkja strukturált `Not yet implemented` hibát dob.

### Hátralékos ügynökök (MITM szükséges — nincs egyéni alap URL támogatás)

A következő eszközök jelenlegi verzióiban nem támogatják az egyéni URLs, így MITM az egyetlen elfogási útvonal. Az életképesség felmérése folyamatban van:

- **Windsurf** (Codeium/Cognition)
- **Amp** (Forrásgrafika)
- **Amazon Q / Kiro CLI** (AWS Bedrock — külön a Kiro IDE től )
- **Cowork** (Anthropic desktop)

Megjegyzés: GitHub Copilot CLI ≥ v1.0.19 támogatja `COPILOT_PROVIDER_BASE_URL` — használatát, MITM helyett a közvetlen konfigurációt használja az adott eszközhöz.
