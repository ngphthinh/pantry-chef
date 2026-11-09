# 🍳 Pantry Chef – Tủ công thức từ nguyên liệu sẵn có

Backend (REST API) cho ứng dụng di động **Smart Recipe & Pantry Assistant** – bài tập lớn môn **Lập trình thiết bị di động** (2101454), đề tài số 10.

![Java](https://img.shields.io/badge/Java-21-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.8-6DB33F) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-336791) ![Redis](https://img.shields.io/badge/Redis-7-DC382D)

> **Trạng thái:** Đã hoàn thành, không còn phát triển thêm.
### Chỉnh sửa lần cuối: 2026-11-09
## Giới thiệu

Ứng dụng giúp quản lý nguyên liệu trong tủ, gợi ý món ăn theo nguyên liệu sẵn có và dùng AI gợi ý nguyên liệu thay thế. Server làm proxy gọi AI/API công thức để không lộ API key trên app, đồng thời trả dữ liệu đủ để app cache xem offline.

## Tính năng

- Xác thực JWT, phân quyền `USER`/`ADMIN`, quên/đổi mật khẩu qua email
- Nguyên liệu, tủ đồ (hạn dùng, ảnh, cảnh báo sắp hết hạn)
- Tìm/gợi ý công thức (Spoonacular), công thức tự tạo, Cookbook
- Thực đơn tuần, danh sách mua sắm
- AI (Gemini): nhận diện nguyên liệu từ ảnh, gợi ý thay thế, tạo thực đơn

## Công nghệ

- Java 21
- Spring Boot 4 
- PostgreSQL
- Redis
- MapStruct
- Spring AI (Gemini)
- Cloudinary
- Swagger
- Docker

## Cài đặt & chạy

Yêu cầu: JDK 21, Maven 3.9+, Docker.

```bash
git clone https://github.com/ngphthinh/pantry-chef.git
cd pantry-chef
# tạo file .env (xem mẫu bên dưới)
docker compose up -d --build        # chạy cả postgres, redis, app
```

Hoặc chạy local khi phát triển:

```bash
docker compose up -d postgres redis
mvn spring-boot:run
```

- Health: `http://localhost:8080/api/actuator/health`
- Swagger: `http://localhost:8080/api/swagger-ui.html`
- Mọi endpoint có dạng `/api/v1/...` (danh sách: [`docs/endpoints.md`](docs/endpoints.md))

### Mẫu `.env`

```properties
SPRING_PROFILES_ACTIVE=dev
SPRING_JPA_HIBERNATE_DDL_AUTO=update
DB_HOST=localhost
DB_PORT=5432
DB_NAME=pantrychef
DB_USER=postgres
DB_PASS=change_me
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=change_me
REDIS_SSL_ENABLED=false
JWT_SECRET=<chuoi-bi-mat-dai>
JWT_EXPIRATION=3600
JWT_REFRESH_EXPIRATION=604800
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
CORS_ALLOWED_ORIGINS=http://localhost:8081
GMAIL_USERNAME=
GMAIL_APP_PASSWORD=
APP_PASSWORD_DEFAULT=
GEMINI_API_KEY=
SPOONACULAR_BASE_URL=https://api.spoonacular.com
SPOONACULAR_API_KEY=
```

> Không commit `.env`. Không đưa API key vào app di động.

## Tài khoản thử nghiệm (profile `dev`)

| Vai trò | Email | Mật khẩu |
|---|---|---|
| Admin | `admin@gmail.com` | `Admin@123` |

## Contributing

Dự án đã hoàn thành và **không còn được phát triển tích cực**. Phần dưới đây là quy trình nhóm đã dùng trong quá trình làm bài; nếu bạn muốn fork hoặc đóng góp sửa lỗi, vui lòng làm theo cùng quy trình (các PR có thể không được xem xét ngay).

**Nhánh:** `main` (ổn định) · `develop` (tích hợp) · `dev/<tên>` (làm việc cá nhân, ví dụ `dev/thinh`).

```bash
git checkout develop && git pull
git checkout dev/<ten-ban> && git rebase develop
# code, commit
git push origin dev/<ten-ban>     # rồi tạo Pull Request vào develop
```

**Commit:** `<type>: <mô tả>` với type là `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `build`, `ci`.
Ví dụ: `feat: add pantry expiring endpoint`.

**Pull Request:**
- Cần ít nhất 1 thành viên khác review trước khi merge
- Không có API key/secret trong code
- Build được (`mvn clean package`), cập nhật `docs/endpoints.md` nếu đổi API

**Quy ước code:** package theo feature (`controller`, `dto`, `entity`, `mapper`, `repository`, `service`); controller chỉ dùng DTO, không trả entity; lỗi ném qua `AppException`.

**Báo lỗi:** tạo Issue kèm các bước tái hiện và kết quả mong đợi. Dự án chỉ nhận sửa lỗi, không nhận thêm tính năng mới.

## Thành viên nhóm

Lớp: `DHKTPM19A` · GVHD: `Nguyễn Vũ Lâm`

| Thành viên | Phụ trách backend |
|---|---|
| Nguyễn Phước Thịnh (Leader) | AI, Auth |
| Nguyễn Trần Quốc Việt | Ingredient, Sync |
| Nguyễn Văn Trường | Pantry, Meal Plan |
| Lê Thanh Tùng | Recipe |
| Nguyễn Đức Thuận | Cookbook, Common |
| Trầm Hồng Viên Thiệu | Shopping, Cuisine |

## Tài liệu

- [Endpoints](docs/endpoints.md)
- [Class diagram](docs/class-diagram.puml) 
- [Phân công](docs/phan-cong.md)
- [Báo cáo tuần 2](docs/tuan02.md) 
- Repo mobile: `https://github.com/ngphthinh/pantry-chef.git`

## Giấy phép

- Dự án học tập, đã đóng băng sau khi hoàn thành.
- Dữ liệu công thức từ Spoonacular, AI từ Google Gemini.

## Copyright © 
- Nguyễn Phước Thịnh
- Nguyễn Trần Quốc Việt
- Nguyễn Văn Trường
- Lê Thanh Tùng
- Nguyễn Đức Thuận
- Trầm Hồng Viên Thiệu.

