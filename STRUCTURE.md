# Структура проекта Laravel

Команды запуска описаны в [инструкции по установке](README.md).

| Путь | Назначение |
| --- | --- |
| `routes/web.php` | Регистрирует веб-маршруты. Маршрут GET / возвращает представление welcome. |
| `app/Http/Controllers/Controller.php` | Базовый контроллер приложения. |
| `resources/views/welcome.blade.php` | Blade-шаблон приветственной страницы. |
| `app/Models/` | Модели Eloquent. |
| `database/migrations/` | Версионируемые изменения схемы базы данных. |
| `public/index.php` | Точка входа для HTTP-запросов. |
| `config/` | Конфигурация приложения. |
| `vendor/` | Зависимости, установленные Composer. |

Корневой запрос обрабатывает замыкание в routes/web.php. Вызов view('welcome') загружает Blade-шаблон и отправляет браузеру HTML. В маршрутах со сложной обработкой её можно вынести в контроллер.

```powershell
php artisan route:list
```
