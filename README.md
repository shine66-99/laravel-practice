# Установка Laravel 12

Для работы нужны PHP 8.4 или новее для версий из composer.lock, Composer 2 и расширения PHP, необходимые проекту. Настройки по умолчанию используют SQLite.

## Создание нового проекта

```powershell
php -v
composer -V
composer create-project laravel/laravel my-app 12.0.0
cd my-app
php artisan serve
```

Откройте http://127.0.0.1:8000/. Остановка сервера — Ctrl+C.

## Запуск этой ветки после клонирования

В корне проекта в PowerShell выполните:

```powershell
composer install
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
php artisan key:generate
if (-not (Test-Path database/database.sqlite)) { New-Item database/database.sqlite | Out-Null }
php artisan migrate
php artisan serve
```

Создавайте `.env` при первом запуске. Он содержит локальные настройки проекта.

