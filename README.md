# П04. Деплой веб-сервера Nginx с помощью Ansible

Практическая работа №4 по курсу DevOps: подготовка двух виртуальных машин (`Control-node` и `Managed-node`), настройка пользователя `runner` с беспарольным `sudo` и SSH-доступом по ключу, написание и проверка Ansible playbook для установки Nginx и развёртывания `index.html`.

## Подготовка ВМ и сети

Работа выполняется на двух виртуальных машинах VirtualBox под управлением Ubuntu 24.04:
- **VM1 (`ubuntu`, Control-node)** — управляющий узел с установленным Ansible (`192.168.56.15`). Задание `cron` из прошлой работы отключено (`crontab -l` подтверждает отсутствие активных задач).
- **VM2 (`ubuntu2`, Managed-node)** — клон первой ВМ со сгенерированными новыми MAC-адресами (`192.168.56.16`).

Проверка отсутствия заданий cron, сетевых интерфейсов на VM1 и доступности VM2 по ICMP:

![Отключение cron, интерфейсы VM1 и ping до VM2](screenshots/01_cron_and_network.png)

На целевом узле `ubuntu2` создан пользователь `runner` (состоит в группе `sudo` и добавлен в `sudoers` с флагом `NOPASSWD: ALL`), а с VM1 скопирован SSH-ключ. Проверка подключения по SSH и прав `sudo` без ввода пароля:

![Проверка SSH-подключения и прав sudo для runner на VM2](screenshots/02_runner_ssh_and_sudo.png)

## Конфигурация инвентаря, плейбука и индексного файла

В репозитории подготовлены:
- [inventory.ini](inventory.ini) — адрес целевого хоста `192.168.56.16` в группе `[webservers]`.
- [playbook.yml](playbook.yml) — сценарий `Deploy nginx` (подключение от имени `runner` с повышением привилегий `become: true`): установка/обновление пакета `nginx`, включение и запуск службы `nginx`, копирование локального `index.html` в `/var/www/html/index.nginx-debian.html`.
- [index.html](index.html) — статическая страница с заголовком `Hello from Ansible playbook!`.

Содержимое `playbook.yml` и `index.html`:

![Файлы playbook.yml и index.html](screenshots/03_ansible_version_and_files.png)

## Тестовый и боевой запуск плейбука

Сначала выполнен тестовый прогон (dry-run) с выводом изменений (`--check --diff`), чтобы убедиться в корректности подключения к `192.168.56.16` и увидеть планируемый diff индексного файла:

```bash
ansible-playbook ./playbook.yml -i ./inventory.ini --check --diff
```

![Тестовый прогон playbook с --check --diff](screenshots/04_playbook_check_diff.png)

Затем выполнен боевой прогон плейбука (`changed=1` на задаче `Copy index`):

```bash
ansible-playbook ./playbook.yml -i ./inventory.ini
```

![Боевой запуск playbook на VM2](screenshots/05_playbook_deploy_run.png)

Повторный запуск подтверждает идемпотентность сценария (`changed=0`), а проверка на VM2 показывает активный сервис `nginx` и развёрнутый файл `/var/www/html/index.nginx-debian.html`:

![Проверка идемпотентности и статуса nginx на VM2](screenshots/06_idempotency_and_nginx_service.png)

## Проверка работы веб-сервера

Проверка HTTP-ответа с управляющей машины VM1 через `curl -i http://192.168.56.16`:

![Проверка ответа Nginx через curl](screenshots/07_curl_check_from_vm1.png)

Проверка открытой страницы `http://192.168.56.16/` в браузере:

![Страница Hello from Ansible playbook! в браузере](screenshots/08_browser_check_vm2.png)
