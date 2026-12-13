# Helpdesk CI

Учебный сервис регистрации заявок в техническую поддержку. Дисциплина 3253.ДЕВ.F.26О DevOps, КТ 3.

## Инструменты

Node.js 22 (не ниже 22.13), npm, Git, Docker Desktop с интеграцией Ubuntu/WSL либо Docker Desktop для macOS. Команды выполняются в Bash.

## Проверки

```
npm ci
npm run lint
npm test
docker compose -f compose.test.yaml up -d --wait
DB_NAME=helpdesk_test DB_PORT=55432 npm run test:integration
docker compose -f compose.test.yaml down
```

Интеграционные тесты обращаются к настоящей отдельной БД helpdesk_test. Рабочая база helpdesk не затрагивается.

## Локальный запуск

```
docker compose up -d --build --wait
curl -f http://localhost:3000/health
curl -f -H 'Content-Type: application/json' -d '{"title":"VPN does not connect","priority":"high"}' http://localhost:3000/tickets
curl -f http://localhost:3000/tickets
docker compose down
```

Если порт `3000` уже занят, можно запустить локальный стенд на `3001`: `APP_PORT=3001 docker compose up -d --build --wait`. Тогда используйте URL с портом `3001`.

Том helpdesk_data сохраняется. Не используйте down -v. Учебный пароль local_training_only предназначен только для локального стенда и одноразовой БД CI.

## Контрольная точка

Выберите стартовый проект и выполните Word-инструкцию: создайте Dockerfile, .dockerignore, .github/workflows/ci-cd.yml; добавьте приоритет critical со сроком реакции 15 минут и тесты; пройдите путь feature -> develop -> release -> main через реальные Pull Request.

В готовом варианте job lint запускает ESLint, test — Jest и настоящие API/SQL-проверки с PostgreSQL. build-and-push публикует образ только после успешных проверок при push в main. При PR и push в develop эта задача пропускается. GITHUB_TOKEN выдаёт GitHub автоматически; создавать PAT для workflow не нужно.

Заполните перед сдачей: ФИО, группа, ссылки на PR, упавший и успешный запуски Actions, полный SHA релизного коммита, адрес образа GHCR. Добавьте в README объяснение CI/Delivery/Deployment и порядок проверки опубликованного образа.

## Релиз КТ 3

### Данные для сдачи

- **ФИО:** Малачиев Абакар.
- **Группа:** 3Р1.
- **Репозиторий GitHub:** https://github.com/AbakarMalachiev/KT3_Helpdesk_CI
- **PR с pipeline:** добавить ссылку после слияния.
- **Красный запуск теста `critical`:** добавить ссылку на запуск GitHub Actions.
- **Зелёный запуск исправления:** добавить ссылку на успешный запуск GitHub Actions.
- **PR исправления:** добавить ссылку после слияния.
- **PR релиза в `main` и возврата в `develop`:** добавить ссылки.
- **Полный SHA релиза:** заполнить после слияния релизного PR.
- **Пакет GHCR:** добавить ссылку после публикации.

### Что делают проверки

1. `lint` устанавливает зависимости из `package-lock.json` и проверяет код ESLint.
2. `test` запускается только после успешного `lint`. Он выполняет 8 юнит-тестов и 4 API-теста с настоящим PostgreSQL в отдельной базе `helpdesk_test`.
3. `build-and-push` запускается после `test` только для события `push` в `main`. Поэтому в Pull Request и в `develop` публикация образа пропускается.

В CI приложение тестируется на runner и подключается к PostgreSQL через `localhost:5432`. В Compose приложение и база работают в отдельных контейнерах, поэтому приложение обращается к базе по имени сервиса `db`. Локальная тестовая база использует порт `55432` и имя `helpdesk_test`.

### CI, Delivery и Deployment

- **CI (непрерывная интеграция)** — автоматические ESLint, юнит-тесты и API/SQL-тесты при изменениях в Pull Request и основных ветках.
- **Delivery (доставка)** — сборка и публикация проверенного образа в GHCR только после успешных проверок при push в `main`. Образ получает теги полного SHA коммита и `latest`.
- **Deployment (развёртывание)** — ручной запуск опубликованного образа через Compose для проверки `/health` и создания critical-заявки. Автоматического production-развёртывания в этом задании нет.

### Git-flow для сдачи

1. Создать `main`, затем `develop` и `feature/pipeline`; открыть PR `feature/pipeline` → `develop`.
2. После первого успешного PR включить защиту для `main` и `develop`: слияние только через PR, обязательные проверки `lint` и `test`, запрет обхода правил.
3. От `develop` создать `feature/critical-priority`. Сначала добавить тест unit на срок в 15 минут, открыть PR и сохранить красный запуск. Затем исправить SLA, добавить API-тест, добиться 8 зелёных unit- и 4 зелёных integration-тестов и слить этот же PR.
4. Создать `release/1.0.0` от `develop`, внести итоговую документацию, открыть PR в `main`. После успешного слияния дождаться публикации SHA-образа и вернуть release в `develop` отдельным PR.
5. Создать Git-тег `v1.0.0` на релизном коммите. Git-тег и SHA-образа GHCR — разные метки.
6. Скачать образ с полным SHA, запустить Compose с `--no-build`, проверить `/health` и POST-заявку `critical` с `response_minutes: 15`.

### Команды проекта

```bash
npm ci
npm run lint
npm test
docker compose -f compose.test.yaml up -d --wait
DB_NAME=helpdesk_test DB_PORT=55432 npm run test:integration
docker compose -f compose.test.yaml down
```

```bash
docker compose up -d --build --wait
curl -f http://localhost:3000/health
curl -f -H 'Content-Type: application/json' -d '{"title":"Production outage","priority":"critical"}' http://localhost:3000/tickets
curl -f http://localhost:3000/tickets
docker compose down
```

При проверке опубликованной версии задайте `APP_IMAGE=ghcr.io/OWNER/REPOSITORY:FULL_SHA`, выполните `docker compose pull`, затем `docker compose up -d --no-build --wait`. В README перед сдачей укажите точный owner/repository и полный SHA вместо примера.
