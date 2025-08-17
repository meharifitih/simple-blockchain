# Simple Blockchain Library Checkout System

This project is a simple blockchain implementation in Go, designed to track book checkouts in a library. It demonstrates basic blockchain concepts such as block creation, hashing, and chain validation, while providing a RESTful API for interacting with books and checkouts.

## Features
- Add new books to the system
- Record book checkouts as blocks on the blockchain
- Retrieve the current blockchain (list of all checkouts)
- Each block contains checkout data, timestamp, hash, and previous hash

## Endpoints

### 1. Get Blockchain
- **GET /**
- Returns the entire blockchain (all book checkouts)

### 2. Add a Book Checkout (Block)
- **POST /**
- Request Body: JSON representing a `BookCheckout`
- Adds a new block to the blockchain

### 3. Add a New Book
- **POST /new**
- Request Body: JSON representing a `Book`
- Returns the book with a generated unique ID

## Data Structures

### Book
```json
{
  "id": "string",           // generated
  "title": "string",
  "author": "string",
  "published_date": "string",
  "isbn": "string"
}
```

### BookCheckout
```json
{
  "book_id": "string",
  "user": "string",
  "checkout_date": "string",
  "is_genesis": false
}
```

## Running the Project

1. **Install dependencies:**
   ```sh
   go mod tidy
   ```
2. **Run the server:**
   ```sh
   go run main.go
   ```
3. **Server will listen on port 3000.**

## Example Usage

- Add a new book:
  ```sh
  curl -X POST http://localhost:3000/new -d '{"title":"Go Programming","author":"Alice","published_date":"2021-01-01","isbn":"1234567890"}' -H 'Content-Type: application/json'
  ```
- Add a book checkout:
  ```sh
  curl -X POST http://localhost:3000/ -d '{"book_id":"<BOOK_ID>","user":"Bob","checkout_date":"2025-08-17","is_genesis":false}' -H 'Content-Type: application/json'
  ```
- Get the blockchain:
  ```sh
  curl http://localhost:3000/
  ```

## Notes
- This project is for educational purposes and does not implement advanced blockchain features like proof-of-work or distributed consensus.
- The blockchain is stored in memory and will reset when the server restarts.

## License
MIT
