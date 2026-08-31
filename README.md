# traefik-infra

Конфигурация Traefik reverse proxy для self-hosted проектов. Автоматический HTTPS через Let's Encrypt, редирект HTTP → HTTPS, маршрутизация по лейблам Docker.

## Возможности

- Автоматические SSL-сертификаты (Let's Encrypt), включая wildcard (`*.domain.com`) — через DNS-01
  challenge (Cloudflare). HTTP-01 challenge не подходит: он в принципе не может подтвердить
  wildcard-домен, только конкретные имена.
- Редирект HTTP → HTTPS
- Маршрутизация трафика по лейблам Docker-контейнеров
- Общая сеть `web` для всех проектов на сервере

## Быстрый старт

### 1. Клонирование

```bash
git clone https://github.com/Manuchehr-IT/traefik-infra.git
cd traefik-infra
```

### 2. Создание внешней сети

```bash
docker network create web
```

### 3. Подготовка хранилища сертификатов

```bash
mkdir -p letsencrypt
touch letsencrypt/acme.json
chmod 600 letsencrypt/acme.json  # только Linux/Mac
```

### 4. Настройка переменных окружения

```bash
cp .env.example .env
```

Откройте `.env` и укажите свой email для Let's Encrypt и Cloudflare API-токен для DNS-01
challenge (нужен для выпуска сертификата — в том числе wildcard):

```bash
ACME_EMAIL=ваш@email.com
CF_DNS_API_TOKEN=токен_с_правами_Zone:DNS:Edit
```

Токен создаётся в Cloudflare → My Profile → API Tokens, права: `Zone:DNS:Edit` (обычно также
`Zone:Zone:Read`) на нужную зону.

### 5. Запуск

```bash
docker compose up -d
```

---

## Подключение проекта

В `docker-compose.yml` вашего проекта добавьте лейблы и подключите сеть `web`:

```yaml
services:
  your-service:
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.your-service.rule=Host(`ваш-домен.com`)"
      - "traefik.http.routers.your-service.entrypoints=websecure"
      - "traefik.http.routers.your-service.tls=true"
      - "traefik.http.routers.your-service.tls.certresolver=myresolver"
      - "traefik.http.services.your-service.loadbalancer.server.port=8000"
    networks:
      - web

networks:
  web:
    external: true
```

Для wildcard-поддоменов (например, `*.domain.com` под динамические клиентские поддомены)
дополнительно укажите домены сертификата на роутере и используйте `HostRegexp` вместо `Host`:

```yaml
      - "traefik.http.routers.your-service.rule=HostRegexp(`^[a-z0-9-]+\\.domain\\.com$`)"
      - "traefik.http.routers.your-service.tls.domains[0].main=domain.com"
      - "traefik.http.routers.your-service.tls.domains[0].sans=*.domain.com"
```

---

## Полезные команды

```bash
# Просмотр логов
docker compose logs -f

# Перезапуск
docker compose restart

# Остановка
docker compose down
```
