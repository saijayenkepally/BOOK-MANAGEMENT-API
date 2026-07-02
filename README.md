# 📚 Book Management REST API

A simple REST API built using **Node.js** and **Express.js**.

## 🚀 Features

- Get all books
- Get a book by ID
- Add a new book
- Update a book
- Delete a book

---

## 🛠 Technologies

- Node.js
- Express.js
- Postman
- VS Code

---

## 📂 Project Structure

```
book-management-api/
│
├── server.js
├── package.json
├── package-lock.json
├── README.md
└── .gitignore
```

---

## ▶ Run Project

Install dependencies

```bash
npm install
```

Start server

```bash
node server.js
```

Server

```
http://localhost:3000
```

---

## API Endpoints

### GET

```
GET /books
```

### GET by ID

```
GET /books/1
```

### POST

```
POST /books
```

Body

```json
{
    "title":"Java Programming",
    "author":"James Gosling"
}
```

### PUT

```
PUT /books/1
```

Body

```json
{
    "title":"Node.js Guide",
    "author":"Ryan Dahl"
}
```

### DELETE

```
DELETE /books/1
```

---

## Author

y.saija