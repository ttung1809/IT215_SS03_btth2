Tiếp tục từ **Bài thực hành 2**, thêm 3 endpoint mới: `/books/statistics`, `/books/categories`, `/books/latest`.

## File `main.py`

```python
from fastapi import FastAPI

app = FastAPI()

books = [
    {
        "id": 1,
        "title": "Python Basic",
        "author": "Lê Minh Thu",
        "category": "programming",
        "year": 2022,
        "is_available": True
    },
    {
        "id": 2,
        "title": "Web API Design",
        "author": "Phạm Lan Hồng",
        "category": "web",
        "year": 2021,
        "is_available": False
    },
    {
        "id": 3,
        "title": "Database System",
        "author": "Lê Minh Huyền",
        "category": "database",
        "year": 2020,
        "is_available": True
    },
    {
        "id": 4,
        "title": "Clean Code",
        "author": "Lê Ánh Linh",
        "category": "programming",
        "year": 2008,
        "is_available": False
    },
    {
        "id": 5,
        "title": "Computer Network",
        "author": "Vũ Hồng Vân",
        "category": "network",
        "year": 2019,
        "is_available": True
    },
    {
        "id": 6,
        "title": "FastAPI Basic",
        "author": "Nguyễn Văn A",
        "category": "web",
        "year": 2023,
        "is_available": True
    }
]


@app.get("/health")
def health():
    return {"message": "Library API is running"}


@app.get("/books")
def get_books():
    return books


@app.get("/books/available")
def get_available_books():
    return [book for book in books if book["is_available"]]


@app.get("/books/borrowed")
def get_borrowed_books():
    return [book for book in books if not book["is_available"]]


@app.get("/books/statistics")
def get_statistics():
    total_books = len(books)

    available_books = len(
        [book for book in books if book["is_available"]]
    )

    borrowed_books = len(
        [book for book in books if not book["is_available"]]
    )

    return {
        "total_books": total_books,
        "available_books": available_books,
        "borrowed_books": borrowed_books
    }


@app.get("/books/categories")
def get_categories():
    categories = list(
        set(book["category"] for book in books)
    )

    return {
        "categories": categories
    }


@app.get("/books/latest")
def get_latest_book():
    if len(books) == 0:
        return {
            "message": "No books available"
        }

    latest_book = max(
        books,
        key=lambda book: book["year"]
    )

    return latest_book
```

---

## Kết quả API

### GET `/books/statistics`

```json
{
  "total_books": 6,
  "available_books": 4,
  "borrowed_books": 2
}
```

---

### GET `/books/categories`

```json
{
  "categories": [
    "programming",
    "web",
    "database",
    "network"
  ]
}
```

> Thứ tự có thể khác nhau vì `set` không đảm bảo thứ tự.

---

### GET `/books/latest`

```json
{
  "id": 6,
  "title": "FastAPI Basic",
  "author": "Nguyễn Văn A",
  "category": "web",
  "year": 2023,
  "is_available": true
}
```

---

### Trường hợp danh sách rỗng

Nếu:

```python
books = []
```

thì gọi:

```http
GET /books/latest
```

kết quả:

```json
{
  "message": "No books available"
}
```

