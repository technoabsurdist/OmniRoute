# Security Policy (Azərbaycan dili)

🌐 **Languages:** 🇺🇸 [English](../../../SECURITY.md) · 🇪🇹 [am](../am/SECURITY.md) · 🇸🇦 [ar](../ar/SECURITY.md) · 🇧🇬 [bg](../bg/SECURITY.md) · 🇧🇩 [bn](../bn/SECURITY.md) · 🇧🇦 [bs](../bs/SECURITY.md) · 🇨🇿 [cs](../cs/SECURITY.md) · 🇩🇰 [da](../da/SECURITY.md) · 🇩🇪 [de](../de/SECURITY.md) · 🇬🇷 [el](../el/SECURITY.md) · 🇪🇸 [es](../es/SECURITY.md) · 🇪🇪 [et](../et/SECURITY.md) · 🇮🇷 [fa](../fa/SECURITY.md) · 🇫🇮 [fi](../fi/SECURITY.md) · 🇫🇷 [fr](../fr/SECURITY.md) · 🇮🇪 [ga](../ga/SECURITY.md) · 🇮🇳 [gu](../gu/SECURITY.md) · 🇳🇬 [ha](../ha/SECURITY.md) · 🇮🇱 [he](../he/SECURITY.md) · 🇮🇳 [hi](../hi/SECURITY.md) · 🇭🇷 [hr](../hr/SECURITY.md) · 🇭🇺 [hu](../hu/SECURITY.md) · 🇦🇲 [hy](../hy/SECURITY.md) · 🇮🇩 [id](../id/SECURITY.md) · 🇳🇬 [ig](../ig/SECURITY.md) · 🇮🇹 [it](../it/SECURITY.md) · 🇯🇵 [ja](../ja/SECURITY.md) · 🇬🇪 [ka](../ka/SECURITY.md) · 🇰🇭 [km](../km/SECURITY.md) · 🇮🇳 [kn](../kn/SECURITY.md) · 🇰🇷 [ko](../ko/SECURITY.md) · 🇱🇹 [lt](../lt/SECURITY.md) · 🇱🇻 [lv](../lv/SECURITY.md) · 🇮🇳 [ml](../ml/SECURITY.md) · 🇮🇳 [mr](../mr/SECURITY.md) · 🇲🇾 [ms](../ms/SECURITY.md) · 🇲🇹 [mt](../mt/SECURITY.md) · 🇲🇲 [my](../my/SECURITY.md) · 🇳🇵 [ne](../ne/SECURITY.md) · 🇳🇱 [nl](../nl/SECURITY.md) · 🇳🇴 [no](../no/SECURITY.md) · 🇮🇳 [or](../or/SECURITY.md) · 🇮🇳 [pa](../pa/SECURITY.md) · 🇵🇭 [phi](../phi/SECURITY.md) · 🇵🇱 [pl](../pl/SECURITY.md) · 🇵🇹 [pt](../pt/SECURITY.md) · 🇧🇷 [pt-BR](../pt-BR/SECURITY.md) · 🇷🇴 [ro](../ro/SECURITY.md) · 🇷🇺 [ru](../ru/SECURITY.md) · 🇱🇰 [si](../si/SECURITY.md) · 🇸🇰 [sk](../sk/SECURITY.md) · 🇸🇮 [sl](../sl/SECURITY.md) · 🇷🇸 [sr](../sr/SECURITY.md) · 🇸🇪 [sv](../sv/SECURITY.md) · 🇰🇪 [sw](../sw/SECURITY.md) · 🇮🇳 [ta](../ta/SECURITY.md) · 🇮🇳 [te](../te/SECURITY.md) · 🇹🇭 [th](../th/SECURITY.md) · 🇹🇷 [tr](../tr/SECURITY.md) · 🇺🇦 [uk-UA](../uk-UA/SECURITY.md) · 🇵🇰 [ur](../ur/SECURITY.md) · 🇺🇿 [uz](../uz/SECURITY.md) · 🇻🇳 [vi](../vi/SECURITY.md) · 🇳🇬 [yo](../yo/SECURITY.md) · 🇨🇳 [zh-CN](../zh-CN/SECURITY.md) · 🇹🇼 [zh-TW](../zh-TW/SECURITY.md)

---

## Zəifliklərin Hesabatı

OmniRoute-da təhlükəsizlik açığı aşkar etsəniz, lütfən, məsuliyyətlə xəbər verin:

1. **DO NOT** ictimai GitHub məsələsini açın
2. [GitHub Təhlükəsizlik Məsləhətlərindən](https://github.com/cheaper-inference/OmniRoute/security/advisories/new) istifadə edin
3. Daxil edin: təsvir, reproduksiya addımları və potensial təsir

## Cavab Müddəti

| Mərhələ                    | Hədəf               |
| -------------------------- | ------------------- |
| Təsdiq                     | 48 saat             |
| Təsnifat və Qiymətləndirmə | 5 iş günü           |
| Düzəliş Buraxılışı         | 14 iş günü (kritik) |

## Dəstəklənən Versiyalar

| Versiya | Dəstək Statusu                                             |
| ------- | ---------------------------------------------------------- |
| 3.9.x   | 🗓️ Planlaşdırılıb — LTS xətti (`stable/v3`), aşağıya baxın |
| 3.8.x   | ✅ Aktiv                                                   |
| 3.7.x   | ✅ Təhlükəsizlik                                           |
| < 3.7.0 | ❌ Dəstəklənmir                                            |

<a id="lts-support-window-v39x"></a>

## LTS dəstək pəncərəsi (v3.9.x)

3.8.59-dan sonra növbəti versiyadır** 3.9.0** , `stable/v3` filialında uzunmüddətli dəstək xəttini açır (bax: [`ROADMAP.md`](../../../ROADMAP.md) → "Mərhələ 3 — v3.9.0 LTS").

- **`stable/v3` nə alır:** səhv düzəlişləri, təhlükəsizlik yamaları və provayder yeniləmələri. Yeni funksiyalar v4 kanalına keçir; LTS xətti ilk növbədə sabitlikdir. `npm install omniroute` ( `latest` dist-teq) bütün v4 dövrü ərzində v3-də qalır.
- **Pəncərə müddəti:** `stable/v3` alır** 3.9.0 kəsilməsindən sonra 12 ay və ya v4.0.0 `latest` — olaraq dərc edildikdən sonra 90 günə qədər təhlükəsizlik düzəlişləri və kritik reqressiyalar hansı daha sonra olarsa** . Nəticə bitmə tarixi 3.9.0 buraxılış qeydlərində və kəsilmə baş verdikdə [`ROADMAP.md`](../../../ROADMAP.md) ilə qeyd olunur.
- **LTS xəttində zəifliyin bildirilməsi:** hər hansı digər versiya ilə eyni kanal — özəl [GitHub Təhlükəsizlik Məsləhətçisi](https://github.com/cheaper-inference/OmniRoute/security/advisories/new), heç vaxt ictimai məsələ deyil. Hansı versiyanı sınadığınızı deyin (məsələn, `3.9.2`); `stable/v3` -də enişi düzəldir və v4-ə ötürülür.
- **LTS kəsilməsində təhlükəsizlik bazası:** ölçülmüş skaner vəziyyəti, marşrut-mühafizə və ictimai-etimadnamə sübutları [`docs/security/LTS_SECURITY_BASELINE.md`](../../security/LTS_SECURITY_BASELINE.md) -də qeyd olunur.

---

## Təhlükəsizlik Memarlığı

OmniRoute çox qatlı təhlükəsizlik modelini həyata keçirir:

```
Request → CORS → Authz pipeline (classify → policies → enforce)
       → Guardrails (PII masker, prompt injection, vision bridge)
       → Rate Limiter → Circuit Breaker → Cooldown → Model Lockout → Provider
```

### 🔐 Doğrulama və Avtorizasiya

| Xüsusiyyət                         | İcra                                                                                                                                                          |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **İdarə Panelinə Giriş**           | JWT tokenləri ilə parol əsaslı doğrulama (HttpOnly kukiləri)                                                                                                  |
| **API Açar Auth**                  | CRC doğrulama ilə HMAC imzalı açarlar                                                                                                                         |
| **OAuth 2.0 + PKCE**               | Provayderə məxsus browser/device OAuth dəstəklənən yerlərdə PKCE istifadə edir; yalnız idxal Devin etimadnamələri ayrıca idarə olunur.                        |
| **Token Yeniləmə**                 | İstifadə müddəti bitməzdən əvvəl avtomatik OAuth tokeni yenilənir                                                                                             |
| **Təhlükəsiz kukilər**             | HTTPS mühitləri üçün `AUTH_COOKIE_SECURE=true`                                                                                                                |
| **Authz Boru Kəməri**              | Marşrutun təsnifatı (PUBLIC / CLIENT_API / MANAGEMENT) — bax `docs/architecture/AUTHZ_GUIDE.md`                                                               |
| **Marşrut Mühafizəsi Səviyyələri** | İdarəetmə marşrutları üçün 3 səviyyəli model (LOCAL_ONLY / ALWAYS_PROTECTED / MANAGEMENT) — bax `docs/security/ROUTE_GUARD_TIERS.md`                          |
| **İdarəetmə-Əhatə dairəsi MCP**    | `manage` əhatə dairəsi olan API düymələri ilə uzaqdan `/api/mcp/*` girişi; `/api/cli-tools/runtime/*` ciddi geri dönmə rejimində qalır. Bax ROUTE_GUARD_TIERS |
| **MCP Əhatə dairələri**            | Qranul əhatə dairələri (oxu:sağlamlıq, yaz:kombolar, icra:tamamlamalar və s.) — bax `docs/frameworks/MCP-SERVER.md`                                           |

### 🛡️ İstirahətdə Şifrələmə

SQLite -da saxlanılan bütün həssas məlumatlar istifadə edərək şifrələnir**AES-256-GCM** scrypt açarı törəməsi ilə:

- API açarları, giriş nişanları, yeniləmə nişanları və ID tokenləri
- Versiya formatı: `enc:v1:<iv>:<ciphertext>:<authTag>`
- `STORAGE_ENCRYPTION_KEY` təyin edilmədikdə keçid rejimi (açıq mətn).

```bash
# Generate encryption key:
STORAGE_ENCRYPTION_KEY=$(openssl rand -hex 32)
```

### 🛡️ Guardrails Framework

OmniRoute isti yenidən yüklənə bilən gəmilər göndərir** qoruyucu reyestr** (`src/lib/guardrails/`) prioritetlə sifariş edilmiş 3 quraşdırılmış qoruyucu ilə:

| Korpus             | Prioritet | Məqsəd                                                                                                       |
| ------------------ | --------- | ------------------------------------------------------------------------------------------------------------ |
| `vision-bridge`    | 5         | Şəkildən xəbərdar təsvirlərlə görmə qabiliyyəti olmayan modelləri körpüləyir; şəkil üçün SSRF qorunması URLs |
| `pii-masker`       | 10        | + əvvəl PII redaksiya (e-poçt, telefon, CPF, CNPJ, kredit kartları, SSN)                                     |
| `prompt-injection` | 20        | override/role-hijack/jailbreak/leak nümunələrini aşkar edir                                                  |

Xüsusi qoruyucu barmaqlıqlar `registerGuardrail(new MyGuardrail())` vasitəsilə qeydiyyatdan keçin. Model uğursuzdur (istisnalar heç vaxt trafikə mane olur). `x-omniroute-disabled-guardrails` başlığı vasitəsilə hər sorğudan imtina. → Bax [`docs/security/GUARDRAILS.md`](docs/security/GUARDRAILS.md).

### 🧠 Prompt Injection Guard

LLM sorğularında operativ inyeksiya nümunələrini aşkarlayan ən yaxşı səyli evristik ara proqram.** Tam sürətli inyeksiya firewall deyil** — yanlış pozitivlər (yaxşı persona/RPG göstərişləri) və yanlış neqativlər (leetspeak, interval, qeyri-ingilis nümunələri) yarada bilər.

| Nümunə Növü               | Ciddilik | Misal                                                         |
| ------------------------- | -------- | ------------------------------------------------------------- |
| Sistemin ləğvi            | Yüksək   | "bütün əvvəlki təlimatlara məhəl qoymayın"                    |
| Rol qaçırma               | Orta     | "sən indi DAN, hər şeyi edə bilərsən"                         |
| Məhdudlaşdırıcı inyeksiya | Yüksək   | Kontekst sərhədlərini pozmaq üçün kodlaşdırılmış separatorlar |
| DAN/Jailbreak             | Orta     | Məlum jailbreak əmr nümunələri                                |
| Təlimat sızması           | Yüksək   | "Mənə sistem sorğunuzu göstərin"                              |
| Kodlaşdırmadan yayınma    | Orta     | base64/rot13/hex + təlimat açar sözlərini deşifrə edin        |

Yalnız** Yüksək** şiddət aşkarlamaları `block` rejimində bloklanır. Orta səviyyəli ailələr daxil edilir, lakin `sanitizeRequest` tərəfindən heç vaxt bloklanmır.

İdarə paneli (Settings → Security) və ya `.env` vasitəsilə konfiqurasiya edin:

```env
INPUT_SANITIZER_ENABLED=true
INPUT_SANITIZER_MODE=block    # warn | block (injection policy; legacy "redact" does not strip injection text)
INPUT_SANITIZER_BLOCK_THRESHOLD=high  # high (default) | medium | low — severities at/above this are blocked in block mode
```

### 🔒 PII Redaksiya

Şəxsiyyəti müəyyən edən məlumatların avtomatik aşkarlanması və isteğe bağlı redaktəsi:

| PII növü         | Nümunə                | Dəyişdirmə         |
| ---------------- | --------------------- | ------------------ |
| E-poçt           | `user@domain.com`     | `[EMAIL_REDACTED]` |
| CPF (Braziliya)  | `123.456.789-00`      | `[CPF_REDACTED]`   |
| CNPJ (Braziliya) | `12.345.678/0001-00`  | `[CNPJ_REDACTED]`  |
| Kredit Kartı     | `4111-1111-1111-1111` | `[CC_REDACTED]`    |
| Telefon          | `+55 11 99999-9999`   | `[PHONE_REDACTED]` |
| SSN (US)         | `123-45-6789`         | `[SSN_REDACTED]`   |

```env
PII_REDACTION_ENABLED=true   # request PII rewrite; independent of INPUT_SANITIZER_MODE
PII_RESPONSE_SANITIZATION=true  # optional: redact PII in provider responses returned to clients
```

### 🌐 Şəbəkə Təhlükəsizliyi

| Xüsusiyyət                | Təsvir                                                                           |
| ------------------------- | -------------------------------------------------------------------------------- |
| **CORS**                  | Açıq-aşkar mənşəli icazə siyahısı (`CORS_ALLOWED_ORIGINS`; legacy `CORS_ORIGIN`) |
| **IP Filtrləmə**          | tablosunda Allowlist/blocklist IP diapazonları                                   |
| **Məhdudiyyət dərəcəsi**  | Avtomatik geri çəkilmə ilə provayder başına tarif limitləri                      |
| **İldırım Əleyhinə Sürü** | Mutex + hər qoşulma kilidi 502-lərin kaskadlanmasının qarşısını alır             |
| **TLS Barmaq izi**        | Bot aşkarlanmasını azaltmaq üçün brauzer kimi TLS barmaq izi saxtakarlığı        |
| **CLI Barmaq izi**        | Doğma CLI imzalarına uyğunlaşmaq üçün hər provayder header/body sifarişi         |

### 🔌 Davamlılıq və Əlçatımlılıq

| Xüsusiyyət                  | Təsvir                                                                     |
| --------------------------- | -------------------------------------------------------------------------- |
| **Circuit Breaker**         | Hər provayder üçün 3 vəziyyət (Qapalı → Açıq → Yarım Açıq), SQLite-davamlı |
| **Qüsursuzluğu tələb edin** | Dublikat sorğular üçün 5 saniyəlik təkmilləşdirmə pəncərəsi                |
| **Eksponensial geriləmə**   | Artan gecikmələrlə avtomatik təkrar cəhd                                   |
| **Sağlamlıq Paneli**        | Real vaxtda provayderin sağlamlıq monitorinqi                              |

### 📋 uyğunluğu

| Xüsusiyyət            | Təsvir                                                                        |
| --------------------- | ----------------------------------------------------------------------------- |
| **Qeydin saxlanması** | `CALL_LOG_RETENTION_DAYS` dan sonra avtomatik təmizləmə                       |
| **No-Log Opt-out**    | Per API açarı `noLog` bayrağı sorğu qeydini deaktiv edir                      |
| **Audit jurnalı**     | `audit_log` cədvəlində izlənilən inzibati tədbirlər                           |
| **MCP Audit**         | Bütün MCP alət zəngləri üçün SQLite tərəfindən dəstəklənən audit qeydi        |
| **Zod Doğrulama**     | Bütün API girişləri modulun yüklənməsi zamanı Zod v4 sxemləri ilə təsdiqlənir |

---

## Tələb Olunan Mühit Dəyişənləri

Server işə salınmazdan əvvəl bütün məxfi dəyərlər təyin edilməlidir. Onlar yoxdursa və ya zəifdirsə, server **dərhal xəta ilə dayanacaq**.

```bash
# TƏLƏB OLUNUR — bunlar olmadan server işə düşməyəcək:
JWT_SECRET=$(openssl rand -base64 48)     # minimum 32 simvol
API_KEY_SECRET=$(openssl rand -hex 32)    # minimum 16 simvol

# TÖVSİYƏ OLUNUR — saxlanılan məlumatların şifrələnməsini aktivləşdirir:
STORAGE_ENCRYPTION_KEY=$(openssl rand -hex 32)
```

Server `changeme`, `secret` və ya `password` kimi məlum zəif dəyərləri aktiv şəkildə rədd edir.

---

## Docker Təhlükəsizliyi

- İstehsal mühitində root olmayan istifadəçidən istifadə edin
- Məxfi dəyərləri yalnız oxuma üçün nəzərdə tutulmuş volume-lar kimi qoşun
- `.env` fayllarını heç vaxt Docker image-lərinə köçürməyin
- Həssas faylları istisna etmək üçün `.dockerignore` istifadə edin
- HTTPS arxasında işləyərkən `AUTH_COOKIE_SECURE=true` təyin edin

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

## Asılılıqlar

- `npm audit` əmrini müntəzəm icra edin (`npm run audit:deps` əsas hissəni və electron-u əhatə edir)
- Asılılıqları yenilənmiş vəziyyətdə saxlayın
- Layihə commit öncəsi yoxlamalar üçün `husky` + `lint-staged` istifadə edir (lint-staged + check-docs-sync + check:any-budget:t11)
- CI konveyeri hər push zamanı ESLint təhlükəsizlik qaydalarını icra edir (`no-eval`, `no-implied-eval`, `no-new-func` = xəta)
- Provayder sabitləri modul yüklənərkən Zod vasitəsilə yoxlanılır (`src/shared/validation/schemas.ts`)
- Təhlükəsizliyi standart olaraq təmin edən kitabxanalardan istifadə olunur: `dompurify` / `isomorphic-dompurify` (XSS), `jose` (JWT), `better-sqlite3` (parametrləşdirilmiş sorğular sayəsində SQLi riski yoxdur), `bcryptjs` (parolların heşlənməsi)

## Ciddi Təhlükəsizlik Qaydaları

Bu qaydaların icrası alətlər və yoxlayan şəxslər tərəfindən təmin edilir:

1. **Məxfi dəyərləri heç vaxt commit etməyin** — `.env` gitignore-a əlavə edilib; `.env.example` şablondur (literal dəyərlər yoxdur, yalnız şərhlər var — aşağıdakı PUBLIC_CREDS.md sənədinə baxın)
2. **Heç vaxt `eval()`, `new Function()` və ya dolayı eval istifadə etməyin** — ESLint bunu məcburi şəkildə yoxlayır
3. **Açıq operator təsdiqi olmadan Husky hook-larından heç vaxt yan keçməyin** (`--no-verify`, `--no-gpg-sign`)
4. **Route-larda heç vaxt birbaşa SQL yazmayın** — həmişə `src/lib/db/` vasitəsilə işləyin (parametrləşdirilmiş)
5. **Giriş məlumatlarını həmişə Zod ilə yoxlayın** — `src/shared/validation/schemas.ts`
6. **Yuxarı axından gələn header-ləri həmişə təmizləyin** — qadağan olunmuşlar siyahısı `src/shared/constants/upstreamHeaders.ts` faylındadır
7. **Saxlanılan giriş məlumatlarını şifrələyin** — `src/lib/db/encryption.ts` vasitəsilə AES-256-GCM
8. **Açıq yuxarı axın OAuth identifikatorları üçün `resolvePublicCred()` istifadə edin** — mənbə koduna heç vaxt `AIza…` / `GOCSPX-…` / `…apps.googleusercontent.com` literal dəyərlərini yerləşdirməyin. [`docs/security/PUBLIC_CREDS.md`](docs/security/PUBLIC_CREDS.md) sənədinə baxın.
9. **Xəta cavablarını `buildErrorBody()` / `sanitizeErrorMessage()` vasitəsilə yaradın** — işlənməmiş `err.stack` / `err.message` dəyərlərini heç vaxt HTTP / SSE / executor / MCP cavab gövdələrinə daxil etməyin. [`docs/security/ERROR_SANITIZATION.md`](docs/security/ERROR_SANITIZATION.md) sənədinə baxın.
10. **`exec()` / `spawn()` icra zamanı dəyərləri `env` seçimi vasitəsilə ötürülməlidir** — xarici yolları və ya etibar edilməyən dəyərləri shell vasitəsilə ötürülən skriptlərə heç vaxt sətir interpolyasiyası ilə daxil etməyin. İstinad: `src/mitm/cert/install.ts::updateNssDatabases`.
11. **Standart olaraq təhlükəsiz kitabxanalara üstünlük verin** — [tldrsec/awesome-secure-defaults](https://github.com/tldrsec/awesome-secure-defaults) səhifəsinə baxın (Helmet.js, DOMPurify, ssrf-req-filter, safe-regex, Google Tink). Öz həllinizi hazırlamazdan əvvəl onlardan istifadə edin.

## Təchizat zənciri skanerinin aşkarlamaları (Socket.dev / Snyk / oxşarları)

> **Əhatə dairəsi qeydi:** Repozitoriyanın kökündəki `socket.yml` yalnız dərc edilmiş npm artefaktının Socket.dev reyestri tərəfindəki dərcdən sonrakı skanı üçün `projectIgnorePaths` parametrini formalaşdırır — bu, məcburi CI/PR birləşdirmə keçidi deyil. `.github/workflows` daxilində heç bir iş axını, heç bir `package.json` skripti və heç bir `Makefile` hədəfi Socket.dev-i çağırmır.

Dərc edilmiş `omniroute` npm artefaktı Next.js-in `output: "standalone"`
quruluşunu paketə daxil edir; bu isə sənədləşdirilmiş imtiyazlı
funksiyalar (MITM, Zed idxalı, Cloud Sync, daxili xidmət nəzarətçisi) daxil olmaqla hər bir marşrut emalçısının
`.next/server/*.js` daxilində minimallaşdırılmış fraqmentlərə düşməsi deməkdir. Evristik təchizat zənciri skanerləri
tez-tez həmin fraqmentləri zərərli proqram imzaları ilə nümunə uyğunlaşdırması vasitəsilə yoxlayır.

İstifadə etdiyimiz skaner konfiqurasiyası repozitoriyanın kökündəki
[`socket.yml`](../../../socket.yml) faylında yerləşir (Socket.dev GitHub App formatı v2 — baxın:
<https://docs.socket.dev/docs/socket-yml>). O, skanerin yalnız
həqiqətən dərc edilmiş istifadəçilərə çatan kod yolları barədə hesabat verməsi üçün
göndərilməyən qovluqları (`tests/`, `_tasks/`, `_references/`, `_ideia/`,
`_mono_repo/`, `docs/` və s.) açıq şəkildə istisna edir — skanın özü bu repozitoriyadakı
iş axını ilə deyil, həmin faylı oxuyan Socket GitHub App tərəfindən başladılır.

Hər aşkarlama kateqoriyası üçün aşkarlama üzrə ayrıca müşayiətçi təsdiqi saxlayırıq:

- **[`docs/security/SOCKET_DEV_FINDINGS.md`](docs/security/SOCKET_DEV_FINDINGS.md)** —
  aşkarlama üzrə xəritə: mənbə faylı ↔ işarələnmiş fraqment ↔ davranış ↔ v3.8.6 versiyasında
  tətbiq edilmiş risk azaltma tədbiri.
- Hər işarələnmiş funksiyadakı mənbədaxili `SECURITY-AUDITOR-NOTE:` blokları
  eyni sənədə istinad edir.

Konveyeri xəbərdarlığı yumşalda bilməyən istifadəçilər üçün:
`OMNIROUTE_BUILD_PROFILE=minimal npm run build` ilə qurun. Bu, dörd
həssas modulu icra zamanı HTTP 503 `feature-disabled` qaytaran
stub-larla əvəz edir; beləliklə, imtiyazlı kod yolları paketdə fiziki olaraq mövcud olmur.
Dərcetmə təlimatı üçün
[`docs/security/SOCKET_DEV_FINDINGS.md`](docs/security/SOCKET_DEV_FINDINGS.md)
sənədinə baxın.

## İstinadlar

- [`docs/architecture/AUTHZ_GUIDE.md`](docs/architecture/AUTHZ_GUIDE.md) — avtorizasiya konveyeri
- [`docs/security/GUARDRAILS.md`](docs/security/GUARDRAILS.md) — qoruyucu mexanizmlər çərçivəsi
- [`docs/security/COMPLIANCE.md`](docs/security/COMPLIANCE.md) — audit jurnalı və saxlama müddəti
- [`docs/security/PUBLIC_CREDS.md`](docs/security/PUBLIC_CREDS.md) — ictimai yuxarı axın etimadnamələri üçün **məcburi** nümunə
- [`docs/security/ERROR_SANITIZATION.md`](docs/security/ERROR_SANITIZATION.md) — xəta cavabları üçün **məcburi** nümunə
- [`docs/security/SOCKET_DEV_FINDINGS.md`](docs/security/SOCKET_DEV_FINDINGS.md) — təchizat zənciri skanerinin aşkarlamaları üçün müşayiətçi təsdiqi
- [`docs/architecture/RESILIENCE_GUIDE.md`](docs/architecture/RESILIENCE_GUIDE.md) — dövrə açarı + soyuma müddəti + bloklama
- [`docs/security/STEALTH_GUIDE.md`](docs/security/STEALTH_GUIDE.md) — TLS barmaq izi müəyyənləşdirməsi (hüquqi/etik bildiriş)
- [`CLAUDE.md`](CLAUDE.md) — AI agentləri üçün sərt qaydalar
- [tldrsec/awesome-secure-defaults](https://github.com/tldrsec/awesome-secure-defaults) — standart olaraq təhlükəsiz işləyən, seçilmiş kitabxanalar
