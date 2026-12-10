# Changelog / История версий / Historial de cambios / 更新日志

Permanent Latest Release: https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest

---

## v1.3 (2026-12-11)

### English
- **Permanent shared WGS reference hosting (`releases/tag/references`):** immutable pre-indexed `hs37.fa.gz` (GRCh37, ~842 MiB) and `hs38.fa.gz` (GRCh38, ~755 MiB) + `.fai` / `.gzi` are hosted once for all future releases instead of bloating every program release.
- **Automatic one-time reference download for WGS CRAM/BAM (Linux, Windows & Android):** on the first whole-genome CRAM run, the app downloads the required `.fa.gz` reference once from this GitHub repository with live **`%` progress, MB & speed (`MB/s`)**; ordinary microarray/VCF files do **not** download any references.
- **Seamless external fallback:** if this repository is unreachable/closed or the CRAM uses a non-standard naming scheme, the app automatically falls back to **UCSC `.fa.gz` → Ensembl `.fa.gz` → 8-way parallel EBI RefGet** with MD5 verification.
- **Compact unified PC archive (~605 MiB):** includes Linux + Windows binaries, `samtools`, all 12 fresh DBs, and 27 PDFs. Linux/Windows users who want full offline WGS files immediately can download `hs37.fa.gz*` / `hs38.fa.gz*` manually from [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) into `RustDNAauditPortable/references/`.

### Русский
- **Постоянное хранилище референсов в проекте (`releases/tag/references`):** неизменяемые проиндексированные `hs37.fa.gz` (GRCh37, ~842 MiB) и `hs38.fa.gz` (GRCh38, ~755 MiB) + `.fai` / `.gzi` выложены один раз для всех будущих релизов программы.
- **Автоматическая одноразовая загрузка референса для полногеномных CRAM/BAM (Linux, Windows и Android):** при первом анализе CRAM программа сама один раз скачивает нужный файл с нашего GitHub с живым **`%` загрузки, объёмом и скоростью (`MB/s`)**; для обычных файлов микрочипов/VCF загрузка референса не требуется.
- **Автоматический резерв:** если файл не найден в проекте (или репозиторий недоступен/закрыт), программа автоматически переключается на внешние зеркала **UCSC → Ensembl → 8-поточный EBI RefGet** с проверкой MD5.
- **Единый лёгкий PC-архив (~605 MiB):** Linux + Windows бинарники, `samtools`, все 12 свежих БД и 27 PDF. Желающие иметь все файлы локально сразу на Linux/Windows могут скачать 3 файла нужной сборки со страницы [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) и положить в `RustDNAauditPortable/references/`.

### Español
- **Referencias WGS permanentes compartidas (`releases/tag/references`):** `hs37.fa.gz` (GRCh37) y `hs38.fa.gz` (GRCh38) alojados una sola vez para todas las versiones; descarga automática única con **`%` en vivo** al primer análisis CRAM (y respaldo automático a UCSC/Ensembl/EBI si el repositorio no está disponible). Los chips microarrays/VCF no descargan referencias.

### 简体中文
- **项目永久共享参考基因组（`releases/tag/references`）：** 一次性托管 `hs37.fa.gz`（GRCh37）与 `hs38.fa.gz`（GRCh38）；首次分析全基因组 CRAM 时自动一次性高速下载并实时显示 **`%` 进度与速度**，若项目不可用则自动回退至 UCSC/Ensembl/EBI RefGet。普通芯片与 VCF 无需下载。

---

## v1.2 (2026-12-10)

### English — Issues in v1.1 & Changes in v1.2

#### Problems in Previous Version (v1.1)
1. **Severe hang at `20% — Checking CRAM chr1 baseline depth (20 kb window)...`:** when no local full-genome reference (`hs37.fa.gz` / `hs38.fa.gz`) was present (typical on Android and fresh PC installs), v1.1 downloaded uncompressed `chr1` (249 MB) from EBI ENA RefGet over a single stream. At ~35–70 KB/s, downloading just `chr1` took **1–2 hours** with no download status shown in the UI.
2. **Cross-build local FASTA fallback:** when only one reference build existed locally (e.g., `hs37.fa.gz`), opening a `GRCh38` CRAM (or vice versa) could pick the incompatible local FASTA instead of fetching the matching build.
3. **Outdated bundled databases in PC archive:** external **NCBI ClinVar (GRCh37 & GRCh38)** released updates on **2026-12-09**, causing fresh PC installs of v1.1 to immediately trigger database downloads on launch.

#### What Changed in v1.2
1. **100–200× faster CRAM reference auto-caching:** switched per-chromosome reference caching to fast gzipped mirrors (**UCSC `hg19`/`hg38` `.fa.gz` at 3–5 MB/s → Ensembl GRCh37/GRCh38 `.fa.gz`**) with strict streaming **MD5 (`@SQ M5`) & length verification** in `O(1)` RAM and automatic PAR1/PAR2 masking for `GRCh38 chrY`. Downloading `chr1` now takes **~17–25 seconds** instead of 1–2 hours.
2. **8-way parallel HTTP Range fallback on EBI RefGet:** for non-standard contigs or assemblies not served by UCSC/Ensembl, EBI RefGet now runs in 8 parallel streams (~8× faster).
3. **Live reference download progress in UI:** progress bar now displays the active chromosome, mirror name, downloaded MB / total MB, and speed (`MB/s`).
4. **Strict GRCh37 vs GRCh38 local FASTA matching:** eliminated cross-build substitution in `find_reference_fasta`.
5. **Fixed Linux & Windows desktop/menu shortcuts with icons:** Linux now refreshes `rustdnaaudit.png` (`gtk-update-icon-cache`), uses an absolute `Icon=` path, sets `0755` permissions, and creates/updates both the application-menu entry and the Desktop shortcut (`xdg-user-dir DESKTOP` + `gio metadata::trusted=true`); Windows explicitly sets `IconLocation` and refreshes the Start Menu shortcut.
6. **Pre-bundled GRCh37 WGS reference genome (`references/hs37.fa.gz` + `.fai` + `.gzi`):** the PC archive (~1.44 GB, well under GitHub's 2 GB limit) now includes the indexed full-genome GRCh37/hs37 reference out of the box for 100% instant offline CRAM analysis with zero chromosome downloads + companion **Part 2 archive `RustDNAauditPortable_GRCh38_Reference.zip`** (~756 MiB) with indexed NCBI **GRCh38 (`references/hs38.fa.gz` + `.fai` + `.gzi`)** — unzip both into the same folder for 100% offline GRCh37 & GRCh38 CRAM analysis.
7. **Added PC Lite archive (`RustDNAauditPortable_PC_Linux_Windows_Lite.zip`, ~602 MiB):** includes all 12 DBs & 27 PDFs without bundled WGS reference genomes for microarray/VCF users who do not need offline CRAM.
8. **Updated offline databases (2026-12-10):** `RustDNAauditPortable_PC_Linux_Windows.zip` now bundles the latest **NCBI ClinVar GRCh37 & GRCh38 (2026-12-09)**, **YFull YTree/MTree**, **AADR**, and a refreshed `update_manifest.json` so no immediate re-download occurs after extraction.

---

### Русский — Какие проблемы были в v1.1 и что изменено в v1.2

#### Проблемы в прошлой версии (v1.1)
1. **Долгое зависание на `20% — Checking CRAM chr1 baseline depth (20 kb window)...`:** если рядом с программой не было локального референс-генома (`hs37.fa.gz` / `hs38.fa.gz` — стандартная ситуация на Android и при чистой установке на ПК), v1.1 скачивала несжатую `chr1` (249 MB) с сервера EBI ENA RefGet в 1 поток. При скорости ~35–70 KB/s загрузка одной только `chr1` растягивалась на **1–2 часа**, а прогресс-бар в интерфейсе оставался застывшим на `20%`.
2. **Ошибочный выбор локального референса при несовпадении сборки:** если на диске лежал только `hs37.fa.gz`, а пользователь открывал `GRCh38` CRAM (или наоборот), поиск мог подставить несовместимую сборку.
3. **Устаревшие базы в PC-архиве:** **9 декабря 2026** вышли свежие обновления **NCBI ClinVar (GRCh37 и GRCh38)**, из-за чего после скачивания архива v1.1 программа начинала заново докачивать базы при старте.

#### Что изменилось в новой версии (v1.2)
1. **Ускорение автозагрузки референсов для CRAM в 100–200 раз:** загрузка хромосом переведена на быстрые сжатые зеркала **UCSC `.fa.gz` (3–5 MB/s) → Ensembl `.fa.gz`** со строгой потоковой проверкой точного **MD5 (`@SQ M5`)** и длины в `O(1)` памяти, включая автоматическое PAR1/PAR2-маскирование `chrY` для GRCh38 (`chr1` теперь кэшируется за **~17–25 секунд** вместо 1–2 часов).
2. **8-поточный HTTP Range-загрузчик EBI RefGet (резерв):** для нестандартных сборок/контигов резервная загрузка с EBI работает в 8 параллельных потоков (~8× быстрее).
3. **Живой прогресс-бар загрузки референса в UI:** интерфейс в реальном времени показывает хромосому, зеркало, скачанные мегабайты и скорость (`MB/s`).
4. **Строгое разделение GRCh37 и GRCh38:** локальный поиск FASTA больше никогда не подменяет одну сборку другой.
5. **Исправлены ярлыки с иконкой на Linux и Windows:** на Linux иконка `rustdnaaudit.png` автоматически обновляется (`gtk-update-icon-cache`), в `.desktop` прописывается абсолютный путь `Icon=...` и права `0755`, создаются и обновляются оба ярлыка — в меню приложений и на Рабочем столе (`xdg-user-dir DESKTOP` + `gio metadata::trusted=true`); на Windows явно задаётся `IconLocation` и обновляется ярлык в меню «Пуск».
6. **Встроенный референс-геном GRCh37 (`references/hs37.fa.gz` + `.fai` + `.gzi`):** в PC-архив (~1.44 ГБ, с запасом в лимите GitHub 2 ГБ) сразу упакован проиндексированный полногеномный референс GRCh37/hs37 — анализ GRCh37 CRAM работает 100 % офлайн сразу без скачивания хромосом + добавлен **второй архив `RustDNAauditPortable_GRCh38_Reference.zip`** (~756 MiB) с проиндексированным эталонным **GRCh38 (`references/hs38.fa.gz` + `.fai` + `.gzi`)** — распакуйте оба архива в одну папку для 100 % офлайн-анализа и GRCh37, и GRCh38 CRAM.
7. **Добавлена облегчённая PC-версия (`RustDNAauditPortable_PC_Linux_Windows_Lite.zip`, ~602 MiB):** содержит оба бинарника, все 12 свежих БД и 27 PDF без тяжёлых полногеномных референсов — для тех, кому не нужен офлайн-анализ CRAM.
8. **Актуальные базы данных в PC-архиве (на 10–11 декабря 2026):** включены свежие **NCBI ClinVar GRCh37 и GRCh38 (от 9 декабря 2026)**, актуальные **YFull YTree/MTree**, **AADR** и обновлённый `update_manifest.json` — после распаковки повторная загрузка баз не требуется.

---

### Español — Problemas en v1.1 y cambios en v1.2

#### Problemas de la versión anterior (v1.1)
1. **Bloqueo prolongado en `20% — Checking CRAM chr1 baseline depth`:** sin un FASTA local (`hs37.fa.gz` / `hs38.fa.gz`), v1.1 descargaba `chr1` sin comprimir (249 MB) desde EBI RefGet en un solo flujo (~35–70 KB/s, 1–2 horas) sin mostrar progreso de descarga en la interfaz.
2. **Sustitución cruzada de ensamblaje local GRCh37/GRCh38:** si solo existía un ensamblaje local, podía seleccionarse para un CRAM del otro ensamblaje.
3. **Bases de datos desactualizadas en el ZIP de PC:** NCBI ClinVar (GRCh37/GRCh38) se actualizó el **2026-12-09**, provocando descargas tras instalar v1.1.

#### Novedades en v1.2
1. **Caché de referencias CRAM 100–200× más rápido:** espejos comprimidos **UCSC `.fa.gz` (3–5 MB/s) → Ensembl `.fa.gz`** con verificación **MD5 (`@SQ M5`)** en tiempo real y soporte PAR para `chrY` (`chr1` en **~17–25 segundos**).
2. **Respaldo EBI RefGet en 8 flujos HTTP Range paralelos** para ensamblajes no estándar.
3. **Progreso de descarga de referencia en vivo en la interfaz** (cromosoma, espejo, MB y `MB/s`).
4. **Separación estricta de FASTA locales GRCh37 y GRCh38.**
5. **Bases de datos actualizadas (2026-12-10):** ClinVar GRCh37/GRCh38 (2026-12-09), YFull YTree/MTree, AADR y `update_manifest.json` incluidos en el ZIP.

---

### 简体中文 — v1.1 存在的问题与 v1.2 更新内容

#### v1.1 存在的问题
1. **CRAM 分析长时间卡在 `20% — Checking CRAM chr1 baseline depth`：** 本地缺少完整 FASTA 参考基因组时，v1.1 从 EBI RefGet 单线程下载未压缩的 `chr1`（249 MB），35–70 KB/s 下需 **1–2 小时**且界面无下载进度显示。
2. **GRCh37 / GRCh38 本地参考基因组误回退：** 仅存在单一版本时可能误用于另一版本 CRAM。
3. **PC 压缩包数据库更新滞后：** NCBI ClinVar（GRCh37/GRCh38）于 **2026-12-09** 更新，导致安装后立即触发重新下载。

#### v1.2 改进内容
1. **CRAM 参考染色体自动缓存提速 100–200 倍：** 改用高速压缩镜像 **UCSC `.fa.gz`（3–5 MB/s）→ Ensembl `.fa.gz`**，流式精确校验 **MD5 (`@SQ M5`)** 与长度，支持 GRCh37/GRCh38 的 PAR 掩码 `chrY`（`chr1` 仅需 **~17–25 秒**）。
2. **EBI RefGet 8 线程并行 HTTP Range 回退**（用于非标准基因组）。
3. **界面实时显示参考染色体下载进度**（染色体、镜像、已下载 MB 与 `MB/s`）。
4. **严格区分 GRCh37 与 GRCh38 本地 FASTA。**
5. **同步最新离线数据库（2026-12-10）：** PC 压缩包内置最新 ClinVar GRCh37/GRCh38（2026-12-09）、YFull、AADR 及 `update_manifest.json`，解压即用。

---

## v1.1 (2026-12-07)

- Bundled cross-platform HTSlib (`samtools` / `samtools.exe` / Android `libsamtools.so`) + offline embedded rCRS mitochondrial reference.
- Complete 12-system ISBT Extended Blood Group decoding (including ABO 5 exon 7 B-markers + `c.261delG`, 4-step RHD, Kell `K/k`, `Kp`, `Js`, RhCE, Kidd, Duffy/Fy-null, MNS, Lutheran, Diego, Colton, Dombrock, Secretor/Lewis).
- Direct parallel per-chromosome ClinVar P/LP & Oncology screening on WGS CRAM-only (~4.6M records) and Hybrid superset merge.
- `chrX` (483-SNP 1000 Genomes Phase 3 AIMs) & Sex-Chromosome × Autosomal F1 cross-analysis; mtDNA private coding mutations & novel YFull MTree subclade candidates.
- 27 UI languages, 27 versionless PDF User Guides, 4-language README (EN / ES / RU / 简体中文), and universal Ed25519-verified support hub.
