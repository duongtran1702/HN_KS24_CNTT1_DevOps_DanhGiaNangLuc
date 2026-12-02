# Bài làm DevOps – ShopLite

Họ tên: Atmin Trần
Mã sinh viên: B24DTCN098
Lớp: CNTT1
Repository: https://github.com/duongtran1702/HN_KS24_CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up` báo `no such service: api` | Dịch vụ `web` khai báo `depends_on: - api` nhưng tên dịch vụ app là `shop` | Đổi `depends_on` của `web` sang `shop` (`condition: service_healthy`) | `docker compose -f junior/docker-compose.yml config` và `up -d --build` |
| 2 | Container `web` (Nginx) lỗi mount cấu hình ở output `docker compose up` | `volumes` của `web` gắn thư mục `./nginx` vào tệp `/etc/nginx/conf.d/default.conf` | Sửa thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker inspect shoplite-tk-web-1 --format "{{range .Mounts}}{{.Source}}->{{.Destination}}{{end}}"` |
| 3 | `shop` không kết nối được CSDL, `docker logs shoplite-tk-shop-1` báo `FATAL: database "shoplite" does not exist` | `db` đặt `POSTGRES_DB: shop` trong khi `shop` đặt `DB_NAME: shoplite` | Đổi `POSTGRES_DB: shoplite` ở `db` cho khớp `DB_NAME` | `curl -s http://localhost:8085/actuator/health` trả `db` là `UP` (`PostgreSQL`) |
| 4 | Gọi `http://localhost:8085/api/products` trả `502 Bad Gateway`, `docker logs shoplite-tk-web-1` báo lỗi kết nối `shop:8080` | `shop` chạy cổng `9090` (`SERVER_PORT: "9090"`) nhưng `junior/nginx/default.conf` cấu hình `proxy_pass http://shop:8080;` | Sửa `proxy_pass http://shop:9090;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8085/api/products` trả `HTTP/1.1 200` |
| 5 | Khởi động lần đầu trên volume trống `shop` chạy trước khi `db` sẵn sàng, chưa có trạng thái `healthy` | `junior/docker-compose.yml` thiếu `healthcheck` cho `db`, `shop` và thiếu `condition: service_healthy` | Thêm `healthcheck` cho `db` (`pg_isready`) và `shop` (`wget` `/actuator/health`), `depends_on: db: condition: service_healthy`, thêm `restart: unless-stopped` và `mem_limit: 512m` cho `shop` | `docker compose -f junior/docker-compose.yml down -v && up -d --build`, `docker compose ps` đều `healthy`, `docker inspect shoplite-tk-shop-1` có `RestartCount=0`, `Memory=536870912` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Trigger sai (`on: release: types: [published]`)**: sửa thành `on: push: tags: ['phat-hanh-*']` để chạy khi push tag dạng `phat-hanh-*`.
2. **Thiếu quyền đẩy lên GHCR**: thêm `packages: write` vào mục `permissions` cùng `contents: read`.
3. **Thiếu `distribution` ở `actions/setup-java@v4`**: bổ sung `distribution: temurin` và `cache: gradle`.
4. **Lệnh `gradlew test` không chạy được trên Linux**: sửa thành `chmod +x gradlew` và `./gradlew test`.
5. **Chưa đẩy image (`push: false`) và chưa hỗ trợ nâng cao**: đổi `push: true`, tách job `test` và `image` (`needs: test`) để chỉ đẩy khi test xanh, chuyển `github.repository_owner` sang chữ thường, gắn cả tag `:${{ github.ref_name }}` và `:latest`, truyền `build-args: APP_VERSION=${{ github.ref_name }}` vào `app/Dockerfile` (`ARG APP_VERSION` / `ENV APP_VERSION`) để `GET /api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Chẩn đoán các lỗi khiến `junior/docker-compose.yml` không chạy và proxy 8085 hỏng | Chỉ ra 5 lỗi: sai tên dịch vụ `api`, mount nhầm thư mục `./nginx`, lệch tên DB `shop` vs `shoplite`, sai cổng `proxy_pass 8080`, thiếu `healthcheck` + `service_healthy`; gợi ý thêm `restart: unless-stopped` và `mem_limit: 512m` | Giữ nguyên toàn bộ và tự kiểm chứng lại bằng `down -v`, `up -d --build`, `curl localhost:8085`, `docker inspect` thấy `RestartCount=0` và `healthy` |
| 2 | Sửa lỗi `.github/workflows/release.yml` và cấu hình truyền version theo tag phát hành | Sửa trigger `phat-hanh-*`, thêm `packages: write`, `distribution: temurin`, `./gradlew test`, tách job `test` -> `image`, `push: true`, thêm tag `latest` và `ARG/ENV APP_VERSION` trong `app/Dockerfile` | Giữ và bổ sung bước chuyển `github.repository_owner` sang chữ thường bằng `tr` để luôn hợp lệ với GHCR; kiểm chứng `docker build --build-arg APP_VERSION=phat-hanh-1` cho `/api/version` trả đúng `{"version":"phat-hanh-1"}` |
