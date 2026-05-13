# PZ11: GraphQL API с использованием gqlgen

Студент: Анастасиади Д.Е. Группа: ПИМО-01-25

## Архитектура

- **GraphQL Server**: Приложение запускает GraphQL-сервер на порту 8080 с Playground для тестирования.
- **In-Memory Storage**: Используется простое хранилище в памяти для демонстрации CRUD-операций.
- **gqlgen Framework**: Автоматическая генерация кода на основе схемы GraphQL.
- **Entity Task**: Реализованы операции чтения, создания, обновления и удаления задач.

## Структура проекта

```
pz11-graphql/
├── cmd/server/main.go (точка входа, не используется, сервер в server.go)
├── graph/
│   ├── generated.go (автогенерированный код)
│   ├── model/models_gen.go (модели GraphQL)
│   ├── resolver.go (базовый резолвер)
│   ├── schema.graphqls (схема GraphQL)
│   └── schema.resolvers.go (реализации резолверов)
├── internal/store/store.go (in-memory хранилище)
├── go.mod
├── go.sum
├── gqlgen.yml (конфигурация gqlgen)
└── server.go (точка входа сервера)
```

## Установка зависимостей

```powershell
go mod init example.com/pz11-graphql
go get github.com/99designs/gqlgen
go run github.com/99designs/gqlgen init
```

## Подготовка схемы и генерация кода

1. Определить схему в `graph/schema.graphqls`
2. Сгенерировать код: `go run github.com/99designs/gqlgen generate`
3. Реализовать резолверы в `graph/schema.resolvers.go`

## Запуск сервиса

```powershell
go run ./server.go
```

![](misc/go%20run.png)

## Быстрая проверка работоспособности

### 1. Получение списка задач

```graphql
query {
  tasks {
    id
    title
    done
  }
}
```
![](misc/query%20tasks.png)

### 2. Получение одной задачи

```graphql
query GetTask($id: ID!) {
  task(id: $id) {
    id
    title
    description
    done
  }
}
```

Переменные:
```json
{
  "id": "t_001"
}
```
![](misc/GetTask.png)

### 3. Создание задачи

```graphql
mutation Create($input: CreateTaskInput!) {
  createTask(input: $input) {
    id
    title
    description
    done
  }
}
```

Переменные:
```json
{
  "input": {
    "title": "Изучить GraphQL",
    "description": "Практическая работа №11"
  }
}
```
![](misc/Create.png)

### 4. Обновление задачи

```graphql
mutation Update($id: ID!, $input: UpdateTaskInput!) {
  updateTask(id: $id, input: $input) {
    id
    title
    description
    done
  }
}
```

Переменные:
```json
{
  "id": "t_001",
  "input": {
    "done": true
  }
}
```
![](misc/update.png)

### 5. Удаление задачи

```graphql
mutation Delete($id: ID!) {
  deleteTask(id: $id)
}
```

Переменные:
```json
{
  "id": "t_002"
}
```
![](misc/delete.png)

## Описание реализации

- `server.go` запускает HTTP-сервер с GraphQL-обработчиком и Playground.
- `graph/schema.graphqls` определяет схему GraphQL с типом Task, Query и Mutation.
- `graph/schema.resolvers.go` содержит реализации резолверов для всех операций CRUD.
- `internal/store/store.go` предоставляет in-memory хранилище для задач.
- gqlgen автоматически генерирует модели и интерфейсы на основе схемы.

## Контрольные вопросы

1. Что такое GraphQL и в чём его основное отличие от REST API?
   - GraphQL – это язык запросов к API, позволяющий клиенту точно указывать, какие данные нужны. В отличие от REST, где сервер возвращает фиксированный формат ответа, GraphQL позволяет избежать over-fetching и under-fetching.

2. Для чего используется GraphQL-схема?
   - Схема определяет доступные типы данных, запросы и мутации. Она служит контрактом между клиентом и сервером.

3. Чем Query отличается от Mutation?
   - Query используется для чтения данных (GET-операции), Mutation – для изменения состояния (POST/PUT/DELETE).

4. Что такое резолвер и какую роль он выполняет?
   - Резолвер – это функция, которая выполняет фактическую логику запроса или мутации, связывая GraphQL-схему с бизнес-логикой приложения.

5. Почему GraphQL позволяет уменьшить over-fetching данных?
   - Клиент сам выбирает поля в запросе, поэтому сервер возвращает только запрашиваемые данные, без лишней информации.

6. Для чего используется библиотека gqlgen в Go-проекте?
   - gqlgen генерирует boilerplate-код для GraphQL-сервера на основе схемы, позволяя разработчику сосредоточиться на бизнес-логике.

7. Почему желательно использовать общий сервисный или репозиторный слой для REST и GraphQL?
   - Это обеспечивает единообразие бизнес-логики, упрощает тестирование и сопровождение кода.

8. Что произойдёт, если GraphQL-запрос попытается получить слишком большой объём данных?
   - Сервер может вернуть ошибку или ограничить запрос. В gqlgen есть механизмы complexity limiting для предотвращения злоупотреблений.

9. Какие преимущества даёт Playground при тестировании API?
   - Встроенная документация, автодополнение, валидация запросов, удобный интерфейс для тестирования без дополнительных инструментов.

10. В каких случаях GraphQL особенно удобен на практике?
    - Когда фронтенд нуждается в гибком управлении данными, при работе с мобильными приложениями, в микросервисной архитектуре для агрегации данных.