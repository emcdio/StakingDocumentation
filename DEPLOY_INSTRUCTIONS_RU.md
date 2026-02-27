# Инструкция по развертыванию документации EMCD Staking

Это руководство объясняет, как развернуть документацию на базе MkDocs Material.

## Содержание

- [Локальная разработка](#локальная-разработка)
- [Развертывание на GitHub Pages](#развертывание-на-github-pages)
- [Развертывание на собственном сервере](#развертывание-на-собственном-сервере)
- [Развертывание на других платформах](#развертывание-на-других-платформах)

---

## Локальная разработка

### Требования

- Python 3.8 или выше
- pip (менеджер пакетов Python)
- Git

### Шаг 1: Установка зависимостей

```bash
# Клонируйте репозиторий (если еще не сделали)
git clone <your-repo-url>
cd StakingDocumentation

# Установите зависимости
pip install -r requirements.txt
```

### Шаг 2: Запуск локального сервера

```bash
# Запустите локальный сервер разработки
mkdocs serve
```

Документация будет доступна по адресу: **http://127.0.0.1:8000**

Сервер автоматически перезагружается при изменении файлов.

### Шаг 3: Просмотр изменений

Откройте браузер и перейдите на `http://127.0.0.1:8000`. Все изменения в Markdown файлах будут отображаться в реальном времени.

---

## Развертывание на GitHub Pages

GitHub Pages - это бесплатный хостинг для статических сайтов от GitHub.

### Автоматическое развертывание (Рекомендуется)

Уже настроено через GitHub Actions! При каждом push в ветку `main` или `master`:

1. **Автоматически запускается workflow** `.github/workflows/deploy-docs.yml`
2. **Собирается документация** с помощью MkDocs
3. **Публикуется** на GitHub Pages

#### Настройка GitHub Pages

1. Перейдите в настройки репозитория: **Settings** → **Pages**
2. В разделе **Source** выберите:
   - Branch: `gh-pages`
   - Folder: `/ (root)`
3. Нажмите **Save**

После первого успешного деплоя ваша документация будет доступна по адресу:
```
https://<your-username>.github.io/<repository-name>/
```

#### Проверка статуса деплоя

1. Перейдите во вкладку **Actions** в вашем репозитории
2. Найдите последний запуск "Deploy Documentation"
3. Проверьте статус (зеленая галочка = успешно)

### Ручное развертывание

Если нужно развернуть вручную:

```bash
# Соберите и разверните на GitHub Pages
mkdocs gh-deploy
```

Эта команда:
1. Собирает статический сайт
2. Создает/обновляет ветку `gh-pages`
3. Пушит изменения в GitHub

---

## Развертывание на собственном сервере

### Шаг 1: Сборка статического сайта

```bash
# Соберите статический сайт
mkdocs build
```

Результат будет в папке `site/`.

### Шаг 2: Копирование файлов на сервер

#### Вариант А: Использование rsync

```bash
# Скопируйте файлы на сервер
rsync -avz --delete site/ user@your-server.com:/var/www/docs/
```

#### Вариант Б: Использование SCP

```bash
# Скопируйте папку site на сервер
scp -r site/* user@your-server.com:/var/www/docs/
```

### Шаг 3: Настройка веб-сервера

#### Nginx

Создайте конфигурацию `/etc/nginx/sites-available/docs`:

```nginx
server {
    listen 80;
    server_name docs.your-domain.com;

    root /var/www/docs;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Опционально: включить gzip сжатие
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
}
```

Активируйте конфигурацию:

```bash
sudo ln -s /etc/nginx/sites-available/docs /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

#### Apache

Создайте конфигурацию `/etc/apache2/sites-available/docs.conf`:

```apache
<VirtualHost *:80>
    ServerName docs.your-domain.com
    DocumentRoot /var/www/docs

    <Directory /var/www/docs>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/docs-error.log
    CustomLog ${APACHE_LOG_DIR}/docs-access.log combined
</VirtualHost>
```

Активируйте конфигурацию:

```bash
sudo a2ensite docs.conf
sudo systemctl reload apache2
```

### Шаг 4: Настройка HTTPS (рекомендуется)

Используйте Let's Encrypt для бесплатного SSL сертификата:

```bash
# Установите certbot
sudo apt install certbot python3-certbot-nginx  # для Nginx
# или
sudo apt install certbot python3-certbot-apache  # для Apache

# Получите сертификат
sudo certbot --nginx -d docs.your-domain.com  # для Nginx
# или
sudo certbot --apache -d docs.your-domain.com  # для Apache
```

---

## Развертывание на других платформах

### Netlify

1. Создайте файл `netlify.toml` в корне проекта:

```toml
[build]
  command = "mkdocs build"
  publish = "site"

[build.environment]
  PYTHON_VERSION = "3.11"
```

2. Подключите репозиторий к Netlify:
   - Зайдите на https://netlify.com
   - Нажмите "New site from Git"
   - Выберите ваш репозиторий
   - Netlify автоматически обнаружит настройки из `netlify.toml`

### Vercel

1. Создайте файл `vercel.json`:

```json
{
  "buildCommand": "pip install -r requirements.txt && mkdocs build",
  "outputDirectory": "site",
  "installCommand": "pip install -r requirements.txt"
}
```

2. Подключите репозиторий к Vercel:
   - Зайдите на https://vercel.com
   - Нажмите "New Project"
   - Выберите ваш репозиторий
   - Vercel автоматически развернет сайт

### GitLab Pages

Создайте файл `.gitlab-ci.yml`:

```yaml
image: python:3.11

pages:
  stage: deploy
  script:
    - pip install -r requirements.txt
    - mkdocs build --site-dir public
  artifacts:
    paths:
      - public
  only:
    - main
```

### Cloudflare Pages

1. Зайдите в Cloudflare Pages
2. Подключите ваш репозиторий
3. Настройте параметры сборки:
   - **Build command**: `mkdocs build`
   - **Build output directory**: `site`
   - **Environment variables**:
     - `PYTHON_VERSION`: `3.11`

### ReadTheDocs

1. Создайте файл `.readthedocs.yml`:

```yaml
version: 2

build:
  os: ubuntu-22.04
  tools:
    python: "3.11"

mkdocs:
  configuration: mkdocs.yml

python:
  install:
    - requirements: requirements.txt
```

2. Зайдите на https://readthedocs.org
3. Импортируйте ваш проект

---

## Обновление документации

### Локальные изменения

1. Внесите изменения в Markdown файлы в папке `docs/`
2. Проверьте изменения локально: `mkdocs serve`
3. Закоммитьте и запушьте изменения:

```bash
git add .
git commit -m "Update documentation"
git push origin main
```

Если настроено автоматическое развертывание, изменения появятся через несколько минут.

### Изменение структуры навигации

Отредактируйте файл `mkdocs.yml`, секцию `nav`:

```yaml
nav:
  - Home: index.md
  - Getting Started:
    - Installation: getting-started/installation.md
    - Configuration: getting-started/configuration.md
```

---

## Устранение неполадок

### Проблема: "Page not found" на GitHub Pages

**Решение**:
1. Проверьте, что в Settings → Pages выбрана ветка `gh-pages`
2. Подождите несколько минут для обновления
3. Проверьте статус в Actions

### Проблема: Стили не загружаются

**Решение**:
1. Проверьте `site_url` в `mkdocs.yml`
2. Убедитесь, что путь соответствует вашему URL

### Проблема: Workflow не запускается

**Решение**:
1. Проверьте, что файл `.github/workflows/deploy-docs.yml` существует
2. Убедитесь, что у репозитория есть права на Actions
3. Проверьте настройки: Settings → Actions → General → Workflow permissions

### Проблема: Сборка падает с ошибкой

**Решение**:
1. Проверьте логи в Actions
2. Запустите `mkdocs build` локально для диагностики
3. Проверьте правильность путей к файлам в `mkdocs.yml`

---

## Полезные команды

```bash
# Запуск локального сервера
mkdocs serve

# Запуск на другом порту
mkdocs serve -a localhost:8001

# Сборка статического сайта
mkdocs build

# Очистка папки site перед сборкой
mkdocs build --clean

# Деплой на GitHub Pages
mkdocs gh-deploy

# Проверка конфигурации
mkdocs build --strict
```

---

## Дополнительная информация

- **Официальная документация MkDocs**: https://www.mkdocs.org
- **Документация Material for MkDocs**: https://squidfunk.github.io/mkdocs-material
- **GitHub Pages документация**: https://docs.github.com/en/pages

---

## Поддержка

Если у вас возникли вопросы или проблемы:

1. Проверьте раздел [Устранение неполадок](#устранение-неполадок)
2. Ознакомьтесь с официальной документацией MkDocs
3. Создайте issue в репозитории проекта
4. Свяжитесь с командой поддержки: support@emcd.io

---

**Готово!** Теперь ваша документация готова к публикации. 🚀
