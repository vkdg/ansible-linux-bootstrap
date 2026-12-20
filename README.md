# Ansible: базовая подготовка и защита серверов Debian / Ubuntu

Плейбук `playbook.yml` приводит «чистый» сервер Debian / Ubuntu к единому базовому состоянию: настройка ОС (hostname, локаль, часовой пояс, NTP), базовые утилиты, ограничение объёма логов `journald`, автоматические обновления безопасности, усиление SSH, `fail2ban`, файрвол UFW и установка Zabbix Agent 2.

Плейбук применяется ко всем хостам из инвентаря (`hosts: all`) с повышением привилегий (`become: true`).

## Требования

- **Управляющий хост:** Ansible (ansible-core) с коллекциями из `requirements.yml`:
  - `ansible.posix` — модуль `authorized_key`;
  - `community.general` — модули `timezone`, `locale_gen`, `ufw`.
- **Целевые хосты:** Debian / Ubuntu (семейство Debian). Роль `zabbix_agent2` проверяет `ansible_facts['os_family'] == 'Debian'` — у Ubuntu это семейство тоже `Debian`.
- **Доступ:** SSH под пользователем `root` (`ansible_user: root` в `group_vars/all.yml`).
- **SSH-ключ:** на управляющем хосте должен существовать публичный ключ `~/.ssh/id_ed25519.pub` — роль `ssh_setup` добавляет его `root` на целевых хостах. Путь переопределяется переменной `ssh_root_key_path`.

## Быстрый старт

1. Установить коллекции:

```bash
ansible-galaxy collection install -r requirements.yml
```

2. Создать рабочие файлы из примеров (оба рабочих файла в `.gitignore`):

```bash
cp inventory.ini.example inventory.ini
cp group_vars/all.yml.example group_vars/all.yml
```

3. Описать хосты в `inventory.ini` и указать адрес Zabbix-сервера в `group_vars/all.yml`:

```yaml
# group_vars/all.yml
---
ansible_user: root
ansible_python_interpreter: /usr/bin/python3

# Адрес Zabbix Server / Proxy (IP или FQDN)
# оставить пустым "", если сервер ещё не развёрнут
zabbix_server_host: "10.0.0.10"
```

4. Проверить доступность хостов:

```bash
ansible all -m ping
```

5. Прогнать плейбук в режиме проверки, затем применить:

```bash
ansible-playbook playbook.yml --check --diff
ansible-playbook playbook.yml
```

Пример `inventory.ini.example`:

```ini
[web]
srv-web-1  ansible_host=127.0.0.1
srv-web-2  ansible_host=127.0.0.2
```

## Структура проекта

```text
ansible_bootstrap_debian/
├── ansible.cfg                 # настройки Ansible (inventory, roles_path, pipelining, без проверки host key)
├── playbook.yml                # плейбук: порядок ролей и теги
├── requirements.yml            # коллекции Ansible (ansible.posix, community.general)
├── inventory.ini.example       # пример инвентаря (inventory.ini создаётся локально и в git не попадает)
├── group_vars/
│   ├── all.yml.example         # пример общих переменных (all.yml создаётся локально и в git не попадает)
│   └── web.yml                 # пример дополнительных правил UFW для группы web (80/443)
├── roles/
│   ├── system_prep/            # hostname, локаль, часовой пояс, .bashrc, systemd-timesyncd
│   ├── base_packages/          # базовый список пакетов
│   ├── journald/               # ограничения размера и срока хранения логов journald
│   ├── unattended_upgrades/    # автоустановка обновлений безопасности
│   ├── ssh_setup/              # SSH-ключ для root и хардненинг sshd
│   ├── fail2ban/               # защита от перебора (jail.local, backend systemd)
│   ├── ufw/                    # файрвол: deny входящие, allow исходящие, правила
│   └── zabbix_agent2/          # репозиторий, установка и конфиг Zabbix Agent 2
├── .ansible-lint               # конфигурация ansible-lint (profile: basic)
├── .github/workflows/lint.yml  # CI: ansible-lint на push/pull_request в main
├── .gitignore                  # исключает inventory.ini, group_vars/all.yml, .ansible/ и т.д.
└── LICENSE                     # MIT
```

## Роли и теги

Порядок применения ролей задан в `playbook.yml`:

| № | Роль | Теги | Назначение |
|---|------|------|------------|
| 1 | `system_prep` | `prep`, `system` | hostname по RFC 1123, `/etc/hosts`, локали, часовой пояс, `.bashrc`, синхронизация времени |
| 2 | `base_packages` | `packages`, `base` | установка базового набора утилит |
| 3 | `journald` | `journald`, `logs`, `system` | лимиты на объём и срок хранения логов systemd-journald |
| 4 | `unattended_upgrades` | `upgrades`, `security` | автоматическая установка обновлений безопасности |
| 5 | `ssh_setup` | `ssh`, `security` | публичный ключ root и хардненинг `sshd` |
| 6 | `fail2ban` | `fail2ban`, `security` | бан по попыткам входа (jail `ssh`, backend `systemd`) |
| 7 | `ufw` | `ufw`, `firewall`, `security` | политики и правила файрвола, включение UFW |
| 8 | `zabbix_agent2` | `monitoring`, `zabbix` | установка и настройка Zabbix Agent 2, правило UFW 10050/tcp |

## Описание ролей

### `system_prep`

Базовая настройка ОС. Имя хоста по умолчанию берётся из `inventory_hostname` (переменная `system_hostname`).

Что делает:

1. Проверяет `system_hostname` на соответствие RFC 1123 (длина 1–63, латиница/цифры/дефис, без `_` и пробелов) — только при `system_manage_hostname: true`.
2. Устанавливает hostname (`ansible.builtin.hostname`) и прописывает его в `/etc/hosts` строкой `127.0.1.1 <hostname>` (важно для корректной работы `sudo`) — при `system_manage_hostname: true`.
3. Устанавливает пакет `locales`, задаёт часовой пояс, генерирует локали из списка и выставляет системную локаль по умолчанию (`update-locale LANG=... LC_ALL=...`).
4. Раскладывает `.bashrc` из шаблона `bashrc.j2`: `/root/.bashrc` для `root`, иначе `/home/<user>/.bashrc`, владелец/группа — сам пользователь, режим `0644`. В шаблоне: настройки истории (`HISTCONTROL`, `HISTSIZE=5000`, `HISTFILESIZE=10000`, `HISTTIMEFORMAT`, `histappend`), цветной `PS1` (красный для root, зелёный для остальных), алиасы (`ls`, `ll`, `l`, `grep --color`, `rm -i`, `cp -i`, `mv -i`), функция `allcrontab` (вывод crontab всех пользователей и `/etc/cron.d`), `umask 022`. Шаблон ничего не делает в неинтерактивных оболочках.
5. Устанавливает и запускает `systemd-timesyncd` (синхронизация времени по NTP), добавляет в автозагрузку.

Переменные (`roles/system_prep/defaults/main.yml`):

| Переменная | По умолчанию | Описание |
|------------|--------------|----------|
| `system_timezone` | `Europe/Moscow` | часовой пояс системы |
| `system_locales` | `["en_US.UTF-8"]` | список генерируемых локалей |
| `system_default_locale` | `en_US.UTF-8` | локаль по умолчанию (`LANG` и `LC_ALL`) |
| `system_bashrc_users` | `["root"]` | пользователи, которым разворачивается `.bashrc` |
| `system_manage_hostname` | `true` | управлять ли hostname и записью в `/etc/hosts` |
| `system_hostname` | `{{ inventory_hostname }}` | итоговое имя хоста |

### `base_packages`

Обновляет кэш `apt` и устанавливает пакеты из `base_package_list` (`update_cache: true`, `cache_valid_time: 3600`).

Переменные (`roles/base_packages/defaults/main.yml`):

| Переменная | По умолчанию |
|------------|--------------|
| `base_package_list` | `curl`, `wget`, `git`, `htop`, `jq`, `tree`, `net-tools`, `dnsutils`, `ca-certificates`, `unzip` |

### `journald`

Создаёт `/etc/systemd/journald.conf.d` (`0755`, `root:root`) и раскладывает `/etc/systemd/journald.conf.d/00-ansible-limits.conf` (`0644`). При изменении файла срабатывает handler **Restart systemd-journald**.

Переменные (`roles/journald/defaults/main.yml`):

| Переменная | По умолчанию | Директива в конфиге |
|------------|--------------|---------------------|
| `journald_system_max_use` | `500M` | `SystemMaxUse` — максимальный объём логов на диске |
| `journald_system_keep_free` | `1G` | `SystemKeepFree` — сколько места должно оставаться |
| `journald_system_max_file_size` | `50M` | `SystemMaxFileSize` — максимальный размер одного файла перед ротацией |
| `journald_runtime_max_use` | `100M` | `RuntimeMaxUse` — объём логов в памяти до сброса на диск |
| `journald_max_retention_sec` | `1month` | `MaxRetentionSec` — максимальный срок хранения записей |

### `unattended_upgrades`

Устанавливает пакет `unattended-upgrades` и раскладывает конфигурацию:

- `/etc/apt/apt.conf.d/50unattended-upgrades` — разрешены только обновления безопасности: `origin=Debian,codename=${distro_codename}-security,label=Debian-Security` и `origin=Ubuntu,codename=${distro_codename}-security,label=Ubuntu`; чёрный список пакетов из `unattended_upgrades_package_blacklist`; удаление неиспользуемых ядер (`Remove-Unused-Kernel-Packages "true"`), удаление неиспользуемых зависимостей (`Remove-Unused-Dependencies` и `Remove-New-Unused-Dependencies`) и автоматическая перезагрузка — по переменным ниже;
- `/etc/apt/apt.conf.d/20auto-upgrades` — `APT::Periodic::Update-Package-Lists` и `APT::Periodic::Unattended-Upgrade` в `1` или `0` в зависимости от `unattended_upgrades_enabled`, `APT::Periodic::AutocleanInterval "7"`.

Служба `unattended-upgrades` запускается и добавляется в автозагрузку.

Переменные (`roles/unattended_upgrades/defaults/main.yml`):

| Переменная | По умолчанию | Описание |
|------------|--------------|----------|
| `unattended_upgrades_enabled` | `true` | включить автоустановку обновлений безопасности |
| `unattended_upgrades_automatic_reboot` | `false` | автоматическая перезагрузка (`Unattended-Upgrade::Automatic-Reboot`) |
| `unattended_upgrades_remove_unused_dependencies` | `true` | удалять неиспользуемые зависимости после обновлений |
| `unattended_upgrades_package_blacklist` | `[]` | пакеты, которые никогда не обновлять автоматически |

### `ssh_setup`

Усиление SSH:

1. Проверяет наличие публичного ключа по пути `ssh_root_key_path` на управляющем хосте (`ansible.builtin.assert`, условие `is file`). Если файла нет — останавливает выполнение с сообщением, как создать ключ или задать другой путь, **до** внесения любых изменений на хосте.
2. Добавляет публичный ключ из файла `ssh_root_key_path` (по умолчанию `~/.ssh/id_ed25519.pub` на управляющем хосте) пользователю `root` на целевом хосте (`ansible.posix.authorized_key`).
3. Создаёт каталог `/etc/ssh/sshd_config.d` (`0755`, `root:root`).
4. Раскладывает шаблон `01-ansible-hardening.conf.j2` в `/etc/ssh/sshd_config.d/01-ansible-hardening.conf` (`0644`) с проверкой синтаксиса `validate: /usr/sbin/sshd -t -f %s`. Содержимое:

```text
PermitRootLogin {{ ssh_permit_root_login }}
PubkeyAuthentication yes
PasswordAuthentication {{ ssh_password_auth }}
KbdInteractiveAuthentication no
```

При изменении конфигурации срабатывает handler **Restart SSH** (служба `ssh`).

Переменные (`roles/ssh_setup/defaults/main.yml`):

| Переменная | По умолчанию | Описание |
|------------|--------------|----------|
| `ssh_root_key_path` | `{{ lookup('env', 'HOME') }}/.ssh/id_ed25519.pub` | путь к публичному ключу на управляющем хосте |
| `ssh_permit_root_login` | `prohibit-password` | `PermitRootLogin` (root только по ключу) |
| `ssh_password_auth` | `no` | `PasswordAuthentication` (вход по паролю запрещён) |

### `fail2ban`

Устанавливает `fail2ban` и `python3-systemd` (интеграция с systemd-journald), раскладывает `/etc/fail2ban/jail.local` (`0644`):

- секция `[default]`: `bantime`, `findtime`, `maxretry`, `ignoreip`, `backend = systemd`;
- секция `[ssh]`: `enabled = true`, `port = ssh`, `mode = normal`.

При изменении конфигурации срабатывает handler **Restart fail2ban**; служба `fail2ban` запускается и добавляется в автозагрузку.

Переменные (`roles/fail2ban/defaults/main.yml`):

| Переменная | По умолчанию | Описание |
|------------|--------------|----------|
| `fail2ban_bantime` | `1h` | время бана |
| `fail2ban_findtime` | `10m` | окно подсчёта попыток |
| `fail2ban_maxretry` | `5` | число попыток до бана |
| `fail2ban_ignoreip` | `["127.0.0.1/8", "::1"]` | адреса, которые никогда не банить |

### `ufw`

Устанавливает `ufw`, задаёт политики по умолчанию, применяет правила и включает файрвол:

1. Политики: `incoming` и `outgoing` из `ufw_default_incoming_policy` / `ufw_default_outgoing_policy` (по умолчанию — запрет входящих, разрешение исходящих).
2. Правила: `ufw_rules + ufw_extra_rules` (по `rule`, `port`, `proto` по умолчанию `tcp`, `comment`).
3. `state: enabled`.

Переменные (`roles/ufw/defaults/main.yml`):

| Переменная | По умолчанию | Описание |
|------------|--------------|----------|
| `ufw_default_incoming_policy` | `deny` | политика для входящих |
| `ufw_default_outgoing_policy` | `allow` | политика для исходящих |
| `ufw_rules` | `limit 22/tcp` «Allow SSH with rate limiting» | базовые правила (SSH с ограничением частоты подключений) |
| `ufw_extra_rules` | `[]` | дополнительные правила, например из `group_vars/web.yml` |

Пример дополнительных правил в `group_vars/web.yml` (открывает HTTP/HTTPS для группы `web`):

```yaml
ufw_extra_rules:
  - rule: "allow"
    port: "80"
    proto: "tcp"
    comment: "Allow HTTP"
  - rule: "allow"
    port: "443"
    proto: "tcp"
    comment: "Allow HTTPS"
```

### `zabbix_agent2`

Установка и настройка Zabbix Agent 2:

1. Проверяет, что ОС относится к семейству Debian (`ansible_facts['os_family'] in ['Debian']`), иначе выполнение прерывается.
2. Выбирает версию агента: `8.0` по умолчанию (`zabbix_version`), но для Debian младше 12 и Ubuntu младше 22.04 автоматически берётся LTS-версия `7.4` (`zabbix_fallback_version`) — вычисляется в `zabbix_use_fallback`, итоговая версия — `zabbix_effective_version`. При использовании резервной версии выводится отладочное сообщение.
3. Скачивает и устанавливает пакет репозитория `zabbix-release` с `repo.zabbix.com`:

   ```text
   https://repo.zabbix.com/zabbix/<версия>/release/<os>/pool/main/z/zabbix-release/zabbix-release_latest_<версия>+<os><мажорная_версия_ОС>_all.deb
   ```

   где `<os>` — `debian` или `ubuntu` (`ansible_facts['distribution'] | lower`).
4. Устанавливает пакет `zabbix-agent2`.
5. Раскладывает `/etc/zabbix/zabbix-agent2.d/001_basic.conf` (`0644`, `root:root`): `PidFile`, `LogFile`, `LogFileSize=0`, `DebugLevel=3`, `Timeout=30`, `Server`, `ServerActive`, `Hostname`, `ControlSocket=/tmp/agent.sock`, `DenyKey=system.run[*]`. При изменении срабатывает handler **Restart zabbix-agent2**.
6. Управляет правилом UFW для порта `10050/tcp`: правило `allow` добавляется только если `zabbix_server` — валидный внешний IP (не пустой, не `127.0.0.1`, соответствует шаблону `^[0-9a-fA-F.:/]+$`) и включён `zabbix_manage_ufw`; устаревшие правила для `10050/tcp` с другими источниками (по выводу `ufw status`) удаляются.
7. Запускает службу `zabbix-agent2` и добавляет её в автозагрузку.

Переменные (`roles/zabbix_agent2/defaults/main.yml`):

| Переменная | По умолчанию | Описание |
|------------|--------------|----------|
| `zabbix_version` | `8.0` | основная версия агента |
| `zabbix_fallback_version` | `7.4` | резервная LTS-версия для старых ОС |
| `zabbix_server` | `{{ zabbix_server_host \| default('127.0.0.1', true) }}` | адрес Zabbix Server (`Server=`) |
| `zabbix_server_active` | `{{ zabbix_server_host \| default('127.0.0.1', true) }}` | адрес активных проверок (`ServerActive=`) |
| `zabbix_hostname` | `{{ inventory_hostname }}` | имя хоста в Zabbix (`Hostname=`) |
| `zabbix_manage_ufw` | `true` | управлять правилом UFW для порта 10050/tcp |

Вычисляемые переменные (`roles/zabbix_agent2/vars/main.yml`): `zabbix_use_fallback`, `zabbix_effective_version`, `zabbix_os_name`, `zabbix_repo_base_url`, `zabbix_deb_pkg_name`, `zabbix_deb_release_url`.

Значение `zabbix_server_host` задаётся в `group_vars/all.yml`. Пустое значение `""` трактуется как «сервер ещё не развёрнут»: `Server`/`ServerActive` получат `127.0.0.1`, а правило UFW для 10050/tcp не добавляется.

## Переменные `group_vars`

- **`group_vars/all.yml`** (создаётся из `all.yml.example`, в git не хранится):
  - `ansible_user: root` — пользователь для подключения;
  - `ansible_python_interpreter: /usr/bin/python3` — интерпретатор Python на целевых хостах;
  - `zabbix_server_host` — адрес Zabbix Server / Proxy (IP или FQDN), по умолчанию в примере `""`.
- **`group_vars/web.yml`** (хранится в репозитории) — пример групповой настройки: `ufw_extra_rules` с разрешением портов 80/tcp и 443/tcp для хостов группы `web`.

Значения по умолчанию каждой роли лежат в `roles/<role>/defaults/main.yml`; их можно переопределять в `group_vars`, в `host_vars` или через `--extra-vars`.

## Запуск по тегам и хостам

```bash
# только безопасность: unattended_upgrades, ssh_setup, fail2ban, ufw
ansible-playbook playbook.yml --tags security

# только мониторинг
ansible-playbook playbook.yml --tags zabbix

# всё, кроме мониторинга
ansible-playbook playbook.yml --skip-tags monitoring

# только на одном хосте
ansible-playbook playbook.yml --limit srv-web-1

# переопределение переменной без правки файлов
ansible-playbook playbook.yml --extra-vars "zabbix_server_host=10.0.0.10"
```

Доступные теги: `prep`, `system`, `packages`, `base`, `journald`, `logs`, `upgrades`, `security`, `ssh`, `fail2ban`, `ufw`, `firewall`, `monitoring`, `zabbix`.

## Проверка качества

- **`ansible-lint`**: настройки в `.ansible-lint` — `profile: basic`, исключены пути `.github/` и `*.example`, отключены правила `meta-no-info` и `var-naming[no-role-prefix]`.

  ```bash
  ansible-lint
  ```

- **CI (GitHub Actions)**: workflow `.github/workflows/lint.yml` (job «Ansible Lint») запускается на `push` и `pull_request` в ветку `main`: checkout репозитория (`actions/checkout`) и запуск `ansible/ansible-lint`.

## Особенности и ограничения

- **SSH**: роль `ssh_setup` отключает вход по паролю (`PasswordAuthentication no`) и разрешает root только по ключу (`PermitRootLogin prohibit-password`). Если `ssh_root_key_path` не найден на управляющем хосте, роль останавливается на первой задаче (`assert`) с понятным сообщением — до внесения любых изменений на хосте.
- **Автоперезагрузка**: `unattended_upgrades_automatic_reboot: false` по умолчанию — после обновления ядра сервер не перезагружается автоматически (перезагрузку предполагается выполнять вручную).
- **Zabbix Agent 2**: роль рассчитана на Debian / Ubuntu (семейство Debian); для Debian < 12 и Ubuntu < 22.04 устанавливается версия `7.4` вместо `8.0`.
- **UFW и порт 10050**: правило `allow 10050/tcp` от адреса Zabbix-сервера добавляется только для валидного внешнего IP (не пусто и не `127.0.0.1`); при изменении адреса старое правило удаляется. При `zabbix_manage_ufw: false` правило не добавляется, а найденные в `ufw status` правила `10050/tcp` удаляются как устаревшие.
- **Файлы вне git**: `inventory.ini`, `group_vars/all.yml`, `.ansible/`, `.vault_pass`, `*.retry`, `*.log`, `__pycache__/`, `.history/`, `.vscode/`, `.DS_Store` перечислены в `.gitignore` — инвентарь и `group_vars/all.yml` нужно создавать из `.example`.
- **`ansible.cfg`**: отключена проверка ключей удалённых хостов (`host_key_checking = False`), отключены `*.retry`-файлы, включён `pipelining = True`, формат вывода — YAML (`result_format = yaml`), callback — `ansible.builtin.default`.

## Лицензия

Проект распространяется под лицензией MIT — см. файл [LICENSE](LICENSE). Copyright (c) 2026 Denis M.
