# Практическая работа № 4. Kittygram

Kittygram запускается в четырёх сервисах Docker Compose. Nginx раздаёт интерфейс React и фотографии, запросы к API и админке передаёт Django. База данных — PostgreSQL 13.

## Запуск на Windows

1. Запустите Docker Desktop в режиме Linux-контейнеров.
2. Распакуйте ZIP и откройте PowerShell в папке с файлом `docker-compose.yml`.
3. Выполните:

   ```powershell
   docker compose up --build -d
   docker compose ps -a
   ```

4. Откройте <http://localhost:9000/kittygram/>. Для проверки зарегистрируйте пользователя, добавьте кота с фотографией и обновите страницу.
5. Чтобы открыть админку, выполните `docker compose exec backend python manage.py createsuperuser` и войдите на <http://localhost:9000/kittygram/admin/>.

Локальный файл `.env` уже есть в архиве. После клонирования из GitHub создайте его командой `Copy-Item .env.example .env` и задайте значения `SECRET_KEY` и `POSTGRES_PASSWORD` до первого запуска. Python и Node.js установятся внутри образов.

Миграции и сбор статики Django выполняются при старте бэкенда. Сервис frontend копирует сборку в общий том и завершает работу с кодом 0. Команда `docker compose down` останавливает проект с сохранением данных. Для повторного запуска используйте `docker compose up -d`.

## Подготовка сервера с Taski

1. На сервере должны работать Docker Engine с Compose v2, системный Nginx и Taski. Для SSH-пользователя деплоя проверьте доступ к Docker командой `docker info`. Порт 9000 на адресе 127.0.0.1 должен быть свободен.
2. Создайте каталог `~/kittygram` под этим пользователем. Поместите в него `.env` на основе `.env.example`. Задайте собственные случайные значения пароля БД и ключа Django. В `ALLOWED_HOSTS` перечислите через запятую домен, внешний IP сервера, localhost и 127.0.0.1 без протоколов, портов и пробелов. Выполните `chmod 600 ~/kittygram/.env`.
3. Вставьте содержимое `deploy/kittygram.locations.conf` внутрь существующего блока `server` системного Nginx, который обслуживает Taski. Если HTTP перенаправляет на HTTPS, добавьте правила в HTTPS-блок. Маршрут Taski остаётся в его текущем `location /`. Проверьте и примените конфигурацию:

   ```bash
   sudo nginx -t && sudo systemctl reload nginx
   ```

4. Для внешних автотестов нужен домен с действующим HTTPS. После деплоя проверьте Taski по корневому адресу и Kittygram по адресу с окончанием `/kittygram/`.

## GitHub Actions и Docker Hub

1. Сделайте форк учебного репозитория kittygram_final на GitHub. Клонируйте форк, скопируйте в него содержимое папки проекта из ZIP, включая `.github`, и переключитесь на ветку `main`. Включите Actions в форке.
2. В вашем аккаунте Docker Hub создайте публичные репозитории `kittygram_backend`, `kittygram_frontend` и `kittygram_gateway`.
3. В GitHub откройте **Settings → Secrets and variables → Actions → New repository secret**. Добавьте:

   | Имя секрета | Значение |
   |---|---|
   | DOCKERHUB_USERNAME | Логин Docker Hub |
   | DOCKERHUB_TOKEN | Токен Docker Hub с правом записи в три репозитория |
   | SSH_HOST | Домен или IP сервера, SSH на порту 22 |
   | SSH_USER | Имя пользователя на сервере |
   | SSH_KEY | Приватный SSH-ключ для деплоя без парольной фразы. Парный публичный ключ добавьте в authorized_keys на сервере |
   | SSH_KNOWN_HOSTS | Проверенная строка known_hosts с именем SSH_HOST и публичным ключом сервера |
   | TELEGRAM_TOKEN | Токен бота от BotFather |
   | TELEGRAM_CHAT_ID | ID чата, куда бот может писать. Для личного чата сначала отправьте боту /start |

4. В `tests.yml` замените четыре примера своими данными. Укажите HTTPS-адрес Kittygram с путём `/kittygram`, HTTPS-адрес Taski, логины GitHub и Docker Hub.
5. Из папки клона отправьте изменения:

   ```bash
   git add .
   git commit -m "Настроить контейнеры и CI/CD для Kittygram"
   git push origin main
   ```

6. Во вкладке **Actions** откройте запуск **Kittygram CI/CD**. Сначала выполняются Ruff, проверки файлов, тесты Django и React и HTTP-проверки контейнеров. Затем публикуются образы с тегами latest и SHA коммита. Сервер скачивает версию по SHA. После успешного развёртывания бот отправляет сообщение в Telegram.

## Проверка

Из папки проекта при запущенном Compose:

```powershell
docker compose exec backend python manage.py test cats
docker compose run --rm --no-deps -e CI=true frontend npm test -- --watchAll=false --runInBand
docker compose logs backend gateway
```

Для полного набора внешних проверок после деплоя установите зависимости в отдельном окружении Python 3.10 и выполните в PowerShell:

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\python -m pip install -r backend/requirements.txt
Get-Content .env | ForEach-Object { if ($_ -match '^([^#=]+)=(.*)$') { [Environment]::SetEnvironmentVariable($Matches[1], $Matches[2], 'Process') } }
.\.venv\Scripts\python -m pytest
```

Внешние проверки из папки tests обращаются к реальным сайтам и Docker Hub по сведениям из tests.yml. Копия workflow для проверки находится в корне проекта — kittygram_workflow.yml.
