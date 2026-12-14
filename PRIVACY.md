# Privacy & Offline Verification — RustDNAauditPortable

<p align="center">
  <a href="#english"><strong>English</strong></a> &nbsp;|&nbsp;
  <a href="#español"><strong>Español</strong></a> &nbsp;|&nbsp;
  <a href="#русский"><strong>Русский</strong></a> &nbsp;|&nbsp;
  <a href="#简体中文"><strong>简体中文</strong></a> &nbsp;|&nbsp;
  <a href="README.md"><strong>← Back to README</strong></a>
</p>

---

<a id="english"></a>

## English

Privacy in **RustDNAauditPortable** is designed to be **technically verifiable, not based on trust**. You do not need to take any claim on faith — you can isolate the binary completely from the network and verify its behavior directly on your own machine.

### 1. Network Policy (When Network Is / Isn't Used)

- **Only optional network activity:** downloading or updating public scientific reference databases (**ClinVar**, **AADR**, **YFull YTree/MTree**, **Ancestry/Oracle**, etc.) and optional WGS reference genomes (**GRCh37** / **GRCh38**) from GitHub Releases (with automatic fallback to official public mirrors: NCBI, 1000 Genomes, UCSC, Ensembl) (signed public catalog/support metadata refreshes **only** when you explicitly click **Check & Update Databases** — never on startup).
  - All databases and WGS reference genomes can be pre-downloaded inside **Database Update** *before* loading any DNA files, or downloaded manually and placed into `db/` and `references/`.
- **On startup and during DNA analysis:** **0 outgoing network requests**, **0 telemetry**, **0 analytics**, **0 accounts** (verifiable with `strace` / Wireshark / TCPView).
  - The local web UI binds strictly to the loopback interface **`127.0.0.1:8787`** (or the next free local loopback port in `8787–8800` if `8787` is already in use) and is never exposed to the LAN or internet.

### 2. Local Storage

- **Linux & Windows (strictly portable):** all program files stay inside the portable folder next to the executable:
  - `db/` — verified public reference databases;
  - `references/` — optional WGS reference genomes (`hs37.fa.gz*`, `hs38.fa.gz*`);
  - `cache/` — local UI preferences (`ui_config.json`) and cached signed metadata;
  - `bin/` — auto-extracted static `samtools` / `samtools.exe`;
  - `output/` — generated analysis reports (or any custom output folder you choose; for CRAM files, HTSlib also writes a `.crai` index beside the `.cram` file).
- **Android 15+:** strictly local device storage (app-private local storage for databases/references and your selected local output directory).
- **No hidden cloud backups:** your raw genome is never uploaded or synced anywhere. Deleting the local folders completely erases all program data and reports.

### 3. How to Verify Independently

- **Linux (network namespace isolation):** launch inside a network namespace with no external network interfaces at all (only loopback `127.0.0.1`):
  ```bash
  unshare -r -n sh -c 'ip link set lo up && ./RustDNAaudit_Linux'
  ```
  Or with Firejail:
  ```bash
  firejail --net=none ./RustDNAaudit_Linux
  ```
  *(Open the local `http://127.0.0.1:8787` URL from a browser running inside the same isolated session, or simply disable Wi-Fi/Ethernet after pre-downloading databases/references.)* The entire analysis runs identically with zero network access.
- **Windows:** add an **Outbound Rule → Block** for `RustDNAaudit_Windows.exe` in **Windows Defender Firewall** (or run on an air-gapped PC / inspect live sockets with **Sysinternals TCPView** or **Wireshark**).
- **Android 15+:** after downloading databases (and GRCh37/GRCh38 if analyzing WGS CRAM/BAM), turn on **Airplane Mode** and run the full analysis completely offline.
- **Verifiable Release Checksums (SHA-256):** every release publishes [`SHA256SUMS.txt`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/SHA256SUMS.txt) (and GitHub's built-in `sha256:` asset digests) so you can verify that your binary matches the official release bit-for-bit:
  ```bash
  # Linux
  sha256sum -c SHA256SUMS.txt
  ```
  ```powershell
  # Windows (PowerShell)
  Get-FileHash .\RustDNAaudit_Windows.exe -Algorithm SHA256
  ```

---

<a id="español"></a>

## Español

La privacidad en **RustDNAauditPortable** está diseñada para ser **técnicamente verificable, no basada en la confianza**. Puede aislar por completo el ejecutable de la red y comprobar su comportamiento directamente en su propio equipo.

### 1. Política de red (Cuándo se usa y cuándo NO se usa la red)

- **Única actividad opcional de red:** descarga o actualización de bases de datos científicas públicas (**ClinVar**, **AADR**, **YFull YTree/MTree**, **Ancestry/Oracle**, etc.) y genomas de referencia WGS opcionales (**GRCh37** / **GRCh38**) desde GitHub Releases (con respaldo automático a espejos públicos oficiales: NCBI, 1000 Genomes, UCSC, Ensembl) (los metadatos públicos firmados se actualizan **únicamente** al pulsar explícitamente **Comprobar y actualizar bases de datos**, nunca al iniciar).
  - Todas las bases y referencias pueden descargarse previamente en **Actualizar bases de datos** *antes* de abrir sus archivos de ADN, o colocarse manualmente en `db/` y `references/`.
- **Al iniciar y durante el análisis de ADN:** **0 peticiones salientes**, **0 telemetría**, **0 analítica**, **0 cuentas**.
  - La interfaz web local escucha estrictamente en **`127.0.0.1:8787`** (o el siguiente puerto loopback libre en `8787–8800`) y nunca se expone a la red local ni a Internet.

### 2. Almacenamiento local

- **Linux y Windows (estrictamente portátil):** todos los archivos permanecen en la carpeta del programa junto al ejecutable:
  - `db/` — bases de datos públicas verificadas;
  - `references/` — genomas de referencia WGS opcionales (`hs37.fa.gz*`, `hs38.fa.gz*`);
  - `cache/` — preferencias locales de interfaz (`ui_config.json`) y caché de metadatos firmados;
  - `bin/` — `samtools` / `samtools.exe` estático autoextraído;
  - `output/` — informes generados (o la carpeta local elegida; para CRAM se crea un índice `.crai` junto al archivo `.cram`).
- **Android 15+:** exclusivamente almacenamiento local del dispositivo.
- **Sin copias ocultas en la nube:** su genoma bruto no se envía ni se sincroniza nunca; eliminar las carpetas locales borra los datos por completo.

### 3. Cómo verificarlo usted mismo

- **Linux:** ejecute en un espacio de nombres de red totalmente aislado (sin más interfaz que `127.0.0.1`):
  ```bash
  unshare -r -n sh -c 'ip link set lo up && ./RustDNAaudit_Linux'
  # o con Firejail:
  firejail --net=none ./RustDNAaudit_Linux
  ```
- **Windows:** cree una regla de bloqueo de tráfico saliente para `RustDNAaudit_Windows.exe` en **Windows Defender Firewall** (o ejecute en modo *air-gap* / verifique con **Sysinternals TCPView** o **Wireshark**).
- **Android 15+:** active el **Modo Avión** tras descargar las bases (y GRCh37/GRCh38 si analiza CRAM/BAM) y ejecute el análisis completo sin conexión.
- **Sumas de comprobación verificables (SHA-256):** cada versión incluye [`SHA256SUMS.txt`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/SHA256SUMS.txt) (y los hashes `sha256:` nativos de GitHub Releases):
  ```bash
  # Linux
  sha256sum -c SHA256SUMS.txt
  ```
  ```powershell
  # Windows (PowerShell)
  Get-FileHash .\RustDNAaudit_Windows.exe -Algorithm SHA256
  ```

---

<a id="русский"></a>

## Русский

Приватность в **RustDNAauditPortable** строится на **технической проверяемости, а не «на слово»**. Вы можете полностью изолировать программу от сети и самостоятельно убедиться в отсутствии сетевой активности во время анализа.

### 1. Чёткая сетевая политика (когда сеть используется, а когда — нет)

- **Единственный момент, когда используется сеть:** опциональная загрузка или обновление публичных научных справочных баз (**ClinVar**, **AADR**, **YFull YTree/MTree**, **Ancestry/Oracle** и др.) и полногеномных референсов (**GRCh37** / **GRCh38**) с GitHub Releases (с резервом на официальные публичные зеркала NCBI, 1000 Genomes, UCSC, Ensembl) (подписанные публичные метаданные каталога и поддержки обновляются **только** при явном нажатии **«Проверить и обновить базы»**, а не при запуске программы).
  - Все нужные базы и референсы можно заранее скачать через окно **«Обновление баз данных»** *до* выбора файлов ДНК или скачать вручную и положить в `db/` и `references/`.
- **При запуске и во время анализа ДНК:** **0 исходящих запросов**, **0 телеметрии**, **0 аналитики**, **0 учётных записей** (проверяется в `strace`, Wireshark или TCPView).
  - Локальный веб-интерфейс слушает строго локальный loopback **`127.0.0.1:8787`** (или следующий свободный локальный порт из диапазона `8787–8800`, если `8787` занят) и никогда не открывается наружу в локальную сеть или интернет.

### 2. Локальное хранение данных

- **Linux и Windows (строго портативно):** все файлы программы хранятся исключительно в папке рядом с исполняемым файлом:
  - `db/` — проверенные публичные справочные базы данных;
  - `references/` — опциональные WGS-референсы (`hs37.fa.gz*`, `hs38.fa.gz*`);
  - `cache/` — локальные настройки интерфейса (`ui_config.json`) и кэш подписанных метаданных;
  - `bin/` — автоматически извлечённый статический `samtools` / `samtools.exe`;
  - `output/` — сгенерированные отчёты (или выбранная вами локальная папка; для CRAM индекс `.crai` создаётся рядом с самим файлом `.cram`).
- **Android 15+:** только локальное хранилище устройства (приватная папка приложения для баз/референсов и выбранная вами локальная папка результатов).
- **Никаких скрытых облачных бэкапов:** сырой геном никуда не отправляется и не синхронизируется; удаление локальных папок полностью стирает все данные.

### 3. Как самостоятельно проверить отсутствие сетевых запросов

- **Linux:** запуск в полностью изолированном сетевом пространстве имён (кроме `127.0.0.1` сетевых интерфейсов нет вообще):
  ```bash
  unshare -r -n sh -c 'ip link set lo up && ./RustDNAaudit_Linux'
  # либо через Firejail:
  firejail --net=none ./RustDNAaudit_Linux
  ```
  *(Откройте `http://127.0.0.1:8787` в браузере внутри этой же изолированной сессии либо просто отключите Wi-Fi/Ethernet после предзагрузки баз и референсов.)* Анализ проходит в полном объёме без сети.
- **Windows:** добавьте правило блокировки всего исходящего трафика для `RustDNAaudit_Windows.exe` в **Брандмауэре Защитника Windows (Windows Defender Firewall)** — либо запускайте в режиме *air-gap* / контролируйте соединения через **Sysinternals TCPView** или **Wireshark**.
- **Android 15+:** переведите смартфон в **Авиарежим (Airplane Mode)** после загрузки баз (и GRCh37/GRCh38 для анализа CRAM/BAM) — анализ полностью работает офлайн.
- **Проверяемость сборок (SHA-256):** для каждого релиза публикуется файл [`SHA256SUMS.txt`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/SHA256SUMS.txt) (а также встроенные SHA-256 дайджесты GitHub Releases), позволяющий побитово сверить скачанные файлы:
  ```bash
  # Linux
  sha256sum -c SHA256SUMS.txt
  ```
  ```powershell
  # Windows (PowerShell)
  Get-FileHash .\RustDNAaudit_Windows.exe -Algorithm SHA256
  ```

---

<a id="简体中文"></a>

## 简体中文

**RustDNAauditPortable** 的隐私保护坚持 **「技术可验证，而非口头承诺」**。您可以将程序完全与网络隔离，在自己的设备上直接验证其行为。

### 1. 明确的网络策略（何时联网 / 何时绝不联网）

- **唯一可选的联网场景：** 从 GitHub Releases 下载或更新公开科学参考数据库（**ClinVar**、**AADR**、**YFull YTree/MTree**、**Ancestry/Oracle** 等）及可选全基因组参考序列（**GRCh37** / **GRCh38**，不可达时自动切换 NCBI、1000 Genomes、UCSC、Ensembl 等官方公开镜像）（已签名的公开目录与支持元数据 **仅** 在您主动点击 **「检查并更新数据库」** 时刷新，启动时绝不联网）。
  - 所有数据库和参考基因组均可在导入 DNA 文件 *之前* 于 **「更新数据库」** 窗口预下载，也可手动下载后放入 `db/` 与 `references/` 目录。
- **启动及 DNA 分析期间：** **0 次对外网络请求**、**0 遥测**、**0 行为统计**、**0 账号登录**。
  - 本地 Web 界面严格仅监听回环地址 **`127.0.0.1:8787`**（如被占用则顺延至 `8787–8800` 本地回环端口），绝不对局域网或公网开放。

### 2. 本地数据存储

- **Linux 与 Windows（纯绿色便携）：** 所有文件均保存在可执行文件同级目录下：
  - `db/` — 已校验的公开参考数据库；
  - `references/` — 可选全基因组参考序列（`hs37.fa.gz*`、`hs38.fa.gz*`）；
  - `cache/` — 本地界面配置（`ui_config.json`）与签名元数据缓存；
  - `bin/` — 自动释放的静态 `samtools` / `samtools.exe`；
  - `output/` — 生成的分析报告（或您自选的本地输出目录；CRAM 的 `.crai` 索引生成在 `.cram` 同级目录）。
- **Android 15+：** 仅保存在设备本地存储中。
- **无隐藏云备份：** 原始基因数据绝不上传或同步到任何服务器；删除本地文件夹即可彻底清除所有数据。

### 3. 如何独立验证零联网行为

- **Linux：** 在完全隔离的网络命名空间中运行（除 `127.0.0.1` 外无任何外部网卡）：
  ```bash
  unshare -r -n sh -c 'ip link set lo up && ./RustDNAaudit_Linux'
  # 或使用 Firejail：
  firejail --net=none ./RustDNAaudit_Linux
  ```
- **Windows：** 在 **Windows Defender 防火墙** 中为 `RustDNAaudit_Windows.exe` 添加出站阻止规则（或在物理隔离 *air-gap* 环境运行，或使用 **Sysinternals TCPView** / **Wireshark** 实时抓包核查）。
- **Android 15+：** 下载完数据库（及 CRAM/BAM 所需的 GRCh37/GRCh38）后开启 **飞行模式（Airplane Mode）**，全流程可 100% 离线运行。
- **构建可校验性（SHA-256）：** 每次发布均附带 [`SHA256SUMS.txt`](https://github.com/RustVibeCoder/RustDNAauditPortable/releases/latest/download/SHA256SUMS.txt)（以及 GitHub Releases 原生 `sha256:` 校验值）：
  ```bash
  # Linux
  sha256sum -c SHA256SUMS.txt
  ```
  ```powershell
  # Windows (PowerShell)
  Get-FileHash .\RustDNAaudit_Windows.exe -Algorithm SHA256
  ```
