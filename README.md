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

## Сборка и проверка опубликованных образов

При пуше в main GitHub запускает тесты, публикует три образа с тегами latest и SHA коммита, затем скачивает образы этого SHA в отдельную чистую виртуальную машину. Compose поднимает PostgreSQL и Kittygram. Проверка обращается к странице сайта, CSS админки и API. Журнал и результат доступны во вкладке Actions. При ошибке job завершается с ошибкой. По окончании запуска временная машина удаляется.

В Settings → Secrets and variables → Actions нужны DOCKERHUB_USERNAME и DOCKERHUB_TOKEN с правом записи. Для уведомлений дополнительно задайте TELEGRAM_TOKEN и TELEGRAM_CHAT_ID. Если оба секрета Telegram отсутствуют, результат остаётся в GitHub Summary.

### Запуск опубликованной версии на Windows

Откройте PowerShell в папке проекта с вашим рабочим файлом .env. Если раньше запускали приложение из другой папки, используйте тот же .env с тем же паролем PostgreSQL. Введите логин Docker Hub, затем запустите образы:

```powershell
$env:DOCKERHUB_USERNAME = Read-Host "Docker Hub username"
$env:IMAGE_TAG = git rev-parse HEAD
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

Дождитесь успешной публикации указанного коммита. Откройте http://localhost:9000/kittygram/. Локальный сценарий не включает публикацию сайта по внешнему адресу и проверку Taski на общем сервере.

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
