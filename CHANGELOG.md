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

> *Note: Both earlier releases `v1.1` and `v1.2` have been **removed** from GitHub Releases and fully superseded by `v1.3` (`v1.1` due to the 1–2h CRAM `chr1` EBI RefGet hang, `GRCh37`/`GRCh38` local fallback bug, shortcut icon issues, and outdated ClinVar DBs; `v1.2` as an internal multi-part packaging experiment).*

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
7. **Resumable `raw.githubusercontent.com` downloads + Android 14/15 CA & `WakeLock`:** `Ancestry Calculators` (55 files) and `Modern Ethnic Oracle Sheets` (37 files) download resumably over standard `raw.githubusercontent.com` with live `[N/55]` & MB counters; Android APK (`versionCode=8`) adds Android 14/15 APEX/user CA loading and `PARTIAL_WAKE_LOCK`, and `.tar.gz` extraction uses safe `io::copy` on a blocking thread.
8. **In-app GRCh37/GRCh38 pre-download, run-specific pre-flight consent, offline integrity checks & atomic resumable updates:**
   - **Database Update** now includes separate **GRCh37 (`hs37`)** and **GRCh38 (`hs38`)** pre-download cards (explaining which platforms use GRCh38 vs GRCh37; GitHub primary → fast NCBI / 1000 Genomes / UCSC / Ensembl fallback; skips already verified local bundles) so users can pre-download everything before running WGS tests completely offline (firewall / air-gap / `unshare -n`).
   - **Run-specific pre-flight check:** inspects only the databases and WGS reference required for the selected input file(s), sex, and enabled modules — zero prompts when everything needed for the chosen tests is already valid locally; asks explicit permission to download *only* the missing files, or runs strictly offline (`0` network calls) with clear warnings; cleanly reports offline/download failures.
   - **Offline integrity validation + HTTP `206` resume + atomic swap:** fast local validation (`~20 ms`, zero internet) for all 12 DBs (`SQLite quick_check`, `BGZF EOF`, `VCF`/`JSON`/`TSV` structure, manifest `Content-Length`) and both references (`BGZF EOF`, `.fai`, `.gzi`); upstream `Content-Length` + **NCBI ClinVar `.md5`** & `SHA-256` verification; HTTP `Range` (`206`) resume on interruptions with automatic clean restart if verification fails; old working databases are never deleted until the new file is completely downloaded and verified.
9. **Fresh offline databases (2026-12-10):** full PC ZIP (~610 MiB) bundles latest **NCBI ClinVar GRCh37 & GRCh38 (2026-12-09)**, **YFull YTree/MTree**, **AADR**, 27 PDFs, and refreshed `update_manifest.json`. Users who want full offline WGS files ready immediately on Linux/Windows can download the 3 files per build from [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) directly into `RustDNAauditPortable/references/`.

---

### v1.2 (2026-12-10 — Intermediate Release, Removed)
- Internal intermediate release used to test multi-part reference archive packaging; removed from GitHub Releases and fully superseded by **`v1.3`** and the permanent **`references`** release.

---

### v1.1 (2026-12-07 — Initial Public Release, Removed)
- **Removed from GitHub Releases** and replaced by **`v1.3`** because `v1.1` suffered from a 1–2 hour stall at `20%` during single-stream EBI RefGet `chr1` downloads without progress UI, cross-build `GRCh37`/`GRCh38` local FASTA substitution, Linux/Windows shortcut icon issues, outdated bundled ClinVar databases, and lacked in-app WGS pre-download, run-specific pre-flight consent, offline structural integrity checks, and HTTP `206` resume.
- Original `v1.1` baseline features (all preserved and upgraded in `v1.3`): bundled HTSlib (`samtools` / `samtools.exe` / Android `libsamtools.so`), offline rCRS, 12-system ISBT blood groups, direct CRAM ClinVar screening, `chrX` AIMs & F1 cross-analysis, 27 UI languages & PDF guides.

---

<a id="español"></a>

## Español

### v1.3 (2026-12-11) — Alojamiento permanente de referencias WGS, motor CRAM rápido, corrección de accesos directos y bases actualizadas

> *Nota: Tanto `v1.1` como `v1.2` han sido **eliminadas** de GitHub Releases y sustituidas por completo por `v1.3` (`v1.1` debido al bloqueo de 1–2 h en `chr1` vía EBI RefGet, sustitución errónea `GRCh37`/`GRCh38`, problemas de iconos en accesos directos y bases ClinVar obsoletas; `v1.2` por ser un experimento interno de archivos divididos).*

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
7. **Descarga reanudable vía `raw.githubusercontent.com` + CA de Android 14/15 y `WakeLock`:** `Ancestry Calculators` (55 archivos) y `Modern Ethnic Oracle Sheets` (37 archivos) se descargan por archivo con progreso real en MB; el APK de Android (`versionCode=8`) añade CA del sistema/usuario de Android 14/15 y `PARTIAL_WAKE_LOCK`.
8. **Descarga previa de GRCh37/GRCh38 en la app, comprobación previa por ejecución, integridad sin conexión y reemplazo atómico:**
   - **Actualizar bases de datos** incorpora botones separados para **GRCh37 (`hs37`)** y **GRCh38 (`hs38`)** (indicando qué plataformas usan GRCh38 frente a GRCh37; GitHub primero y respaldo automático a espejos rápidos NCBI / 1000 Genomes / UCSC / Ensembl; omite archivos íntegros locales) para poder desconectar Internet antes del análisis WGS (*air-gap* / cortafuegos / `unshare -n`).
   - **Comprobación previa específica por ejecución:** verifica solo las bases y la referencia requeridas por los archivos y módulos elegidos — sin avisos si todo lo necesario ya está en local; pide permiso para descargar únicamente lo que falta o permite ejecutar estrictamente sin red (`0` conexiones) con advertencia clara.
   - **Validación local sin conexión (`~20 ms`) + reanudación HTTP `206` + reemplazo seguro:** verifica la estructura de las 12 bases y ambas referencias (`SQLite quick_check`, `BGZF EOF`, `VCF`/`JSON`/`TSV`, `Content-Length`, `SHA-256` y `NCBI MD5`), reanuda descargas interrumpidas con reinicio limpio ante fallos y nunca elimina una base antigua válida hasta verificar por completo la nueva.
9. **Paquete PC completo (~610 MiB) y bases actualizadas (2026-12-10):** incluye ambos ejecutables, **NCBI ClinVar GRCh37/GRCh38 (2026-12-09)**, **YFull YTree/MTree**, **AADR**, 27 manuales PDF y `update_manifest.json`. Para preinstalación manual WGS en Linux/Windows, coloque los 3 archivos desde [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) en `RustDNAauditPortable/references/`.

---

### v1.2 (2026-12-10 — Versión intermedia, eliminada)
- Versión intermedia interna utilizada para probar paquetes divididos de referencias; eliminada de GitHub Releases y sustituida por completo por **`v1.3`** y el lanzamiento permanente **`references`**.

---

### v1.1 (2026-12-07 — Lanzamiento público inicial, eliminado)
- **Eliminado de GitHub Releases** y sustituido por **`v1.3`** debido al bloqueo de 1–2 horas en `20%` al descargar `chr1` en un solo flujo desde EBI RefGet sin indicador de progreso, la sustitución errónea entre `GRCh37` y `GRCh38`, los problemas de accesos directos/iconos, las bases ClinVar obsoletas y la ausencia de descarga previa WGS, comprobación previa por ejecución, validación de integridad sin conexión y reanudación HTTP `206`.
- Todas las capacidades base de `v1.1` (motor HTSlib, 12 sistemas ISBT, cribado ClinVar directo en CRAM, auditoría `chrX` / F1, 27 idiomas y guías PDF) se conservan y amplían en `v1.3`.

---

<a id="русский"></a>

## Русский

### v1.3 (2026-12-11) — Постоянное хранилище WGS-референсов, быстрый движок CRAM, исправление ярлыков и свежие базы

> *Примечание: Оба предыдущих релиза — `v1.1` и `v1.2` — **полностью удалены** из GitHub Releases и заменены на `v1.3` (`v1.1` — из-за зависания на 1–2 часа на `chr1` при однопоточной загрузке EBI RefGet, подмены `GRCh37`/`GRCh38`, проблем с ярлыками/иконками и устаревших баз ClinVar; `v1.2` — как внутренний промежуточный эксперимент с разбиением тяжёлых архивов).*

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
7. **Надёжная докачка баз через `raw.githubusercontent.com` + CA Android 14/15 и `WakeLock`:** `Ancestry Calculators` (55 файлов) и `Modern Ethnic Oracle Sheets` (37 файлов) скачиваются с докачкой и счётчиком файлов/МБ; в Android APK (`versionCode=8`) добавлены системные APEX/пользовательские CA и `PARTIAL_WAKE_LOCK`, а распаковка `.tar.gz` переведена на безопасный `io::copy` в `spawn_blocking`.
8. **Предзагрузка GRCh37/GRCh38 в окне баз, адресная предполётная проверка, офлайн-контроль целостности и безопасное обновление:**
   - В окне **«Обновление баз данных»** появились отдельные пункты предзагрузки **GRCh37 (`hs37`)** и **GRCh38 (`hs38`)** (с пояснением, какие площадки используют GRCh38, а какие GRCh37; сначала GitHub, при неудаче — быстрые зеркала NCBI / 1000 Genomes / UCSC / Ensembl; целые локальные файлы пропускаются), чтобы пользователь мог скачать всё заранее и затем полностью отключить интернет (*air-gap* / фаервол / `unshare -n`).
   - **Адресная предполётная проверка:** перед стартом проверяет строго те БД и референс, которые нужны именно для выбранных файлов ДНК, пола и отмеченных тестов — никаких предупреждений, если нужный набор уже есть локально; при нехватке спрашивает разрешение докачать только недостающее либо запустить тест строго без сети (`0` обращений в интернет) с честным предупреждением.
   - **Локальная проверка целостности (`~20 мс`, без сети) + докачка HTTP `206` + атомарная замена:** проверяет структуру всех 12 БД (`SQLite quick_check`, `BGZF EOF`, `VCF`/`JSON`/`TSV`, `Content-Length`) и обоих референсов (`BGZF EOF`, `.fai`, `.gzi`), сверяет `SHA-256` и официальный `NCBI MD5` для ClinVar, докачивает прерванные файлы по `HTTP Range` с автоперекачиванием при сбое и не удаляет старую рабочую базу, пока новая не скачается и не пройдёт все проверки.
9. **Полный офлайн PC-архив (~610 MiB) и свежие базы (10 декабря 2026):** включает оба бинарника, свежие **NCBI ClinVar GRCh37/GRCh38 (9 декабря 2026)**, **YFull YTree/MTree**, **AADR**, 27 PDF и `update_manifest.json`. Для ручной офлайн-установки WGS на Linux/Windows скачайте 3 файла со страницы [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) в `RustDNAauditPortable/references/`.

---

### v1.2 (2026-12-10 — промежуточный релиз, удалён)
- Внутренний промежуточный релиз (тестирование разбиения архивов с референсами); полностью удалён из GitHub Releases и заменён финальной архитектурой **`v1.3`** + постоянный релиз **`references`**.

---

### v1.1 (2026-12-07 — первый публичный релиз, удалён)
- **Удалён из GitHub Releases** и заменён на **`v1.3`** из-за критического зависания на `20%` (1–2 часа при однопоточной загрузке `chr1` с EBI RefGet без индикации прогресса), ошибочной подмены локальных референсов `GRCh37`/`GRCh38`, проблем с ярлыками и иконками на Linux/Windows, устаревших встроенных баз ClinVar и отсутствия предзагрузки WGS-референсов, адресной предполётной проверки, офлайн-контроля целостности и докачки HTTP `206`.
- Все базовые возможности `v1.1` (встроенный HTSlib, 12 систем групп крови ISBT, прямой скрининг ClinVar по CRAM, `chrX` / кросс-анализ F1, 27 языков и PDF-руководств) полностью сохранены и расширены в `v1.3`.

---

<a id="简体中文"></a>

## 简体中文

### v1.3 (2026-12-11) — 项目永久参考基因组托管、极速 CRAM 引擎、快捷方式图标修复与最新数据库

> *说明：早期版本 `v1.1` 与过渡版本 `v1.2` 均已从 GitHub Releases **彻底移除** 并由 `v1.3` 全面替代（`v1.1` 因单线程 EBI RefGet 下载 `chr1` 卡死 1–2 小时、`GRCh37`/`GRCh38` 误回退、快捷方式图标问题及 ClinVar 数据库滞后而下架；`v1.2` 为内部多卷打包测试过渡版）。*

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
7. **`raw.githubusercontent.com` 断点续传 + Android 14/15 CA 与 `WakeLock`：** `Ancestry Calculators`（55 个文件）与 `Modern Ethnic Oracle Sheets`（37 个文件）支持分文件断点续传与实时进度；Android APK（`versionCode=8`）支持 Android 14/15 系统/用户 CA 与 `PARTIAL_WAKE_LOCK`，`.tar.gz` 解压改为安全的 `io::copy`。
8. **程序内预下载 GRCh37/GRCh38、精准运行前检查、离线完整性校验与原子安全更新：**
   - **「更新数据库」** 窗口新增 **GRCh37（`hs37`）** 与 **GRCh38（`hs38`）** 独立预下载项（注明使用 GRCh38 与 GRCh37 的平台；优先 GitHub，失败自动回退 NCBI / 1000 Genomes / UCSC / Ensembl 高速镜像；已完整校验的本地文件自动跳过），方便用户提前下载后彻底断网运行全基因组分析（*air-gap* / 防火墙 / `unshare -n`）。
   - **按本次配置精准检查：** 仅校验所选 DNA 文件、性别及已勾选模块真正需要的数据库和参考基因组——所需项已齐备时不弹任何警告；缺失时明确征询是否仅下载缺失项，或允许在严格零联网模式下继续（并给出不完整数据提示）。
   - **离线结构校验（约 20 ms）+ HTTP `206` 续传 + 原子替换：** 本地零联网校验全部 12 个数据库（`SQLite quick_check`、`BGZF EOF`、`VCF`/`JSON`/`TSV` 结构、本地清单大小）与双参考基因组，下载时核对 `Content-Length`、`SHA-256` 与 **NCBI ClinVar `.md5`**，支持断点续传与校验失败自动重下，且新文件全部校验通过前绝不删除旧工作数据库。
9. **完整 PC 离线压缩包（约 610 MiB）与最新数据库（2026-12-10）：** 内置双平台独立程序、最新 **NCBI ClinVar GRCh37/GRCh38（2026-12-09）**、**YFull YTree/MTree**、**AADR**、27 份 PDF 手册及 `update_manifest.json`。Linux/Windows 手动预装参考基因组可将 [`releases/tag/references`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/tag/references) 的 3 个文件放入 `RustDNAauditPortable/references/`。

---

### v1.2 (2026-12-10 — 过渡版本，已移除)
- 内部过渡版本（用于测试分卷参考基因组打包方案）；已从 GitHub Releases 删除，由 **`v1.3`** 与永久 **`references`** 发布页全面替代。

---

### v1.1 (2026-12-07 — 首个公开发布版本，已移除)
- **已从 GitHub Releases 移除** 并由 **`v1.3`** 替代：原 `v1.1` 存在单线程 EBI RefGet 下载 `chr1` 卡在 `20%` 长达 1–2 小时且无进度条、`GRCh37`/`GRCh38` 本地参考误替换、Linux/Windows 快捷方式图标异常、内置 ClinVar 数据库滞后等问题，且缺少程序内 WGS 参考预下载、精准运行前检查、离线完整性校验及 HTTP `206` 断点续传。
- `v1.1` 的全部核心功能（内置 HTSlib、12 套 ISBT 血型、CRAM 直接 ClinVar 筛查、`chrX` / F1 交叉分析、27 种语言与 PDF 指南）均已在 `v1.3` 中完整保留并大幅升级。
