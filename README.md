# Kittygram

В Kittygram можно зарегистрироваться, опубликовать фотографию кота,
добавить его возраст, окрас и достижения. Фронтенд написан на React,
API работает на Django REST Framework и PostgreSQL.

## Локальный запуск

Установите Docker с Compose v2 и запустите Docker Engine. Затем выполните

```bash
git clone https://github.com/staypog/kittygram_final.git
cd kittygram_final
cp .env.example .env
```

В файле `.env` задайте разные случайные значения для `SECRET_KEY` и
`POSTGRES_PASSWORD`. Для генерации каждого подойдёт `openssl rand -hex 32`.
Укажите часовой пояс сервера в `TIME_ZONE`. По умолчанию используется `Europe/Moscow`.
Не добавляйте `.env` в Git. При занятом порте 9000 измените `KITTYGRAM_PORT`.

```bash
docker compose up -d --build
docker compose ps -a
```

Откройте [Kittygram](http://localhost:9000/). Регистрация доступна
на главной странице. Для доступа к [админке](http://localhost:9000/admin/)
создайте администратора через `docker compose exec backend python manage.py createsuperuser`.

При запуске бэкенд дожидается готовности базы, применяет миграции,
собирает статику и запускает Gunicorn. Контейнер frontend копирует
готовое приложение в том static и завершается с кодом 0.
Nginx отдаёт файлы из static и media и направляет запросы к /api/ и /admin/
в backend. Данные PostgreSQL хранятся в pg_data.

Остановить проект можно командой `docker compose down`. Тома сохранятся.
Для диагностики используйте `docker compose logs backend gateway`.

## Проверка

```bash
docker compose exec backend python manage.py test
cd frontend
npm ci
CI=true npm test -- --watchAll=false --runInBand
cd ..
```

Для проверки кода на Python 3.12 установите зависимости из
`requirements-dev.txt` и выполните `ruff check backend`.
В каталоге tests есть дополнительные проверки внешних доменов
Kittygram и Taski. Для них требуется отдельный сервер с HTTPS
и файл tests.yml с адресами развёрнутых приложений.

## GitHub Actions

При пуше в main или открытии pull request запускаются Ruff, тесты Django
с PostgreSQL и тесты React. Затем Actions собирает образы, запускает
Compose и проверяет главную страницу, API и статику админки.

Для публикации из main добавьте в Settings → Secrets and variables → Actions
четыре секрета.

| Имя | Значение |
| --- | --- |
| DOCKER_USERNAME | Имя пользователя Docker Hub |
| DOCKER_PASSWORD | Токен Docker Hub с правами чтения и записи |
| TELEGRAM_TOKEN | Токен бота для уведомлений |
| TELEGRAM_TO | Идентификатор личного чата с ботом |

После проверки workflow отправляет в Docker Hub образы
`kittygram_backend`, `kittygram_frontend`, `kittygram_gateway` с тегами
`latest` и SHA коммита, затем присылает ссылку на запуск в Telegram.
Без реквизитов Docker Hub выполняются только проверки и сборка.
Повторный запуск доступен через Actions → Kittygram CI/CD → Run workflow.

## Запуск опубликованных образов

Укажите в .env имя владельца образов в DOCKER_USERNAME. Если уже
запущена локальная сборка, сначала остановите её.

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

Автор настройки контейнеров и CI/CD — [Георгий](https://github.com/staypog).
