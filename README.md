# Express Server Homework

## Опис
У цьому проєкті реалізовано сервер на Node.js та Express.js з використанням MVC-архітектури.

Сервер обробляє маршрути для:
- головної сторінки
- користувачів
- статей

Відповіді сервера повертаються у текстовому форматі.

## Технології
- Node.js
- Express.js

## Встановлення

- npm install

## Запуск
- npm start

Сервер запускається на:

- http://localhost:3000

## Маршрути
## Root
- GET / → Get root route
## Users
- GET /users → Get users route
- POST /users → Post users route
- GET /users/:userId → Get user by Id route: {userId}
- PUT /users/:userId → Put user by Id route: {userId}
- DELETE /users/:userId → Delete user by Id route: {userId}
## Articles
- GET /articles → Get articles route
- POST /articles → Post articles route
- GET /articles/:articleId → Get article by Id route: {articleId}
- PUT /articles/:articleId → Put article by Id route: {articleId}
- DELETE /articles/:articleId → Delete article by Id route: {articleId}

## Архітектура

У проєкті використано підхід MVC:

- routes — маршрути сервера
- controllers — логіка обробки запитів
- models — не використовуються, оскільки база даних не підключена