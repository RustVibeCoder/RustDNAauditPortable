# Changelog / Historial de cambios / История версий / 更新日志

<p align="center">
  <a href="#english"><strong>English</strong></a> &nbsp;|&nbsp;
  <a href="#español"><strong>Español</strong></a> &nbsp;|&nbsp;
  <a href="#русский"><strong>Русский</strong></a> &nbsp;|&nbsp;
  <a href="#简体中文"><strong>简体中文</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest"><strong>Latest Release</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references"><strong>Permanent WGS References (GRCh37 / GRCh38)</strong></a>
</p>

---

<a id="english"></a>

## English

### v1.3 (2026-12-11) — Permanent WGS Reference Hosting, Fast CRAM Engine, Shortcut Fixes & Updated Databases

> *Note: Version `v1.2` was an internal intermediate release (used to test multi-part bundled archives) and has been removed from GitHub Releases; all its fixes and improvements are consolidated and superseded in `v1.3`.*

#### Problems Fixed from v1.1
1. **Severe hang at `20% — Checking CRAM chr1 baseline depth (20 kb window)...`:** when no local full-genome reference FASTA (`hs37.fa.gz` / `hs38.fa.gz`) existed (typical on Android and fresh PC installs), `v1.1` downloaded uncompressed `chr1` (249 MB) from EBI ENA RefGet over a single stream. At ~35–70 KB/s this stalled for **1–2 hours per chromosome** with no download indicator in the UI.
2. **Cross-build local FASTA fallback (`GRCh37` vs `GRCh38`):** when only one reference build existed locally, opening a CRAM aligned to the other build could fall back to the incompatible local FASTA instead of downloading the matching build.
3. **Outdated bundled databases in the PC archive:** external **NCBI ClinVar (GRCh37 & GRCh38)** published updates on **2026-12-09**, causing fresh `v1.1` PC installs to trigger immediate database downloads on first launch.
4. **Desktop & application-menu shortcuts missing icon on some Linux/Windows setups:** on Linux, desktop/menu launchers could fail to refresh the cached icon or omit the Desktop shortcut; on Windows, the Start Menu shortcut did not always bind an explicit icon location.

#### What's New in v1.3
1. **Permanent shared WGS reference release ([`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references)):** immutable pre-indexed BGZF reference genomes **`hs37.fa.gz`** (GRCh37, ~842 MiB) and **`hs38.fa.gz`** (GRCh38, ~755 MiB) with `.fai` and `.gzi` indexes are hosted **once for all future program releases**, keeping every program release fast and compact.
2. **Automatic one-time WGS reference download with live `%` progress (Linux, Windows & Android):**
   - **Ordinary microarray files (`CSV`, `TXT`, `TSV`) and `VCF` require NO reference download** — they run 100% offline immediately.
   - On the **first** whole-genome **`CRAM` / `BAM`** analysis, the app automatically downloads the required `.fa.gz` (+ `.fai` + `.gzi`) once from this repository with **live `%`, downloaded MB / total MB, and speed (`MB/s`)** displayed in the UI, then caches it permanently for offline reuse.
3. **Automatic multi-tier external fallback + MD5 verification:** if this repository is unreachable or closed, or if a CRAM uses non-standard contigs, the engine seamlessly falls back to fast gzipped **UCSC `.fa.gz` → Ensembl `.fa.gz` → 8-way parallel HTTP Range EBI RefGet**, with strict streaming `O(1)`-RAM **`@SQ M5` MD5 & length verification** and automatic PAR1/PAR2 masking for `GRCh38 chrY`.
4. **Strict portable `GRCh37` vs `GRCh38` local FASTA separation:** eliminated cross-build substitution and removed hidden external home-directory lookups (`find_reference_fasta` now checks only `references/` next to the app and the CRAM file's own folder, validating the complete 3-file `.fa.gz` + `.fai` + `.gzi` bundle).
5. **Fixed Linux & Windows shortcuts with icons:** Linux refreshes `rustdnaaudit.png` (`gtk-update-icon-cache`), writes an absolute `Icon=` path with `0755` permissions, and creates/updates both the application-menu entry and Desktop launcher (`xdg-user-dir DESKTOP` + `gio metadata::trusted=true`); Windows explicitly sets `IconLocation` on the Start Menu shortcut.
6. **True single-file portable mode (Linux & Windows) with embedded `samtools` 1.21:** static HTSlib `samtools` / `samtools.exe` is embedded directly inside `RustDNAaudit_Linux` (~12.1 MiB) and `RustDNAaudit_Windows.exe` (~14.2 MiB) (both available standalone in the release or inside the ~610 MiB full offline ZIP), and the pure-Rust `noodles` fallback path also auto-downloads WGS references. Dropping just the single executable into any empty folder automatically extracts `bin/samtools(.exe)`, downloads all 12 verified DBs, and fetches CRAM references on demand.
7. **Resumable `raw.githubusercontent.com` downloads + Android 14/15 CA & `WakeLock`:** `Ancestry Calculators` (55 files) and `Modern Ethnic Oracle Sheets` (37 files) download resumably over standard `raw.githubusercontent.com` with live `[N/55]` & MB counters; Android APK (`versionCode=7`) adds Android 14/15 APEX/user CA loading and `PARTIAL_WAKE_LOCK`, and `.tar.gz` extraction uses safe `io::copy` on a blocking thread.
8. **In-app GRCh37/GRCh38 pre-download, run-specific pre-flight consent, offline integrity checks & atomic resumable updates:**
   - **Database Update** now includes separate **GRCh37 (`hs37`)** and **GRCh38 (`hs38`)** pre-download cards (explaining which platforms use GRCh38 vs GRCh37; GitHub primary → fast NCBI / 1000 Genomes / UCSC / Ensembl fallback; skips already verified local bundles) so users can pre-download everything before running WGS tests completely offline (firewall / air-gap / `unshare -n`).
   - **Run-specific pre-flight check:** inspects only the databases and WGS reference required for the selected input file(s), sex, and enabled modules — zero prompts when everything needed for the chosen tests is already valid locally; asks explicit permission to download *only* the missing files, or runs strictly offline (`0` network calls) with clear warnings; cleanly reports offline/download failures.
   - **Offline integrity validation + HTTP `206` resume + atomic swap:** fast local validation (`~20 ms`, zero internet) for all 12 DBs (`SQLite quick_check`, `BGZF EOF`, `VCF`/`JSON`/`TSV` structure, manifest `Content-Length`) and both references (`BGZF EOF`, `.fai`, `.gzi`); upstream `Content-Length` + **NCBI ClinVar `.md5`** & `SHA-256` verification; HTTP `Range` (`206`) resume on interruptions with automatic clean restart if verification fails; old working databases are never deleted until the new file is completely downloaded and verified.
9. **Fresh offline databases (2026-12-10):** full PC ZIP (~610 MiB) bundles latest **NCBI ClinVar GRCh37 & GRCh38 (2026-12-09)**, **YFull YTree/MTree**, **AADR**, 27 PDFs, and refreshed `update_manifest.json`. Users who want full offline WGS files ready immediately on Linux/Windows can download the 3 files per build from [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) directly into `RustDNAauditPortable/references/`.

---

### v1.2 (2026-12-10 — Intermediate Release, Removed)
- Internal intermediate release used to test multi-part reference archive packaging; removed from GitHub Releases and fully superseded by **`v1.3`** and the permanent **`references`** release.

---

### v1.1 (2026-12-07 — Initial Public Release)
- Bundled cross-platform HTSlib (`samtools` / `samtools.exe` / Android `libsamtools.so`) + offline embedded rCRS mitochondrial reference.
- Complete 12-system ISBT Extended Blood Group decoding (`ABO` with 5 exon 7 B-markers + `c.261delG`, 4-step WGS `RHD`, **Kell factor `K/k`, `Kp`, `Js`**, `RhCE`, `Kidd`, `Duffy`/`Fy-null`, `MNS`, `Lutheran`, `Diego`, `Colton`, `Dombrock`, `Secretor FUT2`, `Lewis FUT3`).
- Direct parallel per-chromosome **ClinVar P/LP & Oncology screening** on WGS CRAM-only (~4.6M records) and Hybrid superset merge, plus `Q>=13` quality filtering and `OK_LOW_DP_DROPOUT` distinction.
- `chrX` (483-SNP 1000 Genomes Phase 3 AIMs) & Sex-Chromosome × Autosomal F1 cross-analysis; mtDNA private coding mutations & novel YFull MTree subclade candidates.
- 27 UI languages, 27 versionless PDF User Guides, 4-language README, and Ed25519-verified offline databases & support hub.

---

<a id="español"></a>

## Español

### v1.3 (2026-12-11) — Alojamiento permanente de referencias WGS, motor CRAM rápido, corrección de accesos directos y bases actualizadas

> *Nota: La versión `v1.2` fue una versión intermedia interna (empleada para probar archivos divididos) y ha sido eliminada de GitHub Releases; todas sus correcciones y mejoras se consolidaron y superaron en `v1.3`.*

#### Problemas corregidos respecto a v1.1
1. **Bloqueo grave en `20% — Checking CRAM chr1 baseline depth (20 kb window)...`:** cuando no había un genoma de referencia FASTA local (`hs37.fa.gz` / `hs38.fa.gz`, habitual en Android y nuevas instalaciones de PC), `v1.1` descargaba `chr1` sin comprimir (249 MB) desde EBI ENA RefGet en un solo flujo. A ~35–70 KB/s tardaba **1–2 horas por cromosoma** sin indicador de progreso de descarga.
2. **Sustitución errónea entre ensamblajes `GRCh37` y `GRCh38`:** si solo existía un ensamblaje local, un archivo CRAM del otro ensamblaje podía usar el FASTA incompatible en lugar de descargar el correcto.
3. **Bases de datos desactualizadas en el archivo de PC:** **NCBI ClinVar (GRCh37 y GRCh38)** publicó actualizaciones el **2026-12-09**, provocando descargas inmediatas tras extraer `v1.1`.
4. **Accesos directos sin icono en algunos sistemas Linux/Windows:** en Linux la caché de iconos no siempre se actualizaba ni se creaba el lanzador en el Escritorio; en Windows el acceso directo del menú Inicio no siempre fijaba `IconLocation`.

#### Novedades en v1.3
1. **Alojamiento permanente y compartido de referencias WGS ([`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references)):** los genomas BGZF preindexados e inmutables **`hs37.fa.gz`** (GRCh37, ~842 MiB) y **`hs38.fa.gz`** (GRCh38, ~755 MiB) con índices `.fai` y `.gzi` se alojan **una sola vez para todas las versiones futuras**.
2. **Descarga automática única con porcentaje `%` en vivo para WGS (Linux, Windows y Android):**
   - **Los archivos de chips microarrays (`CSV`, `TXT`, `TSV`) y `VCF` NO requieren descarga de referencias** — funcionan 100 % sin conexión de inmediato.
   - En el **primer** análisis de un genoma completo **`CRAM` / `BAM`**, la aplicación descarga automáticamente el `.fa.gz` (+ `.fai` + `.gzi`) correspondiente una sola vez desde este repositorio mostrando **`%`, MB descargados y velocidad (`MB/s`)** en vivo, y lo guarda en caché para uso futuro sin conexión.
3. **Respaldo automático multinivel + verificación MD5:** si este repositorio no está disponible o cerrado, o si el CRAM usa nombres no estándar, el motor cambia automáticamente a **UCSC `.fa.gz` → Ensembl `.fa.gz` → EBI RefGet en 8 flujos HTTP Range paralelos**, con verificación estricta **`@SQ M5` MD5** en `O(1)` de RAM y enmascaramiento PAR1/PAR2 de `GRCh38 chrY`.
4. **Separación estricta y portátil entre `GRCh37` y `GRCh38`:** se eliminó la sustitución cruzada y la búsqueda oculta en carpetas externas del usuario (`find_reference_fasta` solo revisa `references/` junto a la app y la carpeta del propio CRAM, validando el conjunto completo `.fa.gz` + `.fai` + `.gzi`).
5. **Accesos directos con icono corregidos en Linux y Windows:** Linux actualiza `rustdnaaudit.png` (`gtk-update-icon-cache`), usa ruta absoluta `Icon=`, permisos `0755` y crea/actualiza tanto el menú de aplicaciones como el Escritorio (`xdg-user-dir DESKTOP` + `gio metadata::trusted=true`); Windows configura explícitamente `IconLocation` en el menú Inicio.
6. **Modo portátil de un solo archivo (Linux y Windows) con `samtools` 1.21 integrado:** `RustDNAaudit_Linux` (~12.1 MiB) y `RustDNAaudit_Windows.exe` (~14.2 MiB) llevan `samtools` integrado y pueden ejecutarse como un único archivo en cualquier carpeta vacía (además, el respaldo `noodles` también descarga referencias CRAM automáticamente).
7. **Descarga reanudable vía `raw.githubusercontent.com` + CA de Android 14/15 y `WakeLock`:** `Ancestry Calculators` (55 archivos) y `Modern Ethnic Oracle Sheets` (37 archivos) se descargan por archivo con progreso real en MB; el APK de Android (`versionCode=7`) añade CA del sistema/usuario de Android 14/15 y `PARTIAL_WAKE_LOCK`.
8. **Descarga previa de GRCh37/GRCh38 en la app, comprobación previa por ejecución, integridad sin conexión y reemplazo atómico:**
   - **Actualizar bases de datos** incorpora botones separados para **GRCh37 (`hs37`)** y **GRCh38 (`hs38`)** (indicando qué plataformas usan GRCh38 frente a GRCh37; GitHub primero y respaldo automático a espejos rápidos NCBI / 1000 Genomes / UCSC / Ensembl; omite archivos íntegros locales) para poder desconectar Internet antes del análisis WGS (*air-gap* / cortafuegos / `unshare -n`).
   - **Comprobación previa específica por ejecución:** verifica solo las bases y la referencia requeridas por los archivos y módulos elegidos — sin avisos si todo lo necesario ya está en local; pide permiso para descargar únicamente lo que falta o permite ejecutar estrictamente sin red (`0` conexiones) con advertencia clara.
   - **Validación local sin conexión (`~20 ms`) + reanudación HTTP `206` + reemplazo seguro:** verifica la estructura de las 12 bases y ambas referencias (`SQLite quick_check`, `BGZF EOF`, `VCF`/`JSON`/`TSV`, `Content-Length`, `SHA-256` y `NCBI MD5`), reanuda descargas interrumpidas con reinicio limpio ante fallos y nunca elimina una base antigua válida hasta verificar por completo la nueva.
9. **Paquete PC completo (~610 MiB) y bases actualizadas (2026-12-10):** incluye ambos ejecutables, **NCBI ClinVar GRCh37/GRCh38 (2026-12-09)**, **YFull YTree/MTree**, **AADR**, 27 manuales PDF y `update_manifest.json`. Para preinstalación manual WGS en Linux/Windows, coloque los 3 archivos desde [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) en `RustDNAauditPortable/references/`.

---

### v1.2 (2026-12-10 — Versión intermedia, eliminada)
- Versión intermedia interna utilizada para probar paquetes divididos de referencias; eliminada de GitHub Releases y sustituida por completo por **`v1.3`** y el lanzamiento permanente **`references`**.

---

### v1.1 (2026-12-07 — Lanzamiento público inicial)
- Motor HTSlib multiplataforma integrado (`samtools` / `samtools.exe` / Android `libsamtools.so`) + referencia mitocondrial rCRS sin conexión.
- Decodificación completa de los 12 sistemas de grupos sanguíneos ISBT (`ABO`, `RHD` en 4 pasos, **factor Kell `K/k`, `Kp`, `Js`**, `RhCE`, `Kidd`, `Duffy`/`Fy-null`, `MNS`, `Lutheran`, `Diego`, `Colton`, `Dombrock`, `Secretor FUT2`, `Lewis FUT3`).
- Cribado directo paralelo por cromosoma de **ClinVar P/LP y oncología** en CRAM puro (~4,6 M registros) y modo híbrido, filtro `Q>=13` y distinción `OK_LOW_DP_DROPOUT`.
- Auditoría de `chrX` (483 AIMs de 1000 Genomes Phase 3), análisis cruzado cromosomas sexuales × autosomas (F1), mutaciones privadas de mtDNA y candidatos a nuevas subramas YFull MTree.
- 27 idiomas de interfaz, 27 manuales PDF sin número de versión, README en 4 idiomas y bases de datos verificadas con Ed25519.

---

<a id="русский"></a>

## Русский

### v1.3 (2026-12-11) — Постоянное хранилище WGS-референсов, быстрый движок CRAM, исправление ярлыков и свежие базы

> *Примечание: Версия `v1.2` была внутренним промежуточным релизом (эксперимент с разбиением тяжёлых архивов) и полностью удалена из GitHub Releases; все её исправления и улучшения объединены и доведены до совершенства в `v1.3`.*

#### Какие проблемы были в v1.1 и исправлены в v1.3
1. **Долгое зависание на `20% — Checking CRAM chr1 baseline depth (20 kb window)...`:** если рядом с программой не было локального полногеномного референса (`hs37.fa.gz` / `hs38.fa.gz` — стандартная ситуация на Android и при чистой установке на ПК), `v1.1` скачивала несжатую `chr1` (249 МБ) с EBI ENA RefGet в 1 поток. При скорости ~35–70 КБ/с загрузка одной хромосомы растягивалась на **1–2 часа**, а прогресс-бар в интерфейсе стоял на `20%`.
2. **Ошибочный выбор локального референса при несовпадении сборки (`GRCh37` / `GRCh38`):** если локально присутствовала только одна сборка, при открытии CRAM другой сборки поиск мог подставить несовместимый FASTA.
3. **Устаревшие базы в PC-архиве:** **9 декабря 2026** вышли свежие обновления **NCBI ClinVar (GRCh37 и GRCh38)**, поэтому после распаковки `v1.1` программа сразу начинала заново докачивать базы.
4. **Проблемы с ярлыком и иконкой на Linux и Windows:** на Linux в ряде окружений переставал создаваться ярлык на Рабочем столе или не обновлялась кэшированная иконка в меню приложений; на Windows не всегда явно привязывался путь к иконке в меню «Пуск».

#### Что нового в v1.3
1. **Постоянное хранилище WGS-референсов в проекте ([`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references)):** неизменяемые проиндексированные BGZF-файлы **`hs37.fa.gz`** (GRCh37, ~842 MiB) и **`hs38.fa.gz`** (GRCh38, ~755 MiB) вместе с индексами `.fai` и `.gzi` выложены **один раз для всех будущих релизов**, не утяжеляя архивы программы.
2. **Автоматическая одноразовая загрузка референса с живым `%` для полного генома (Linux, Windows и Android):**
   - **Для обычных файлов микрочипов (`CSV`, `TXT`, `TSV`) и `VCF` загрузка референсов НЕ требуется** — анализ работает 100 % офлайн сразу.
   - При **первом** анализе полногеномного **`CRAM` / `BAM`** программа автоматически один раз скачивает нужный `.fa.gz` (+ `.fai` + `.gzi`) с нашего проекта с отображением **живого `%`, мегабайт и скорости (`MB/s`)** в интерфейсе, после чего сохраняет локально и больше не скачивает.
3. **Автоматический многоуровневый резерв + проверка MD5:** если файл недоступен в проекте (или репозиторий закрыт) либо в CRAM нестандартные контиги, программа автоматически переключается на быстрые сжатые зеркала **UCSC `.fa.gz` → Ensembl `.fa.gz` → 8-поточный HTTP Range EBI RefGet** с потоковой проверкой **`@SQ M5` MD5** и длины в `O(1)` памяти и автоматическим PAR1/PAR2-маскированием `GRCh38 chrY`.
4. **Строго портативное разделение `GRCh37` и `GRCh38`:** исключена подмена сборок и убран скрытый поиск во внешних домашних папках (`find_reference_fasta` ищет референс только в `references/` рядом с программой и рядом с самим CRAM-файлом, проверяя целостность полного комплекта `.fa.gz` + `.fai` + `.gzi`).
5. **Исправлены ярлыки с иконкой на Linux и Windows:** на Linux обновляется `rustdnaaudit.png` (`gtk-update-icon-cache`), прописывается абсолютный `Icon=...`, права `0755`, создаются и обновляются оба ярлыка — в меню приложений и на Рабочем столе (`xdg-user-dir DESKTOP` + `gio metadata::trusted=true`); на Windows явно задаётся `IconLocation` для ярлыка в меню «Пуск».
6. **Работа одним файлом в любой пустой папке (Linux и Windows) со встроенным `samtools` 1.21:** статический `samtools` / `samtools.exe` вшит прямо в `RustDNAaudit_Linux` (~12.1 MiB) и `RustDNAaudit_Windows.exe` (~14.2 MiB) — оба файла выложены отдельно в релизе и внутри полного PC-архива (~610 MiB); резервная ветка `noodles` также умеет сама скачивать референсы. Достаточно одного файла в пустой папке: программа сама извлечёт `bin/samtools(.exe)`, докачает 12 баз и при анализе CRAM загрузит нужный референс.
7. **Надёжная докачка баз через `raw.githubusercontent.com` + CA Android 14/15 и `WakeLock`:** `Ancestry Calculators` (55 файлов) и `Modern Ethnic Oracle Sheets` (37 файлов) скачиваются с докачкой и счётчиком файлов/МБ; в Android APK (`versionCode=7`) добавлены системные APEX/пользовательские CA и `PARTIAL_WAKE_LOCK`, а распаковка `.tar.gz` переведена на безопасный `io::copy` в `spawn_blocking`.
8. **Предзагрузка GRCh37/GRCh38 в окне баз, адресная предполётная проверка, офлайн-контроль целостности и безопасное обновление:**
   - В окне **«Обновление баз данных»** появились отдельные пункты предзагрузки **GRCh37 (`hs37`)** и **GRCh38 (`hs38`)** (с пояснением, какие площадки используют GRCh38, а какие GRCh37; сначала GitHub, при неудаче — быстрые зеркала NCBI / 1000 Genomes / UCSC / Ensembl; целые локальные файлы пропускаются), чтобы пользователь мог скачать всё заранее и затем полностью отключить интернет (*air-gap* / фаервол / `unshare -n`).
   - **Адресная предполётная проверка:** перед стартом проверяет строго те БД и референс, которые нужны именно для выбранных файлов ДНК, пола и отмеченных тестов — никаких предупреждений, если нужный набор уже есть локально; при нехватке спрашивает разрешение докачать только недостающее либо запустить тест строго без сети (`0` обращений в интернет) с честным предупреждением.
   - **Локальная проверка целостности (`~20 мс`, без сети) + докачка HTTP `206` + атомарная замена:** проверяет структуру всех 12 БД (`SQLite quick_check`, `BGZF EOF`, `VCF`/`JSON`/`TSV`, `Content-Length`) и обоих референсов (`BGZF EOF`, `.fai`, `.gzi`), сверяет `SHA-256` и официальный `NCBI MD5` для ClinVar, докачивает прерванные файлы по `HTTP Range` с автоперекачиванием при сбое и не удаляет старую рабочую базу, пока новая не скачается и не пройдёт все проверки.
9. **Полный офлайн PC-архив (~610 MiB) и свежие базы (10 декабря 2026):** включает оба бинарника, свежие **NCBI ClinVar GRCh37/GRCh38 (9 декабря 2026)**, **YFull YTree/MTree**, **AADR**, 27 PDF и `update_manifest.json`. Для ручной офлайн-установки WGS на Linux/Windows скачайте 3 файла со страницы [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) в `RustDNAauditPortable/references/`.

---

### v1.2 (2026-12-10 — промежуточный релиз, удалён)
- Внутренний промежуточный релиз (тестирование разбиения архивов с референсами); полностью удалён из GitHub Releases и заменён финальной архитектурой **`v1.3`** + постоянный релиз **`references`**.

---

### v1.1 (2026-12-07 — первый публичный релиз)
- Встроенный кроссплатформенный HTSlib (`samtools` / `samtools.exe` / Android `libsamtools.so`) + офлайн-референс митохондриальной ДНК rCRS.
- Полная расшифровка всех 12 систем групп крови ISBT (`ABO` с 5 B-маркерами экзона 7 и `c.261delG`, 4-шаговый WGS `RHD`, **фактор Келл `K/k`, `Kp`, `Js`**, `RhCE`, `Kidd`, `Duffy`/`Fy-null`, `MNS`, `Lutheran`, `Diego`, `Colton`, `Dombrock`, `Secretor FUT2`, `Lewis FUT3`).
- Прямое многопоточное сканирование **ClinVar P/LP и онкологии** по чистому WGS CRAM (~4,6 млн записей) и гибридное объединение с CSV, фильтр качества `Q>=13` и различение `OK_LOW_DP_DROPOUT`.
- Аудит X-хромосомы (`chrX`, 483 AIMs 1000 Genomes Phase 3) и кросс-анализ половых × аутосомных хромосом (F1); частные кодирующие мутации мтДНК и кандидаты новых субкладов YFull MTree.
- 27 языков интерфейса, 27 PDF-руководств без номера версии, README на 4 языках и 12 баз данных с криптографической проверкой Ed25519.

---

<a id="简体中文"></a>

## 简体中文

### v1.3 (2026-12-11) — 项目永久参考基因组托管、极速 CRAM 引擎、快捷方式图标修复与最新数据库

> *说明：`v1.2` 为内部过渡版本（用于测试多卷压缩包方案），已从 GitHub Releases 中移除；其全部修复与改进均已整合并升级至 `v1.3`。*

#### 修复的 v1.1 问题
1. **严重卡死在 `20% — Checking CRAM chr1 baseline depth (20 kb window)...`：** 当本地缺少完整参考基因组（`hs37.fa.gz` / `hs38.fa.gz`，Android 与新装电脑常见情况）时，`v1.1` 通过单线程从 EBI ENA RefGet 下载未压缩的 `chr1`（249 MB），在 35–70 KB/s 速度下每条染色体需 **1–2 小时**且界面无下载进度反馈。
2. **`GRCh37` 与 `GRCh38` 本地参考基因组误回退：** 本地仅存单一版本时，打开另一版本 CRAM 可能误选不兼容的本地 FASTA。
3. **PC 压缩包内置数据库滞后：** **NCBI ClinVar（GRCh37 与 GRCh38）** 已于 **2026-12-09** 更新，导致解压 `v1.1` 后首次启动即触发数据库重新下载。
4. **部分 Linux / Windows 环境下快捷方式图标异常：** Linux 桌面快捷方式缺失或图标缓存未刷新；Windows 开始菜单快捷方式未显式指定图标路径。

#### v1.3 新增功能与改进
1. **项目永久共享全基因组参考托管（[`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references)）：** 不可变的预索引 BGZF 参考基因组 **`hs37.fa.gz`**（GRCh37，约 842 MiB）和 **`hs38.fa.gz`**（GRCh38，约 755 MiB）及 `.fai` / `.gzi` 索引一次性托管，供所有后续程序版本共享。
2. **全基因组 CRAM/BAM 首次自动下载并实时显示 `%` 进度（Linux、Windows、Android）：**
   - **普通基因芯片文件（`CSV`、`TXT`、`TSV`）与 `VCF` 无需下载任何参考基因组**，解压即可 100% 离线分析。
   - **首次**分析全基因组 **`CRAM` / `BAM`** 时，程序自动从本项目一次性下载所需 `.fa.gz`（含 `.fai` + `.gzi`），界面实时显示 **进度 `%`、已下载 MB 与速度（`MB/s`）**，下载后永久本地离线缓存。
3. **多级自动回退 + 流式 MD5 校验：** 若本项目不可达或关闭，或遇到非标准染色体命名，自动无缝回退至高速压缩镜像 **UCSC `.fa.gz` → Ensembl `.fa.gz` → 8 线程并行 HTTP Range EBI RefGet**，全程 `O(1)` 内存校验 **`@SQ M5` MD5** 与长度，并支持 `GRCh38 chrY` PAR1/PAR2 掩码。
4. **严格便携隔离 `GRCh37` 与 `GRCh38` 本地 FASTA：** 杜绝跨版本误用并移除对外部主目录的隐式查找（仅检查程序旁 `references/` 与 CRAM 同级目录，并校验 `.fa.gz` + `.fai` + `.gzi` 完整三件套）。
5. **修复 Linux 与 Windows 带图标的快捷方式：** Linux 自动刷新 `rustdnaaudit.png`（`gtk-update-icon-cache`）、写入绝对 `Icon=` 路径与 `0755` 权限，并同步创建/更新应用菜单与桌面快捷方式（`xdg-user-dir DESKTOP` + `gio metadata::trusted=true`）；Windows 显式设置开始菜单快捷方式的 `IconLocation`。
6. **单文件绿色便携模式（Linux / Windows，内置 `samtools` 1.21）：** 静态 `samtools` / `samtools.exe` 已直接嵌入 `RustDNAaudit_Linux`（约 12.1 MiB）与 `RustDNAaudit_Windows.exe`（约 14.2 MiB），两者既独立发布也可在约 610 MiB 完整离线包中找到；备用 `noodles` 引擎同样支持自动下载参考基因组。单个文件放入任意空目录即可自动释放 `bin/samtools(.exe)`、下载 12 个数据库及按需下载 CRAM 参考基因组。
7. **`raw.githubusercontent.com` 断点续传 + Android 14/15 CA 与 `WakeLock`：** `Ancestry Calculators`（55 个文件）与 `Modern Ethnic Oracle Sheets`（37 个文件）支持分文件断点续传与实时进度；Android APK（`versionCode=7`）支持 Android 14/15 系统/用户 CA 与 `PARTIAL_WAKE_LOCK`，`.tar.gz` 解压改为安全的 `io::copy`。
8. **程序内预下载 GRCh37/GRCh38、精准运行前检查、离线完整性校验与原子安全更新：**
   - **「更新数据库」** 窗口新增 **GRCh37（`hs37`）** 与 **GRCh38（`hs38`）** 独立预下载项（注明使用 GRCh38 与 GRCh37 的平台；优先 GitHub，失败自动回退 NCBI / 1000 Genomes / UCSC / Ensembl 高速镜像；已完整校验的本地文件自动跳过），方便用户提前下载后彻底断网运行全基因组分析（*air-gap* / 防火墙 / `unshare -n`）。
   - **按本次配置精准检查：** 仅校验所选 DNA 文件、性别及已勾选模块真正需要的数据库和参考基因组——所需项已齐备时不弹任何警告；缺失时明确征询是否仅下载缺失项，或允许在严格零联网模式下继续（并给出不完整数据提示）。
   - **离线结构校验（约 20 ms）+ HTTP `206` 续传 + 原子替换：** 本地零联网校验全部 12 个数据库（`SQLite quick_check`、`BGZF EOF`、`VCF`/`JSON`/`TSV` 结构、本地清单大小）与双参考基因组，下载时核对 `Content-Length`、`SHA-256` 与 **NCBI ClinVar `.md5`**，支持断点续传与校验失败自动重下，且新文件全部校验通过前绝不删除旧工作数据库。
9. **完整 PC 离线压缩包（约 610 MiB）与最新数据库（2026-12-10）：** 内置双平台独立程序、最新 **NCBI ClinVar GRCh37/GRCh38（2026-12-09）**、**YFull YTree/MTree**、**AADR**、27 份 PDF 手册及 `update_manifest.json`。Linux/Windows 手动预装参考基因组可将 [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) 的 3 个文件放入 `RustDNAauditPortable/references/`。

---

### v1.2 (2026-12-10 — 过渡版本，已移除)
- 内部过渡版本（用于测试分卷参考基因组打包方案）；已从 GitHub Releases 删除，由 **`v1.3`** 与永久 **`references`** 发布页全面替代。

---

### v1.1 (2026-12-07 — 首个公开发布版本)
- 内置跨平台 HTSlib（`samtools` / `samtools.exe` / Android `libsamtools.so`）与离线嵌入式 rCRS 线粒体参考序列。
- 完整 12 大 ISBT 血型系统解码（`ABO` 含第 7 外显子 5 个 B 位点与 `c.261delG`、4 步法 WGS `RHD`、**Kell 因子 `K/k`、`Kp`、`Js`**、`RhCE`、`Kidd`、`Duffy`/`Fy-null`、`MNS`、`Lutheran`、`Diego`、`Colton`、`Dombrock`、`Secretor FUT2`、`Lewis FUT3`）。
- 纯 WGS CRAM 按染色体并行直扫 **ClinVar P/LP 与肿瘤基因**（约 460 万条记录）及混合模式并集融合，支持 `Q>=13` 过滤与 `OK_LOW_DP_DROPOUT` 识别。
- `chrX`（1000 Genomes Phase 3 共 483 个 AIM 位点）与性染色体 × 常染色体 F1 交叉分析；mtDNA 私有编码突变与 YFull MTree 新支系候选识别。
- 27 种界面语言、27 份无版本号 PDF 使用指南、4 语言 README 与 Ed25519 签名校验离线数据库。
