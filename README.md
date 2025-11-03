# GameStore API

GameStore API — минималистичное веб-приложение на ASP.NET Core (.NET 9) для управления каталогом видеоигр. Оно предоставляет REST API поверх SQLite базы данных и использует Entity Framework Core для доступа к данным.

## Возможности
- Просмотр полного списка игр с жанром, ценой и датой релиза.
- Получение подробностей по отдельной игре.
- Создание новой игры с валидацией входных данных.
- Обновление существующей игры.
- Удаление игры.
- Получение списка жанров, предзагруженных миграцией.

## Используемые технологии
- .NET 9, ASP.NET Core Minimal APIs
- Entity Framework Core с провайдером SQLite
- MinimalApis.Extensions для валидации параметров
- Автоматическое применение миграций при старте приложения

## Быстрый старт
1. Убедитесь, что установлен SDK .NET 9.0 или новее (`dotnet --list-sdks`).
2. Восстановите зависимости из корня репозитория:
   ```bash
   dotnet restore GameStore.Api/GameStore.Api.csproj
   ```
3. Запустите API (миграции будут применены автоматически, файл базы `GameStore.db` создастся при первом запуске):
   ```bash
   dotnet run --project GameStore.Api
   ```
4. Приложение будет доступно по умолчанию на `https://localhost:5001` и `http://localhost:5000`.

Для горячей перезагрузки можно использовать `dotnet watch run --project GameStore.Api`.

## API
| Метод | Маршрут | Описание | Тело/ответ |
|-------|---------|----------|------------|
| GET | /games | Возвращает список игр с жанром | — |
| GET | /games/{id} | Возвращает подробности игры | — |
| POST | /games | Создает игру | JSON: `{ "name": "...", "genreId": 1, "price": 9.99, "releaseDate": "2025-01-01" }` |
| PUT | /games/{id} | Обновляет игру | JSON, как в POST |
| DELETE | /games/{id} | Удаляет игру | — |
| GET | /genres | Возвращает справочник жанров | — |

### Пример: создание игры
```http
POST /games
Content-Type: application/json

{
  "name": "Hades II",
  "genreId": 5,
  "price": 39.99,
  "releaseDate": "2025-05-16"
}
```

### Пример ответа списка игр
```json
[
  {
    "id": 1,
    "name": "Street Fighter II",
    "genre": "Fighting",
    "price": 19.99,
    "releaseDate": "1991-02-06"
  }
]
```

HTTP-файлы `games.http` и `genres.http` можно открывать в IDE (Visual Studio Code, Rider) для отправки готовых запросов.

## Структура проекта
- `Program.cs` — минимальная точка входа и регистрация зависимостей.
- `Data/` — контекст базы данных, миграции и расширение для автоматического применения миграций.
- `Entities/` — доменные сущности EF Core.
- `Dtos/` — контракты запросов и ответов API.
- `Mapping/` — расширения для преобразования между сущностями и DTO.
- `endpoints/` — группировка HTTP-эндпойнтов Minimal API.
- `GameStore.db` — файл базы данных SQLite (создается автоматически).

## Работа с миграциями
1. Установите глобальный инструмент `dotnet-ef`, если он ещё не установлен: `dotnet tool install --global dotnet-ef`.
2. Создайте новую миграцию: `dotnet ef migrations add <MigrationName> --project GameStore.Api`.
3. Обновите базу вручную (при необходимости): `dotnet ef database update --project GameStore.Api`.

Предустановленная миграция добавляет набор жанров, поэтому после запуска API вы сразу получите заполненный справочник.
