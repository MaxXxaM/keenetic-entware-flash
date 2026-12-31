# Keenetic Entware Flash

**Подготовка USB-флешки для Entware на Keenetic роутерах — одной командой.**

[English](README.md) | [中文](README.zh.md)

## Быстрый старт

Вставьте USB-флешку и выполните:

```bash
git clone https://github.com/MaxXxaM/keenetic-entware-flash.git
cd keenetic-entware-flash
sudo ./run.sh
```

Скрипт покажет доступные USB-устройства:

```
============================================
 Select USB device
============================================

  1) /dev/disk4 — USB DISK 2.0 (15.5 GB)
  2) /dev/disk6 — MassStorageClass (64.9 GB)

  0) Cancel

Select device [1-2]:
```

Docker-образ скачивается автоматически. Если реестр недоступен — собирается локально.

## Требования

Что нужно — зависит от запускаемого скрипта:

| Скрипт | macOS | Linux |
|--------|-------|-------|
| `run.sh` (запись флешки) | Docker Desktop | Docker |
| `clone.sh backup` | встроено (`dd`, `diskutil`) | встроено (`dd`, `lsblk`) |
| `clone.sh restore` (с авто-расширением) | Docker Desktop | `parted`, `e2fsprogs`, `util-linux`, `kpartx`, `gdisk` |
| `clone.sh restore --no-expand` | встроено | встроено |
| `check.sh` (quick / full / write) | встроено | встроено |
| `check.sh entware` (глубокая проверка) | `e2fsprogs` (Docker не нужен) | `e2fsprogs` |

### macOS

```bash
# Docker Desktop — нужен для run.sh и для clone.sh restore с расширением ext4.
# macOS не умеет менять размер ext4 нативно, поэтому это делает Linux-контейнер.
brew install --cask docker
# затем один раз запустите Docker Desktop, чтобы поднялся демон

# e2fsprogs — нужен для check.sh entware и проверки целостности ext4.
# Даёт e2fsck и debugfs. Homebrew ставит keg-only (не в PATH);
# check.sh находит их в кеге автоматически.
brew install e2fsprogs

# ddrescue — нужен только для спасения умирающей флешки (см. «Восстановление умирающей флешки»).
brew install ddrescue
```

> В Docker Desktop file sharing должен разрешать `/Users` (по умолчанию так и есть).
> `clone.sh` кладёт временные образы в `~/.cache/keenetic-flash`, чтобы контейнер
> мог их примонтировать.

### Linux

```bash
# Debian / Ubuntu (и большинство хостов-роутеров)
sudo apt install docker.io parted e2fsprogs util-linux kpartx gdisk gddrescue

# Docker на Linux опционален: clone.sh расширяет ext4 нативно, если есть parted,
# e2fsprogs, util-linux и kpartx. Docker используется как fallback / для run.sh.
```

## Поддерживаемые модели

| Архитектура | Модели | `ARCH` |
|---|---|---|
| **MIPSEL** (по умолчанию) | Keenetic Ultra, Giga, Viva, Extra, Air, City, Omni, Lite, Start, KN-1010–KN-2310 | `mipsel` |
| **MIPS** | KN-2410, KN-2510, KN-2010, KN-3610 | `mips` |
| **AARCH64** | Keenetic Peak, Titan, Hopper, KN-2710, KN-2810, KN-2910, KN-3510 | `aarch64` |

## Параметры

| Переменная | Описание | По умолчанию |
|---|---|---|
| `ARCH` | Архитектура: `mipsel`, `mips`, `aarch64` | `mipsel` |
| `SWAP_SIZE` | Размер swap-раздела в МБ | `1024` |
| `PARTITION_TABLE` | Таблица разделов: `mbr` или `gpt` | `mbr` |
| `SKIP_ENTWARE` | Пропустить установщик Entware (`1` — пропустить) | `0` |

## Примеры

```bash
# Интерактивный выбор флешки
sudo ./run.sh

# Указать устройство напрямую
sudo ./run.sh /dev/disk4          # macOS
sudo ./run.sh /dev/sdb            # Linux

# AArch64 (Peak, Titan, Hopper) с GPT и 512MB swap
sudo ARCH=aarch64 SWAP_SIZE=512 PARTITION_TABLE=gpt ./run.sh

# Только разметка, без Entware
sudo SKIP_ENTWARE=1 ./run.sh
```

## Прямой запуск через Docker (Linux)

```bash
docker run --rm -it --privileged \
  -v /dev/sdb:/dev/target \
  ghcr.io/maxxxam/keenetic-entware-flash:main
```

## macOS: Ручная подготовка (без Docker)

Если вы не хотите устанавливать Docker, можно подготовить флешку напрямую в macOS.

### Требования

```bash
brew install e2fsprogs
```

### Шаги

1. Вставьте USB-флешку и найдите её идентификатор:

```bash
diskutil list external physical
```

Найдите вашу флешку (например, `/dev/disk4`). **Перепроверьте номер диска** — выбор неправильного диска уничтожит данные.

2. Создайте таблицу разделов MBR с двумя разделами (замените `disk4` на ваш диск):

```bash
sudo diskutil partitionDisk /dev/disk4 MBRFormat \
  "MS-DOS FAT32" "SWAP" 1024M \
  "MS-DOS FAT32" "OPKG" R
```

Это создаст:
- **Раздел 1** — 1 ГБ для SWAP
- **Раздел 2** — оставшееся место для данных Entware

3. Переформатируйте раздел 2 в ext4:

```bash
diskutil unmountDisk /dev/disk4
sudo $(brew --prefix e2fsprogs)/sbin/mkfs.ext4 -O ^metadata_csum -L OPKG -F /dev/disk4s2
```

4. Извлеките флешку:

```bash
diskutil eject /dev/disk4
```

5. Вставьте флешку в Keenetic роутер и следуйте шагам из раздела [После записи](#после-записи).

> **Примечание:** SWAP-раздел будет автоматически инициализирован init-скриптом на роутере (`mkswap` + `swapon`). Роутер сам скачает Entware при включении компонента OPKG — требуется подключение к интернету.

### Настройки

- **Размер swap**: замените `1024M` на нужный размер (например, `512M`, `2048M`)
- **GPT вместо MBR**: замените `MBRFormat` на `GPTFormat`

## Как это работает

1. `run.sh` показывает список USB-устройств и предлагает выбрать
2. Скачивает готовый Docker-образ (или собирает локально при недоступности)
3. На macOS создаёт временный образ диска, на Linux пробрасывает устройство напрямую
4. Контейнер создаёт таблицу разделов MBR/GPT:
   - **Раздел 1** — SWAP
   - **Раздел 2** — EXT4 (метка: OPKG) с установщиком Entware
5. На macOS записывает образ на флешку (пропуская пустые блоки для скорости)
6. Готово — вставляйте флешку в роутер

## После записи

### Шаг 1: Установка OPKG

1. Вставьте USB-флешку в Keenetic роутер
2. Откройте веб-интерфейс роутера (обычно http://192.168.1.1)
3. Перейдите в **Управление** → **Общие настройки** → **Обновления и компоненты**
4. Найдите и установите **Менеджер пакетов OPKG**:
   > Позволяет устанавливать пакеты OpenWRT для расширения возможностей интернет-центра.
   > Обсуждение работы интернет-центра с открытыми пакетами ведется на форуме [forum.keenetic.ru](https://forum.keenetic.ru). Техническая поддержка Keenetic такие вопросы не рассматривает.
5. Роутер перезагрузится и начнёт установку Entware автоматически

Процесс установки можно наблюдать в журнале роутера:
**Диагностика** → **Общие** → **Журнал** (`/diagnostics/general/log`)

По завершении вы увидите:
```
[5/5] Установка системы пакетов "Entware" завершена!
Не забудьте сменить пароль и номер порта!
```

### Шаг 2: Смена пароля и настройка SSH

После установки Entware предоставляет собственный SSH-доступ (Dropbear):
- **Логин:** `root`
- **Пароль:** `keenetic`
- **Порт:** `222`

Подключитесь и сразу смените пароль по умолчанию:

```bash
ssh root@192.168.1.1 -p 222

passwd root
# Changing password for root
# New password:
# Retype password:
# passwd: password for root changed by root
```

Обновите список пакетов и установленные пакеты:

```bash
opkg update
opkg upgrade
```

#### Настройка SSH-портов

После установки Entware у вас будет два SSH-сервиса. Рекомендуется перенести встроенный SSH Keenetic на другой порт, чтобы избежать конфликтов:

**Вариант А: Через веб-интерфейс**
1. Откройте веб-интерфейс роутера → **Управление** → **Общие настройки**
2. Найдите раздел **Командная строка** или **Удалённый доступ**
3. Измените порт SSH с `22` на `2222`

**Вариант Б: Через CLI Keenetic**
```bash
ssh admin@192.168.1.1 -p 22

(config)> ip ssh
(config-ssh)> port 2222
(config-ssh)> exit
(config)> system configuration save
```

После настройки у вас будет два раздельных SSH-подключения:

```bash
# CLI Keenetic (управление роутером)
ssh admin@192.168.1.1 -p 2222

# Entware shell (полноценная Linux-среда)
ssh root@192.168.1.1 -p 22
```

> Порт SSH Entware можно изменить в `/opt/etc/config/dropbear.conf` при необходимости.

### Шаг 3: Включение SWAP (рекомендуется)

Swap значительно повышает стабильность при работе нескольких пакетов Entware. SWAP **не активируется автоматически** без init-скрипта — после каждой перезагрузки роутера `free -m` покажет `Swap: 0`.

Скрипт автозапуска уже записан на флешку при прошивке. Он сам определяет SWAP раздел (по метке OPKG на соседнем разделе) и выполняет `mkswap` + `swapon`.

Подключитесь к Entware по SSH и выполните:

Скопируйте скрипт в автозагрузку:

```bash
cp /opt/scripts/S01swap /opt/etc/init.d/S01swap && chmod +x /opt/etc/init.d/S01swap
```

Запустите — скрипт сам найдёт раздел, инициализирует и активирует SWAP:

```bash
/opt/etc/init.d/S01swap start
```

Проверьте:

```bash
/opt/etc/init.d/S01swap status
```

```bash
free -m
```

В строке `Swap` должны быть значения (например, `Swap: 1023 MB`).

---

<details>
<summary>Если скрипта нет в /opt/scripts/ — создайте вручную</summary>

Скопируйте и вставьте эту команду целиком (она создаст файл скрипта):

```bash
cat > /opt/etc/init.d/S01swap <<'SWAP'
#!/bin/sh
find_swap() {
    if command -v blkid >/dev/null 2>&1; then
        OPKG=$(blkid -L OPKG 2>/dev/null)
        [ -n "$OPKG" ] && DEV=$(echo "$OPKG" | sed 's/2$/1/') && [ -b "$DEV" ] && echo "$DEV" && return
    fi
    for d in /dev/sda1 /dev/sdb1 /dev/sdc1; do [ -b "$d" ] && echo "$d" && return; done
    return 1
}
case "$1" in
  start)
    DEV=$(find_swap) || { echo "SWAP not found"; exit 1; }
    swapon "$DEV" 2>/dev/null || { mkswap -L SWAP "$DEV" >/dev/null 2>&1; swapon "$DEV"; }
    echo "SWAP started on $DEV"
    ;;
  stop) swapoff -a 2>/dev/null ;;
  restart) "$0" stop; sleep 1; "$0" start ;;
  status) cat /proc/swaps; free -m | grep -i swap ;;
  *) echo "Usage: $0 {start|stop|restart|status}" ;;
esac
SWAP
```

Сделайте скрипт исполняемым:

```bash
chmod +x /opt/etc/init.d/S01swap
```

</details>

---

После перезагрузки роутера SWAP включится автоматически. Проверка:

```bash
free -m
```

```bash
cat /proc/swaps
```

### Шаг 4: Проверка

```bash
# Проверить работу Entware
opkg update
opkg list-installed

# Проверить, что swap активен
free -m
```

Подробнее: [help.keenetic.com](https://help.keenetic.com/hc/ru/articles/360021888880)

## Локальная сборка

```bash
# Стандартная сборка
docker build --platform linux/amd64 -t keenetic-entware-flash .

# Сборка в России (с доступными зеркалами)
docker build --platform linux/amd64 \
  --build-arg BASE_IMAGE=cr.yandex/mirror/ubuntu:22.04 \
  --build-arg APT_MIRROR=http://mirror.yandex.ru \
  -t keenetic-entware-flash .
```

## Клонирование USB (Backup / Restore)

Флешки в роутерах работают 24/7 и могут выходить из строя. Используйте `clone.sh` для создания полного побайтового слепка флешки и восстановления на новый накопитель.

### Backup (USB → файл)

```bash
# Интерактивный выбор флешки
sudo ./clone.sh backup

# Указать устройство напрямую
sudo ./clone.sh backup /dev/disk4          # macOS
sudo ./clone.sh backup /dev/sdb            # Linux

# Указать путь к файлу
sudo ./clone.sh backup /dev/disk4 ~/backup.img

# Сжатый backup (gzip)
sudo ./clone.sh backup --compress
sudo ./clone.sh backup /dev/disk4 --compress
```

По умолчанию сохраняет в `~/keenetic-backup-YYYY-MM-DD.img`

### Restore (файл → USB)

```bash
# Интерактивный выбор флешки
sudo ./clone.sh restore backup.img

# Указать устройство напрямую
sudo ./clone.sh restore backup.img /dev/disk4

# Восстановить точную исходную разметку без расширения раздела 2
sudo ./clone.sh restore backup.img /dev/disk4 --no-expand
```

- Сжатые образы (`.img.gz`) определяются автоматически
- Прогресс backup и restore выводится одной строкой: сколько сделано, сколько всего, сколько осталось и текущая скорость
- Raw-образы записываются точно, включая нулевые блоки
- Если целевая флешка больше образа, раздел 2 (ext4 / OPKG) расширяется автоматически
- На macOS для автоматического расширения ext4 используется Docker, потому что macOS не умеет менять размер ext4 нативно
- Скрипт проверяет, что образ помещается на целевой диск
- Перед записью требуется подтверждение

## Проверка состояния USB

USB-флешки в роутерах работают 24/7 и со временем выходят из строя. `check.sh`
диагностирует состояние накопителя и проверяет корректность клонированной Entware,
чтобы отличить умирающую флешку от исправной до того, как доверить ей данные.

```bash
# Список всех дисков (без sudo) — найти нужный девайс
./check.sh list

# Быстрая проверка: инфо, пробы чтения (начало/середина/конец), скорость, fsck (RO)
sudo ./check.sh quick /dev/disk4        # macOS
sudo ./check.sh quick /dev/sdb          # Linux

# Полное чтение всего устройства (медленно, ловит битые блоки где угодно)
sudo ./check.sh full /dev/disk4

# Проверка клонированной Entware: разделы, fsck ext4, swap, маркеры Entware
sudo ./check.sh entware /dev/disk4

# Деструктивный тест записи/чтения — СТИРАЕТ ВСЕ ДАННЫЕ, только для подозрительной флешки
sudo ./check.sh write /dev/disk4
```

### Режимы

| Режим | Что делает |
|-------|------------|
| `list` | Перечисляет все диски (внутренние + USB). sudo не нужен. |
| `quick` (по умолчанию) | Инфо об устройстве, пробы чтения в начале/середине/конце, скорость последовательного чтения, проверка ФС в read-only. Сэмплирует ~12 МиБ. |
| `full` | Всё из `quick` плюс полное последовательное чтение всего устройства с live-прогрессом (процент, средняя/мгновенная скорость, ETA). Выявляет битые блоки в любом месте. |
| `entware` | Проверяет восстановленную флешку Keenetic Entware: разметку, магию ext4, целостность `e2fsck`, swap-раздел (по метке тома `SWAP`) и маркеры Entware (`/opt`, `/bin/opkg`, `/etc/opkg.conf`, `/etc/init.d`). |
| `write` | **Деструктивный.** Перезаписывает первые 256 МиБ случайным паттерном и сверяет чтение. Требует ввести `YES`. Только чтобы подтвердить, что флешка умирает. |

### Глубокая проверка (рекомендуется для `entware` и `quick`)

Этапы `entware` и проверки ФС требуют утилит `e2fsprogs` (`e2fsck`, `debugfs`).
На macOS они не входят в систему, а Homebrew ставит их keg-only — `check.sh`
находит их в кеге автоматически, но сначала их надо установить:

```bash
brew install e2fsprogs            # macOS
sudo apt install e2fsprogs        # Debian / Ubuntu / хост-роутер на Linux
```

Без `e2fsprogs` `check.sh` всё равно определит типы разделов по сигнатурам на
диске, но не сможет проверить целостность и показать содержимое ФС.

### Восстановление умирающей флешки

Если `full` или бэкап обрывается с `Input/output error` или
`OSError: [Errno 6] Device not configured` — контроллер флешки умирает, обычный
`dd` останавливается на первом битом секторе. Используйте `ddrescue`: он
пропускает ошибки, повторяет попытки и хранит карту, позволяя продолжить после
передёргивания:

```bash
brew install ddrescue                                            # macOS
sudo ddrescue -d -r0 -b 4096 /dev/rdisk4 rescue.img rescue.map   # быстрый первый проход
sudo ddrescue -d -r3 -R      /dev/rdisk4 rescue.img rescue.map   # повтор по битым зонам
```

Затем починить и восстановить спасённый образ:

```bash
brew install e2fsprogs
sudo ./clone.sh restore rescue.img /dev/diskN
sudo ./check.sh entware /dev/diskN
```

## Решение проблем

**"No external USB devices found"** — вставьте USB-флешку и попробуйте снова.

**"Permission denied"** — запускайте с `sudo`:
```bash
sudo ./run.sh
```

**macOS: "Resource busy"** — скрипт размонтирует диск автоматически, но если не получилось:
```bash
diskutil unmountDisk /dev/diskN
```

**Docker Hub / GHCR недоступен** — скрипт автоматически соберёт образ локально через доступные зеркала.

**Установщик Entware не скачался** — флешка всё равно готова. Установщик зашит в Docker-образ как fallback. Если и он не сработал — роутер скачает Entware сам при включении OPKG.

### После перезагрузки SSH в Entware возвращает `Connection refused`

Если веб-интерфейс Keenetic доступен, а журнал загрузки показывает, что `/opt` смонтирован и `rc.unslung` запущен, проверьте PID-файл Dropbear. В затронутых версиях Entware скрипт `S51dropbear` принимает за Dropbear любой процесс с PID из `/opt/var/run/dropbear.pid`. После перезагрузки этот PID может достаться другому сервису, например `tsmb-server`, и порт `222` останется закрытым. [Ошибка Entware #1260](https://github.com/Entware/entware/issues/1260)

Войдите в веб-интерфейс Keenetic, откройте Web CLI по пути `/a` и выполните команду ниже на вкладке **Parse**. Она покажет PID из файла и путь к исполняемому файлу текущего процесса.

```text
exec sh -c "read -r pid </opt/var/run/dropbear.pid && echo pid=$pid && /opt/bin/busybox readlink /proc/$pid/exe"
```

Если путь принадлежит другому сервису, выполните команду ниже. Она ещё раз проверит PID, сохранит старый файл под именем `dropbear.pid.stale-<PID>` и запустит Dropbear. Используйте `start`. Команды `stop` и `restart` могут завершить чужой процесс.

```text
exec sh -c "src=/opt/var/run/dropbear.pid; read -r pid <$src || exit 1; case $pid in ''|*[!0-9]*) exit 1;; esac; exe=$(/opt/bin/busybox readlink /proc/$pid/exe) || exit 1; case $exe in ''|*dropbear*) exit 1;; esac; dst=$src.stale-$pid; [ ! -e $dst ] && [ ! -L $dst ] && /opt/bin/busybox mv $src $dst && /opt/etc/init.d/S51dropbear start"
```

С компьютера подключитесь к LAN-адресу своего роутера и убедитесь, что команда SSH возвращает `0`. Если SSH дошёл до аутентификации и вернул `Permission denied`, укажите приватный ключ, чей публичный ключ уже разрешён для `root`.

```bash
ssh -p 222 root@192.168.1.1 'id -u'
```

## Лицензия

MIT — см. [LICENSE](LICENSE).
