# Kittygram

Kittygram — сайт для публикации фотографий котиков и их достижений. React
работает с API Django, PostgreSQL хранит записи, а Nginx отдаёт сайт, статику
админки и загруженные изображения.

## Локальный запуск

1. Скопируйте `.env.example` в `.env`.
2. Задайте в `.env` случайные значения `POSTGRES_PASSWORD` и `DJANGO_SECRET_KEY`.
3. Соберите и запустите контейнеры.

```bash
docker compose up --build --wait
```

Сайт доступен на `http://localhost:9000/`, админка — на
`http://localhost:9000/admin/`. Для входа в админку создайте пользователя
командой `docker compose exec backend python manage.py createsuperuser`.
Миграции и сборка статики Django выполняются при старте бэкенда.

Локальные тесты и проверка GitHub Actions:

```bash
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements.txt ruff
ruff check --select E,F --line-length 79 --extend-exclude migrations backend
python backend/manage.py test cats
cd frontend
npm ci
CI=true npm test -- --watchAll=false --runInBand
```

Для отдельного набора тестов Практикума скопируйте `tests.yml.example` в
`tests.yml`, заполните актуальные HTTPS-адреса Kittygram и Taski и укажите имя
аккаунта Docker Hub. Запустите `python -m pytest` из корня проекта.
Оба сайта должны быть доступны на одном сервере, а образы — публичны.

## GitHub Actions

При пуше в `main` workflow проверяет Python-код с Ruff, запускает тесты
Django на PostgreSQL и тесты React. После успешных тестов публикует образы
`kittygram_backend`, `kittygram_frontend` и `kittygram_gateway` с тегами
`latest` и SHA коммита, затем отправляет уведомление в Telegram.

В настройках GitHub Actions установите переменную `DOCKERHUB_USERNAME` и
секреты `DOCKERHUB_TOKEN`, `TELEGRAM_BOT_TOKEN` и `TELEGRAM_CHAT_ID`.
Сборка и публикация запускаются после настройки имени и токена Docker Hub.
Для прогона проверок эти настройки не нужны.
Токену Docker Hub нужен доступ для записи образов. Для уведомлений начните
диалог со своим ботом или добавьте его в выбранный чат. Файл
`kittygram_workflow.yml` в корне — копия рабочего workflow для проверки.

## Развёртывание

На сервере с Docker Compose подготовьте каталог `~/kittygram` с
`docker-compose.production.yml` и отдельным `.env`. В `.env` укажите имя
Docker Hub, пароль базы, ключ Django и домен Kittygram в
`DJANGO_ALLOWED_HOSTS`. Сервисы обновляются командами:

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d --wait
```

В существующем Nginx добавьте отдельный HTTPS-виртуальный хост для домена
Kittygram. После настройки сертификата направьте его запросы в gateway,
сохранив исходный хост и протокол:

```nginx
location / {
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass http://127.0.0.1:9000;
}
```

Для совместного запуска с Taski используйте
[`deploy/nginx/sprint.conf.example`](deploy/nginx/sprint.conf.example).
Замените оба домена, направьте их DNS-записи на один Linux-сервер и добавьте
соответствующий домен в `DJANGO_ALLOWED_HOSTS` каждого проекта. Порты
контейнеров остаются локальными для сервера: Taski слушает 8000, Kittygram
9000. После установки конфига проверьте его командой `sudo nginx -t`,
перезагрузите Nginx и выпустите сертификаты для обоих доменов через Certbot.
Когда оба сайта откроются по HTTPS, укажите их адреса в `tests.yml`.

Для автоматического обновления сервера включите переменную
`KITTYGRAM_DEPLOY_ENABLED=true`. Задайте переменные `SSH_HOST`, `SSH_USER`
и секреты `SSH_KEY`, `SSH_KNOWN_HOSTS`. В `SSH_KNOWN_HOSTS` должна быть
проверенная запись с публичным ключом хоста. Пользователю SSH нужен доступ к
каталогу `~/kittygram` и Docker Compose. Workflow копирует production-конфиг
и запускает образы с тегом SHA проверенного коммита.
