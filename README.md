<p align="center">
  <img src="assets/logo.png" alt="RustDNAauditPortable Logo" width="108" />
  &nbsp;&nbsp;&nbsp;
  <img src="assets/rustvibecoder_emblem.png" alt="RustVibeCoder Emblem" width="104" />
</p>

<h1 align="center">RustDNAauditPortable (v1.1)</h1>

<p align="center">
  <strong>100% Local, Portable Genealogical &amp; Medical DNA Audit Utility for Linux, Windows &amp; Android</strong><br/>
  <em>Zero cloud uploads &bull; 25 local DNA modules &bull; Microarray, VCF &amp; WGS (CRAM/BAM) &bull; Ready for AI &amp; NotebookLM</em>
</p>

<p align="center">
  <a href="#english"><strong>English</strong></a> &nbsp;|&nbsp;
  <a href="#español"><strong>Español</strong></a> &nbsp;|&nbsp;
  <a href="#русский"><strong>Русский</strong></a> &nbsp;|&nbsp;
  <a href="#user-guides-27-languages"><strong>User Guides (27 PDFs)</strong></a> &nbsp;|&nbsp;
  <a href="https://youtu.be/-9f8WcyxAWA"><strong>▶ Video Guide (EN, 27 subs)</strong></a> &nbsp;|&nbsp;
  <a href="https://youtu.be/nu57Ub5y69Y"><strong>▶ Видео (RU)</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustDNAauditPortable/discussions"><strong>Comments &amp; Discussions</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustDNAauditPortable/issues"><strong>Report a Problem</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1"><strong>♥ Voluntary Support</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest"><strong>Download Latest</strong></a>
</p>

---

<a id="english"></a>

## English

**RustDNAauditPortable** is a fast, self-contained Rust application by **RustVibeCoder** that analyzes your raw DNA data **100% locally** on your computer or smartphone — supporting microarray exports (`CSV`, `TXT`, `TSV`), `VCF`, and whole-genome sequencing (`CRAM` / `BAM`, automatically unpacking `.zip`, `.gz`, `.tar.gz`, and `.bz2` archives).

Your raw DNA files, name, and personal genetic results **never leave your device**. All 25 genealogical and medical screening modules run locally against 12 Ed25519-verified offline reference databases, producing a clean structured dataset (`DNA_Audit_Data_Source-1.md`) plus ready-to-use universal prompts for deep AI interpretation, optional clinical medical PDFs for physicians, 30-slide presentations, 22–25 minute audio podcasts, and 9:16 smartphone infographics.

<p align="center">
  <img src="assets/webui_en.png" alt="RustDNAauditPortable Web Interface" width="880" />
</p>

> **▶ Video User Guide (English, with subtitles in all 27 languages):** [https://youtu.be/-9f8WcyxAWA](https://youtu.be/-9f8WcyxAWA)

### Key Features

- **100% Private & Offline-Capable:** Zero external uploads of your genome. On PC all 12 local databases are pre-bundled; on Android they download once and work offline afterward.
- **25 Built-In Analysis Modules:**
  - **Origin & Genealogy (6 modules):** Paternal Y-DNA Lineage (YFull YTree / ISOGG), Maternal mtDNA Lineage (YFull MTree / rCRS-RSRS with full-genome private coding mutation & novel subclade candidate detection), non-PAR X-Chromosome (`chrX`, 1000 Genomes Phase 3 AIMs) ancestry audit & Sex-Chromosome × Autosomal Cross-Analysis (first-generation F1 parental deconvolution & Single-Population Oracle Midpoint-Effect detection), Ancient Ancestral Components (Admixture), Archaeological Cultures & Ancient Migrations (balanced Y-DNA + mtDNA AADR v66.p1), Regional Genetic Models, and Modern Ethnic Oracle (Top-10 & 2-Way Mixtures).
  - **Self-Contained WGS CRAM Engine (Linux, Windows & Android):** Bundled HTSlib (`samtools`), offline embedded rCRS mitochondrial reference, and automatic on-demand EBI ENA RefGet per-chromosome reference caching (`references/chrom_cache/`) — decodes CRAM v2.1/v3.0 (including Ultima Genomics UG 100) cleanly out of the box without manual 900 MB FASTA installation.
  - **Medicine & Health (19 modules):** Complete 12-System Extended Blood Group (ISBT: `ABO` with all 5 exon 7 B-markers & `c.261delG`, 4-step WGS `RHD`, **Kell factor `K/k` KEL1/2, `Kp`, `Js`**, `RhCE` `E/e` & `C/c`, `Kidd`, `Duffy` + `Fy-null`, `MNS`, `Lutheran`, `Diego`, `Colton`, `Dombrock`, `ABH Secretor FUT2` & `Lewis FUT3`), Quality Control (`Q>=13` base-quality filtering & low-depth `OK_LOW_DP_DROPOUT` distinction), **ClinVar Pathogenic / Likely Pathogenic & Oncology Screening (works on microarray CSV/TXT, directly on WGS CRAM-only via parallel per-chromosome ~4.6M-record scan with `alt>=2x, VAF>=20%, Q>=15`, and in Hybrid mode as a strict superset)**, Hereditary Diseases & Family Planning (Carrier / Partner Check), ACMG SF v3.2 Secondary Findings, Allergies / Drug Hypersensitivity & Autoimmune, Pharmacogenetics (CPIC / PharmGKB) & Thrombophilia, Cardiometabolic (`APOE`, Lipids, Blood Pressure), Diabetes (T2D + T1D/LADA) & Weight Control, Joints / Urate / Gout & Iron Metabolism, Nutrigenetics / Immunity & Neuro/Sport, Neurological & Psychiatric Diseases, Vision & All Types of Color Blindness, Gastrointestinal (GI) & Liver, Musculoskeletal System, Reproductive System & Hormones, Respiratory System (Lungs, Asthma, COPD), and Hereditary Immunity & Lymphatic System.
- **Hybrid 2-File Cross-Check:** Optionally select a second DNA file (for example, combining a microarray file with a second lab or WGS CRAM/BAM) to cross-verify SNPs and automatically fill in chromosomes omitted by one platform.
- **Smart Language Detection (`Default` + 27 Languages):** Defaults to your browser's language automatically. If your browser language is not among the 27 UI languages, the interface displays in English while AI prompts automatically request reports in your browser's language.
- **Pre-Run Database Integrity Guard:** Checks all 12 Ed25519-verified databases before starting; automatically downloads them if none are present, or offers **Download** / **Test without them** if any are missing.

### Downloads ([Latest Release](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest))

| Platform | File | Notes |
| --- | --- | --- |
| **Linux x64 & Windows 10/11 x64** | [`RustDNAauditPortable_PC_Linux_Windows.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_PC_Linux_Windows.zip) | Portable archive with both PC binaries (`RustDNAaudit_Linux` and `RustDNAaudit_Windows.exe`), all 12 reference databases, and all 27 PDF User Guides. |
| **Android 15+ (arm64-v8a)** | [`RustDNAauditPortable_Android15_arm64-v8a.apk`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_Android15_arm64-v8a.apk) | Lightweight standalone APK (`dev.rustvibecoder.dnaaudit`) without bundled databases; downloads databases once on first launch, then runs 100% offline. |

### Quick Start

1. **Linux (any x86_64 distro):** Unzip `RustDNAauditPortable_PC_Linux_Windows.zip` and double-click `RustDNAaudit_Linux` (or run `chmod +x RustDNAaudit_Linux && ./RustDNAaudit_Linux`). Your browser opens automatically and an app-menu shortcut **`RustDNA audit Portable`** is created.
2. **Windows 10/11 (x64):** Unzip into any folder (e.g. `C:\RustDNAauditPortable`) and double-click `RustDNAaudit_Windows.exe`. Your browser opens automatically and a Start Menu shortcut **`RustDNA audit Portable`** is created.
3. **Android 15+ (arm64-v8a):** Install `RustDNAauditPortable_Android15_arm64-v8a.apk`, open **`RustDNA audit Portable`**, tap **Database Update** once (or start a test to trigger automatic download), and choose your DNA file(s). Results default to `Documents/RustDNAauditPortable` (customizable via **Browse...**).

> **Note on Download & Processing Time:** Initial database download on Android (~650 MB across 12 databases) may take a long time — **do not interrupt or close the app** until it completes. Analyzing a whole-genome sequencing (**CRAM / BAM**) file takes noticeably longer than a microarray chip file alone (several minutes, especially on the first run); this is normal.

### Output Files & Two-Source AI Workflow

After analysis finishes, a clean timestamped folder `<Nickname>_<YYYY-MM-DD_HH-MM-SS>/` is created containing all ready-to-use files (no archive is generated — compress it yourself if needed):

- `00_README_INSTRUCTIONS.txt` — step-by-step guide in your selected language.
- `DNA_Audit_Data_Source-1.md` — **Source #1 (Raw Ground Truth):** exact genotypes, rsIDs, haplogroups, ancestry metrics, and clinical tables computed locally without speculation (Nickname only for privacy).
- `Prompt_DNA_Guide_Source-2.txt` — **Step 1 prompt:** creates your full plain-language DNA guide (recommended filename: **`DNA_Guide_Source-2.md`**, `.md` preferred, optional `.pdf` / `.docx` — naming is optional; the key is to attach it alongside Source #1 in subsequent AI chats).
- `Prompt_Medical_Specialist_PDF.txt` — *(optional, generated when Medicine is enabled)* clinical **Medical Report PDF for Doctors & Specialists** using **ALL attached source files** (no web search required; includes a full 12-system Immunohematology table with **Kell factor**; optional Name/DOB appear only here).
- `Prompt_Presentation.txt` — universal prompt (≤ 500 chars) for a **30-slide presentation** (including Y-DNA, mtDNA, `chrX`, and overall/consolidated ethnic calculator summary) using **ALL attached source files**.
- `Prompt_Audio_Podcast.txt` — universal prompt (≤ 500 chars) for a **22–25 minute audio podcast** (including Y-DNA, mtDNA, `chrX`, overall/consolidated ethnic calculator & sex-autosome split) using **ALL attached source files**.
- `Prompt_Infographics.txt` — universal prompt (≤ 500 chars) for a **9:16 vertical smartphone infographic card** (ONLY Origin — Y-DNA, mtDNA, `chrX`, and overall/consolidated ethnic calculator summary with parental split if detected — plus ONLY Blood Group `ABO/Rh/Kell` from medicine if determined).

#### Step-by-Step AI Workflow

1. **Step 1 — Create Source #2 (Expanded DNA Guide, `.md` / `.pdf` / `.docx`):**
   Open Gemini, ChatGPT, Claude, or Perplexity. **Strongly recommended:** manually turn on the special **"Deep Research"** mode/toggle in the chat before sending (it also works without Deep Research, though with less scientific and historical depth). Attach `DNA_Audit_Data_Source-1.md`, paste `Prompt_DNA_Guide_Source-2.txt`, and save the generated file (preferably named **`DNA_Guide_Source-2.md`** — Markdown `.md` preferred, optional `.pdf` / `.docx`; the exact filename is not mandatory, just make sure you attach it together with `DNA_Audit_Data_Source-1.md` in the next steps).
   > **Recommended Markdown (`.md`) Readers (direct official installer links):**
   > - **Windows / Linux / macOS:** [Obsidian](https://obsidian.md/download) or [MarkText](https://github.com/marktext/marktext/releases/latest)
   > - **Android:** [Markor](https://github.com/gsantner/markor/releases/latest) or [Obsidian](https://obsidian.md/download)
2. **Step 2 (Optional) — Medical Report PDF for Doctors & Specialists:**
   If you enabled Medicine modules and want a physician-ready document, open a new AI chat, attach **BOTH sources** (`DNA_Audit_Data_Source-1.md` + your expanded DNA guide file), and paste `Prompt_Medical_Specialist_PDF.txt`. No web search is needed — all prompts account for all attached source files automatically.
3. **Step 3 — 30-Slide Presentation, 22–25 Min Audio Podcast & 9:16 Smartphone Infographic:**
   `Prompt_Presentation.txt`, `Prompt_Audio_Podcast.txt`, and `Prompt_Infographics.txt` (each ≤ 500 characters) are **universal prompts** usable on any AI platform, with **[Google NotebookLM](https://notebooklm.google.com) strongly recommended**:
   - Open **[https://notebooklm.google.com](https://notebooklm.google.com)** → create a new notebook → upload **BOTH** `DNA_Audit_Data_Source-1.md` (**Source #1**: exact raw facts, zero hallucinations) and your expanded DNA guide file (recommended name: `DNA_Guide_Source-2.md` / `.pdf` / `.docx` — **Source #2**: verified research & plain-language context) as **Sources**.
   - Paste `Prompt_Presentation.txt` for a 30-slide deck, `Prompt_Audio_Podcast.txt` (under *Audio Overview → Customize*) for a 22–25 minute podcast, and `Prompt_Infographics.txt` for a 9:16 smartphone quick-reference infographic.

### Comments, Feedback & Bug Reports

Have a question, suggestion, or comment, or encountered a problem with the program?
- **Comments, reviews & questions:** [GitHub Discussions](https://github.com/RustVibeCoder/RustDNAauditPortable/discussions)
- **Report a bug or technical issue:** [GitHub Issues](https://github.com/RustVibeCoder/RustDNAauditPortable/issues)

### Free Software & Voluntary Support

**RustDNAauditPortable** is **100% free for personal, non-commercial use** — every module and feature works without limits or paywalls. Donations are strictly a **voluntary decision of the user**. If you find the software helpful and would like to thank developer **RustVibeCoder**, visit the official voluntary sponsorship page (all active platforms are maintained in `RustVibeCoder/.github/.github/FUNDING.yml`):

- **Voluntary Support Page:** [https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1)

<p align="left">
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1"><img src="https://raw.githubusercontent.com/RustVibeCoder/.github/main/donate/donate_qr.png" alt="RustVibeCoder Voluntary Support QR" width="136" /></a>
</p>

### Supported DNA Testing Platforms

RustDNAauditPortable directly supports raw DNA exports from **12 major consumer & WGS platforms** (microarrays `CSV`/`TXT`/`TSV`, `VCF`/`gVCF`, and `CRAM`/`BAM`):

- **MyHeritage** | **23andMe** | **AncestryDNA** | **FamilyTreeDNA** (Family Finder, Y-STR, Big Y-700, mtDNA) | **Living DNA** | **Genotek** | **TellmeGen** (Chip & Ultra 30x WGS) | **WeGene / Atlas** | **Nebula Genomics / DNA Complete** | **Dante Labs** | **Sequencing.com** | **YSEQ**

> **Important Note on Raw DNA Data Truncation Across Platforms:**
> Not all DNA testing platforms export complete genetic data. Standard microarray chips read only **~0.02%–0.1%** of the genome (missing indels, CNV/SV, and rare variants), and several platforms actively strip or separate sex chromosomes and mtDNA — for example, **MyHeritage's** 2025–2026 2x low-pass WGS CSV export contains autosomes `chr1–22` only, and its standard WGS CRAM export also strips `chrX`, **Y-DNA, and mtDNA** by default (full unstripped CRAM files are typically obtained only upon explicit request to MyHeritage support, and when present are decoded natively by RustDNAauditPortable); **AncestryDNA** encodes chromosomes numerically (`23–26`) without filtering Y-SNPs in women; **Living DNA** and **FamilyTreeDNA** split autosomal+X, Y, and mtDNA across separate downloads or products.
> **For the complete breakdown, 12-platform comparison matrix, WGS file format guide (`FASTQ` / `BAM` / `CRAM` / `gVCF` / `VCF`), and local backup recommendations, please read Chapter 8 in your User Guide PDF below.**

*Disclaimer: All analysis outputs are strictly informational and educational. They are not medically accurate, do not constitute a medical diagnosis, and carry no legal liability. Always confirm any medical findings through certified clinical testing and a qualified physician.*

---

<a id="español"></a>

## Español

**RustDNAauditPortable** es una aplicación portátil y rápida escrita en Rust por **RustVibeCoder** que analiza sus archivos brutos de ADN **100 % en local** en su ordenador o teléfono móvil — compatible con microarrays (`CSV`, `TXT`, `TSV`), `VCF` y secuenciación de genoma completo WGS (`CRAM` / `BAM`, descomprimiendo automáticamente `.zip`, `.gz`, `.tar.gz` y `.bz2`).

Sus datos de ADN y su información personal **nunca salen de su dispositivo**. Los 25 módulos genealógicos y médicos (6 de Origen + 19 de Medicina y Salud) se ejecutan localmente con 12 bases de datos de referencia verificadas mediante firma criptográfica Ed25519.

> **▶ Videotutorial completo (inglés, con subtítulos en español y 26 idiomas más):** [https://youtu.be/-9f8WcyxAWA](https://youtu.be/-9f8WcyxAWA)

### Descargas e inicio rápido ([Último lanzamiento](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest))

- **Linux x64 y Windows 10/11 x64 (`RustDNAauditPortable_PC_Linux_Windows.zip`):** archivo portátil con ambos ejecutables (`RustDNAaudit_Linux` y `RustDNAaudit_Windows.exe`), motor CRAM integrado (`bin/samtools` + caché automático EBI RefGet + rCRS sin conexión), las 12 bases de datos y los 27 manuales PDF.
- **Android 15+ (`RustDNAauditPortable_Android15_arm64-v8a.apk`):** paquete ligero (`dev.rustvibecoder.dnaaudit`) con motor CRAM nativo integrado (`libsamtools.so`) sin bases integradas; descarga las bases una sola vez en el primer inicio y luego trabaja 100 % sin conexión.
- **Nota sobre tiempos de carga y análisis:** la descarga inicial de las 12 bases en Android (~650 MB) puede tardar bastante tiempo — **no la interrumpa ni cierre la app**. Además, procesar un archivo de genoma completo (**CRAM / BAM**) lleva más tiempo que un archivo de chip microarray (varios minutos).
- **Nuevas funciones científicas y clínicas v1.1:** detección de mutaciones privadas de mtDNA y candidatos a nuevas subramas en YFull MTree; auditoría del cromosoma X (`chrX`, 1000 Genomes Phase 3) y análisis cruzado cromosomas sexuales × autosomas (efecto de punto medio F1 y desconvolución parental); **perfil sanguíneo completo de 12 sistemas ISBT** (`ABO` con 5 marcadores B del exón 7 + `c.261delG`, `RHD` en 4 pasos, **factor Kell `K/k`, `Kp`, `Js`**, `RhCE`, `Kidd`, `Duffy`, `MNS`, `Lutheran`, `Diego`, `Colton`, `Dombrock`, `Secretor FUT2` y `Lewis FUT3`); y **cribado ClinVar P/LP y oncología directo en CRAM** (en paralelo sobre ~4,6 M de registros, también en modo CRAM puro e híbrido, con filtro `Q>=13/15` y distinción `OK_LOW_DP_DROPOUT`).
- **Detección inteligente de idioma:** el valor inicial `Default` adopta automáticamente el idioma del navegador (27 idiomas de interfaz).

### Flujo de informes con IA (2 fuentes, sin ZIP y sin logotipo como fuente)

Tras el análisis se crea la carpeta `<Apodo>_<AAAA-MM-DD_HH-MM-SS>/` con los archivos listos para usar:

1. **Paso 1 — Crear la Fuente n.º 2 (guía ampliada, `.md` / `.pdf` / `.docx`):** abra Gemini, ChatGPT, Claude o Perplexity. **Muy recomendable:** active manualmente la opción/modo especial **«Deep Research» (Búsqueda profunda)** antes de enviar (funciona también sin él, pero con menos detalle). Adjunte `DNA_Audit_Data_Source-1.md` (**Fuente n.º 1**), pegue `Prompt_DNA_Guide_Source-2.txt` y guarde el archivo generado (nombre recomendado: **`DNA_Guide_Source-2.md`** — se prefiere `.md`, opcional `.pdf`/`.docx`; el nombre no es obligatorio, lo importante es no olvidar adjuntarlo junto con `DNA_Audit_Data_Source-1.md` en los siguientes chats).
   - **Lectores recomendados para `.md` (descargas oficiales directas):** Windows/Linux/macOS — [Obsidian](https://obsidian.md/download) o [MarkText](https://github.com/marktext/marktext/releases/latest) · Android — [Markor](https://github.com/gsantner/markor/releases/latest) u [Obsidian](https://obsidian.md/download).
2. **Paso 2 (Opcional) — Informe médico PDF para médicos y especialistas:** si activó Medicina, en un nuevo chat adjunte **AMBAS fuentes** (`DNA_Audit_Data_Source-1.md` + su archivo de guía ampliada) y pegue `Prompt_Medical_Specialist_PDF.txt` (sin búsqueda web; los prompts tienen en cuenta todos los archivos adjuntos).
3. **Paso 3 — Prompts universales (≤ 500 caracteres) para presentación (30 diapositivas), pódcast (22–25 min) e infografía 9:16 para smartphone:** funcionan en cualquier plataforma de IA, aunque se recomienda **[Google NotebookLM](https://notebooklm.google.com)**. Cree un cuaderno, suba **AMBAS fuentes** (`DNA_Audit_Data_Source-1.md` + su guía ampliada) y use `Prompt_Presentation.txt` (30 diapositivas con `chrX` y resumen étnico consolidado), `Prompt_Audio_Podcast.txt` (*Audio Overview → Customize*, 22–25 min con `chrX` y cruce sexual/autosómico) y `Prompt_Infographics.txt` (tarjeta vertical 9:16: solo Origen — líneas Y/mt/`chrX` y calculadora étnica consolidada — más únicamente Grupo sanguíneo `ABO/Rh/Kell`).

### Comentarios y reporte de problemas

- **Comentarios, sugerencias y preguntas:** [GitHub Discussions](https://github.com/RustVibeCoder/RustDNAauditPortable/discussions)
- **Informar de errores o problemas técnicos:** [GitHub Issues](https://github.com/RustVibeCoder/RustDNAauditPortable/issues)

### Software gratuito y apoyo voluntario

**RustDNAauditPortable** es **100 % gratuito para uso personal no comercial** sin límites ni funciones bloqueadas. Las donaciones son una decisión **estrictamente voluntaria del usuario**. Si desea agradecer al desarrollador **RustVibeCoder**, visite la página oficial de apoyo voluntario: [https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1) (o escanee el código QR superior).

### Plataformas de ADN compatibles y aviso sobre recorte de datos

Admite **12 plataformas principales**: **MyHeritage**, **23andMe**, **AncestryDNA**, **FamilyTreeDNA**, **Living DNA**, **Genotek**, **TellmeGen**, **WeGene / Atlas**, **Nebula Genomics / DNA Complete**, **Dante Labs**, **Sequencing.com** y **YSEQ** (con soporte de **2.º archivo opcional**).

> **Aviso sobre el recorte de datos en archivos de ADN bruto:** algunas plataformas recortan o separan datos (los chips solo leen ~0,02 %–0,1 % del genoma; **MyHeritage** 2x WGS exporta solo `chr1–22` en CSV y en su archivo CRAM estándar también recorta `chrX`, **Y-ADN y mtDNA** por defecto (los datos completos en CRAM suelen obtenerse solo tras solicitarlo explícitamente al soporte); **AncestryDNA** no filtra Y en mujeres; **Living DNA / FTDNA** separan descargas). **Consulte el Capítulo 8 completo en el Manual de usuario en PDF abajo.**

*Aviso médico: los resultados tienen carácter estrictamente informativo y educativo, no constituyen un diagnóstico médico y no conllevan responsabilidad legal.*

---

<a id="русский"></a>

## Русский

**RustDNAauditPortable** — это быстрая портативная программа на языке Rust от **RustVibeCoder**, которая **на 100 % локально** (на вашем ПК или смартфоне) анализирует сырые файлы ДНК: выгрузки микрочипов (`CSV`, `TXT`, `TSV`), `VCF` и полногеномное секвенирование WGS (`CRAM` / `BAM`), автоматически распаковывая `.zip`, `.gz`, `.tar.gz` и `.bz2`.

Ваши сырые файлы ДНК и личные данные **никогда не отправляются на сторонние серверы**. Все 25 модулей (6 модулей Происхождения + 19 модулей Медицины и здоровья) выполняются локально по 12 справочным базам данных с проверкой криптографической подписи Ed25519.

> **▶ Видео-руководства на YouTube:**
> - **На русском языке** (субтитры RU / KK / UK): [https://youtu.be/nu57Ub5y69Y](https://youtu.be/nu57Ub5y69Y)
> - **На английском языке** (субтитры на всех 27 языках): [https://youtu.be/-9f8WcyxAWA](https://youtu.be/-9f8WcyxAWA)

### Скачивание и быстрый старт ([Последний релиз](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest))

- **Linux x64 и Windows 10/11 x64 (`RustDNAauditPortable_PC_Linux_Windows.zip`):** портативный архив с обоими бинарниками (`RustDNAaudit_Linux` и `RustDNAaudit_Windows.exe`), встроенным CRAM-движком (`bin/samtools` + автокэш EBI RefGet + офлайн rCRS), всеми 12 базами данных и 27 PDF-руководствами.
- **Android 15+ (`RustDNAauditPortable_Android15_arm64-v8a.apk`):** компактный APK (`dev.rustvibecoder.dnaaudit`) со встроенным нативным CRAM-движком (`libsamtools.so`) без встроенных баз; скачивает базы один раз при первом запуске, далее работает 100 % офлайн.
- **Важно о времени загрузки и анализа:** при первоначальном скачивании 12 баз в Android (~650 МБ) загрузка может занимать продолжительное время — **не прерывайте её и не закрывайте приложение**. Если указан полногеномный файл (**CRAM / BAM**), обработка также будет длительнее, чем у обычного файла микрочипа (несколько минут, особенно при первом запуске) — это нормально.
- **Расширенные научные и клинические возможности v1.1:**
  - Поиск частных кодирующих мутаций мтДНК и кандидатов новых субкладов YFull MTree; аудит X-хромосомы (`chrX` по 483 AIM-маркерам 1000 Genomes Phase 3) и перекрёстный анализ половых × аутосомных хромосом (диагностика эффекта средней точки у гибридов F1 и расчёт родительского вклада); сбалансированный поиск древних геномов AADR (Y-ДНК + мтДНК).
  - **Полная расшифровка всех 12 систем крови ISBT:** `ABO` (все 5 B-маркеров экзона 7 + индел `c.261delG`), 4-шаговый WGS `RHD`, **фактор Келл (`Kell` `K/k` KEL1/2, `Kp`, `Js`)**, `RhCE` (`E/e`, `C/c`), `Kidd`, `Duffy` + `Fy-null`, `MNS`, `Lutheran`, `Diego`, `Colton`, `Dombrock`, `ABH-секреторство (FUT2)` и `Lewis (FUT3)`.
  - **Прямое многопоточное сканирование `ClinVar P/LP & Oncology` по CRAM:** проверяет ~4,6 млн записей ClinVar не только на CSV/TXT, но и напрямую на одном WGS CRAM-файле (`alt>=2x`, `VAF>=20%`, `Q>=15`, `MAPQ>=20`), а в гибридном режиме объединяет находки CSV и CRAM без потерь; фильтр качества баз `Q>=13` и честное разделение низкопокрытого выпадения аллеля (`OK_LOW_DP_DROPOUT`) от реальных конфликтов.
- **Умный выбор языка (`Default` + 27 языков):** автоматически подстраивается под язык вашего браузера.

### Новая схема выходных файлов и работа с ИИ (2 источника, без архива и без логотипа)

После анализа создаётся папка `<Никнейм>_<ГГГГ-ММ-ДД_ЧЧ-ММ-СС>/` с готовыми файлами (архив не создаётся — при необходимости папку легко сжать самостоятельно):

1. **Шаг 1 — Создание Источника №2 (подробное руководство в `.md` / `.pdf` / `.docx`):**
   Откройте Gemini, ChatGPT, Claude или Perplexity. **Желательно вручную включить спецрежим «Глубокий поиск» (Deep Research)** в окне чата перед отправкой запроса — это отдельная опция в интерфейсе ИИ (можно запускать и без неё, но тогда научных и исторических подробностей будет меньше). Прикрепите `DNA_Audit_Data_Source-1.md` (**Источник №1** — точные сырые данные, только Никнейм), вставьте `Prompt_DNA_Guide_Source-2.txt` и сохраните итоговый файл (желательно назвать **`DNA_Guide_Source-2.md`** — предпочтительно `.md`, дополнительно можно `.pdf` или `.docx`; точное имя не обязательно, главное — не забудьте прикрепить этот файл вместе с `DNA_Audit_Data_Source-1.md` в следующих чатах).
   > **Чем удобно читать файл `DNA_Guide_Source-2.md` (прямые ссылки на официальные установщики):**
   > - **Windows / Linux / macOS:** [Obsidian](https://obsidian.md/download) или [MarkText](https://github.com/marktext/marktext/releases/latest)
   > - **Android:** [Markor](https://github.com/gsantner/markor/releases/latest) или [Obsidian](https://obsidian.md/download)
2. **Шаг 2 (по желанию) — Медицинский PDF-отчёт для врачей и специалистов:**
   Если вы включали медицинские модули и хотите получить клинический отчёт для врача (включая сводную иммуногематологическую таблицу по всем 12 системам крови и фактору Келл), в новом чате ИИ прикрепите **ОБА источника** (`DNA_Audit_Data_Source-1.md` + ваш сохранённый второй файл-руководство) и вставьте `Prompt_Medical_Specialist_PDF.txt`. Поиск в интернете уже не нужен — промты автоматически учитывают все прикреплённые файлы (необязательные Имя, Фамилия и Дата рождения попадают только в этот промт).
3. **Шаг 3 — Универсальные промты (до 500 символов) для презентации (30 слайдов), аудиоподкаста (22–25 мин) и инфографики 9:16 на смартфон:**
   Промты подходят для разных ИИ-платформ, но **предпочтительна [Google NotebookLM](https://notebooklm.google.com)**:
   - Откройте **[https://notebooklm.google.com](https://notebooklm.google.com)** → создайте новый блокнот → загрузите как источники (**Sources**) **ОБА файла**: `DNA_Audit_Data_Source-1.md` (**Источник №1**: точные факты и генотипы без галлюцинаций) и ваш второй файл-руководство (желательно `DNA_Guide_Source-2.md` / `.pdf` / `.docx` — **Источник №2**: проверенная научная расшифровка понятным языком).
   - Используйте `Prompt_Presentation.txt` (30 слайдов с `chrX` и общим этническим калькулятором), `Prompt_Audio_Podcast.txt` (*Audio Overview → Customize*, 22–25 мин с `chrX` и кросс-анализом) и `Prompt_Infographics.txt` (вертикальная карточка-памятка 9:16 на экран смартфона: **только происхождение** — Y-ДНК, мтДНК, `chrX` и итоговый этнический калькулятор с разбивкой по родителям — и **из медицины только группа крови `ABO/Rh/Kell`**, без лишней медицинской сноски).

### Комментарии, отзывы и сообщения о проблемах

- **Комментарии, вопросы и обсуждения:** [GitHub Discussions](https://github.com/RustVibeCoder/RustDNAauditPortable/discussions)
- **Сообщить о проблеме или ошибке:** [GitHub Issues](https://github.com/RustVibeCoder/RustDNAauditPortable/issues)

### Бесплатное ПО и добровольная поддержка

**RustDNAauditPortable** полностью **бесплатна для личного некоммерческого использования** — все функции доступны без ограничений. Донаты являются исключительно **добровольным решением самого пользователя**. Если вы хотите отблагодарить разработчика **RustVibeCoder**, откройте единую страницу добровольной поддержки (все актуальные площадки указаны в `RustVibeCoder/.github`): [https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1) (или отсканируйте QR-код выше / внутри программы).

### Поддерживаемые платформы ДНК-тестирования и важное замечание об урезании данных

Поддерживаются сырые выгрузки **12 ведущих ДНК-платформ**: **MyHeritage**, **23andMe**, **AncestryDNA**, **FamilyTreeDNA**, **Living DNA**, **Genotek**, **TellmeGen**, **WeGene / Atlas**, **Nebula Genomics / DNA Complete**, **Dante Labs**, **Sequencing.com** и **YSEQ** (плюс поле **второго файла** для перекрёстного анализа).

> **Важно: некоторые платформы урезают сырые данные ДНК при выгрузке**
> Обычные микрочипы считывают лишь ~0,02 %–0,1 % генома; в выгрузках **MyHeritage** 2x WGS (2025–2026) файл CSV содержит только аутосомы `chr1–22`, а в стандартном файле CRAM по умолчанию также вырезаны `chrX`, **Y-ДНК и мтДНК** (полный неурезанный CRAM удаётся получить лишь после отдельного обращения и требования в службу поддержки; при наличии полных данных RustDNAauditPortable декодирует их напрямую); **AncestryDNA** не фильтрует Y-SNP у женщин и кодирует хромосомы индексами `23–26`; **Living DNA** и **FamilyTreeDNA** разносят аутосомы+X, Y и mtDNA по разным файлам или продуктам.
> **Подробный разбор всех 12 платформ, сравнительная матрица, отличия `FASTQ` / `BAM` / `CRAM` / `gVCF` / `VCF` и советы по локальному бэкапу приведены в Главе 8 руководства пользователя (PDF ниже).**

*Дисклеймер: все результаты носят исключительно информационно-ознакомительный и образовательный характер, не являются медицинским диагнозом и не влекут юридической ответственности. Для подтверждения любых медицинских находок обратитесь к квалифицированному врачу и пройдите сертифицированные клинические исследования.*

---

<a id="user-guides-27-languages"></a>

## User Guides / Manuales de usuario / Руководства пользователя (27 PDFs)

Select your language tab below to open the complete **User Guide (PDF)** — including installation, step-by-step Two-Source AI & NotebookLM instructions, Markdown reader links, and **Chapter 8** on raw DNA export formats & platform data truncation:

<p align="center">
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_ENG.pdf"><img src="https://img.shields.io/static/v1?label=ENG&message=English&color=0D3549&style=for-the-badge" alt="English User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_SPA.pdf"><img src="https://img.shields.io/static/v1?label=SPA&message=Espa%C3%B1ol&color=C0392B&style=for-the-badge" alt="Español User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_RUS.pdf"><img src="https://img.shields.io/static/v1?label=RUS&message=%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9&color=1F618D&style=for-the-badge" alt="Русский User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_KAZ.pdf"><img src="https://img.shields.io/static/v1?label=KAZ&message=%D2%9A%D0%B0%D0%B7%D0%B0%D2%9B%D1%88%D0%B0&color=148F77&style=for-the-badge" alt="Қазақша User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_UKR.pdf"><img src="https://img.shields.io/static/v1?label=UKR&message=%D0%A3%D0%BA%D1%80%D0%B0%D1%97%D0%BD%D1%81%D1%8C%D0%BA%D0%B0&color=2980B9&style=for-the-badge" alt="Українська User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_DEU.pdf"><img src="https://img.shields.io/static/v1?label=DEU&message=Deutsch&color=B7950B&style=for-the-badge" alt="Deutsch User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_FRA.pdf"><img src="https://img.shields.io/static/v1?label=FRA&message=Fran%C3%A7ais&color=2471A3&style=for-the-badge" alt="Français User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_POR.pdf"><img src="https://img.shields.io/static/v1?label=POR&message=Portugu%C3%AAs&color=1E8449&style=for-the-badge" alt="Português User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_ITA.pdf"><img src="https://img.shields.io/static/v1?label=ITA&message=Italiano&color=27AE60&style=for-the-badge" alt="Italiano User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_POL.pdf"><img src="https://img.shields.io/static/v1?label=POL&message=Polski&color=A93226&style=for-the-badge" alt="Polski User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_TUR.pdf"><img src="https://img.shields.io/static/v1?label=TUR&message=T%C3%BCrk%C3%A7e&color=CB4335&style=for-the-badge" alt="Türkçe User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_AZE.pdf"><img src="https://img.shields.io/static/v1?label=AZE&message=Az%C9%99rbaycanca&color=138D75&style=for-the-badge" alt="Azərbaycanca User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_UZB.pdf"><img src="https://img.shields.io/static/v1?label=UZB&message=O%CA%BBzbekcha&color=1ABC9C&style=for-the-badge" alt="Oʻzbekcha User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_CES.pdf"><img src="https://img.shields.io/static/v1?label=CES&message=%C4%8Ce%C5%A1tina&color=2E86C1&style=for-the-badge" alt="Čeština User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_SLK.pdf"><img src="https://img.shields.io/static/v1?label=SLK&message=Sloven%C4%8Dina&color=3498DB&style=for-the-badge" alt="Slovenčina User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_SLV.pdf"><img src="https://img.shields.io/static/v1?label=SLV&message=Sloven%C5%A1%C4%8Dina&color=5DADE2&style=for-the-badge" alt="Slovenščina User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_SRP.pdf"><img src="https://img.shields.io/static/v1?label=SRP&message=%D0%A1%D1%80%D0%BF%D1%81%D0%BA%D0%B8&color=7D3C98&style=for-the-badge" alt="Српски User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_HRV.pdf"><img src="https://img.shields.io/static/v1?label=HRV&message=Hrvatski&color=884EA0&style=for-the-badge" alt="Hrvatski User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_RON.pdf"><img src="https://img.shields.io/static/v1?label=RON&message=Rom%C3%A2n%C4%83&color=D4AC0D&style=for-the-badge" alt="Română User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_HUN.pdf"><img src="https://img.shields.io/static/v1?label=HUN&message=Magyar&color=229954&style=for-the-badge" alt="Magyar User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_FAS.pdf"><img src="https://img.shields.io/static/v1?label=FAS&message=%D9%81%D8%A7%D8%B1%D8%B3%DB%8C&color=117A65&style=for-the-badge" alt="فارسی User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_ARA.pdf"><img src="https://img.shields.io/static/v1?label=ARA&message=%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9&color=196F3D&style=for-the-badge" alt="العربية User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_YID.pdf"><img src="https://img.shields.io/static/v1?label=YID&message=%D7%99%D7%99%D6%B4%D7%93%D7%99%D7%A9&color=5B2C6F&style=for-the-badge" alt="ייִדיש User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_HEB.pdf"><img src="https://img.shields.io/static/v1?label=HEB&message=%D7%A2%D7%91%D7%A8%D7%99%D7%AA&color=2874A6&style=for-the-badge" alt="עברית User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_ZHO.pdf"><img src="https://img.shields.io/static/v1?label=ZHO&message=%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87&color=B03A2E&style=for-the-badge" alt="简体中文 User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_KOR.pdf"><img src="https://img.shields.io/static/v1?label=KOR&message=%ED%95%9C%EA%B5%AD%EC%96%B4&color=1B4F72&style=for-the-badge" alt="한국어 User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_User_Guide_JPN.pdf"><img src="https://img.shields.io/static/v1?label=JPN&message=%E6%97%A5%E6%9C%AC%E8%AA%9E&color=922B21&style=for-the-badge" alt="日本語 User Guide PDF" /></a>
</p>
