# https://nginx.shtaiger.kitek-pg.ru

> Публичный адрес с валидным Let's Encrypt-сертификатом: https://nginx.185.178.73.179.nip.io/
> Для `nginx.shtaiger.kitek-pg.ru` DNS-запись ещё не создана, поэтому на сервере установлен self-signed сертификат; после создания A-записи на `185.178.73.179` нужно повторить `certbot certonly --standalone -d nginx.shtaiger.kitek-pg.ru` и переключить конфиг на Let's Encrypt.

# Лабораторная: Nginx

## Цель

Развернуть веб-страницу на поддомене:

```text
nginx.%ваш_сабдомен%.kitek-pg.ru
```

и настроить для неё HTTPS с сертификатом Let's Encrypt.

---

# 1. Проверить исходное состояние

Проверить контейнер:

```bash
docker ps
```

---

# 2. Создать поддомен

_В рамках того, что мы используем один и тот же домен - это делаю я за вас. Просто проверьте, что сабдомен я создал правильно и там ваш айпи_

Для поддомена должна существовать DNS-запись:

```text
nginx.%ваш_сабдомен%.kitek-pg.ru
```

Она должна указывать на IP вашего VPS.

Проверить DNS:

```bash
dig +short nginx.%ваш_сабдомен%.kitek-pg.ru
```

В результате должен быть IP вашего VPS.

---

# 3. Добавить поддомен в Nginx

Откройте существующий конфигурационный файл:

```bash
nano /srv/web/nginx/nginx.conf
```

Добавьте отдельный `server` для поддомена:

```nginx
server {
    listen 80;
    server_name nginx.%ваш_сабдомен%.kitek-pg.ru;

    location / {
        root /var/www/nginx/html;
        index index.html;
    }
}
```

Проверить конфигурацию:

```bash
docker exec nginx nginx -t
```

После успешной проверки:

```bash
docker compose restart
```

Проверить:

```bash
curl -I http://nginx.%ваш_сабдомен%.kitek-pg.ru
```

Создать папку под `test`

```bash
mkdir /srv/web/nginx/www/nginx
```

Склонируйте репо так, чтобы внутри папки nginx было содержимое репо.

---

# 4. Проверить firewall

HTTPS будет работать через TCP-порт 443.

Проверить UFW:

```bash
sudo ufw status numbered
```

Если `443/tcp` отсутствует, добавить:

```bash
sudo ufw allow 443/tcp
```

Снова проверить:

```bash
sudo ufw status numbered
```

На этом этапе должны быть доступны как минимум:

```text
32164
80
443
```

---

# 5. Установить Certbot

Установить Certbot на VPS:

```bash
sudo apt update
sudo apt install certbot
```

Проверить:

```bash
certbot --version
```

---

# 6. Подготовиться к получению сертификата

В этой работе сертификат будем получать вручную через режим `standalone`.

Certbot временно должен занять порт `80`.

Поэтому перед получением сертификата остановите Nginx-контейнер:

```bash
docker compose down
```

Проверить:

```bash
docker ps
```

Контейнера Nginx быть не должно.

---

# 7. Получить сертификат Let's Encrypt

Выполнить:

```bash
sudo certbot certonly --standalone -d nginx.%ваш_сабдомен%.kitek-pg.ru
```

Certbot выполнит проверку домена и создаст сертификат.

При успешном выполнении сертификаты будут находиться примерно здесь:

```text
/etc/letsencrypt/live/nginx.%ваш_сабдомен%.kitek-pg.ru/
```

Проверить:

```bash
sudo ls -la /etc/letsencrypt/live/nginx.%ваш_сабдомен%.kitek-pg.ru/
```

В каталоге должны присутствовать:

```text
cert.pem
chain.pem
fullchain.pem
privkey.pem
```

---

# 8. Добавить сертификаты в Docker Compose

Откройте:

```bash
nano /srv/web/docker-compose.yaml
```

В `nginx` добавьте монтирование:

_У вас оно уже будет_

```yaml
volumes:
    - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    - ./nginx/www:/var/www/nginx/html:ro
    - /etc/letsencrypt:/etc/letsencrypt:ro
```

В результате часть Compose должна выглядеть примерно так:

```yaml
services:
    nginx:
        container_name: nginx
        volumes:
            - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
            - ./nginx/www:/var/www/nginx/html:ro
            - /etc/letsencrypt:/etc/letsencrypt:ro
        image: nginx
        ports:
            - 80:80
            - 443:443
        restart: unless-stopped
```

Обратите внимание на:

```text
:ro
```

Сертификаты монтируются в контейнер только для чтения.

---

# 9. Настроить HTTPS в Nginx

Откройте:

```bash
nano /srv/web/nginx/nginx.conf
```

Для `nginx.%ваш_сабдомен%.kitek-pg.ru` настройте два `server` блока:

```nginx
server {
    listen 80;
    server_name nginx.%ваш_сабдомен%.kitek-pg.ru;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name nginx.%ваш_сабдомен%.kitek-pg.ru;

    ssl_certificate
        /etc/letsencrypt/live/nginx.%ваш_сабдомен%.kitek-pg.ru/fullchain.pem;

    ssl_certificate_key
        /etc/letsencrypt/live/nginx.%ваш_сабдомен%.kitek-pg.ru/privkey.pem;

    location / {
        root /var/www/nginx/html/nginx;
        index index.html;
    }
}
```

Существующий блок для:

```text
%ваш_сабдомен%.kitek-pg.ru
```

не удаляйте.

---

# 10. Запустить Nginx

Проверить Compose:

```bash
docker compose config
```

Запустить контейнер:

```bash
docker compose up -d
```

Проверить:

```bash
docker compose ps
```

---

# 11. Проверить конфигурацию Nginx

Выполнить:

```bash
docker exec nginx nginx -t
```

Ожидаемый результат:

```text
syntax is ok
test is successful
```

Посмотреть итоговую конфигурацию:

```bash
docker exec nginx nginx -T
```

В выводе должен присутствовать:

```nginx
listen 443 ssl;
```

и:

```nginx
ssl_certificate
```

---

# 12. Проверить, что сертификат доступен внутри контейнера

Выполнить:

```bash
docker exec nginx ls -la /etc/letsencrypt/live/nginx.%ваш_сабдомен%.kitek-pg.ru/
```

---

# 13. Проверить HTTPS

Выполнить:

```bash
curl -I https://nginx.%ваш_сабдомен%.kitek-pg.ru
```

Ожидаемый ответ:

```text
HTTP/1.1 200 OK
```

или другой успешный HTTP-код.

---

# 14. Проверить перенаправление HTTP → HTTPS

Выполнить:

```bash
curl -I http://nginx.%ваш_сабдомен%.kitek-pg.ru
```

Ожидаемый результат:

```text
HTTP/1.1 301 Moved Permanently
Location: https://nginx.%ваш_сабдомен%.kitek-pg.ru/...
```

Таким образом:

```text
http://nginx.%ваш_сабдомен%.kitek-pg.ru
        ↓
      301
        ↓
https://nginx.%ваш_сабдомен%.kitek-pg.ru
```

---

# 15. Проверить сертификаты Certbot

Выполнить:

```bash
sudo certbot certificates
```

В выводе должен присутствовать сертификат:

```text
nginx.%ваш_сабдомен%.kitek-pg.ru
```

# 16. Сделать коммит
Поменять сверху URL, сделать коммит в репозиторий `websec-nginx-lab-ваша-фамилия` в ветку wip и сделать пул-реквест

Выполнено: ветка `wip` запушена, пул-реквест №1 создан — https://github.com/41ISR/websec-nginx-lab-shtaiger/pull/1

---

# 17. Результаты проверок на VPS (185.178.73.179)

| Проверка | Результат |
| --- | --- |
| `docker ps` | контейнер `nginx` запущен, порты `80/tcp`, `443/tcp` |
| `dig +short nginx.shtaiger.kitek-pg.ru A @8.8.8.8` | пусто — публичной DNS-записи нет (её создаёт преподаватель) |
| `dig +short nginx.185.178.73.179.nip.io A @8.8.8.8` | `185.178.73.179` |
| `docker exec nginx nginx -t` | `syntax is ok`, `test is successful` |
| `curl -I http://nginx.shtaiger.kitek-pg.ru/` | `301 Moved Permanently`, `Location: https://nginx.shtaiger.kitek-pg.ru/` |
| `curl -skI https://nginx.shtaiger.kitek-pg.ru/` | `HTTP/1.1 200 OK` |
| `curl -sI https://nginx.185.178.73.179.nip.io/` | `HTTP/1.1 200 OK`, валидный сертификат Let's Encrypt |
| `certbot certificates` | `nginx.185.178.73.179.nip.io`, валиден до 2027-03-18 |
| `docker exec nginx ls -la /etc/letsencrypt/live/...` | `cert.pem`, `chain.pem`, `fullchain.pem`, `privkey.pem` на месте |
| `ufw status` | разрешены `22`, `32164`, `80`, `443` |
| `docker compose config` / `docker compose ps` | `CONFIG_OK`, контейнер `Up` |

После того как преподаватель создаст A-запись `nginx.shtaiger.kitek-pg.ru → 185.178.73.179`, нужно выполнить:

```bash
cd /srv/web && docker compose down
certbot certonly --standalone --non-interactive --agree-tos \
  --register-unsafely-without-email -d nginx.shtaiger.kitek-pg.ru
cd /srv/web && docker compose up -d
```

Сертификат для `nginx.shtaiger.kitek-pg.ru` в конфиге уже прописан — достаточно будет только успешно его получить.
