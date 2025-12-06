\# Inventory Service API



Сервіс інвентаризації речей з можливістю завантаження фото.



\## Встановлення



npm install



\## Запуск



node main.js --host localhost --port 3000 --cache ./cache



\## Endpoints



\- POST /register - Реєстрація нової речі

\- GET /inventory - Список всіх речей

\- GET /inventory/:id - Інформація про річ

\- PUT /inventory/:id - Оновлення речі

\- DELETE /inventory/:id - Видалення речі

\- GET /inventory/:id/photo - Фото речі

\- PUT /inventory/:id/photo - Оновлення фото

\- GET /search - Пошук речі

\- GET /docs - Swagger документація

