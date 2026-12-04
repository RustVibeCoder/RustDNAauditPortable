<p align="center">
  <img src="assets/logo.png" alt="RustDNAauditPortable Logo" width="110" />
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
  <a href="https://github.com/RustVibeCoder/RustDNAauditPortable/discussions"><strong>Comments &amp; Discussions</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustDNAauditPortable/issues"><strong>Report a Problem</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/v1.1"><strong>Download v1.1</strong></a>
</p>

---

<a id="english"></a>

## English

**RustDNAauditPortable** is a fast, self-contained Rust application that analyzes your raw DNA data **100% locally** on your computer or smartphone — supporting microarray exports (`CSV`, `TXT`, `TSV`), `VCF`, and whole-genome sequencing (`CRAM` / `BAM`, automatically unpacking `.zip`, `.gz`, `.tar.gz`, and `.bz2` archives).

Your raw DNA files, name, and personal genetic results **never leave your device**. All 25 genealogical and medical screening modules run locally against 12 Ed25519-verified offline reference databases, producing a clean structured dataset (`DNA_Audit_Data_Source.md`) plus tailored prompts for deep AI interpretation, medical PDF generation, slide decks, and audio podcasts.

<p align="center">
  <img src="assets/webui_en.png" alt="RustDNAauditPortable Web Interface" width="880" />
</p>

### Key Features

- **100% Private & Offline-Capable:** Zero external uploads of your genome. On PC all 12 local databases are pre-bundled; on Android they download once and work offline afterward.
- **25 Built-In Analysis Modules:**
  - **Origin & Genealogy (6 modules):** Paternal Y-DNA Lineage (ISOGG / Y-Chromosome), Maternal mtDNA Lineage (PhyloTree), Ancient Ancestral Components (Admixture), Archaeological Cultures & Ancient Migrations, Regional Genetic Models (G25 / Global Coordinates), and Modern Ethnic Composition.
  - **Medicine & Health (19 modules):** Blood Group & Extended Systems (ABO, Rh, Kell, Duffy, Kidd, MNS, Lutheran, Diego, Colton), Quality Control (QC) & Artifact Filtering, ClinVar Pathogenic / Likely Pathogenic Screening, Hereditary Diseases & Family Planning (Carrier / Partner Check), Hereditary Oncology & Cancer Risk Genes, ACMG SF v3.2 Secondary Findings, Allergies / Drug Hypersensitivity & Autoimmune, Pharmacogenetics (CPIC / PharmGKB) & Thrombophilia, Cardiometabolic (APOE, Lipids, Blood Pressure), Diabetes (T2D + T1D/LADA) & Weight Control, Joints / Urate / Gout & Iron Metabolism, Nutrigenetics / Immunity & Neuro/Sport, Neurological & Psychiatric Diseases, Vision & All Types of Color Blindness, Gastrointestinal (GI) & Liver, Musculoskeletal System, Reproductive System & Hormones, Respiratory System (Lungs, Asthma, COPD), and Hereditary Immunity & Lymphatic System.
- **Hybrid 2-File Cross-Check:** Optionally select a second DNA file (for example, combining a microarray file with a second lab or WGS CRAM/BAM) to cross-verify SNPs and automatically fill in chromosomes omitted by one platform.
- **Smart Language Detection (`Default` + 27 Languages):** Defaults to your browser's language automatically. If your browser language is not among the 27 UI languages, the interface displays in English while AI prompts automatically request reports in your browser's language.
- **Pre-Run Database Integrity Guard:** Checks all 12 Ed25519-verified databases before starting; automatically downloads them if none are present, or offers **Download** / **Test without them** if any are missing.

### Downloads ([Release v1.1](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/v1.1))

| Platform | File | Notes |
| --- | --- | --- |
| **Linux x64 & Windows 10/11 x64** | `RustDNAauditPortable_v1.1_PC_Linux_Windows.zip` | Portable archive with both PC binaries (`RustDNAaudit_Linux` and `RustDNAaudit_Windows.exe`) and all 12 reference databases pre-bundled. |
| **Android 15+ (arm64-v8a)** | `RustDNAauditPortable_v1.1_Android15_arm64-v8a.apk` | Lightweight standalone APK without bundled databases; downloads databases once on first launch, then runs 100% offline. |

### Quick Start

1. **Linux (any x86_64 distro):** Unzip `RustDNAauditPortable_v1.1_PC_Linux_Windows.zip` and double-click `RustDNAaudit_Linux` (or run `chmod +x RustDNAaudit_Linux && ./RustDNAaudit_Linux`). Your browser opens automatically and an app-menu shortcut **`RustDNA audit Portable`** is created.
2. **Windows 10/11 (x64):** Unzip into any folder (e.g. `C:\RustDNAauditPortable`) and double-click `RustDNAaudit_Windows.exe`. Your browser opens automatically and a Start Menu shortcut **`RustDNA audit Portable`** is created.
3. **Android 15+ (arm64-v8a):** Install `RustDNAauditPortable_v1.1_Android15_arm64-v8a.apk`, open **`RustDNA audit Portable`**, tap **Database Update** once (or start a test to trigger automatic download), and choose your DNA file(s). Results default to `Documents/RustDNAauditPortable` (customizable via **Browse...**).

### Output Files, Medical Report for Doctors & Two-Source AI / NotebookLM Workflow

After analysis finishes, a timestamped folder `<Nickname>_<YYYY-MM-DD_HH-MM-SS>/` is created containing all files already unpacked (plus an identical backup `.zip` archive):

- `DNA_Audit_Data_Source.md` — **Source #1 (Raw Ground Truth):** exact genotypes, rsIDs, haplogroups, ancestry metrics, and clinical tables computed locally without speculation.
- `01_Prompt_Medical_Specialist_PDF.txt` — **Medical Report PDF for Doctors & Specialists:** tailored clinical prompt (generated when Medicine modules are enabled). Optional First/Last Name and Date of Birth are placed **only** inside this prompt — never in `DNA_Audit_Data_Source.md`.
- `02_Prompt_Full_DNA_Guide_MD.txt` — prompt for generating your comprehensive, plain-language full DNA report (`.md`).
- `03_Prompt_NotebookLM_Presentation.txt` — prompt for a 24–30 slide visual presentation in NotebookLM.
- `04_Prompt_NotebookLM_Audio_Podcast.txt` — prompt for an engaging 16–22 minute audio podcast in NotebookLM.
- `logo.png` — project emblem for slides and visual styling.

#### Step-by-Step AI Report Creation

1. **Step A — Clinical Medical Report PDF for Doctors & Specialists (when Medicine is enabled):**
   Open Gemini, ChatGPT, or Claude, attach `DNA_Audit_Data_Source.md`, and paste the full text of `01_Prompt_Medical_Specialist_PDF.txt`. The AI performs deep clinical verification across current databases (ClinVar, CPIC/PharmGKB, ACMG SF v3.2, extended blood groups, carrier screening, pharmacogenetics, hereditary oncology, and 19 organ/system panels) and produces a **structured clinical PDF report written in medical terminology specifically for doctors and healthcare specialists**.
2. **Step B — Full Plain-Language DNA Report (`.md` + optional PDF):**
   In a new AI chat, attach `DNA_Audit_Data_Source.md` and paste `02_Prompt_Full_DNA_Guide_MD.txt`. Download and save the comprehensive `.md` report the AI produces — **this file becomes your Source #2**.
3. **Step C — Visual Presentation & Audio Podcast in [Google NotebookLM](https://notebooklm.google.com) (or Any Other AI Platform):**
   Upload **BOTH `.md` files together** as paired sources (plus `logo.png`), then apply `03_Prompt_NotebookLM_Presentation.txt` (24–30 slides) and `04_Prompt_NotebookLM_Audio_Podcast.txt` (16–22 min audio podcast):
   - **Source #1 (`DNA_Audit_Data_Source.md`):** supplies exact, verified raw numbers, SNPs, genotypes, and tables — preventing hallucinations.
   - **Source #2 (your Step-B Full AI DNA Report `.md`):** supplies verified scientific research, plain-language explanations, historical narrative, and practical context.

> **Why Both Sources Matter:** Combining **Source #1 (`DNA_Audit_Data_Source.md`) + Source #2 (your generated Full AI DNA Report `.md`)** gives NotebookLM — or any other AI platform you use for Q&A, slides, or podcasts — both exact raw measurements and rich human-readable interpretation, delivering far higher accuracy and depth than either file alone.

### Comments, Feedback & Bug Reports

Have a question, suggestion, or comment, or encountered a problem with the program?
- **Comments, reviews & questions:** [GitHub Discussions](https://github.com/RustVibeCoder/RustDNAauditPortable/discussions)
- **Report a bug or technical issue:** [GitHub Issues](https://github.com/RustVibeCoder/RustDNAauditPortable/issues)

### Supported DNA Testing Platforms

RustDNAauditPortable directly supports raw DNA exports from **12 major consumer & WGS platforms** (microarrays `CSV`/`TXT`/`TSV`, `VCF`/`gVCF`, and `CRAM`/`BAM`):

- **MyHeritage** | **23andMe** | **AncestryDNA** | **FamilyTreeDNA** (Family Finder, Y-STR, Big Y-700, mtDNA) | **Living DNA** | **Genotek** | **TellmeGen** (Chip & Ultra 30x WGS) | **WeGene / Atlas** | **Nebula Genomics / DNA Complete** | **Dante Labs** | **Sequencing.com** | **YSEQ**

> **Important Note on Raw DNA Data Truncation Across Platforms:**
> Not all DNA testing platforms export complete genetic data. Standard microarray chips read only **~0.02%–0.1%** of the genome (missing indels, CNV/SV, and rare variants), and several platforms actively strip or separate sex chromosomes and mtDNA — for example, **MyHeritage's** 2025–2026 2x low-pass WGS CSV exports contain autosomes `chr1–22` only and its Oct 2026 CRAM file strips **Y-DNA and mtDNA** reads; **AncestryDNA** encodes chromosomes numerically (`23–26`) without filtering Y-SNPs in women; **Living DNA** and **FamilyTreeDNA** split autosomal+X, Y, and mtDNA across separate downloads or products.
> **For the complete breakdown, 12-platform comparison matrix, WGS file format guide (`FASTQ` / `BAM` / `CRAM` / `gVCF` / `VCF`), and local backup recommendations, please read Chapter 8 in your User Guide PDF below.**

*Disclaimer: All analysis outputs are strictly informational and educational. They are not medically accurate, do not constitute a medical diagnosis, and carry no legal liability. Always confirm any medical findings through certified clinical testing and a qualified physician.*

---

<a id="español"></a>

## Español

**RustDNAauditPortable** es una aplicación portátil y rápida escrita en Rust que analiza sus archivos brutos de ADN **100 % en local** en su ordenador o teléfono móvil — compatible con microarrays (`CSV`, `TXT`, `TSV`), `VCF` y secuenciación de genoma completo WGS (`CRAM` / `BAM`, descomprimiendo automáticamente `.zip`, `.gz`, `.tar.gz` y `.bz2`).

Sus datos de ADN y su información personal **nunca salen de su dispositivo**. Los 25 módulos genealógicos y médicos (6 de Origen + 19 de Medicina y Salud) se ejecutan localmente con 12 bases de datos de referencia verificadas mediante firma criptográfica Ed25519 y generan un archivo estructurado (`DNA_Audit_Data_Source.md`) junto con prompts listos para interpretación profunda con IA.

### Descargas e inicio rápido ([Release v1.1](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/v1.1))

- **Linux x64 y Windows 10/11 x64 (`RustDNAauditPortable_v1.1_PC_Linux_Windows.zip`):** archivo portátil con ambos ejecutables (`RustDNAaudit_Linux` y `RustDNAaudit_Windows.exe`) y las 12 bases de datos ya incluidas. Descomprima y abra el ejecutable; la interfaz web se abre automáticamente en su navegador y crea el acceso directo **`RustDNA audit Portable`**.
- **Android 15+ (`RustDNAauditPortable_v1.1_Android15_arm64-v8a.apk`):** paquete ligero sin bases integradas. En el primer inicio pulse **Actualización de bases de datos** una sola vez (o inicie un análisis para descargarlas automáticamente); después funciona 100 % sin conexión. La carpeta de salida predeterminada es `Documents/RustDNAauditPortable` (modificable).
- **Detección inteligente de idioma:** el valor inicial `Default` adopta el idioma del navegador automáticamente (27 idiomas de interfaz y prompts en cualquier idioma del navegador).

### Informes con IA: Informe médico para médicos y especialistas + flujo de 2 fuentes para NotebookLM

Tras el análisis, se crea la carpeta `<Apodo>_<AAAA-MM-DD_HH-MM-SS>/` con todos los archivos ya descomprimidos (más una copia `.zip`):

1. **Paso A — Informe médico PDF para médicos y especialistas (`01_Prompt_Medical_Specialist_PDF.txt`):** si activó módulos de Medicina, adjunte `DNA_Audit_Data_Source.md` en Gemini, ChatGPT o Claude y pegue el texto de `01_Prompt_Medical_Specialist_PDF.txt`. La IA verifica los hallazgos con bases clínicas actuales (ClinVar, CPIC/PharmGKB, ACMG SF v3.2, grupos sanguíneos, estado de portador, farmacogenética, oncología hereditaria y 19 paneles clínicos) y redacta un **informe clínico estructurado en PDF dirigido específicamente a médicos y especialistas**. Los datos opcionales (Nombre, Apellidos y Fecha de nacimiento) se incluyen **únicamente** en este prompt médico y nunca en `DNA_Audit_Data_Source.md`.
2. **Paso B — Informe completo de ADN en lenguaje claro (`.md` — su Fuente n.º 2):** en un nuevo chat de IA, adjunte `DNA_Audit_Data_Source.md` (**Fuente n.º 1**, datos exactos y genotipos sin alucinaciones) y envíe `02_Prompt_Full_DNA_Guide_MD.txt`. **Guarde el archivo `.md` completo que genera la IA.**
3. **Paso C — Subir AMBAS fuentes juntas a [Google NotebookLM](https://notebooklm.google.com) o a cualquier otra plataforma de IA:** cargue **tanto `DNA_Audit_Data_Source.md` (Fuente n.º 1) como el informe completo de IA `.md` del Paso B (Fuente n.º 2)** junto con `logo.png`.
   - La **Fuente n.º 1** garantiza precisión numérica y genética exacta.
   - La **Fuente n.º 2** aporta contexto científico verificado, explicación clara y narrativa humana.
   - Usar **ambos archivos juntos** hace que las presentaciones (24–30 diapositivas con `03_Prompt_NotebookLM_Presentation.txt`), el pódcast de audio (16–22 min con `04_Prompt_NotebookLM_Audio_Podcast.txt`) y cualquier conversación posterior con la IA sean mucho más precisos, ricos y comprensibles.

### Comentarios y reporte de problemas

- **Comentarios, sugerencias y preguntas:** [GitHub Discussions](https://github.com/RustVibeCoder/RustDNAauditPortable/discussions)
- **Informar de errores o problemas técnicos:** [GitHub Issues](https://github.com/RustVibeCoder/RustDNAauditPortable/issues)

### Plataformas de ADN compatibles y aviso sobre recorte de datos

RustDNAauditPortable admite exportaciones brutas de **12 plataformas principales**:
**MyHeritage**, **23andMe**, **AncestryDNA**, **FamilyTreeDNA**, **Living DNA**, **Genotek**, **TellmeGen**, **WeGene / Atlas**, **Nebula Genomics / DNA Complete**, **Dante Labs**, **Sequencing.com** y **YSEQ** (además de admitir un **2.º archivo opcional** para combinar dos laboratorios).

> **Aviso sobre el recorte de datos en archivos de ADN bruto:**
> Algunas plataformas recortan o limitan la información que exportan: los chips solo leen ~0,02 %–0,1 % del genoma, **MyHeritage** (2x WGS 2025–2026) exporta solo autosomas `chr1–22` en CSV y elimina las lecturas de **Y-ADN y mtDNA** en su archivo CRAM, **AncestryDNA** no filtra SNP de Y en mujeres y **Living DNA / FamilyTreeDNA** separan autosomas+X, Y y mtDNA en descargas o productos distintos.
> **Consulte el Capítulo 8 completo en el Manual de usuario en PDF (en español o cualquiera de los 27 idiomas más abajo) para ver la matriz comparativa detallada de las 12 plataformas, formatos WGS y consejos de copia de seguridad local.**

*Aviso médico: los resultados tienen carácter estrictamente informativo y educativo, no constituyen un diagnóstico médico y no conllevan responsabilidad legal. Confirme siempre cualquier hallazgo clínico mediante pruebas certificadas y consulta con un médico cualificado.*

---

<a id="русский"></a>

## Русский

**RustDNAauditPortable** — это быстрая портативная программа на языке Rust, которая **на 100 % локально** (на вашем ПК или смартфоне) анализирует сырые файлы ДНК: выгрузки микрочипов (`CSV`, `TXT`, `TSV`), `VCF` и полногеномное секвенирование WGS (`CRAM` / `BAM`), автоматически распаковывая архивы `.zip`, `.gz`, `.tar.gz` и `.bz2`.

Ваши сырые файлы ДНК и личные данные **никогда не отправляются на сторонние серверы**. Все 25 модулей (6 модулей Происхождения + 19 модулей Медицины и здоровья) выполняются локально по 12 справочным базам данных с криптографической проверкой подписи Ed25519 и формируют единый структурированный файл (`DNA_Audit_Data_Source.md`) и готовые промты для глубокой расшифровки с помощью ИИ.

### Скачивание и быстрый старт ([Релиз v1.1](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/v1.1))

- **Linux x64 и Windows 10/11 x64 (`RustDNAauditPortable_v1.1_PC_Linux_Windows.zip`):** единый портативный архив с обоими исполняемыми файлами (`RustDNAaudit_Linux` и `RustDNAaudit_Windows.exe`) и всеми 12 локальными базами данных внутри. Распакуйте архив и запустите файл для вашей ОС — веб-интерфейс откроется в браузере, а в меню системы автоматически создастся ярлык **`RustDNA audit Portable`**.
- **Android 15+ (`RustDNAauditPortable_v1.1_Android15_arm64-v8a.apk`):** компактный APK без встроенных баз. При первом запуске нажмите **«Обновление баз данных»** один раз (или сразу запустите тест — скачивание начнётся автоматически), после чего программа работает 100 % офлайн. Результаты по умолчанию сохраняются в `Documents/RustDNAauditPortable` (папку можно изменить кнопкой **«Обзор...»**).
- **Умный выбор языка (`Default` + 27 языков):** при запуске программа автоматически подстраивается под язык вашего браузера (даже если его нет среди 27 языков интерфейса, интерфейс откроется на английском, но в промтах ИИ будет указано готовить отчёты на языке браузера).

### ИИ-отчёты: медицинский отчёт для врачей и специалистов + два источника для NotebookLM

После анализа создаётся папка `<Никнейм>_<ГГГГ-ММ-ДД_ЧЧ-ММ-СС>/`, где все файлы уже распакованы (плюс резервный `.zip` с тем же именем):

1. **Шаг А — Медицинский PDF-отчёт для врачей и специалистов (`01_Prompt_Medical_Specialist_PDF.txt`):** если включены медицинские модули, прикрепите `DNA_Audit_Data_Source.md` в Gemini, ChatGPT или Claude и вставьте текст из `01_Prompt_Medical_Specialist_PDF.txt`. ИИ перепроверит находки по актуальным клиническим базам (ClinVar, CPIC/PharmGKB, ACMG SF v3.2, расширенные системы крови, статус носительства, фармакогенетика, наследственная онкология и 19 медицинских панелей) и сформирует **структурированный клинический PDF-отчёт в профессиональной терминологии специально для врачей и профильных специалистов**. Необязательные поля (Имя, Фамилия и Дата рождения) попадают **исключительно** в этот медицинский промт и никогда не записываются в `DNA_Audit_Data_Source.md`.
2. **Шаг Б — Полный ИИ-отчёт по ДНК понятным языком (`.md` — ваш Источник №2):** в новом чате ИИ прикрепите `DNA_Audit_Data_Source.md` (**Источник №1** — база точных сырых генотипов, rsID, гаплогрупп и таблиц без галлюцинаций) и вставьте текст из `02_Prompt_Full_DNA_Guide_MD.txt`. **Сохраните готовый `.md`-файл с подробной расшифровкой**, который сформирует ИИ.
3. **Шаг В — Загрузите ОБА файла вместе в [Google NotebookLM](https://notebooklm.google.com) или на любую другую ИИ-платформу:** добавьте в источники **сразу два документа — `DNA_Audit_Data_Source.md` (Источник №1) и ваш сохранённый полный ИИ-отчёт `.md` из Шага Б (Источник №2)**, а также `logo.png`.
   - **Источник №1** даёт ИИ безупречные сырые цифры и маркеры без искажений.
   - **Источник №2** даёт глубокий научный контекст, проверенные пояснения понятным языком и связную историю.
   - Именно пара **Источник №1 + Источник №2** позволяет NotebookLM (или любой другой ИИ-платформе) создавать максимально точные и содержательные презентации (24–30 слайдов по промту `03_Prompt_NotebookLM_Presentation.txt`), аудиоподкасты (16–22 минуты по промту `04_Prompt_NotebookLM_Audio_Podcast.txt`) и отвечать на любые уточняющие вопросы по вашей ДНК.

### Комментарии, отзывы и сообщения о проблемах

Оставить отзыв, задать вопрос или сообщить об ошибке в программе можно напрямую на GitHub:
- **Комментарии, вопросы и обсуждения:** [GitHub Discussions](https://github.com/RustVibeCoder/RustDNAauditPortable/discussions)
- **Сообщить о проблеме или ошибке:** [GitHub Issues](https://github.com/RustVibeCoder/RustDNAauditPortable/issues)

### Поддерживаемые платформы ДНК-тестирования и важное замечание об урезании данных

RustDNAauditPortable поддерживает сырые выгрузки **12 ведущих ДНК-платформ**:
**MyHeritage**, **23andMe**, **AncestryDNA**, **FamilyTreeDNA**, **Living DNA**, **Genotek**, **TellmeGen**, **WeGene / Atlas**, **Nebula Genomics / DNA Complete**, **Dante Labs**, **Sequencing.com** и **YSEQ** (плюс предусмотрено поле **второго файла** для перекрёстного анализа и восполнения недостающих хромосом).

> **Важно: некоторые платформы урезают сырые данные ДНК при выгрузке**
> Объём информации в скачиваемых файлах сильно различается: обычные микрочипы считывают лишь ~0,02 %–0,1 % генома, а ряд сервисов намеренно урезает или разделяет половые хромосомы и mtDNA. Например, в новых выгрузках **MyHeritage** 2x WGS (2025–2026) файл CSV содержит только аутосомы `chr1–22`, а в CRAM вырезаны прочтения **Y-ДНК и mtDNA**; **AncestryDNA** не фильтрует Y-SNP у женщин и кодирует хромосомы индексами `23–26`; **Living DNA** и **FamilyTreeDNA** разносят аутосомы+X, Y и mtDNA по разным файлам или продуктам.
> **Подробный разбор всех 12 платформ, сравнительная таблица, отличия форматов `FASTQ` / `BAM` / `CRAM` / `gVCF` / `VCF` и рекомендации по локальному бэкапу приведены в отдельной Главе 8 руководства пользователя (PDF ниже).**

*Дисклеймер: все результаты носят исключительно информационно-ознакомительный и образовательный характер, не являются медицинским диагнозом и не влекут юридической ответственности. Для подтверждения любых медицинских находок обратитесь к квалифицированному врачу и пройдите сертифицированные клинические исследования.*

---

<a id="user-guides-27-languages"></a>

## User Guides / Manuales de usuario / Руководства пользователя (27 PDFs)

Select your language tab below to open the complete **User Guide (PDF)** — including installation, step-by-step AI/NotebookLM instructions, and **Chapter 8** on raw DNA export formats & platform data truncation:

<p align="center">
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_ENG.pdf"><img src="https://img.shields.io/static/v1?label=ENG&message=English&color=0D3549&style=for-the-badge" alt="English User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_SPA.pdf"><img src="https://img.shields.io/static/v1?label=SPA&message=Espa%C3%B1ol&color=C0392B&style=for-the-badge" alt="Español User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_RUS.pdf"><img src="https://img.shields.io/static/v1?label=RUS&message=%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9&color=1F618D&style=for-the-badge" alt="Русский User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_KAZ.pdf"><img src="https://img.shields.io/static/v1?label=KAZ&message=%D2%9A%D0%B0%D0%B7%D0%B0%D2%9B%D1%88%D0%B0&color=148F77&style=for-the-badge" alt="Қазақша User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_UKR.pdf"><img src="https://img.shields.io/static/v1?label=UKR&message=%D0%A3%D0%BA%D1%80%D0%B0%D1%97%D0%BD%D1%81%D1%8C%D0%BA%D0%B0&color=2980B9&style=for-the-badge" alt="Українська User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_DEU.pdf"><img src="https://img.shields.io/static/v1?label=DEU&message=Deutsch&color=B7950B&style=for-the-badge" alt="Deutsch User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_FRA.pdf"><img src="https://img.shields.io/static/v1?label=FRA&message=Fran%C3%A7ais&color=2471A3&style=for-the-badge" alt="Français User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_POR.pdf"><img src="https://img.shields.io/static/v1?label=POR&message=Portugu%C3%AAs&color=1E8449&style=for-the-badge" alt="Português User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_ITA.pdf"><img src="https://img.shields.io/static/v1?label=ITA&message=Italiano&color=27AE60&style=for-the-badge" alt="Italiano User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_POL.pdf"><img src="https://img.shields.io/static/v1?label=POL&message=Polski&color=A93226&style=for-the-badge" alt="Polski User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_TUR.pdf"><img src="https://img.shields.io/static/v1?label=TUR&message=T%C3%BCrk%C3%A7e&color=CB4335&style=for-the-badge" alt="Türkçe User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_AZE.pdf"><img src="https://img.shields.io/static/v1?label=AZE&message=Az%C9%99rbaycanca&color=138D75&style=for-the-badge" alt="Azərbaycanca User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_UZB.pdf"><img src="https://img.shields.io/static/v1?label=UZB&message=O%CA%BBzbekcha&color=1ABC9C&style=for-the-badge" alt="Oʻzbekcha User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_CES.pdf"><img src="https://img.shields.io/static/v1?label=CES&message=%C4%8Ce%C5%A1tina&color=2E86C1&style=for-the-badge" alt="Čeština User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_SLK.pdf"><img src="https://img.shields.io/static/v1?label=SLK&message=Sloven%C4%8Dina&color=3498DB&style=for-the-badge" alt="Slovenčina User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_SLV.pdf"><img src="https://img.shields.io/static/v1?label=SLV&message=Sloven%C5%A1%C4%8Dina&color=5DADE2&style=for-the-badge" alt="Slovenščina User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_SRP.pdf"><img src="https://img.shields.io/static/v1?label=SRP&message=%D0%A1%D1%80%D0%BF%D1%81%D0%BA%D0%B8&color=7D3C98&style=for-the-badge" alt="Српски User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_HRV.pdf"><img src="https://img.shields.io/static/v1?label=HRV&message=Hrvatski&color=884EA0&style=for-the-badge" alt="Hrvatski User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_RON.pdf"><img src="https://img.shields.io/static/v1?label=RON&message=Rom%C3%A2n%C4%83&color=D4AC0D&style=for-the-badge" alt="Română User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_HUN.pdf"><img src="https://img.shields.io/static/v1?label=HUN&message=Magyar&color=229954&style=for-the-badge" alt="Magyar User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_FAS.pdf"><img src="https://img.shields.io/static/v1?label=FAS&message=%D9%81%D8%A7%D8%B1%D8%B3%DB%8C&color=117A65&style=for-the-badge" alt="فارسی User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_ARA.pdf"><img src="https://img.shields.io/static/v1?label=ARA&message=%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9&color=196F3D&style=for-the-badge" alt="العربية User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_YID.pdf"><img src="https://img.shields.io/static/v1?label=YID&message=%D7%99%D7%99%D6%B4%D7%93%D7%99%D7%A9&color=5B2C6F&style=for-the-badge" alt="ייִדיש User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_HEB.pdf"><img src="https://img.shields.io/static/v1?label=HEB&message=%D7%A2%D7%91%D7%A8%D7%99%D7%AA&color=2874A6&style=for-the-badge" alt="עברית User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_ZHO.pdf"><img src="https://img.shields.io/static/v1?label=ZHO&message=%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87&color=B03A2E&style=for-the-badge" alt="简体中文 User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_KOR.pdf"><img src="https://img.shields.io/static/v1?label=KOR&message=%ED%95%9C%EA%B5%AD%EC%96%B4&color=1B4F72&style=for-the-badge" alt="한국어 User Guide PDF" /></a>
  <a href="docs/manuals/RustDNAauditPortable_v1.1_User_Guide_JPN.pdf"><img src="https://img.shields.io/static/v1?label=JPN&message=%E6%97%A5%E6%9C%AC%E8%AA%9E&color=922B21&style=for-the-badge" alt="日本語 User Guide PDF" /></a>
</p>
