# Auction Lab — управление конфигурацией (LR7)

Каталог `ansible/` содержит Ansible-контур для целевой ВМ `auction-lr7`
(Debian 13, VirtualBox). Контур разворачивает Docker, собирает приложение
Auction Lab, запускает стек через systemd/Docker Compose и настраивает UFW.

## Состав

```text
ansible/
├── ansible.cfg
├── inventory/
│   ├── dev.yml
│   └── prod.yml
├── group_vars/
│   ├── all/
│   │   ├── vars.yml
│   │   └── vault.yml
│   ├── dev/
│   │   ├── vars.yml
│   │   └── vault.yml
│   └── prod/
│       ├── vars.yml
│       └── vault.yml
├── host_vars/
│   ├── auction-dev.yml
│   └── auction-prod.yml
├── playbooks/
│   └── site.yml
├── roles/
│   ├── bootstrap/   # пользователь deploy, базовые пакеты, SSH
│   ├── docker/      # Docker Engine и Compose plugin
│   ├── app/         # исходники, compose-шаблон, systemd-юнит, health-check
│   └── firewall/    # UFW и профиль приложения
├── requirements.yml
├── requirements-tools.txt
├── Jenkinsfile
└── .ansible-lint
```

Ansible ищет `group_vars` и `host_vars` рядом с playbook/inventory.
Если для одной группы одновременно существуют `group_vars/<group>.yml` и
каталог `group_vars/<group>/`, файл игнорируется, поэтому для разделения
обычных переменных и секретов используется каноническая форма
`group_vars/<group>/vars.yml` + `group_vars/<group>/vault.yml`.

Playbook расположен в `playbooks/`, поэтому Ansible ищет переменные также
рядом с ним. В `playbooks/` добавлены относительные симлинки
`group_vars -> ../group_vars` и `host_vars -> ../host_vars`: это позволяет
хранить единственные копии переменных в корне Ansible-проекта.

## Инвентари

- `inventory/dev.yml` — стенд `auction-dev`: `127.0.0.1:2222` (NAT-проброс
  VirtualBox), окружение `development`, приложение на порту 8000.
- `inventory/prod.yml` — `auction-prod` на той же ВМ, окружение `production`,
  приложение на порту 8001. Это позволяет проверить разделение окружений без
  второй ВМ; применяется отдельным запуском.

Для prod действуют отдельные секреты из `group_vars/prod/vault.yml`.

## Секреты

Открытых секретов в репозитории нет. Секреты хранятся в файлах
`group_vars/*/vault.yml` в формате `$ANSIBLE_VAULT;1.1;AES256`:

- `vault_deploy_password` — пароль пользователя `deploy` (он же пароль sudo);
- `vault_db_password`, `vault_app_secret_key` — для каждого окружения свои.

Пароль vault находится вне репозитория:
`~/.config/lr7-ansible/vault-pass` (режим 600). В Jenkins он передаётся
через credential `auction-lr7-vault-pass`. Приватный SSH-ключ Ansible
лежит в `~/.ssh/auction_lr7_ed25519`; в Jenkins используется файловый
credential `auction-lr7-ssh-key`.

Примеры шифрования и просмотра:

```bash
ansible-vault encrypt group_vars/dev/vault.yml
ansible-vault view group_vars/dev/vault.yml
ansible-vault rekey group_vars/dev/vault.yml
```

## Docker Engine

Docker Engine, containerd и плагины устанавливаются из официального
APT-репозитория Docker для Debian по инструкции
<https://docs.docker.com/engine/install/debian/>.

Роль `docker`:

- удаляет конфликтующие пакеты Debian (`docker.io`, `docker-compose`,
  `docker-doc`, `docker-buildx`, `podman-docker`, `containerd`, `runc`),
  если они установлены;
- скачивает официальный GPG-ключ в `/etc/apt/keyrings/docker.asc`;
- создаёт источник `/etc/apt/sources.list.d/docker.sources` в формате
  deb822 с `Signed-By: /etc/apt/keyrings/docker.asc`;
- устанавливает `docker-ce`, `docker-ce-cli`, `containerd.io`,
  `docker-buildx-plugin`, `docker-compose-plugin`;
- при необходимости обновляет кеш APT и включает `docker.service`.

В check mode задачи установки пакетов из Docker-репозитория и обновления
его кеша пропускаются: до первого apply этот репозиторий на чистой ВМ ещё
не настроен, поэтому имена пакетов ещё неизвестны apt. Настройка ключа и
источника, удаление конфликтующих пакетов в check mode отображаются.

## Подготовка контроллера

```bash
python3 -m venv ~/.venvs/lr7
~/.venvs/lr7/bin/pip install -r requirements-tools.txt
~/.venvs/lr7/bin/ansible-galaxy collection install -r requirements.yml
```

## Запуск

```bash
cd ansible
~/.venvs/lr7/bin/ansible-playbook --syntax-check -i inventory/dev.yml playbooks/site.yml
~/.venvs/lr7/bin/ansible-playbook --check --diff -i inventory/dev.yml playbooks/site.yml
~/.venvs/lr7/bin/ansible-playbook -i inventory/dev.yml playbooks/site.yml
~/.venvs/lr7/bin/ansible-playbook -i inventory/dev.yml playbooks/site.yml
```

Первый реальный запуск приводит чистую ВМ к целевому состоянию, второй
должен завершиться с `changed=0`. Playbook в конце проверяет
`http://127.0.0.1:8000/health` на самой ВМ.

## Idempotence и дрейф

Повторный запуск playbook — проверка идемпотентности. Для проверки дрейфа
можно изменить управляемый несекретный параметр на ВМ, например
`CATALOG_PAGE_SIZE` в `/opt/auction-dev/compose.yml`, и выполнить playbook
повторно: шаблон вернёт исходное значение, handler перезапустит стек.

```bash
ssh -i ~/.ssh/auction_lr7_ed25519 -p 2222 deploy@127.0.0.1
sudo sed -i 's/CATALOG_PAGE_SIZE: "9"/CATALOG_PAGE_SIZE: "99"/' /opt/auction-dev/compose.yml
```

## Jenkins

`ansible/Jenkinsfile` — Declarative Pipeline с этапами:
`Lint` → `Syntax check` → `Check (dry-run)` → `Apply` → `Verify`.

В Jenkins создаётся отдельный Pipeline job с:

- SCM: https://github.com/Haoedon/auction.git, ветка `lab7/ansible`;
- Script Path: `ansible/Jenkinsfile`;
- credentials: `auction-lr7-vault-pass` (Secret file), `auction-lr7-ssh-key` (Secret file);
- Verify обращается к приложению через NAT-проброс хоста
  `http://127.0.0.1:18080/health` и `/version`.

## Безопасность

- SSH: вход только по ключу, `PermitRootLogin no`, разрешён только `deploy`;
- UFW: входящие по умолчанию запрещены, открыты только SSH и HTTP-порт приложения;
- секреты не выводятся Ansible благодаря `no_log` на шаблоне compose и
  шифрованию vault;
- исходники приложения копируются из текущего checkout контура, а не
  скачиваются из непроверенного источника;
- Docker daemon настроен на ограничение размера логов.
