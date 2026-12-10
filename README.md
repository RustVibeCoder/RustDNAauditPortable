<p align="center">
  <img src="assets/logo.png" alt="RustDNAauditPortable Logo" width="108" />
  &nbsp;&nbsp;&nbsp;
  <img src="assets/rustvibecoder_emblem.png" alt="RustVibeCoder Emblem" width="104" />
</p>

<h1 align="center">RustDNAauditPortable (v1.2)</h1>

<p align="center">
  <strong>100% Local, Portable Genealogical &amp; Medical DNA Audit Utility for Linux, Windows &amp; Android</strong><br/>
  <em>Zero cloud uploads &bull; 25 local DNA modules &bull; Microarray, VCF &amp; WGS (CRAM/BAM) &bull; Ready for AI &amp; NotebookLM</em>
</p>

<p align="center">
  <a href="#english"><strong>English</strong></a> &nbsp;|&nbsp;
  <a href="#español"><strong>Español</strong></a> &nbsp;|&nbsp;
  <a href="#русский"><strong>Русский</strong></a> &nbsp;|&nbsp;
  <a href="#简体中文"><strong>简体中文</strong></a> &nbsp;|&nbsp;
  <a href="#user-guides-27-languages"><strong>User Guides (27 PDFs)</strong></a> &nbsp;|&nbsp;
  <a href="https://youtu.be/-9f8WcyxAWA"><strong>▶ Video Guide (EN, 27 subs)</strong></a> &nbsp;|&nbsp;
  <a href="https://youtu.be/nu57Ub5y69Y"><strong>▶ Видео (RU)</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustDNAauditPortable/discussions"><strong>Comments &amp; Discussions</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustDNAauditPortable/issues"><strong>Report a Problem</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1"><strong>♥ Voluntary Support</strong></a> &nbsp;|&nbsp;
  <a href="CHANGELOG.md"><strong>Changelog (v1.2)</strong></a> &nbsp;|&nbsp;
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

### What's New in v1.2 — Issues in v1.1 Fixed ([Full Changelog](CHANGELOG.md))

- **Fixed v1.1 hang at `20% — Checking CRAM chr1 baseline depth`:** v1.1 downloaded uncompressed `chr1` (249 MB) from EBI RefGet in 1 stream (~35–70 KB/s, 1–2 hours) with no UI indicator. **v1.2** switches to fast gzipped **UCSC / Ensembl `.fa.gz`** mirrors (3–5 MB/s) with streaming **MD5 (`@SQ M5`)** verification + 8-way parallel EBI Range fallback (**~17–25 sec** for `chr1`) and **live UI download progress (`MB` + `MB/s`)**.
- **Fixed GRCh37/GRCh38 local FASTA mismatch:** `find_reference_fasta` no longer cross-substitutes an incompatible local genome build.
- **Fixed Linux & Windows shortcuts with icons:** Linux now uses an absolute `Icon=` path, refreshes the icon cache, and creates/updates both the app-menu and Desktop (`xdg-user-dir DESKTOP`) shortcuts (`0755` + `gio trusted`); Windows sets explicit `IconLocation`.
- **Pre-bundled GRCh37 WGS reference (`references/hs37.fa.gz` + `.fai` + `.gzi`):** included directly in the PC ZIP (~1.44 GB) for instant 100% offline GRCh37 CRAM analysis without downloading chromosomes.
- **Updated bundled PC databases (2026-12-10):** includes the latest **NCBI ClinVar GRCh37 & GRCh38 (2026-12-09)**, YFull YTree/MTree, AADR, and refreshed `update_manifest.json` so fresh PC installs do not need to re-download databases on startup.

### Key Features

- **100% Private & Offline-Capable:** Zero external uploads of your genome. On PC all 12 local databases are pre-bundled; on Android they download once and work offline afterward.
- **25 Built-In Analysis Modules:**
  - **Origin & Genealogy (6 modules):** Paternal Y-DNA Lineage (YFull YTree / ISOGG), Maternal mtDNA Lineage (YFull MTree / rCRS-RSRS with full-genome private coding mutation & novel subclade candidate detection), non-PAR X-Chromosome (`chrX`, 1000 Genomes Phase 3 AIMs) ancestry audit & Sex-Chromosome × Autosomal Cross-Analysis (first-generation F1 parental deconvolution & Single-Population Oracle Midpoint-Effect detection), Ancient Ancestral Components (Admixture), Archaeological Cultures & Ancient Migrations (balanced Y-DNA + mtDNA AADR v66.p1), Regional Genetic Models, and Modern Ethnic Oracle (Top-10 & 2-Way Mixtures).
  - **Self-Contained WGS CRAM Engine (Linux, Windows & Android):** Bundled HTSlib (`samtools`), offline embedded rCRS mitochondrial reference, and fast automatic per-chromosome reference caching (`references/chrom_cache/` via gzipped **UCSC / Ensembl** mirrors with MD5 verification + 8-way parallel EBI RefGet fallback & live UI progress) — decodes CRAM v2.1/v3.0 (including Ultima Genomics UG 100) cleanly out of the box without manual 900 MB FASTA installation.
  - **Medicine & Health (19 modules):** Complete 12-System Extended Blood Group (ISBT: `ABO` with all 5 exon 7 B-markers & `c.261delG`, 4-step WGS `RHD`, **Kell factor `K/k` KEL1/2, `Kp`, `Js`**, `RhCE` `E/e` & `C/c`, `Kidd`, `Duffy` + `Fy-null`, `MNS`, `Lutheran`, `Diego`, `Colton`, `Dombrock`, `ABH Secretor FUT2` & `Lewis FUT3`), Quality Control (`Q>=13` base-quality filtering & low-depth `OK_LOW_DP_DROPOUT` distinction), **ClinVar Pathogenic / Likely Pathogenic & Oncology Screening (works on microarray CSV/TXT, directly on WGS CRAM-only via parallel per-chromosome ~4.6M-record scan with `alt>=2x, VAF>=20%, Q>=15`, and in Hybrid mode as a strict superset)**, Hereditary Diseases & Family Planning (Carrier / Partner Check), ACMG SF v3.2 Secondary Findings, Allergies / Drug Hypersensitivity & Autoimmune, Pharmacogenetics (CPIC / PharmGKB) & Thrombophilia, Cardiometabolic (`APOE`, Lipids, Blood Pressure), Diabetes (T2D + T1D/LADA) & Weight Control, Joints / Urate / Gout & Iron Metabolism, Nutrigenetics / Immunity & Neuro/Sport, Neurological & Psychiatric Diseases, Vision & All Types of Color Blindness, Gastrointestinal (GI) & Liver, Musculoskeletal System, Reproductive System & Hormones, Respiratory System (Lungs, Asthma, COPD), and Hereditary Immunity & Lymphatic System.
- **Hybrid 2-File Cross-Check:** Optionally select a second DNA file (for example, combining a microarray file with a second lab or WGS CRAM/BAM) to cross-verify SNPs and automatically fill in chromosomes omitted by one platform.
- **Smart Language Detection (`Default` + 27 Languages):** Defaults to your browser's language automatically. If your browser language is not among the 27 UI languages, the interface displays in English while AI prompts automatically request reports in your browser's language.
- **Pre-Run Database Integrity Guard:** Checks all 12 Ed25519-verified databases before starting; automatically downloads them if none are present, or offers **Download** / **Test without them** if any are missing.

### Downloads ([Latest Release](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest))

| Platform | File | Notes |
| --- | --- | --- |
| **Linux x64 & Windows 10/11 x64 — Lite (Microarrays / VCF)** | [`RustDNAauditPortable_PC_Linux_Windows_Lite.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_PC_Linux_Windows_Lite.zip) | Lightweight PC archive (~602 MiB): both PC binaries, `samtools`, all 12 updated DBs, and 27 PDF User Guides — **without** bundled WGS reference genomes (if you later open a CRAM, reference chromosomes will download on demand). |
| **Linux x64 & Windows 10/11 x64 — Full (Part 1 + GRCh37)** | [`RustDNAauditPortable_PC_Linux_Windows.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_PC_Linux_Windows.zip) | Main portable archive (~1.41 GiB): both PC binaries (`RustDNAaudit_Linux` & `RustDNAaudit_Windows.exe`), `samtools`, all 12 DBs, indexed GRCh37 WGS reference (`references/hs37.fa.gz`), and 27 PDF User Guides. |
| **Optional Part 2 — Offline GRCh38 WGS Reference** | [`RustDNAauditPortable_GRCh38_Reference.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_GRCh38_Reference.zip) | Indexed NCBI GRCh38/hs38 reference (`references/hs38.fa.gz` + `.fai` + `.gzi`, ~756 MiB). Unzip into the same folder for 100% offline GRCh38 CRAM analysis with zero internet downloads. |
| **Android 15+ (arm64-v8a)** | [`RustDNAauditPortable_Android15_arm64-v8a.apk`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_Android15_arm64-v8a.apk) | Lightweight standalone APK (`dev.rustvibecoder.dnaaudit`) without bundled databases; downloads databases once on first launch, then runs 100% offline. |

### Quick Start

1. **Linux (any x86_64 distro):** Unzip `RustDNAauditPortable_PC_Linux_Windows.zip` and double-click `RustDNAaudit_Linux` (or run `chmod +x RustDNAaudit_Linux && ./RustDNAaudit_Linux`). Your browser opens automatically and an app-menu shortcut **`RustDNA audit Portable`** is created.
2. **Windows 10/11 (x64):** Unzip into any folder (e.g. `C:\RustDNAauditPortable`) and double-click `RustDNAaudit_Windows.exe`. Your browser opens automatically and a Start Menu shortcut **`RustDNA audit Portable`** is created.
3. **Android 15+ (arm64-v8a):** Install `RustDNAauditPortable_Android15_arm64-v8a.apk`, open **`RustDNA audit Portable`**, tap **Database Update** once (or start a test to trigger automatic download), and choose your DNA file(s). Results default to `Documents/RustDNAauditPortable` (customizable via **Browse...**).

> **Note on Download & Processing Time:** Initial database download on Android (~650 MB across 12 databases) may take a long time — **do not interrupt or close the app** until it completes. Analyzing a whole-genome sequencing (**CRAM / BAM**) file takes noticeably longer than a microarray chip file alone (several minutes, especially on the first run); this is normal.

### Output Files & AI Workflow (2 Source Files + Prompts)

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

### Novedades en v1.2 — Problemas de v1.1 corregidos ([Historial completo](CHANGELOG.md))

- **Corregido el bloqueo de v1.1 en `20% — Checking CRAM chr1 baseline depth`:** v1.1 descargaba `chr1` sin comprimir (249 MB) desde EBI RefGet a ~35–70 KB/s (1–2 horas) sin aviso en pantalla. **v1.2** usa espejos comprimidos rápidos **UCSC / Ensembl `.fa.gz`** (3–5 MB/s) con verificación **MD5 (`@SQ M5`)** + respaldo EBI en 8 flujos paralelos (**~17–25 s** para `chr1`) y **progreso en vivo (`MB` y `MB/s`)**.
- **Separación estricta GRCh37 / GRCh38:** ya no sustituye un FASTA local de un ensamblaje por el otro.
- **Bases de datos actualizadas en el ZIP de PC (2026-12-10):** incluye el último **NCBI ClinVar GRCh37/GRCh38 (2026-12-09)** y `update_manifest.json` actualizado para evitar descargas inmediatas al iniciar.

### Descargas e inicio rápido ([Último lanzamiento](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest))

- **Linux x64 y Windows 10/11 x64 — Versión ligera Lite (~602 MiB, [`RustDNAauditPortable_PC_Linux_Windows_Lite.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_PC_Linux_Windows_Lite.zip)):** ejecutables Linux/Windows, `samtools`, las 12 bases de datos y 27 PDF **sin** genomas de referencia WGS (ideal para microarrays/VCF; si luego abre un CRAM, descargará las referencias bajo demanda).
- **Linux x64 y Windows 10/11 x64 — Completo Parte 1 (`RustDNAauditPortable_PC_Linux_Windows.zip`):** archivo portátil con ambos ejecutables (`RustDNAaudit_Linux` y `RustDNAaudit_Windows.exe`), motor CRAM integrado (`bin/samtools` + caché rápido UCSC/Ensembl/RefGet + rCRS sin conexión), las 12 bases de datos, el genoma de referencia **GRCh37 (`references/hs37.fa.gz`)** y los 27 manuales PDF (~1.41 GiB).
- **Parte 2 opcional — Referencia WGS GRCh38 sin conexión ([`RustDNAauditPortable_GRCh38_Reference.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_GRCh38_Reference.zip), ~756 MiB):** referencia oficial indexada **GRCh38 (`references/hs38.fa.gz` + `.fai` + `.gzi`)**; descomprímala en la misma carpeta para analizar CRAM GRCh38 100 % sin conexión.
- **Android 15+ (`RustDNAauditPortable_Android15_arm64-v8a.apk`):** paquete ligero (`dev.rustvibecoder.dnaaudit`) con motor CRAM nativo integrado (`libsamtools.so`) sin bases integradas; descarga las bases una sola vez en el primer inicio y luego trabaja 100 % sin conexión.
- **Nota sobre tiempos de carga y análisis:** la descarga inicial de las 12 bases en Android (~650 MB) puede tardar bastante tiempo — **no la interrumpa ni cierre la app**. Además, procesar un archivo de genoma completo (**CRAM / BAM**) lleva más tiempo que un archivo de chip microarray (varios minutos).
- **Funciones científicas y clínicas (v1.2):** detección de mutaciones privadas de mtDNA y candidatos a nuevas subramas en YFull MTree; auditoría del cromosoma X (`chrX`, 1000 Genomes Phase 3) y análisis cruzado cromosomas sexuales × autosomas (efecto de punto medio F1 y desconvolución parental); **perfil sanguíneo completo de 12 sistemas ISBT** (`ABO` con 5 marcadores B del exón 7 + `c.261delG`, `RHD` en 4 pasos, **factor Kell `K/k`, `Kp`, `Js`**, `RhCE`, `Kidd`, `Duffy`, `MNS`, `Lutheran`, `Diego`, `Colton`, `Dombrock`, `Secretor FUT2` y `Lewis FUT3`); y **cribado ClinVar P/LP y oncología directo en CRAM** (en paralelo sobre ~4,6 M de registros, también en modo CRAM puro e híbrido, con filtro `Q>=13/15` y distinción `OK_LOW_DP_DROPOUT`).
- **Detección inteligente de idioma:** el valor inicial `Default` adopta automáticamente el idioma del navegador (27 idiomas de interfaz).

### Flujo de archivos de salida e informes con IA (2 archivos fuente + prompts)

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

### Что изменилось в v1.2 — какие проблемы v1.1 исправлены ([Полная история версий](CHANGELOG.md))

- **Исправлено долгое зависание v1.1 на `20% — Checking CRAM chr1 baseline depth`:** при отсутствии локального `hs37/hs38.fa.gz` версия v1.1 молча качала несжатую `chr1` (249 MB) с EBI RefGet в 1 поток (~35–70 KB/s, 1–2 часа). В **v1.2** добавлены быстрые сжатые зеркала **UCSC / Ensembl `.fa.gz` (3–5 MB/s)** со строгой потоковой проверкой **MD5 (`@SQ M5`)**, поддержкой PAR-маскированного `chrY` и 8-поточным резервом EBI (**~17–25 сек** вместо 1–2 часов) + **живой прогресс-бар в UI (`MB` и `MB/s`)**.
- **Исправлен ошибочный подбор локального референса GRCh37 / GRCh38:** поиск FASTA больше не подменяет несовместимую сборку.
- **Исправлены ярлыки с иконкой на Linux и Windows:** на Linux теперь используется абсолютный путь `Icon=...`, обновляется кэш иконок, создаются оба ярлыка (в меню приложений и на Рабочем столе с правами `0755` и `gio trusted`); на Windows задаётся явный `IconLocation`.
- **В PC-архив сразу упакован референс-геном GRCh37 (`references/hs37.fa.gz` + `.fai` + `.gzi`, итого ~1.44 ГБ):** полногеномный GRCh37 CRAM работает 100 % офлайн без скачивания хромосом (для GRCh38 действует быстрый автокэш UCSC/Ensembl).
- **Обновлены все 12 баз в PC-архиве (на 10–11 декабря 2026):** включены свежие **NCBI ClinVar GRCh37 и GRCh38 (от 9 декабря 2026)**, актуальные YFull YTree/MTree, AADR и обновлённый `update_manifest.json` — после распаковки повторная докачка баз при старте не требуется.

### Скачивание и быстрый старт ([Последний релиз](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest))

- **Linux x64 и Windows 10/11 x64 — Облегчённая версия Lite (~602 MiB, [`RustDNAauditPortable_PC_Linux_Windows_Lite.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_PC_Linux_Windows_Lite.zip)):** оба бинарника (Linux + Windows), `samtools`, все 12 свежих баз данных и 27 PDF **без** тяжёлых полногеномных референсов GRCh37/GRCh38 — оптимально для микрочипов и VCF (если позже открыть CRAM, программа докачает референс из сети, что займёт дополнительное время).
- **Linux x64 и Windows 10/11 x64 — Полный архив 1 (основной + GRCh37, ~1.41 GiB, [`RustDNAauditPortable_PC_Linux_Windows.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_PC_Linux_Windows.zip)):** портативный архив с обоими бинарниками (`RustDNAaudit_Linux` и `RustDNAaudit_Windows.exe`), встроенным CRAM-движком (`bin/samtools` + быстрый автокэш UCSC/Ensembl/RefGet с проверкой MD5 + офлайн rCRS), всеми 12 базами данных, полным референсом **GRCh37 (`references/hs37.fa.gz`)** и 27 PDF-руководствами.
- **Архив 2 (дополнительный, для 100 % офлайн GRCh38 CRAM, ~756 MiB, [`RustDNAauditPortable_GRCh38_Reference.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_GRCh38_Reference.zip)):** официальный проиндексированный референс **GRCh38 (`references/hs38.fa.gz` + `.fai` + `.gzi`)** — просто распакуйте в ту же папку поверх первого архива.
- **Android 15+ (`RustDNAauditPortable_Android15_arm64-v8a.apk`):** компактный APK (`dev.rustvibecoder.dnaaudit`) со встроенным нативным CRAM-движком (`libsamtools.so`) без встроенных баз; скачивает базы один раз при первом запуске, далее работает 100 % офлайн.
- **Важно о времени загрузки и анализа:** при первоначальном скачивании 12 баз в Android (~650 МБ) загрузка может занимать продолжительное время — **не прерывайте её и не закрывайте приложение**. Если указан полногеномный файл (**CRAM / BAM**), обработка также будет длительнее, чем у обычного файла микрочипа (несколько минут, особенно при первом запуске) — это нормально.
- **Расширенные научные и клинические возможности (v1.2):**
  - Поиск частных кодирующих мутаций мтДНК и кандидатов новых субкладов YFull MTree; аудит X-хромосомы (`chrX` по 483 AIM-маркерам 1000 Genomes Phase 3) и перекрёстный анализ половых × аутосомных хромосом (диагностика эффекта средней точки у гибридов F1 и расчёт родительского вклада); сбалансированный поиск древних геномов AADR (Y-ДНК + мтДНК).
  - **Полная расшифровка всех 12 систем крови ISBT:** `ABO` (все 5 B-маркеров экзона 7 + индел `c.261delG`), 4-шаговый WGS `RHD`, **фактор Келл (`Kell` `K/k` KEL1/2, `Kp`, `Js`)**, `RhCE` (`E/e`, `C/c`), `Kidd`, `Duffy` + `Fy-null`, `MNS`, `Lutheran`, `Diego`, `Colton`, `Dombrock`, `ABH-секреторство (FUT2)` и `Lewis (FUT3)`.
  - **Прямое многопоточное сканирование `ClinVar P/LP & Oncology` по CRAM:** проверяет ~4,6 млн записей ClinVar не только на CSV/TXT, но и напрямую на одном WGS CRAM-файле (`alt>=2x`, `VAF>=20%`, `Q>=15`, `MAPQ>=20`), а в гибридном режиме объединяет находки CSV и CRAM без потерь; фильтр качества баз `Q>=13` и честное разделение низкопокрытого выпадения аллеля (`OK_LOW_DP_DROPOUT`) от реальных конфликтов.
- **Умный выбор языка (`Default` + 27 языков):** автоматически подстраивается под язык вашего браузера.

### Схема выходных файлов и работа с ИИ (2 файла источника + промты)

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

<a id="简体中文"></a>

## 简体中文

**RustDNAauditPortable** 是一款由 **RustVibeCoder** 使用 Rust 编写的轻量级便携式本地 DNA 分析工具，可在您的电脑或智能手机上 **100% 本地离线** 分析原始基因数据——支持主流基因芯片导出文件（`CSV`、`TXT`、`TSV`）、`VCF` 以及全基因组测序 WGS（`CRAM` / `BAM`，自动解压 `.zip`、`.gz`、`.tar.gz` 和 `.bz2` 压缩包）。

您的原始 DNA 文件、姓名及个人基因结果 **绝不会上传到任何外部服务器**。全部 **25 个祖源与医学健康分析模块**（6 个祖源与家谱模块 + 19 个医学与健康模块）均基于 12 个经 Ed25519 数字签名校验的本地离线参考数据库运行，生成结构化数据文件（`DNA_Audit_Data_Source-1.md`）与可直接使用的 AI 提示词，支持深度报告、医生版临床医学 PDF、30 页演示文稿、22–25 分钟双人音频播客以及 9:16 手机竖版信息图。

> **▶ 视频使用指南（英语，含简体中文在内的全部 27 种语言字幕）：** [https://youtu.be/-9f8WcyxAWA](https://youtu.be/-9f8WcyxAWA)

### v1.2 更新日志 — 修复 v1.1 问题（[完整版本记录](CHANGELOG.md)）

- **修复 v1.1 卡在 `20% — Checking CRAM chr1 baseline depth`：** v1.1 从 EBI RefGet 单线程下载未压缩 `chr1`（249 MB，35–70 KB/s 需 1–2 小时且无界面提示）。**v1.2** 改用高速压缩镜像 **UCSC / Ensembl `.fa.gz`（3–5 MB/s）** 配合流式 **MD5 (`@SQ M5`)** 校验、GRCh37/GRCh38 PAR 掩码 `chrY` 与 8 线程 EBI 并行回退（`chr1` 仅需 **~17–25 秒**），并在界面实时显示下载进度与速度（`MB/s`）。
- **修复 GRCh37 / GRCh38 本地参考基因组误匹配问题。**
- **更新 PC 压缩包离线数据库（2026-12-10）：** 内置最新 **NCBI ClinVar GRCh37 & GRCh38（2026-12-09）** 及 `update_manifest.json`，解压即用无需立即重下。

### 下载与快速开始（[最新正式版](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest)）

- **Linux x64 与 Windows 10/11 x64 — 轻量版 Lite（[`RustDNAauditPortable_PC_Linux_Windows_Lite.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_PC_Linux_Windows_Lite.zip)，约 602 MiB）：** 内置双平台程序、全部 12 个最新数据库与 27 种语言 PDF，**不含**全基因组参考序列（适合仅分析芯片/VCF 用户；若后续打开 CRAM 将按需联网下载参考染色体）。
- **Linux x64 与 Windows 10/11 x64 — 完整版第 1 部分（[`RustDNAauditPortable_PC_Linux_Windows.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_PC_Linux_Windows.zip)）：** 便携压缩包内置双平台可执行程序（`RustDNAaudit_Linux` 与 `RustDNAaudit_Windows.exe`）、内置全基因组 CRAM 解码引擎（`bin/samtools` + 离线 rCRS + UCSC/Ensembl 压缩高速镜像 MD5 校验与 8 线程 EBI RefGet 回退自动缓存）、全部 12 个参考数据库、完整预置 **GRCh37 参考基因组（`references/hs37.fa.gz`）** 以及 27 种语言 PDF 使用指南（约 1.41 GiB）。
- **可选第 2 部分 — 离线 GRCh38 全基因组参考包（[`RustDNAauditPortable_GRCh38_Reference.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_GRCh38_Reference.zip)，约 756 MiB）：** 内含官方索引版 **GRCh38（`references/hs38.fa.gz` + `.fai` + `.gzi`）**，解压至同一目录即可 100% 离线分析 GRCh38 CRAM，无需联网下载参考染色体。
- **Android 15+（[`RustDNAauditPortable_Android15_arm64-v8a.apk`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_Android15_arm64-v8a.apk)）：** 轻量化独立安装包（`dev.rustvibecoder.dnaaudit`），内置原生 CRAM 引擎（`libsamtools.so`），不含预装数据库；首次启动时一次性下载 12 个参考数据库，之后可 100% 离线运行。
- **关于下载与处理时长的重要提示：** 在 Android 上首次下载全部 12 个数据库（约 650 MB）可能需要较长时间——请保持应用开启，**切勿中断下载或关闭应用**。如果选择了全基因组测序文件（**CRAM / BAM**），分析耗时也会明显长于普通基因芯片文件（通常需数分钟，首次运行时尤为明显），属于正常现象。
- **核心科研与临床分析能力：**
  - **深度单亲支系与性染色体交叉分析：** 父系 Y-DNA（YFull YTree）、母系 mtDNA（基于 RSRS 的全线粒体私有编码区突变与新支系候选检测）、非 PAR 区 X 染色体祖源审计（`chrX`，1000 Genomes Phase 3 共 483 个 AIM 位点）及性染色体 × 常染色体交叉分析（识别一代混血 F1 的中点效应与父母双方祖源占比），搭配平衡的 AADR 古基因组匹配（Y-DNA + mtDNA）与 27 个祖源计算器/现代人群 Oracle（Top-10 与双向混合）。
  - **完整 12 大 ISBT 血型系统：** `ABO`（覆盖第 7 外显子全部 5 个 B 型位点 + `c.261delG` 缺失）、4 步法全基因组 `RHD` 拷贝数审计、**Kell 因子（`K/k` KEL1/2、`Kp`、`Js`）**、`RhCE`（`E/e`、`C/c`）、`Kidd`、`Duffy`（含 `Fy-null`）、`MNS`、`Lutheran`、`Diego`、`Colton`、`Dombrock`、`ABH 分泌型（FUT2）` 与 `Lewis（FUT3）`。
  - **CRAM 直接全基因组 `ClinVar P/LP` 与肿瘤基因筛查：** 不仅支持芯片 CSV/TXT，还可直接在纯 CRAM 文件上按染色体并行扫描约 460 万条 ClinVar 记录（`alt>=2x`、`VAF>=20%`、`Q>=15`、`MAPQ>=20`），混合模式严格合并两者发现；具备 `Q>=13` 碱基质量过滤及低深度等位基因脱扣识别（`OK_LOW_DP_DROPOUT`）。
  - **智能语言识别（`Default` + 27 种界面语言）：** 默认自动匹配浏览器语言，内置简体中文界面与简体中文 PDF 手册。

### 输出文件方案与 AI 协作流程（2 份源文件 + 提示词）

分析完成后，程序会生成一个带时间戳的结果文件夹 `<昵称>_<YYYY-MM-DD_HH-MM-SS>/`，包含全部可直接使用的文件：

1. **第 1 步 — 生成源文件 #2（通俗易懂的完整基因解读指南，`.md` / `.pdf` / `.docx`）：**
   打开 Gemini、ChatGPT、Claude 或 Perplexity。**强烈建议**在发送前手动开启对话界面中的 **「深度研究 / Deep Research」** 模式（不开启也可运行，但科研与历史背景会较简略）。上传 `DNA_Audit_Data_Source-1.md`（**源文件 #1**：本地计算的精确原始数据，仅含昵称），粘贴 `Prompt_DNA_Guide_Source-2.txt`，并将生成的文件保存（推荐命名为 **`DNA_Guide_Source-2.md`**，优先 `.md`，可选 `.pdf`/`.docx`；文件名非强制，关键是在后续对话中与源文件 #1 一同上传）。
   > **推荐的 Markdown（`.md`）阅读器（官方直链）：**
   > - **Windows / Linux / macOS：** [Obsidian](https://obsidian.md/download) 或 [MarkText](https://github.com/marktext/marktext/releases/latest)
   > - **Android：** [Markor](https://github.com/gsantner/markor/releases/latest) 或 [Obsidian](https://obsidian.md/download)
2. **第 2 步（可选）— 面向医生与临床专家的医学 PDF 报告：**
   如果启用了医学模块，新建 AI 对话，同时上传 **两份源文件**（`DNA_Audit_Data_Source-1.md` + 您的完整基因解读指南），粘贴 `Prompt_Medical_Specialist_PDF.txt`（无需联网搜索；含完整 12 大血型免疫血液学汇总表及 Kell 因子；可选姓名与出生日期仅出现在此提示词中）。
3. **第 3 步 — 通用短提示词（≤ 500 字符）：30 页演示文稿、22–25 分钟播客与 9:16 手机信息图：**
   适用于各大 AI 平台，**强烈推荐使用 [Google NotebookLM](https://notebooklm.google.com)**：新建笔记本，将 **两份源文件** 一同上传为来源（Sources），分别使用 `Prompt_Presentation.txt`（30 页幻灯片，含 `chrX` 与综合祖源计算器）、`Prompt_Audio_Podcast.txt`（*Audio Overview → Customize*，22–25 分钟双人播客，含 `chrX` 与性/常染色体交叉分析）及 `Prompt_Infographics.txt`（9:16 手机竖版信息图：仅包含祖源 Y/mt/`chrX` 及综合民族占比 + 医学部分仅保留血型 `ABO/Rh/Kell`）。

### 意见反馈与问题报告

- **评论、交流与功能建议：** [GitHub Discussions](https://github.com/RustVibeCoder/RustDNAauditPortable/discussions)
- **提交 Bug 或技术问题：** [GitHub Issues](https://github.com/RustVibeCoder/RustDNAauditPortable/issues)

### 免费软件与自愿赞助

**RustDNAauditPortable** 对个人非商业用途 **100% 免费**，全部功能无限制开放。赞助完全出于用户自愿；如您希望支持开发者 **RustVibeCoder**，可访问统一自愿支持页面：[https://github.com/RustVibeCoder/.github?sponsor=1](https://github.com/RustVibeCoder/.github?sponsor=1)（或扫描上方/程序内二维码）。

### 支持的基因检测平台与原始数据截断说明

支持 **12 家主流消费级与全基因组检测平台** 的原始数据导出（微阵列芯片 `CSV`/`TXT`/`TSV`、`VCF`/`gVCF` 与 `CRAM`/`BAM`，并支持可选的第 2 个文件进行双平台交叉核验）：
**WeGene（微基因）/ Atlas** | **MyHeritage** | **23andMe** | **AncestryDNA** | **FamilyTreeDNA** | **Living DNA** | **Genotek** | **TellmeGen** | **Nebula Genomics / DNA Complete** | **Dante Labs** | **Sequencing.com** | **YSEQ**

> **关于部分平台截断原始 DNA 数据的提示：** 普通基因芯片仅读取约 0.02%–0.1% 的基因组；**MyHeritage** 2x WGS 导出的 CSV 仅包含常染色体 `chr1–22`，且其默认 CRAM 文件通常也会剔除 `chrX`、**Y-DNA 与 mtDNA**（通常需主动联系客服要求才可获取完整未截断 CRAM）；**AncestryDNA** 以数字 `23–26` 编码染色体且不对女性过滤 Y-SNP；**Living DNA / FTDNA** 将不同染色体拆分为多个文件。**完整的 12 平台对比矩阵、WGS 格式说明及本地备份建议请查阅下方简体中文 PDF 使用指南第 8 章。**

*免责声明：本程序的所有分析结果仅供信息参考与科普教育，不具备临床医疗准确性，不构成医疗诊断，也不承担任何法律责任。任何医学发现均须通过正规临床实验室检测并咨询执业医师确认。*

---

<a id="user-guides-27-languages"></a>

## User Guides / Manuales de usuario / Руководства пользователя / 使用指南 (27 PDFs)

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
