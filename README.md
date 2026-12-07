# MD05_SS14_Ex01 — Giao tiếp giữa Grafana và Prometheus

## 1. Cấu hình `docker-compose.yml` tích hợp Grafana (Port `3000`)
Xem chi tiết tại [`docker-compose.yml`](./docker-compose.yml) và [`prometheus.yml`](./prometheus.yml).

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-storage:/var/lib/grafana
    depends_on:
      - prometheus

volumes:
  grafana-storage:
```

## 2. Các bước thêm Prometheus làm Data Source trên Grafana UI
1. Khởi chạy cụm container:
   ```bash
   docker compose up -d
   ```
2. Mở trình duyệt truy cập `http://localhost:3000` (hoặc `http://<IP_VPS>:3000`) và đăng nhập bằng tài khoản mặc định **`admin` / `admin`**.
3. Ở menu bên trái, chọn **Connections -> Data sources -> Add data source**.
4. Chọn loại **Prometheus**.
5. Tại ô **Connection -> Prometheus server URL**, nhập chính xác:
   ```text
   http://prometheus:9090
   ```
6. Cuộn xuống dưới cùng và nhấn **Save & test**. Hệ thống báo xanh *"Successfully queried the Prometheus API."* là kết nối thành công.

## 3. Trả lời câu hỏi bẫy: `http://localhost:9090` hay `http://prometheus:9090`?
- **Đáp án chính xác:** Phải dùng **`http://prometheus:9090`** (tên service trong `docker-compose.yml`), **không** dùng `http://localhost:9090`.
- **Giải thích dựa trên kiến trúc mạng của Docker Compose:**
  - Khi chạy `docker compose up -d`, Docker tạo một **Bridge Network nội bộ chung** cho tất cả các service trong file và kích hoạt **Embedded DNS Server (`127.0.0.11`)** bên trong mạng đó.
  - Mỗi container có **network namespace** (giao diện loopback `localhost` / `127.0.0.1`) độc lập hoàn toàn với nhau.
  - Nếu điền `http://localhost:9090` vào Grafana, container `grafana` sẽ tự gọi vào cổng `9090` **của chính container Grafana** -> gây lỗi `Connection refused`.
  - Khi điền `http://prometheus:9090`, Docker DNS tự động phân giải tên service `prometheus` sang địa chỉ IP nội bộ của container Prometheus và kết nối thành công mà không phụ thuộc vào IP động của container.

## 4. Kiểm chứng cấu hình
- `docker compose config`: exit code `0`.
- `promtool check config`: `SUCCESS`.
