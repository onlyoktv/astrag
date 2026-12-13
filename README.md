# AstraG — Нативный C-сервер цифрового ТВ и IPTV-вещания (в стиле Cesbo Astra)

Автономный однофайловый сервер приёма, буферизации и раздачи цифровых телевизионных потоков (**MPEG-TS / HLS / HTTP / HTTPS / UDP / RTP**) с встроенной веб-панелью управления, полностью повторяющий архитектуру и установку классического **Cesbo Astra** (`astrag init`, `astrag remove`, `systemctl start astrag`).

Начиная с версии **2.0.0**, AstraG полностью написана на чистом **C** (исходники в `c_src/`):
- **Один полностью статический ELF-бинарник `astrag` (~4.6 МБ, `musl + OpenSSL + zlib` внутри)** — никаких зависимостей Python, `fastapi`, `uvicorn`, `pip`, `libssl.so.3`, `glibc` и распаковки в `/opt/astrag`. Работает на любом Linux `x86_64` (Ubuntu 18.04–24.04, Debian 10–12+, CentOS, Alpine).
- **Встроенный веб-интерфейс** — сжатые gzip-ресурсы (`index.html`, `mod.js`, `account.html`, `favicon.png`) вшиты прямо в бинарник (`c_src/www_embed.h`).
- **Двойная HLS-буферизация из `astron` (`cseg` + `oseg_t->data`)** — каждый HLS-сегмент собирается в собственный буфер с префиксом PAT/PMT поверх кольцевого буфера `ch->ring`, чтобы перезапись кольца не рвала HLS-сегменты у зрителей.
- **Режим «По запросу» (`IN_IDLE`)** — каналы без зрителей и активного `output` находятся в состоянии `Inactive` (0% CPU, 0 МБ буфера), мгновенно просыпаются по запросу `/play/<id>` и засыпают через 20 сек после ухода последнего зрителя.
- **Сквозной прокси кластера** — асинхронная синхронизация каналов с удалённых узлов (`Settings → Servers`) и проксирование без лишней промежуточной перепаковки.

---

## Скриншоты интерфейса

### Окно входа в веб-панель AstraG
![Вход в AstraG](docs/screenshots/astrag-login.png)

### Основное окно управления потоками (Dashboard)
![Основное окно AstraG](docs/screenshots/astrag-main.png)

---

## Установка на сервер (любой Linux `x86_64`: Ubuntu 18.04–24.04, Debian 10–12+, CentOS)

### Вариант 1: Установка одним бинарником `astrag` (как в оригинальной Cesbo Astra)

Скачайте готовый нативный ELF-бинарник `astrag` (~300 КБ) в `/usr/bin/astrag`, сделайте его исполняемым и зарегистрируйте системный сервис:

```bash
sudo curl -Lo /usr/bin/astrag https://raw.githubusercontent.com/udemika/astrag/main/astrag
sudo chmod +x /usr/bin/astrag
sudo astrag init 8000
sudo systemctl start astrag
sudo systemctl enable astrag
```

#### То же самое одной командой (быстрая установка и автозапуск):

```bash
sudo curl -Lo /usr/bin/astrag https://raw.githubusercontent.com/udemika/astrag/main/astrag && sudo chmod +x /usr/bin/astrag && sudo astrag init 8000 --start
```

> Никаких `apt-get install python3-*`, никаких виртуальных окружений и `/opt/astrag`: `astrag init` сразу создаёт системного пользователя `astrag`, файл конфигурации `/etc/astrag/astrag.conf` и службу `systemd`. В `htop` работает один процесс **`astrag`**.

---

### Вариант 2: Быстрая установка через `install.sh`

```bash
curl -fsSL https://raw.githubusercontent.com/udemika/astrag/main/install.sh | sudo bash -s -- --start --port 8000
```

---

### Вариант 3: Сборка из исходников C (`c_src/`)

Если требуется собрать под другую архитектуру (ARM64 и др.) или вручную из исходного кода:

```bash
sudo apt-get update && sudo apt-get install -y gcc make libssl-dev zlib1g-dev
git clone --depth 1 https://github.com/udemika/astrag.git
cd astrag/c_src
make
sudo install -m 0755 astrag /usr/bin/astrag
sudo astrag init 8000 --start
```

---

## Вход в веб-интерфейс

После запуска откройте в браузере:

```text
http://<IP_ВАШЕГО_СЕРВЕРА>:8000/
```

Данные для входа по умолчанию:
- **Логин**: `admin`
- **Пароль**: `admin`

*(Пароль можно сразу изменить в верхнем меню **Settings → Users** или **Account**).*

---

## Управление сервисом

```bash
# Запуск / остановка / перезапуск сервера
sudo systemctl start astrag
sudo systemctl stop astrag
sudo systemctl restart astrag

# Статус и логи
sudo systemctl status astrag
sudo journalctl -u astrag -f
```

### Конфигурационный файл `/etc/astrag/astrag.conf`

Все настройки сервера (`port`, `users`, `make_stream`, `categories`, `servers`, `settings`, `hls`) хранятся в едином JSON-файле `/etc/astrag/astrag.conf` (полностью совместимо с предыдущими версиями и с конфигами Astra):

```json
{
  "port": 8000,
  "host": "0.0.0.0",
  "gid": 466560,
  "auth": {
    "enable": true
  },
  "users": {
    "admin": {
      "type": 1,
      "role": "admin",
      "enable": true,
      "password": "admin",
      "created": 1793775989
    }
  },
  "make_stream": []
}
```

### Запуск второго независимого экземпляра на другом порту (например, `8001`)

```bash
sudo astrag init 8001 --start
sudo systemctl status astrag8001
sudo astrag remove 8001 --purge
```

### Сброс пароля администратора через консоль

```bash
sudo astrag reset-password admin НовыйПароль123
sudo systemctl restart astrag
```

---

## Обновление AstraG

```bash
sudo curl -Lo /usr/bin/astrag https://raw.githubusercontent.com/udemika/astrag/main/astrag && sudo chmod +x /usr/bin/astrag && sudo astrag init 8000 --start && sudo systemctl restart astrag
```

---

## Удаление AstraG

```bash
sudo astrag remove
# Или полное удаление со всеми конфигами (/etc/astrag, /var/lib/astrag, /usr/bin/astrag):
sudo astrag remove --purge
```
