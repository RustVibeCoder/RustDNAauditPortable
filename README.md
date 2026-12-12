<p align="center">
  <img src="assets/logo.png" alt="RustDNAauditPortable Logo" width="108" />
  &nbsp;&nbsp;&nbsp;
  <img src="assets/rustvibecoder_emblem.png" alt="RustVibeCoder Emblem" width="104" />
</p>

<h1 align="center">RustDNAauditPortable (v1.3)</h1>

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
  <a href="https://www.youtube.com/playlist?list=PLA4fLmsaAcMk"><strong>▶ YouTube Playlist (RustDNAauditPortable)</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustDNAauditPortable/discussions"><strong>Comments &amp; Discussions</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustDNAauditPortable/issues"><strong>Report a Problem</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/.github?sponsor=1"><strong>♥ Voluntary Support</strong></a> &nbsp;|&nbsp;
  <a href="CHANGELOG.md"><strong>Changelog (v1.3)</strong></a> &nbsp;|&nbsp;
  <a href="PRIVACY.md"><strong>Privacy &amp; Offline Verification</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references"><strong>WGS References (GRCh37/38)</strong></a> &nbsp;|&nbsp;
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

> **▶ Video User Guides (YouTube Playlist — EN with 27 subtitle languages & RU):** [https://www.youtube.com/playlist?list=PLA4fLmsaAcMk](https://www.youtube.com/playlist?list=PLA4fLmsaAcMk)

### What's New in v1.3 ([Full Changelog](CHANGELOG.md))

- **Problems fixed from `v1.1` (both `v1.1` and `v1.2` removed):** resolved the 1–2 hour hang at `20% — Checking CRAM chr1 baseline depth` (caused by single-stream EBI RefGet at 35–70 KB/s with no progress indicator), fixed cross-build `GRCh37`/`GRCh38` local FASTA fallback, updated bundled **NCBI ClinVar** databases (2026-12-09) so fresh PC installs do not re-download on launch, and fixed Linux/Windows desktop & menu shortcuts with icons. *(Both earlier releases `v1.1` and `v1.2` were removed from GitHub Releases and fully superseded by `v1.3`.)*
- **One-time project-hosted WGS references (`hs37.fa.gz` & `hs38.fa.gz`) + automatic fallback:** immutable GRCh37/GRCh38 references are hosted once for all future releases at [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references). On the **first** WGS CRAM analysis (Linux, Windows & Android), the app downloads the required reference once with **live `%` progress, MB & speed (`MB/s`)**; if this repository is unavailable/closed, it automatically falls back to **UCSC `.fa.gz` → Ensembl `.fa.gz` → 8× EBI RefGet** with streaming MD5 verification.
- **Zero reference downloads for microarrays/VCF** — ordinary DNA chip files run 100% offline immediately.
- **True single-file portable mode (Linux & Windows):** static `samtools` 1.21 is embedded directly inside [`RustDNAaudit_Linux`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Linux) (~12.1 MiB) and [`RustDNAaudit_Windows.exe`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Windows.exe) (~14.2 MiB) (plus fallback CRAM auto-download in `noodles`). You can run **just that single file inside any empty folder** — it automatically extracts `bin/samtools(.exe)`, downloads all 12 verified DBs, and fetches WGS CRAM references on demand.
- **PC archive with pre-installed databases (~603 MiB):** includes both self-contained PC binaries, all 12 verified DBs (including ClinVar 2026-12-09), and 27 PDF User Guides — ready 100% offline immediately for microarrays & VCF *(WGS GRCh37/GRCh38 references are not bundled and are downloaded separately only for CRAM/BAM)*.
- **Reliable Android & restricted-network DB sync + pre-downloadable WGS references & offline integrity:** `Ancestry Calculators` (55 files) & `Oracle Sheets` (37 files) download resumably via `raw.githubusercontent.com`; **Database Update** now includes separate **GRCh37 / GRCh38** pre-download buttons (GitHub first → fast mirrors fallback), run-specific pre-flight checks (asking permission only for files needed by your selected tests/files, or running strictly offline), fast offline structural integrity validation for all 12 DBs + references (`SQLite quick_check`, `BGZF EOF`, `NCBI MD5`, `SHA-256`), HTTP `Range` (`206`) resume with clean-restart fallback, and atomic replacement that never deletes an existing working DB until the new file passes verification. Android APK (`versionCode=7`) adds Android 14/15 CA support & `PARTIAL_WAKE_LOCK`.

### Key Features

- **100% Private & Offline-Capable:** Zero external uploads of your genome. On PC all 12 local databases are pre-bundled; on Android they download once and work offline afterward.
- **25 Built-In Analysis Modules:**
  - **Origin & Genealogy (6 modules):** Paternal Y-DNA Lineage (YFull YTree / ISOGG), Maternal mtDNA Lineage (YFull MTree / rCRS-RSRS with full-genome private coding mutation & novel subclade candidate detection), non-PAR X-Chromosome (`chrX`, 1000 Genomes Phase 3 AIMs) ancestry audit & Sex-Chromosome × Autosomal Cross-Analysis (first-generation F1 parental deconvolution & Single-Population Oracle Midpoint-Effect detection), Ancient Ancestral Components (Admixture), Archaeological Cultures & Ancient Migrations (balanced Y-DNA + mtDNA AADR v66.p1), Regional Genetic Models, and Modern Ethnic Oracle (Top-10 & 2-Way Mixtures).
  - **Self-Contained WGS CRAM Engine (Linux, Windows & Android):** Bundled HTSlib (`samtools`), offline embedded rCRS mitochondrial reference, and automatic one-time full-genome reference download from our permanent [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) release with live `%` progress (plus automatic fallback to gzipped **UCSC / Ensembl** mirrors with MD5 verification and 8-way parallel EBI RefGet) — decodes CRAM v2.1/v3.0 (including Ultima Genomics UG 100) cleanly out of the box.
  - **Medicine & Health (19 modules):** Complete 12-System Extended Blood Group (ISBT: `ABO` with all 5 exon 7 B-markers & `c.261delG`, 4-step WGS `RHD`, **Kell factor `K/k` KEL1/2, `Kp`, `Js`**, `RhCE` `E/e` & `C/c`, `Kidd`, `Duffy` + `Fy-null`, `MNS`, `Lutheran`, `Diego`, `Colton`, `Dombrock`, `ABH Secretor FUT2` & `Lewis FUT3`), Quality Control (`Q>=13` base-quality filtering & low-depth `OK_LOW_DP_DROPOUT` distinction), **ClinVar Pathogenic / Likely Pathogenic & Oncology Screening (works on microarray CSV/TXT, directly on WGS CRAM-only via parallel per-chromosome ~4.6M-record scan with `alt>=2x, VAF>=20%, Q>=15`, and in Hybrid mode as a strict superset)**, Hereditary Diseases & Family Planning (Carrier / Partner Check), ACMG SF v3.2 Secondary Findings, Allergies / Drug Hypersensitivity & Autoimmune, Pharmacogenetics (CPIC / PharmGKB) & Thrombophilia, Cardiometabolic (`APOE`, Lipids, Blood Pressure), Diabetes (T2D + T1D/LADA) & Weight Control, Joints / Urate / Gout & Iron Metabolism, Nutrigenetics / Immunity & Neuro/Sport, Neurological & Psychiatric Diseases, Vision & All Types of Color Blindness, Gastrointestinal (GI) & Liver, Musculoskeletal System, Reproductive System & Hormones, Respiratory System (Lungs, Asthma, COPD), and Hereditary Immunity & Lymphatic System.
- **Hybrid 2-File Cross-Check:** Optionally select a second DNA file (for example, combining a microarray file with a second lab or WGS CRAM/BAM) to cross-verify SNPs and automatically fill in chromosomes omitted by one platform.
- **Smart Language Detection (`Default` + 27 Languages):** Defaults to your browser's language automatically. If your browser language is not among the 27 UI languages, the interface displays in English while AI prompts automatically request reports in your browser's language.
- **Run-Specific Pre-Flight Guard & Offline Integrity Verification:** Before starting, verifies locally (~20 ms, zero internet) only the databases and WGS reference required for your chosen DNA file(s), sex, and enabled test modules (checking SQLite `quick_check`, BGZF EOF, JSON/TSV structure, and manifest sizes). If everything needed for your selected tests is already valid locally, analysis runs immediately with zero prompts; if anything is missing or corrupted, asks permission to download **only** what is missing (with HTTP `Range` resume, `SHA-256`/`NCBI MD5` verification, and atomic swap preserving old DBs on failure) or lets you run strictly offline with clear warnings.

### Downloads ([Latest Release](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest))

| Platform | File | Notes |
| --- | --- | --- |
| **Linux x64 & Windows 10/11 x64 (PC Archive with 12 Pre-Installed DBs)** | [`RustDNAauditPortable_PC_Linux_Windows.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_PC_Linux_Windows.zip) | Portable archive (~603 MiB): both self-contained PC binaries (`RustDNAaudit_Linux` & `RustDNAaudit_Windows.exe`), `samtools`, all 12 verified databases, and all 27 PDF User Guides — ready offline immediately for microarrays & VCF *(WGS GRCh37/GRCh38 references downloaded separately only for CRAM/BAM)*. |
| **Linux x64 (Single-File Standalone)** | [`RustDNAaudit_Linux`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Linux) | Self-contained single executable (~12.1 MiB) with embedded `samtools` — works in any empty folder; automatically downloads the 12 databases once on first launch and runs 100% offline afterward. |
| **Windows 10/11 x64 (Single-File Standalone)** | [`RustDNAaudit_Windows.exe`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Windows.exe) | Self-contained single executable (~14.2 MiB) with embedded `samtools.exe` — works in any empty folder; automatically downloads the 12 databases once on first launch and runs 100% offline afterward. |
| **Android 15+ (arm64-v8a)** | [`RustDNAauditPortable_Android15_arm64-v8a.apk`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_Android15_arm64-v8a.apk) | Lightweight standalone APK (`dev.rustvibecoder.dnaaudit`, ~14.0 MiB) with native `libsamtools.so`; downloads the 12 databases once on first launch, then runs 100% offline. |
| **Permanent WGS References (Optional Manual Pre-Install)** | [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) | Immutable pre-indexed **`hs37.fa.gz`** (GRCh37, ~842 MiB) & **`hs38.fa.gz`** (GRCh38, ~755 MiB) + `.fai` / `.gzi` shared across all releases. |

> **Important Notice for Whole-Genome (`CRAM` / `BAM`) vs. Microarray Users:**
> - **Ordinary microarray files (`23andMe`, `AncestryDNA`, `MyHeritage CSV`, `FTDNA`, `WeGene`, `23mofang`, etc.) & `VCF`:** **no reference download is required** — analysis runs 100% offline immediately.
> - **Whole-genome (`CRAM` / `BAM`) files:** on your **first** WGS analysis (Linux, Windows, or Android), the app will automatically download one large reference genome file (**~842 MiB** for GRCh37 or **~755 MiB** for GRCh38) from this repository. This takes a few minutes — **you will see live `%` progress, downloaded MB, and speed (`MB/s`)**; please do not interrupt it. Afterwards it is cached locally and never downloaded again. If this repository is unavailable, the app automatically falls back to UCSC / Ensembl / 8× EBI RefGet.
> - **Pre-download for 100% offline / air-gap WGS testing (built right into the app):** if you prefer **zero internet access** during DNA analysis (behind a firewall, air-gapped, or `unshare -n`), open **Database Update** inside the app *before* selecting your DNA files and click **Download GRCh37** or **Download GRCh38** separately (each checks local file integrity, skips already intact local bundles, resumes interrupted downloads, and automatically falls back from GitHub to fast external mirrors — NCBI / 1000 Genomes / UCSC / Ensembl). Once downloaded, disconnect from the internet and run WGS tests completely offline.
>   - **Platforms already on GRCh38 (`hs38`, ~755 MiB):** `Nebula Genomics / DNA Complete`, `Sequencing.com`, `TellmeGen Ultra (30x WGS)`, `Dante Labs (GRCh38)`, `YSEQ (GRCh38)`, `FamilyTreeDNA Big Y-700`, and modern clinical WGS.
>   - **Platforms on GRCh37 (`hs37`, ~842 MiB):** `MyHeritage WGS` and the remaining / legacy WGS exports (`Dante Labs GRCh37`, `YSEQ GRCh37`, etc.).
> - **Manual pre-installation for Linux & Windows (optional):** you can also download the 3 files manually and place them directly into **`RustDNAauditPortable/references/`**:
>   - **GRCh37 (`hs37`):** [`hs37.fa.gz`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs37.fa.gz), [`hs37.fa.gz.fai`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs37.fa.gz.fai), [`hs37.fa.gz.gzi`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs37.fa.gz.gzi)
>   - **GRCh38 (`hs38`):** [`hs38.fa.gz`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs38.fa.gz), [`hs38.fa.gz.fai`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs38.fa.gz.fai), [`hs38.fa.gz.gzi`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs38.fa.gz.gzi)

### Quick Start

1. **Linux (any x86_64 distro):** Unzip `RustDNAauditPortable_PC_Linux_Windows.zip` (all 12 DBs ready offline immediately) — **or place the single standalone file [`RustDNAaudit_Linux`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Linux) in any empty folder** (it automatically extracts embedded `samtools` and downloads the 12 DBs once). Double-click `RustDNAaudit_Linux` (or run `chmod +x RustDNAaudit_Linux && ./RustDNAaudit_Linux`). Your browser opens automatically and shortcuts with icon are created.
2. **Windows 10/11 (x64):** Unzip into any folder (e.g. `C:\RustDNAauditPortable`) — **or place the single standalone file [`RustDNAaudit_Windows.exe`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Windows.exe) in any empty folder** (it extracts embedded `samtools.exe` and downloads the 12 DBs automatically). Double-click `RustDNAaudit_Windows.exe`. Your browser opens automatically and a Start Menu shortcut **`RustDNA audit Portable`** is created.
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

### Privacy & Offline Verification (Why the Source Code Is Closed)

**RustDNAauditPortable** is built by an independent developer for **free personal, non-commercial use**. The source code is kept closed for practical protection against commercial appropriation: so commercial services cannot silently absorb the algorithms into proprietary cloud products (an independent solo author does not have the resources to monitor violations and litigate across jurisdictions).

Privacy is **technically verifiable rather than based on trust** (full guide in **[PRIVACY.md](PRIVACY.md)**):

1. **Clear network policy:** the *only* optional network usage is downloading/updating public reference databases (**ClinVar**, **AADR**, **YFull**, **Ancestry/Oracle**, etc.) and optional WGS references (**GRCh37** / **GRCh38**) from GitHub Releases (or official public mirrors), plus a silent optional metadata check at startup — all databases & references can be pre-downloaded in **Database Update** or placed manually into `db/` and `references/`. **During DNA analysis:** **0 outgoing requests**, **0 telemetry**, **0 analytics**; the web UI binds strictly to loopback **`127.0.0.1:8787`** (or next free loopback port `8787–8800`).
2. **Local storage only:** all files remain inside the portable folder next to the binary (`db/`, `references/`, `cache/`, `bin/`, `output/`; on **Android 15+**, strictly local device storage). No hidden cloud backups; your raw genome is never transmitted anywhere — deleting local folders erases everything.
3. **How to verify independently:**
   - **Linux:** run with zero external network interfaces via `unshare -r -n sh -c 'ip link set lo up && ./RustDNAaudit_Linux'` (or `firejail --net=none ./RustDNAaudit_Linux`) — analysis runs in full.
   - **Windows:** block outbound traffic for `RustDNAaudit_Windows.exe` in **Windows Defender Firewall** (or run air-gapped / verify via **TCPView** or **Wireshark**).
   - **Android 15+:** enable **Airplane Mode** after downloading databases/references.
   - **Verifiable builds (SHA-256):** verify release binaries against [`SHA256SUMS.txt`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/SHA256SUMS.txt) (`sha256sum -c SHA256SUMS.txt` / `Get-FileHash -Algorithm SHA256`).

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

> **▶ Videotutoriales en YouTube (lista de reproducción oficial — inglés con subtítulos en español y 26 idiomas más, y ruso):** [https://www.youtube.com/playlist?list=PLA4fLmsaAcMk](https://www.youtube.com/playlist?list=PLA4fLmsaAcMk)

### Novedades en v1.3 ([Historial completo](CHANGELOG.md))

- **Problemas corregidos respecto a `v1.1` (`v1.1` y `v1.2` eliminadas):** solucionado el bloqueo de 1–2 horas en `20% — Checking CRAM chr1 baseline depth` (causado por EBI RefGet en 1 flujo a 35–70 KB/s sin progreso), corregida la confusión local entre `GRCh37`/`GRCh38`, actualizadas las bases **NCBI ClinVar** (2026-12-09) para evitar descargas tras extraer el ZIP, y corregidos los accesos directos con icono en Linux y Windows. *(Tanto `v1.1` como la versión intermedia `v1.2` fueron eliminadas de GitHub Releases y sustituidas por completo por `v1.3`.)*
- **Referencias WGS permanentes en GitHub (`hs37.fa.gz` y `hs38.fa.gz`) + respaldo automático:** los genomas de referencia inmutables se alojan una sola vez para todas las versiones futuras en [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references). En el **primer** análisis de un archivo WGS CRAM (Linux, Windows o Android), la app descarga automáticamente el archivo grande (**~842 MiB** para GRCh37 o **~755 MiB** para GRCh38) mostrando el **porcentaje `%`, MB y velocidad (`MB/s`)** en vivo; si el repositorio no está disponible o se cierra, cambia automáticamente a **UCSC `.fa.gz` → Ensembl `.fa.gz` → EBI RefGet 8×** con verificación MD5.
- **Para chips microarrays (`CSV`/`TXT`/`TSV`) y `VCF` NO se descarga ninguna referencia** — se analizan 100 % sin conexión de inmediato.
- **Modo portátil de un solo archivo (Linux y Windows) + control de integridad y descarga previa de referencias:** `samtools` 1.21 viene integrado directamente en [`RustDNAaudit_Linux`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Linux) (~12.1 MiB) y [`RustDNAaudit_Windows.exe`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Windows.exe) (~14.2 MiB). La ventana **Actualizar bases de datos** incluye botones independientes para predescargar **GRCh37** y **GRCh38**, verificación local de integridad sin Internet para las 12 bases y ambas referencias (`SQLite quick_check`, `BGZF EOF`, `NCBI MD5`, `SHA-256`), comprobación previa específica por ejecución (solo solicita o descarga lo necesario para los archivos y módulos elegidos, con modo 100 % sin red), reanudación HTTP `206` con reinicio limpio ante fallos y reemplazo atómico que conserva la base anterior hasta verificar por completo la nueva (Android APK `versionCode=7` con CA Android 14/15 + `PARTIAL_WAKE_LOCK`).
- **Descarga previa para análisis WGS 100 % sin conexión (integrada en la app):** si no confía en mantener el equipo conectado durante el análisis de su ADN, abra **Actualizar bases de datos** *antes* de seleccionar sus archivos y descargue por separado **GRCh37** o **GRCh38** (verifica integridad local, omite descargas si los archivos ya están completos, reanuda descargas interrumpidas y usa GitHub primero con respaldo automático a espejos rápidos — NCBI / 1000 Genomes / UCSC / Ensembl). Luego desconecte Internet por completo (cortafuegos / *air-gap* / `unshare -n`) y ejecute el análisis WGS 100 % offline.
  - **Ya usan GRCh38 (`hs38`, ~755 MiB):** `Nebula Genomics / DNA Complete`, `Sequencing.com`, `TellmeGen Ultra (30x WGS)`, `Dante Labs (GRCh38)`, `YSEQ (GRCh38)`, `FamilyTreeDNA Big Y-700` y WGS clínico moderno.
  - **Usan GRCh37 (`hs37`, ~842 MiB):** `MyHeritage WGS` y el resto / exportaciones WGS anteriores (`Dante Labs GRCh37`, `YSEQ GRCh37`, etc.).
- **Preinstalación manual opcional (Linux y Windows):** también puede descargar los 3 archivos y colocarlos en **`RustDNAauditPortable/references/`**:
  - **GRCh37 (`hs37`):** [`hs37.fa.gz`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs37.fa.gz), [`hs37.fa.gz.fai`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs37.fa.gz.fai), [`hs37.fa.gz.gzi`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs37.fa.gz.gzi)
  - **GRCh38 (`hs38`):** [`hs38.fa.gz`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs38.fa.gz), [`hs38.fa.gz.fai`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs38.fa.gz.fai), [`hs38.fa.gz.gzi`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs38.fa.gz.gzi)

### Descargas e inicio rápido ([Último lanzamiento](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest))

- **Linux x64 y Windows 10/11 x64 — Paquete PC con 12 bases preinstaladas ([`RustDNAauditPortable_PC_Linux_Windows.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_PC_Linux_Windows.zip), ~603 MiB):** ambos ejecutables autónomos, `samtools`, las 12 bases verificadas y los 27 manuales PDF — listo 100 % sin conexión al instante para microarrays y VCF *(las referencias WGS GRCh37/GRCh38 no están incluidas y solo se descargan aparte para CRAM/BAM)*.
- **Un solo archivo portátil (funciona en cualquier carpeta vacía, con `samtools` integrado y descarga automática de bases):** Linux x64 — [`RustDNAaudit_Linux`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Linux) (~12.1 MiB) · Windows x64 — [`RustDNAaudit_Windows.exe`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Windows.exe) (~14.2 MiB).
- **Android 15+ ([`RustDNAauditPortable_Android15_arm64-v8a.apk`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_Android15_arm64-v8a.apk), ~14.0 MiB):** paquete ligero con motor CRAM nativo (`libsamtools.so`); descarga las 12 bases una vez al inicio y luego funciona 100 % sin conexión.
- **Referencias WGS manuales opcionales (GRCh37 / GRCh38):** [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) → colocar en **`RustDNAauditPortable/references/`**.
- **Nota sobre tiempos de carga y análisis:** la descarga inicial de las 12 bases en Android (~650 MB) puede tardar — **no la interrumpa**. Al analizar un genoma completo (**CRAM / BAM**) por primera vez, se descargará un archivo de referencia grande (~755–842 MiB) mostrando su **`%` de progreso**; para chips normales no se requiere descarga adicional.
- **Funciones científicas y clínicas (v1.3):** detección de mutaciones privadas de mtDNA y candidatos a nuevas subramas en YFull MTree; auditoría del cromosoma X (`chrX`, 1000 Genomes Phase 3) y análisis cruzado cromosomas sexuales × autosomas (efecto de punto medio F1 y desconvolución parental); **perfil sanguíneo completo de 12 sistemas ISBT** (`ABO` con 5 marcadores B del exón 7 + `c.261delG`, `RHD` en 4 pasos, **factor Kell `K/k`, `Kp`, `Js`**, `RhCE`, `Kidd`, `Duffy`, `MNS`, `Lutheran`, `Diego`, `Colton`, `Dombrock`, `Secretor FUT2` y `Lewis FUT3`); y **cribado ClinVar P/LP y oncología directo en CRAM** (en paralelo sobre ~4,6 M de registros, también en modo CRAM puro e híbrido, con filtro `Q>=13/15` y distinción `OK_LOW_DP_DROPOUT`).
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

### Privacidad y verificación sin conexión (por qué el código fuente es cerrado)

**RustDNAauditPortable** ha sido creado por un autor independiente para **uso personal gratuito y no comercial**. El código fuente permanece cerrado como protección práctica frente a la apropiación comercial: para impedir que servicios comerciales incorporen silenciosamente los algoritmos en sus productos propietarios en la nube (un desarrollador independiente no dispone de recursos para rastrear infracciones ni litigar en distintas jurisdicciones).

La privacidad se **verifica técnicamente y no «bajo palabra»** (guía completa en **[PRIVACY.md](PRIVACY.md#español)**):

1. **Política de red clara:** la *única* actividad opcional con Internet es descargar/actualizar bases científicas públicas (**ClinVar**, **AADR**, **YFull**, **Ancestry/Oracle**, etc.) y referencias WGS opcionales (**GRCh37** / **GRCh38**) desde GitHub Releases (o espejos públicos), además de una comprobación ligera opcional al iniciar; todo puede descargarse previamente en **Actualizar bases de datos** o colocarse manualmente en `db/` y `references/`. **Durante el análisis:** **0 peticiones salientes**, **0 telemetría**, **0 analítica**; la interfaz web escucha estrictamente en **`127.0.0.1:8787`** (loopback local).
2. **Almacenamiento estrictamente local:** todos los archivos se guardan junto al ejecutable (`db/`, `references/`, `cache/`, `bin/`, `output/`; en **Android 15+**, solo en el almacenamiento local del dispositivo). Sin copias ocultas en la nube; borrar las carpetas locales elimina todos los datos por completo.
3. **Cómo verificarlo por su cuenta:**
   - **Linux:** `unshare -r -n sh -c 'ip link set lo up && ./RustDNAaudit_Linux'` (o `firejail --net=none ./RustDNAaudit_Linux`) — sin más interfaz que `127.0.0.1`, el análisis funciona al 100 %.
   - **Windows:** regla de bloqueo saliente para `RustDNAaudit_Windows.exe` en **Windows Defender Firewall** (o ejecución *air-gap* / comprobación con **TCPView** o **Wireshark**).
   - **Android 15+:** activar el **Modo Avión** tras descargar las bases/referencias.
   - **Compilaciones verificables (SHA-256):** compruebe los binarios con [`SHA256SUMS.txt`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/SHA256SUMS.txt).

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

> **▶ Видео-руководства на YouTube (плейлист RustDNAauditPortable — RU и EN с субтитрами на всех 27 языках):** [https://www.youtube.com/playlist?list=PLA4fLmsaAcMk](https://www.youtube.com/playlist?list=PLA4fLmsaAcMk)

### Что изменилось в v1.3 ([Полная история версий](CHANGELOG.md))

- **Исправлены проблемы `v1.1` (релизы `v1.1` и `v1.2` удалены):** устранено зависание на 1–2 часа на `20% — Checking CRAM chr1 baseline depth` (из-за однопоточного EBI RefGet на 35–70 КБ/с без индикации загрузки), устранена путаница локальных сборок `GRCh37`/`GRCh38`, обновлены встроенные базы **NCBI ClinVar** (от 9 декабря 2026), чтобы после распаковки PC-архива базы не скачивались заново, и исправлены ярлыки с иконкой на Linux и Windows. *(Оба предыдущих релиза `v1.1` и `v1.2` полностью удалены из GitHub Releases и заменены на `v1.3`.)*
- **Постоянное хранилище референсов в проекте (`hs37.fa.gz` и `hs38.fa.gz`) + авторезерв:** неизменяемые проиндексированные референс-геномы GRCh37 и GRCh38 выложены **один раз для всех будущих релизов** на [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references). При первом анализе полногеномного CRAM (Linux, Windows и Android) программа сама один раз скачает нужный референс с нашего проекта с отображением **`%`, МБ и скорости (`MB/s`)**, а если проект недоступен/закрыт — автоматически перейдёт на резервные зеркала **UCSC `.fa.gz` → Ensembl `.fa.gz` → 8-поточный EBI RefGet** с проверкой MD5.
- **Для обычных файлов микрочипов (`CSV`/`TXT`/`TSV`) и `VCF` загрузка референсов НЕ требуется** — всё работает 100 % офлайн сразу.
- **Полноценная работа одним файлом в любой пустой папке (Linux и Windows):** статический `samtools` 1.21 теперь вшит прямо внутрь [`RustDNAaudit_Linux`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Linux) (~12.1 MiB) и [`RustDNAaudit_Windows.exe`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Windows.exe) (~14.2 MiB), а резервный движок `noodles` также умеет сам скачивать референсы. Можно положить **один-единственный файл программы в пустую папку** (без папок `bin/` и `db/`) — программа сама извлечёт `samtools`, скачает все 12 баз данных и при анализе CRAM автоматически загрузит референс.
- **Надёжная загрузка, проверка целостности офлайн и адресная предполётная проверка:** в окне **«Обновление баз данных»** добавлены отдельные кнопки предзагрузки **GRCh37** и **GRCh38** (GitHub → быстрые зеркала; пропуск целых файлов и докачка неполных). Перед запуском теста программа локально без интернета (~20 мс) проверяет целостность всех 12 БД и референсов (`SQLite quick_check`, `BGZF EOF`, `VCF/JSON/TSV`, `Content-Length`) и запрашивает разрешение на докачку **только тех файлов, которых не хватает именно для выбранных вами тестов и файлов** (если всё нужное уже есть — предупреждений нет; при отказе анализ идёт строго без сети с предупреждением). Все загрузки поддерживают докачку по HTTP `Range` (`206`) с автоперекачиванием при сбое, сверку `SHA-256` и `NCBI MD5`, а старая рабочая база никогда не удаляется, пока новая не скачается и не пройдёт все проверки. Android APK (`versionCode=7`) поддерживает CA Android 14/15 и `PARTIAL_WAKE_LOCK`.
- **ПК-архив с предзагруженными базами (~603 MiB):** оба самодостаточных PC-бинарника, `samtools`, все 12 проверенных баз данных и 27 PDF-руководств — работает офлайн сразу для микрочипов и VCF *(WGS-референсы GRCh37/GRCh38 в ZIP не включены и при необходимости докачиваются отдельно только для CRAM/BAM)*.

### Скачивание и быстрый старт ([Последний релиз](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest))

- **Linux x64 и Windows 10/11 x64 — ПК-архив с 12 предзагруженными базами ([`RustDNAauditPortable_PC_Linux_Windows.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_PC_Linux_Windows.zip), ~603 MiB):** оба самодостаточных бинарника (`RustDNAaudit_Linux` и `RustDNAaudit_Windows.exe`), `samtools`, все 12 свежих баз данных и 27 PDF-руководств — работает 100 % офлайн сразу после распаковки для микрочипов и VCF *(WGS-референсы GRCh37/GRCh38 скачиваются отдельно только при анализе CRAM/BAM)*.
- **Работа одним файлом в пустой папке (тонкий клиент со встроенным `samtools` — сам скачает 12 баз при первом запуске):** Linux x64 — [`RustDNAaudit_Linux`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Linux) (~12.1 MiB) · Windows 10/11 x64 — [`RustDNAaudit_Windows.exe`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Windows.exe) (~14.2 MiB).
- **Android 15+ ([`RustDNAauditPortable_Android15_arm64-v8a.apk`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_Android15_arm64-v8a.apk), ~14.0 MiB):** компактный APK (`dev.rustvibecoder.dnaaudit`) со встроенным нативным CRAM-движком (`libsamtools.so`); скачивает 12 баз один раз при первом запуске, далее работает 100 % офлайн.
- **Важно о загрузке при первом анализе полного генома (CRAM / BAM):**
  - Для обычных файлов микрочипов загрузка референса **не требуется**.
  - При **первом** запуске анализа полногеномного файла (**CRAM / BAM**) будет автоматически скачан большой файл референс-генома (**~842 MiB** для GRCh37 или **~755 MiB** для GRCh38) — это займёт некоторое время, **в интерфейсе будет виден живой `%` его загрузки, объём и скорость (`MB/s`)**, не прерывайте процесс. После загрузки файл остаётся локально и больше не скачивается. (На Android первичная загрузка 12 баз ~650 МБ тоже требует времени — не закрывайте приложение.)
- **Предварительная загрузка референсов до запуска полногеномных тестов (для 100 % офлайн-режима без интернета):** если вы не доверяете работе с сетью при анализе своих ДНК-данных, откройте окно **«Обновление баз данных»** *до* выбора файлов ДНК и отдельно нажмите **«Скачать GRCh37»** или **«Скачать GRCh38»** (программа проверяет целостность локальных файлов, пропускает уже скачанный полный набор, докачивает неполные загрузки и сначала качает с GitHub, а при недоступности — с быстрых зеркал NCBI / 1000 Genomes / UCSC / Ensembl). После этого можно полностью отключить интернет (фаервол / *air-gap* / `unshare -n`) и прогнать полногеномный анализ полностью автономно.
  - **Площадки уже на GRCh38 (`hs38`, ~755 MiB):** `Nebula Genomics / DNA Complete`, `Sequencing.com`, `TellmeGen Ultra (30x WGS)`, `Dante Labs (GRCh38)`, `YSEQ (GRCh38)`, `FamilyTreeDNA Big Y-700` и современные клинические WGS.
  - **Площадки на GRCh37 (`hs37`, ~842 MiB):** `MyHeritage WGS` и остальные / более ранние WGS-выгрузки (`Dante Labs GRCh37`, `YSEQ GRCh37` и др.).
- **Ручная предзагрузка (по желанию, Linux и Windows):** при желании те же 3 файла можно скачать вручную со страницы [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) и положить в **`RustDNAauditPortable/references/`**:
  - **GRCh37 (`hs37`):** [`hs37.fa.gz`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs37.fa.gz), [`hs37.fa.gz.fai`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs37.fa.gz.fai), [`hs37.fa.gz.gzi`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs37.fa.gz.gzi)
  - **GRCh38 (`hs38`):** [`hs38.fa.gz`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs38.fa.gz), [`hs38.fa.gz.fai`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs38.fa.gz.fai), [`hs38.fa.gz.gzi`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs38.fa.gz.gzi)
- **Расширенные научные и клинические возможности (v1.3):**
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

### Приватность и офлайн-проверка (почему исходный код закрыт)

**RustDNAauditPortable** создана независимым автором для **бесплатного личного (некоммерческого) использования**. Исходный код закрыт ради практической защиты от коммерческого заимствования: чтобы коммерческие сервисы не могли молча забрать алгоритмы в свои закрытые облачные продукты (у автора-одиночки нет ресурсов отслеживать нарушения и судиться в разных юрисдикциях).

Приватность **проверяется технически, а не «на слово»** (подробная инструкция — в **[PRIVACY.md](PRIVACY.md#русский)**):

1. **Чёткая сетевая политика:** *единственный* момент с сетью — опциональная загрузка/обновление публичных справочных баз (**ClinVar**, **AADR**, **YFull**, **Ancestry/Oracle** и др.) и WGS-референсов (**GRCh37** / **GRCh38**) с GitHub Releases (или официальных зеркал), плюс опциональная тихая проверка подписанных метаданных при старте; всё можно заранее скачать в окне **«Обновление баз данных»** или вручную положить в `db/` и `references/`. **Во время анализа:** **0 исходящих запросов**, **0 телеметрии**, **0 аналитики**; веб-интерфейс слушает строго **`127.0.0.1:8787`** (только локальный loopback).
2. **Только локальное хранение:** все файлы лежат рядом с бинарником (`db/`, `references/`, `cache/`, `bin/`, `output/`; на **Android 15+** — только в локальном хранилище устройства). Программа не создаёт скрытых облачных бэкапов и никуда не отправляет сырой геном — удаление локальных папок полностью стирает данные.
3. **Как проверить самостоятельно:**
   - **Linux:** запуск в изолированном сетевом пространстве `unshare -r -n sh -c 'ip link set lo up && ./RustDNAaudit_Linux'` (или `firejail --net=none ./RustDNAaudit_Linux`) — кроме `127.0.0.1` сети нет вообще, анализ работает полностью.
   - **Windows:** правило блокировки исходящего трафика для `RustDNAaudit_Windows.exe` в **Windows Defender Firewall** (или запуск в *air-gap* / проверка через **TCPView** или **Wireshark**).
   - **Android 15+:** работа в **Авиарежиме (Airplane Mode)** после загрузки баз/референсов.
   - **Проверяемость сборок (SHA-256):** контрольные суммы всех файлов релиза публикуются в [`SHA256SUMS.txt`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/SHA256SUMS.txt) (`sha256sum -c SHA256SUMS.txt` / `Get-FileHash -Algorithm SHA256`).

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

> **▶ 官方 YouTube 视频指南播放列表（英语配音含简体中文在内的 27 种语言字幕，以及俄语版）：** [https://www.youtube.com/playlist?list=PLA4fLmsaAcMk](https://www.youtube.com/playlist?list=PLA4fLmsaAcMk)

### v1.3 更新日志（[完整版本记录](CHANGELOG.md)）

- **修复 `v1.1` 关键问题（`v1.1` 与 `v1.2` 均已移除）：** 彻底解决 CRAM 卡在 `20% — Checking CRAM chr1 baseline depth` 长达 1–2 小时的问题（旧版单线程 EBI RefGet 仅 35–70 KB/s 且无进度提示），修复 `GRCh37`/`GRCh38` 本地参考基因组误回退，同步内置最新 **NCBI ClinVar**（2026-12-09）避免解压后重新下载，并修复 Linux/Windows 桌面与应用菜单快捷方式图标。*（早期版本 `v1.1` 与过渡版本 `v1.2` 均已从 GitHub Releases 移除并由 `v1.3` 全面替代。）*
- **项目永久托管全基因组参考文件（`hs37.fa.gz` 与 `hs38.fa.gz`）+ 自动回退：** 不可变的预索引参考基因组已一次性托管在 [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) 供所有未来版本共享。首次分析全基因组 CRAM（Linux、Windows、Android）时自动一次性高速下载并实时显示 **下载百分比 `%`、MB 与速度（`MB/s`）**；若本项目不可用或关闭，则自动回退到 **UCSC `.fa.gz` → Ensembl `.fa.gz` → 8 线程 EBI RefGet** 并校验 MD5。
- **普通芯片（`23andMe`、`WeGene`、`23mofang` 等）与 `VCF` 无需下载参考基因组**，解压即可 100% 离线分析。
- **真正的单文件绿色便携模式（Linux / Windows）：** 静态 `samtools` 1.21 已直接内嵌在 [`RustDNAaudit_Linux`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Linux)（约 12.1 MiB）与 [`RustDNAaudit_Windows.exe`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Windows.exe)（约 14.2 MiB）中（备用 `noodles` 也支持自动下载参考基因组）。只需将 **单个文件放入任意空文件夹** 即可运行，程序会自动释放 `samtools`、首次下载 12 个数据库并在需要时下载 CRAM 参考基因组。
- **Android 与受限网络稳定下载、参考基因组预下载与离线完整性校验：** `Ancestry Calculators`（55 文件）与 `Oracle Sheets`（37 文件）通过 `raw.githubusercontent.com` 断点续传；**「更新数据库」** 窗口新增 **GRCh37 / GRCh38** 独立预下载按钮（优先 GitHub，失败自动切换高速镜像），支持全部 12 个数据库与双参考基因组的快速离线完整性校验（`SQLite quick_check`、`BGZF EOF`、`NCBI MD5`、`SHA-256`）、按本次所选文件与检测模块的精准运行前检查（已齐备则零弹窗直接运行，缺少时仅按需询问下载或严格零联网离线运行）、HTTP `Range`（`206`）断点续传与失败自动重下，以及新文件校验通过前绝不删除旧数据库的原子替换保护；Android APK（`versionCode=7`）新增 Android 14/15 CA 支持与 `PARTIAL_WAKE_LOCK`。
- **含 12 个预装数据库的 PC 压缩包（约 603 MiB）：** 内置双平台独立程序、`samtools`、全部 12 个已校验数据库与 27 份 PDF 指南——解压即可对芯片与 VCF 100% 离线使用*（不包含体积较大的 GRCh37/GRCh38 全基因组参考序列，仅分析 CRAM/BAM 时单独下载）*。

### 下载与快速开始（[最新正式版](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest)）

- **Linux x64 与 Windows 10/11 x64 — 含预装数据库的 PC 压缩包（[`RustDNAauditPortable_PC_Linux_Windows.zip`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_PC_Linux_Windows.zip)，约 603 MiB）：** 解压即可对基因芯片与 VCF 完全离线运行，内置双平台程序、`samtools`、全部 12 个数据库（含 ClinVar 2026-12-09）与 27 种语言 PDF 指南*（全基因组 CRAM/BAM 参考序列 GRCh37/GRCh38 需按需单独下载）*。
- **单文件便携版（放入任意空文件夹即可运行，内置 `samtools` 并自动下载 12 个数据库）：** Linux x64 — [`RustDNAaudit_Linux`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Linux)（约 12.1 MiB）· Windows 10/11 x64 — [`RustDNAaudit_Windows.exe`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAaudit_Windows.exe)（约 14.2 MiB）。
- **Android 15+（[`RustDNAauditPortable_Android15_arm64-v8a.apk`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/RustDNAauditPortable_Android15_arm64-v8a.apk)，约 14.0 MiB）：** 轻量化独立安装包，内置原生 `libsamtools.so`，首次启动下载 12 个数据库后即可 100% 离线使用。
- **关于下载与处理时长的重要提示：** 普通基因芯片无需下载参考基因组；首次分析全基因组 **CRAM / BAM** 文件时，程序会自动下载较大的参考基因组文件（GRCh37 约 **842 MiB**，GRCh38 约 **755 MiB**），界面会实时显示 **下载百分比 `%` 与速度**，请耐心等待不要中断（完成后永久离线缓存）。Android 首次下载 12 个数据库（约 650 MB）也请勿中断。
- **提前在程序内预下载参考基因组（适合彻底断网运行全基因组检测）：** 如您担心数据联网隐私，可在选择 DNA 文件 **之前** 打开程序内的 **「更新数据库」** 窗口，分别按需点击 **「下载 GRCh37」** 或 **「下载 GRCh38」**（优先从 GitHub 下载，失败时自动切换高速镜像 NCBI / 1000 Genomes / UCSC / Ensembl；已完整校验的本地文件自动跳过，未完成下载支持断点续传）。下载完成后即可彻底断开网络（防火墙 / *air-gap* / `unshare -n`），100% 离线运行全基因组分析。
  - **已采用 GRCh38（`hs38`，约 755 MiB）的平台：** `Nebula Genomics / DNA Complete`、`Sequencing.com`、`TellmeGen Ultra (30x WGS)`、`Dante Labs (GRCh38)`、`YSEQ (GRCh38)`、`FamilyTreeDNA Big Y-700` 及现代临床全基因组测序。
  - **采用 GRCh37（`hs37`，约 842 MiB）的平台：** `MyHeritage WGS` 及其他/早期全基因组导出（旧版 `Dante Labs`、`YSEQ` 等）。
- **Linux / Windows 手动预置参考基因组（可选）：** 也可从 [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) 手动下载对应 3 个文件放入 **`RustDNAauditPortable/references/`** 目录：
  - **GRCh37：** [`hs37.fa.gz`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs37.fa.gz)、[`hs37.fa.gz.fai`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs37.fa.gz.fai)、[`hs37.fa.gz.gzi`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs37.fa.gz.gzi)
  - **GRCh38：** [`hs38.fa.gz`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs38.fa.gz)、[`hs38.fa.gz.fai`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs38.fa.gz.fai)、[`hs38.fa.gz.gzi`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/download/references/hs38.fa.gz.gzi)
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

### 隐私保护与离线自检（为何保持闭源）

**RustDNAauditPortable** 由独立开发者打造，面向 **个人免费（非商业）使用**。源代码保持闭源是出于防止商业挪用的现实考量：避免商业服务将算法悄悄整合进其闭源云端产品中（独立个人开发者没有精力跨法域追踪侵权并提起诉讼）。

隐私保护 **可以通过技术手段独立验证，而非仅靠口头承诺**（完整指南见 **[PRIVACY.md](PRIVACY.md#简体中文)**）：

1. **明确的网络策略：** *唯一* 可选联网场景是从 GitHub Releases（或官方公开镜像）下载/更新公开科学数据库（**ClinVar**、**AADR**、**YFull**、**Ancestry/Oracle** 等）及可选全基因组参考序列（**GRCh37** / **GRCh38**），以及启动时可选的轻量签名元数据检查；所有文件均可提前在 **「更新数据库」** 窗口预下载或手动放入 `db/` 与 `references/`。**分析期间：** **0 对外请求**、**0 遥测**、**0 行为统计**；Web 界面严格仅监听本地回环 **`127.0.0.1:8787`**。
2. **纯本地存储：** 所有文件均存放在可执行文件同级目录（`db/`、`references/`、`cache/`、`bin/`、`output/`；**Android 15+** 仅保存在设备本地存储）。无隐藏云备份，绝不上传原始基因数据，删除本地目录即可彻底清除。
3. **如何自行独立验证：**
   - **Linux：** 在无外网命名空间中运行 `unshare -r -n sh -c 'ip link set lo up && ./RustDNAaudit_Linux'`（或 `firejail --net=none ./RustDNAaudit_Linux`），除 `127.0.0.1` 外完全无网络，分析可完整运行。
   - **Windows：** 在 **Windows Defender 防火墙** 中为 `RustDNAaudit_Windows.exe` 添加出站阻止规则（或在 *air-gap* 物理隔离环境运行 / 用 **TCPView** 或 **Wireshark** 检查）。
   - **Android 15+：** 下载完数据库/参考基因组后开启 **飞行模式（Airplane Mode）** 即可全流程离线分析。
   - **构建可校验（SHA-256）：** 每次发布均提供 [`SHA256SUMS.txt`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/SHA256SUMS.txt) 供核对文件哈希值。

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
