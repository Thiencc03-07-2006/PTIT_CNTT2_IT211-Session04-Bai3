## Phần 1 – Lý thuyết

### So sánh @PathVariable và @RequestParam

| Tiêu chí | @PathVariable | @RequestParam |
| :--- | :--- | :--- |
| **Vị trí trên URL** | Nằm trong path URL | Nằm sau dấu `?` |
| **Ví dụ** | `/movies/M001` | `/movies?genre=Sci-Fi` |
| **Mục đích** | Xác định tài nguyên cụ thể | Lọc, tìm kiếm, phân trang |
| **Mang tính bắt buộc** | Thường bắt buộc | Có thể optional (tùy chọn) |
| **RESTful semantics** | Đại diện identity (định danh) của resource | Đại diện điều kiện truy vấn |

---

### Tình huống nào dùng gì?

#### Tình huống A — Xem chi tiết phim
Request:
```http
GET /api/v1/movies/M001

```

**→ Dùng `@PathVariable**`

Ví dụ:

```java
@GetMapping("/{movieId}")

```

Vì:

* `M001` là định danh duy nhất của resource Movie.
* URL đang chỉ tới một tài nguyên cụ thể.

*RESTful interpretation:* `/movies/M001` nghĩa là `"Resource Movie có ID M001"`.

#### Tình huống B — Lọc theo thể loại

Request:

```http
GET /api/v1/movies?genre=Sci-Fi

```

**→ Dùng `@RequestParam**`

Ví dụ:

```java
@RequestParam String genre

```

Vì:

* `genre` chỉ là điều kiện lọc.
* Không phải identity của resource.
* Resource vẫn là collection `/movies`.

*RESTful interpretation:* `/movies` nghĩa là `"Danh sách movies"` và `?genre=Sci-Fi` nghĩa là `"lọc collection theo genre"`.

---

### Tại sao không nên hoán đổi?

#### Sai nếu dùng PathVariable cho filter

Ví dụ:

```http
GET /movies/Sci-Fi

```

Vấn đề:

* Server không biết đây là `movieId` hay `genre`.
* URI semantics bị mơ hồ.
* Không RESTful.

#### Sai nếu dùng RequestParam cho ID chính

Ví dụ:

```http
GET /movies?id=M001

```

Dù chạy được, nhưng không RESTful bằng `GET /movies/M001` vì:

* ID là identity của resource.
* REST ưu tiên path-based resource identification (định danh tài nguyên dựa trên đường dẫn).

---

### Thiết kế RESTful chuẩn hơn

* **Lấy 1 phim:**
```http
GET /api/v1/movies/M001


```




* **Lọc danh sách:**
```http
  GET /api/v1/movies?genre=Sci-Fi
  

```

Đây là thiết kế chuẩn và phổ biến trong REST API thực tế.
