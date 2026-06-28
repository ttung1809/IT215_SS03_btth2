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
    }
]


@app.get("/health")
def health():
    return {
        "message": "Library API is running"
    }


@app.get("/books")
def get_books():
    return books


@app.get("/books/available")
def get_available_books():
    result = []

    for book in books:
        if book["is_available"]:
            result.append(book)

    return result


@app.get("/books/borrowed")
def get_borrowed_books():
    result = []

    for book in books:
        if not book["is_available"]:
            result.append(book)

    return result
```

---

## Nếu muốn dùng List Comprehension

Hai API trên có thể viết ngắn gọn như sau:

```python
@app.get("/books/available")
def get_available_books():
    return [book for book in books if book["is_available"]]


@app.get("/books/borrowed")
def get_borrowed_books():
    return [book for book in books if not book["is_available"]]
```

---

## Kiểm tra trên Swagger

Sau khi chạy:

```bash
uvicorn main:app --reload
```

Mở:

```
http://127.0.0.1:8000/docs
```

Sẽ có **4 endpoint**:

* ✅ `GET /health`
* ✅ `GET /books`
* ✅ `GET /books/available`
* ✅ `GET /books/borrowed`

---

### Kết quả `GET /books/available`

```json
[
  {
    "id": 1,
    "title": "Python Basic",
    "author": "Lê Minh Thu",
    "category": "programming",
    "year": 2022,
    "is_available": true
  },
  {
    "id": 3,
    "title": "Database System",
    "author": "Lê Minh Huyền",
    "category": "database",
    "year": 2020,
    "is_available": true
  },
  {
    "id": 5,
    "title": "Computer Network",
    "author": "Vũ Hồng Vân",
    "category": "network",
    "year": 2019,
    "is_available": true
  }
]
```

### Kết quả `GET /books/borrowed`

```json
[
  {
    "id": 2,
    "title": "Web API Design",
    "author": "Phạm Lan Hồng",
    "category": "web",
    "year": 2021,
    "is_available": false
  },
  {
    "id": 4,
    "title": "Clean Code",
    "author": "Lê Ánh Linh",
    "category": "programming",
    "year": 2008,
    "is_available": false
  }
]
```