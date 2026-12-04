<p align="center"><img src="evidence/logo-tnut.png" alt="Đại học Kỹ thuật Công nghiệp" width="140"></p>

# BÁO CÁO BÀI TẬP LỚN — MÔN PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB

<p align="center"><strong>TRƯỜNG ĐẠI HỌC KỸ THUẬT CÔNG NGHIỆP — KHOA ĐIỆN TỬ</strong><br>
<strong>BỘ MÔN: CÔNG NGHỆ THÔNG TIN</strong><br>
<strong>THÁI NGUYÊN – 2026</strong></p>

| Hạng mục | Chi tiết |
| :--- | :--- |
| **Giáo viên hướng dẫn** | ThS. ĐỖ DUY CỐP |
| **Họ và tên sinh viên** | TRẦN ĐÌNH QUANG |
| **Lớp** | K59KMT.K01 |
| **MSSV** | K235480106057 |
| **Môn học** | Phát triển ứng dụng trên nền Web |
| **Repository** | [DWanqq/BT-LapTrinhWEB](https://github.com/DWanqq/BT-LapTrinhWEB) |
| **Tên miền chính** | [https://dwanqq.id.vn](https://dwanqq.id.vn) |
| **Tên miền phụ** | [https://dashboard.dwanqq.id.vn](https://dashboard.dwanqq.id.vn) |

---

## THÔNG TIN SINH VIÊN

| Hạng mục | Chi tiết |
| :--- | :--- |
| Họ và tên | Trần Đình Quang |
| Mã sinh viên (MSSV) | K235480106057 |
| Lớp | K59KMT.K01 |
| Môn học | Phát triển ứng dụng trên nền Web |
| Giảng viên hướng dẫn | ThS. Đỗ Duy Cốp |
| Repository | [DWanqq/BT-LapTrinhWEB](https://github.com/DWanqq/BT-LapTrinhWEB) |
| Tên miền Public | [dwanqq.id.vn](https://dwanqq.id.vn) |

## NỘI DUNG THỰC HIỆN

**Bài tập 1 — Xây dựng hạ tầng máy chủ và triển khai đa tên miền:**

- Cài đặt và cấu hình Git/GitHub; giả lập Linux trên WSL2.
- Cài đặt Docker và Docker Compose; triển khai 07 dịch vụ: Website 1, Website 2, Nginx, Node-RED, MariaDB, phpMyAdmin, Cloudflare Tunnel.
- Cấu hình Nginx Reverse Proxy và Virtual Host; kiểm tra Node-RED, MariaDB và phpMyAdmin.
- Cấu hình Cloudflare và tên miền; triển khai hai website.

**Bài tập 2 — Xây dựng và tích hợp dịch vụ API:**

- Tạo luồng API trên Node-RED (HTTP In – Function – HTTP Response), endpoint `GET /api/tacke`.
- Cấu hình Nginx kết nối tới Node-RED; kiểm tra API nội bộ và qua tên miền công khai.
- Tích hợp Frontend bằng JavaScript Fetch.

## THỜI HẠN NỘP BÀI

- **Thời gian:** 09:00 ngày 04/12/2026.
- **Địa điểm:** Nộp quyển tại phòng 410TN.

## TÓM TẮT KẾT QUẢ TẠI THỜI ĐIỂM LẬP BÁO CÁO

| Nội dung | Kết quả hiện tại | Việc cần làm thêm |
| :--- | :--- | :--- |
| Docker Compose và 07 dịch vụ | Đã có ảnh xác nhận; MariaDB Healthy. | Lưu cấu hình cuối cùng và rà soát lần cuối. |
| Website 1 và Website 2 | Đã có ảnh truy cập. | Đã kiểm tra độc lập subdomain dashboard ngày 04/12/2026: HTTP 200. |
| Cloudflare Tunnel | Tunnel và tên miền chính đã kiểm tra. | Xác nhận DNS/hostname phụ. |
| Node-RED API /api/tacke | Đã trả JSON nội bộ và công khai HTTP/2 200. | Giữ ảnh minh chứng và cấu hình Flow. |
| Nginx /api/ | Đã thấy location và proxy_pass. | Rà soát cú pháp cuối cùng. |
| JavaScript Fetch | Chưa có ảnh chứng minh tích hợp. | Tích hợp vào Website 2 và chụp kết quả. |
| GitHub README.md + evidence/ | Có báo cáo Markdown và bộ ảnh minh chứng đã sắp xếp. | Cập nhật trạng thái mới và push bản cuối. |

---

## MỞ ĐẦU

Trong học phần Phát triển ứng dụng trên nền Web, bài tập lớn yêu cầu sinh viên thực hành triển khai hạ tầng máy chủ Linux, quản lý nhiều dịch vụ bằng Docker Compose, cấu hình Nginx Reverse Proxy/Virtual Host, kết nối Internet thông qua Cloudflare Tunnel và xây dựng API bằng Node-RED. Bên cạnh phần Backend, sinh viên cần tích hợp JavaScript ở phía Frontend để gửi yêu cầu, nhận dữ liệu JSON và hiển thị kết quả trên website.

Báo cáo này trình bày quá trình thực hiện dự án BTL_Web_TranDinhQuang_K235480106057, gồm hai phần tương ứng với đề cương của giảng viên. Nội dung được tổng hợp từ tài liệu yêu cầu, báo cáo dự án, các lệnh CMD/Ubuntu đã chạy và ảnh chụp màn hình thực tế. Những phần chưa có minh chứng được ghi rõ là cần hoàn thiện, không mô tả như chức năng đã nghiệm thu.

### Mục tiêu thực hiện

- Thiết lập môi trường Linux trên WSL2 và sử dụng Docker/Docker Compose để quản lý các dịch vụ.
- Triển khai Nginx, hai website, Node-RED, MariaDB, phpMyAdmin và Cloudflare Tunnel.
- Cấu hình Nginx định tuyến website và API đến đúng dịch vụ trong mạng Docker.
- Tạo API GET /api/tacke trả dữ liệu JSON theo cấu trúc đề cương.
- Kiểm tra truy cập API ở môi trường nội bộ và qua tên miền công khai HTTPS.
- Ghi lại lỗi, cách khắc phục và các hạng mục còn cần bổ sung.

### Môi trường và công nghệ sử dụng

| Thành phần | Vai trò trong dự án |
| :--- | :--- |
| Windows 11 + WSL2 Ubuntu | Môi trường Linux để chạy lệnh và thao tác dự án. |
| Docker Desktop | Cung cấp Docker Engine trên Windows. |
| Docker Compose | Khai báo, khởi chạy và quản lý nhiều container. |
| Nginx | Web Server, Reverse Proxy và Virtual Host. |
| Node-RED | Thiết kế luồng xử lý và cung cấp REST API. |
| MariaDB | Hệ quản trị cơ sở dữ liệu quan hệ. |
| phpMyAdmin | Giao diện quản trị MariaDB/MySQL trên trình duyệt. |
| Cloudflare Tunnel | Đưa dịch vụ nội bộ ra Internet qua tên miền công khai. |
| Python/Flask | Chạy các ứng dụng Website 1 và Website 2. |
| Git/GitHub | Quản lý phiên bản và lưu trữ mã nguồn. |

### Mô hình kiến trúc tổng thể

```
Người dùng
   |
   v
Tên miền công khai / HTTPS
   |
   v
Cloudflare
   |
   v
Cloudflare Tunnel (cloudflared)
   |
   v
Nginx Reverse Proxy
   |-------------------------------|
   |               |               |
   v               v               v
Website 1       Website 2       Node-RED API
Flask           Flask           REST API
   |
   +---- MariaDB / phpMyAdmin (dịch vụ dữ liệu và quản trị)
```

Các container cùng tham gia mạng Docker của dự án để có thể giao tiếp bằng tên dịch vụ hoặc địa chỉ mạng nội bộ. Cloudflare Tunnel tạo kết nối từ hệ thống đến Cloudflare, còn Nginx tiếp nhận yêu cầu và chuyển tiếp đến website hoặc API tương ứng.

---

## PHẦN I – BÀI TẬP 1

### XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN

Bài tập 1 yêu cầu thiết lập môi trường Linux trên nền tảng ảo hóa phù hợp (trong dự án sử dụng WSL2), cài đặt Docker và Docker Compose, triển khai đồng thời các dịch vụ Nginx, Node-RED, MariaDB, phpMyAdmin và Cloudflare Tunnel. Nginx phải vận hành độc lập hai website tương ứng với hai tên miền hoặc tên miền phụ khác nhau; các tên miền phải là tên miền thật và được công khai qua Cloudflare Tunnel.

### 1.1. Cài đặt và cấu hình Git/GitHub

Kiểm tra phiên bản Git đã được cài đặt trên máy:

```bash
git --version
```

![HÌNH 04. Kiểm tra Git trong Ubuntu (08:52, ngày 03/12/2026)](evidence/hinh/HINH-04.png)

*HÌNH 04. Kiểm tra Git trong Ubuntu (08:52, ngày 03/12/2026)*

Kết quả cho thấy Git đã được cài đặt và hoạt động trong Ubuntu.

Kiểm tra tên người dùng và email đã cấu hình cho Git:

```bash
git config --global user.name "Tran Dinh Quang"
git config --global user.email "dwanqq@example.com"
git config --list
```

Kiểm tra kết nối SSH với tài khoản GitHub:

```bash
ssh -T git@github.com
```

Sau khi Git hoạt động, clone repository của dự án về thư mục làm việc:

```bash
cd ~/BTL_Web_TranDinhQuang_K235480106057
git clone https://github.com/DWanqq/BT-LapTrinhWEB.git
```

![HÌNH 05. Clone repository DWanqq/BT-LapTrinhWEB (08:53, ngày 03/12/2026)](evidence/hinh/HINH-05.png)

*HÌNH 05. Clone repository DWanqq/BT-LapTrinhWEB (08:53, ngày 03/12/2026)*

Kết quả cho thấy repository DWanqq/BT-LapTrinhWEB đã được clone thành công.

Kiểm tra cấu trúc thư mục dự án:

```bash
ls -R ~/BTL_Web_TranDinhQuang_K235480106057
```

![HÌNH 06. Kiểm tra cấu trúc thư mục dự án (08:57, ngày 03/12/2026)](evidence/hinh/HINH-06.png)

*HÌNH 06. Kiểm tra cấu trúc thư mục dự án (08:57, ngày 03/12/2026)*

Kết quả cho thấy thư mục dự án gồm website1, website2, nginx và cloudflared, đúng với cấu trúc đã thiết kế.

### 1.2. Giả lập hệ điều hành Linux

Bài tập yêu cầu giả lập Linux trước khi cài Docker Compose. Trong dự án sử dụng WSL2 trên Windows 11 để chạy Ubuntu. Khởi chạy Ubuntu trên WSL2 và kiểm tra hệ thống:

```bash
wsl --install -d Ubuntu
wsl --status
uname -a
```

![HÌNH 03. Khởi chạy Ubuntu trên WSL2 và kiểm tra hệ thống (08:43, ngày 03/12/2026)](evidence/hinh/HINH-03.png)

*HÌNH 03. Khởi chạy Ubuntu trên WSL2 và kiểm tra hệ thống (08:43, ngày 03/12/2026)*

Kết quả cho thấy Ubuntu đã được cài đặt và hoạt động trên WSL2.

Docker Desktop được bật chế độ khởi động cùng máy để Docker Engine luôn sẵn sàng khi làm việc:

![HÌNH 21. Docker Desktop bật Start Docker Desktop when you sign in to your computer (10:51, ngày 03/12/2026)](evidence/hinh/HINH-21.png)

*HÌNH 21. Docker Desktop bật Start Docker Desktop when you sign in to your computer (10:51, ngày 03/12/2026)*

Kết quả cho thấy Docker Desktop đã bật Start Docker Desktop when you sign in to your computer.

### 1.3. Cài đặt Docker và Docker Compose

Kiểm tra Docker Engine và môi trường Docker Desktop:

```bash
docker --version
docker info
```

![HÌNH 01. Kiểm tra Docker Engine và môi trường Docker Desktop (08:19, ngày 03/12/2026)](evidence/hinh/HINH-01.png)

*HÌNH 01. Kiểm tra Docker Engine và môi trường Docker Desktop (08:19, ngày 03/12/2026)*

Kết quả cho thấy Docker Engine đang chạy trên Docker Desktop.

Kiểm tra phiên bản Docker Compose:

```bash
docker compose version
```

![HÌNH 02. Kiểm tra phiên bản Docker Compose (08:33, ngày 03/12/2026)](evidence/hinh/HINH-02.png)

*HÌNH 02. Kiểm tra phiên bản Docker Compose (08:33, ngày 03/12/2026)*

Kết quả cho thấy Docker Compose đã được cài đặt thành công.

### 1.4. Triển khai các dịch vụ bằng Docker Compose

Docker Compose được dùng để khai báo và vận hành các dịch vụ trong dự án. Nội dung file docker-compose.yml (giá trị bí mật được đưa qua biến môi trường trong tệp .env, không ghi vào báo cáo):

```yaml
version: '3.8'

services:
  website1:
    build: ./website1
    container_name: running-website1
    restart: always

  website2:
    build: ./website2
    container_name: running-website2
    restart: always

  nginx:
    image: nginx:alpine
    container_name: running-nginx
    ports:
      - "80:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - website1
      - website2
    restart: always

  nodered:
    image: nodered/node-red:latest
    container_name: running-nodered
    ports:
      - "1880:1880"
    volumes:
      - nodered-data:/data
    restart: always

  mariadb:
    image: mariadb:latest
    container_name: running-mariadb
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - mariadb-data:/var/lib/mysql
    restart: always

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: running-phpmyadmin
    ports:
      - "8080:80"
    environment:
      PMA_HOST: mariadb
      PMA_USER: root
      PMA_PASSWORD: ${MYSQL_ROOT_PASSWORD}
    depends_on:
      - mariadb
    restart: always

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    restart: unless-stopped
    command: "tunnel --no-autoupdate run --token ${CLOUDFLARE_TUNNEL_TOKEN}"

volumes:
  nodered-data:
  mariadb-data:
```

Kiểm tra cấu hình Compose và khởi động các dịch vụ:

```bash
cd ~/BTL_Web_TranDinhQuang_K235480106057

# Kiểm tra cấu hình Compose
docker compose config --quiet

# Khởi động các dịch vụ
docker compose up -d

# Xem trạng thái các dịch vụ
docker compose ps

# Xem danh sách container
docker ps -a

# Xem nhật ký khi cần kiểm tra lỗi
docker compose logs
```

![HÌNH 07. Kiểm tra Docker Compose và các dịch vụ ban đầu; Token đã được che (09:01, ngày 03/12/2026)](evidence/hinh/HINH-07.png)

*HÌNH 07. Kiểm tra Docker Compose và các dịch vụ ban đầu; Token đã được che (09:01, ngày 03/12/2026)*

Kết quả cho thấy cấu hình Compose hợp lệ và các dịch vụ ban đầu đã được khởi chạy.

Kiểm tra chính sách khởi động lại của các container:

```bash
docker inspect --format "{{.Name}}: {{.HostConfig.RestartPolicy.Name}}" $(docker ps -aq)
```

![HÌNH 22. Kiểm tra chính sách restart của Cloudflare Tunnel, Nginx, Website 1 và Website 2 (11:04, ngày 03/12/2026)](evidence/hinh/HINH-22.png)

*HÌNH 22. Kiểm tra chính sách restart của Cloudflare Tunnel, Nginx, Website 1 và Website 2 (11:04, ngày 03/12/2026)*

Kết quả cho thấy Cloudflare Tunnel, Nginx, Website 1 và Website 2 đều có chính sách restart đã cấu hình.

Khởi chạy thành công các container ban đầu và kiểm tra HTTP 200:

![HÌNH 18. Khởi chạy thành công các container ban đầu và kiểm tra HTTP 200 (10:33, ngày 03/12/2026)](evidence/hinh/HINH-18.png)

*HÌNH 18. Khởi chạy thành công các container ban đầu và kiểm tra HTTP 200 (10:33, ngày 03/12/2026)*

Kết quả cho thấy các container ban đầu đã chạy và truy cập trả về HTTP 200.

Docker Desktop liệt kê các container của dự án:

![HÌNH 30. Docker Desktop – danh sách container của dự án (00:09, ngày 04/12/2026)](evidence/BAI_1/01-docker-desktop-cac-container.png)

*HÌNH 30. Docker Desktop – danh sách container của dự án (00:09, ngày 04/12/2026)*

Kết quả cho thấy Docker Desktop liệt kê đầy đủ các container của dự án.

Kiểm tra lại toàn bộ 07 dịch vụ sau khi bổ sung Node-RED, MariaDB và phpMyAdmin:

```bash
docker compose ps
```

![HÌNH 26. Kiểm tra 07 dịch vụ Docker đang chạy; MariaDB ở trạng thái Healthy (00:29, ngày 04/12/2026)](evidence/BAI_1/05-bay-dich-vu-mariadb-healthy.png)

*HÌNH 26. Kiểm tra 07 dịch vụ Docker đang chạy; MariaDB ở trạng thái Healthy (00:29, ngày 04/12/2026)*

Kết quả cho thấy 07 dịch vụ đang ở trạng thái Running, trong đó MariaDB hiển thị trạng thái Healthy. Danh sách gồm Website 1, Website 2, Nginx, Node-RED, MariaDB, phpMyAdmin và Cloudflare Tunnel.

| Dịch vụ | Chức năng | Trạng thái có minh chứng |
| :--- | :--- | :--- |
| Website 1 | Ứng dụng trang đăng nhập. | Running |
| Website 2 | Ứng dụng Dashboard. | Running |
| Nginx | Web Server / Reverse Proxy. | Running |
| Node-RED | Nền tảng xây dựng API. | Running |
| MariaDB | Cơ sở dữ liệu. | Running – Healthy |
| phpMyAdmin | Quản trị cơ sở dữ liệu. | Running |
| Cloudflare Tunnel | Kết nối tên miền công khai. | Running |

### 1.5. Cấu hình Nginx Reverse Proxy và Virtual Host

Nginx tiếp nhận request từ phía người dùng và chuyển tiếp đến ứng dụng tương ứng. Nội dung file nginx/default.conf:

```nginx
server {
    listen 80;
    server_name dwanqq.id.vn;

    location / {
        proxy_pass http://website1:5000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /dashboard/ {
        proxy_pass http://website2:5001/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api/ {
        proxy_pass http://nodered:1880;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

server {
    listen 80;
    server_name dashboard.dwanqq.id.vn;

    location / {
        proxy_pass http://website2:5001/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Cấu hình này giúp Nginx xác định website cần trả về dựa trên tên miền mà người dùng truy cập: / chuyển đến Website 1, /dashboard/ chuyển đến Website 2, còn /api/ chuyển đến Node-RED ở cổng 1880. Khối server riêng cho dashboard.dwanqq.id.vn phục vụ Website 2 trên tên miền phụ độc lập.

Kiểm tra cú pháp cấu hình Nginx:

```bash
docker compose exec nginx nginx -t
docker exec running-nginx nginx -T
```

Kiểm tra lại localhost và tên miền công khai:

```bash
curl -i http://localhost
curl -i https://dwanqq.id.vn
```

![HÌNH 23. Kiểm tra lại localhost và dwanqq.id.vn; phản hồi HTTP 200 (15:20, ngày 03/12/2026)](evidence/hinh/HINH-23.png)

*HÌNH 23. Kiểm tra lại localhost và dwanqq.id.vn; phản hồi HTTP 200 (15:20, ngày 03/12/2026)*

Kết quả cho thấy cả localhost và dwanqq.id.vn đều phản hồi HTTP 200.

### 1.6. Kiểm tra Node-RED

Node-RED được triển khai bằng Docker Compose và chạy trên cổng 1880. Truy cập:

```
http://localhost:1880
```

Kết quả cho thấy Node-RED đang chạy cùng 07 dịch vụ trong ảnh kiểm tra trạng thái (Hình 26). Luồng API chi tiết của Node-RED được trình bày ở Bài tập 2.

### 1.7. Kiểm tra MariaDB và phpMyAdmin

MariaDB được sử dụng để lưu trữ và quản lý dữ liệu. phpMyAdmin cung cấp giao diện web giúp quản lý cơ sở dữ liệu MariaDB. Kiểm tra trạng thái:

```bash
docker compose ps
# MariaDB hien thi: Running (Healthy)
```

Kết quả cho thấy MariaDB ở trạng thái Healthy trong ảnh kiểm tra 07 dịch vụ (Hình 26). Sau khi đăng nhập, phpMyAdmin kết nối thành công với MariaDB và có thể truy cập cơ sở dữ liệu đã cấu hình.

Kiểm tra tài khoản cơ sở dữ liệu và tên database; ảnh không hiển thị mật khẩu:

![HÌNH 31. Kiểm tra tài khoản cơ sở dữ liệu và tên database; ảnh không hiển thị mật khẩu (00:20, ngày 04/12/2026)](evidence/BAI_1/02-thong-tin-tai-khoan-va-database.png)

*HÌNH 31. Kiểm tra tài khoản cơ sở dữ liệu và tên database; ảnh không hiển thị mật khẩu (00:20, ngày 04/12/2026)*

Kết quả cho thấy tài khoản cơ sở dữ liệu và tên database đã được cấu hình; ảnh không hiển thị mật khẩu.

phpMyAdmin kết nối đến máy chủ MariaDB thành công:

![HÌNH 32. phpMyAdmin kết nối đến máy chủ MariaDB thành công (00:23, ngày 04/12/2026)](evidence/BAI_1/03-phpmyadmin-ket-noi-mariadb.png)

*HÌNH 32. phpMyAdmin kết nối đến máy chủ MariaDB thành công (00:23, ngày 04/12/2026)*

Kết quả cho thấy phpMyAdmin đã kết nối thành công đến máy chủ MariaDB.

Bảng system_status hiển thị trạng thái bảy thành phần của hệ thống:

![HÌNH 33. Bảng system_status hiển thị trạng thái bảy thành phần của hệ thống (00:25, ngày 04/12/2026)](evidence/BAI_1/04-bang-system-status.png)

*HÌNH 33. Bảng system_status hiển thị trạng thái bảy thành phần của hệ thống (00:25, ngày 04/12/2026)*

Kết quả cho thấy bảng system_status liệt kê trạng thái của bảy thành phần hệ thống.

Khi kiểm tra kết nối Node-RED với MariaDB, ban đầu xuất hiện lỗi không phân giải được tên máy chủ mariadb (ENOTFOUND). Sau khi kiểm tra mạng Docker, kết quả DNS trong container Node-RED phân giải được địa chỉ 172.19.0.4 và kết nối TCP đến cổng 3306 thành công. Tuy nhiên, node MySQL sau đó vẫn ghi nhận lỗi ER_ACCESS_DENIED_ERROR đối với tài khoản webuser. Vì vậy, chỉ xác nhận được kết nối mạng TCP; chưa xác nhận việc xác thực tài khoản MySQL của node này thành công.

![HÌNH 34. Lỗi xác thực MySQL (ER_ACCESS_DENIED_ERROR) khi node MySQL thử kết nối; đây là ảnh ghi nhận lỗi, không phải kết quả kết nối thành công (01:23, ngày 04/12/2026)](evidence/BAI_2/10-nodered-loi-xac-thuc-mysql.png)

*HÌNH 34. Lỗi xác thực MySQL (ER_ACCESS_DENIED_ERROR) khi node MySQL thử kết nối; đây là ảnh ghi nhận lỗi, không phải kết quả kết nối thành công (01:23, ngày 04/12/2026)*

Kết quả cho thấy node MySQL ghi nhận lỗi ER_ACCESS_DENIED_ERROR; đây là bằng chứng xử lý lỗi, chưa xác nhận xác thực tài khoản MySQL thành công.

### 1.8. Cấu hình Cloudflare và tên miền

Cloudflare được sử dụng để quản lý tên miền và tạo Tunnel, giúp website đang chạy trên máy ảo Ubuntu có thể được truy cập từ Internet mà không cần mở trực tiếp cổng trên router.

Ủy quyền kết nối Cloudflare với GitHub:

![HÌNH 08. Ủy quyền kết nối Cloudflare với GitHub (09:03, ngày 03/12/2026)](evidence/hinh/HINH-08.png)

*HÌNH 08. Ủy quyền kết nối Cloudflare với GitHub (09:03, ngày 03/12/2026)*

Kết quả cho thấy việc ủy quyền kết nối Cloudflare với GitHub đã hoàn thành.

Mở bảng điều khiển Cloudflare và tên miền dự án:

![HÌNH 09. Mở bảng điều khiển Cloudflare và tên miền dự án (09:06, ngày 03/12/2026)](evidence/hinh/HINH-09.png)

*HÌNH 09. Mở bảng điều khiển Cloudflare và tên miền dự án (09:06, ngày 03/12/2026)*

Kết quả cho thấy tên miền dwanqq.id.vn đã có trong bảng điều khiển Cloudflare.

Kiểm tra danh sách Cloudflare Tunnel:

```bash
cloudflared tunnel list
```

![HÌNH 10. Kiểm tra danh sách Cloudflare Tunnel (09:08, ngày 03/12/2026)](evidence/hinh/HINH-10.png)

*HÌNH 10. Kiểm tra danh sách Cloudflare Tunnel (09:08, ngày 03/12/2026)*

Kết quả cho thấy Tunnel web-dwanqq đã có trong danh sách.

Kiểm tra Tunnel ở trạng thái Healthy:

![HÌNH 11. Kiểm tra Tunnel web-dwanqq ở trạng thái Healthy (09:10, ngày 03/12/2026)](evidence/hinh/HINH-11.png)

*HÌNH 11. Kiểm tra Tunnel web-dwanqq ở trạng thái Healthy (09:10, ngày 03/12/2026)*

Kết quả cho thấy Tunnel web-dwanqq đã ở trạng thái Healthy.

Xoay vòng Tunnel Token để bảo mật (giá trị Token được che trong ảnh):

![HÌNH 12. Xoay vòng Tunnel Token; giá trị Token được che (09:11, ngày 03/12/2026)](evidence/hinh/HINH-12.png)

*HÌNH 12. Xoay vòng Tunnel Token; giá trị Token được che (09:11, ngày 03/12/2026)*

Kết quả cho thấy Token đã được xoay vòng; giá trị Token không hiển thị trong ảnh minh chứng.

Mở hướng dẫn cài đặt Cloudflare Tunnel trên Windows:

![HÌNH 13. Mở hướng dẫn cài đặt Cloudflare Tunnel trên Windows (09:19, ngày 03/12/2026)](evidence/hinh/HINH-13.png)

*HÌNH 13. Mở hướng dẫn cài đặt Cloudflare Tunnel trên Windows (09:19, ngày 03/12/2026)*

Mở hướng dẫn chạy Cloudflare Tunnel bằng Docker:

![HÌNH 14. Mở hướng dẫn chạy Cloudflare Tunnel bằng Docker (09:20, ngày 03/12/2026)](evidence/hinh/HINH-14.png)

*HÌNH 14. Mở hướng dẫn chạy Cloudflare Tunnel bằng Docker (09:20, ngày 03/12/2026)*

Kết quả cho thấy đã đối chiếu cả hai cách chạy Cloudflare Tunnel trước khi chọn chạy bằng Docker Compose.

Rà soát Docker Compose, che Token và bổ sung .env vào .gitignore:

![HÌNH 15. Rà soát Docker Compose, che Token và bổ sung .env vào .gitignore (09:29, ngày 03/12/2026)](evidence/hinh/HINH-15.png)

*HÌNH 15. Rà soát Docker Compose, che Token và bổ sung .env vào .gitignore (09:29, ngày 03/12/2026)*

Kết quả cho thấy Token đã được che và .env đã được đưa vào .gitignore.

Kiểm tra kết nối Cloudflare: DNS, UDP, TCP và Cloudflare API:

```bash
cloudflared tunnel info web-dwanqq
```

![HÌNH 16. Kiểm tra kết nối Cloudflare: DNS, UDP, TCP và Cloudflare API (09:45, ngày 03/12/2026)](evidence/hinh/HINH-16.png)

*HÌNH 16. Kiểm tra kết nối Cloudflare: DNS, UDP, TCP và Cloudflare API (09:45, ngày 03/12/2026)*

Kết quả cho thấy kết nối Cloudflare gồm DNS, UDP, TCP và Cloudflare API đều hoạt động.

Lưu Tunnel Token vào .env; kiểm tra Git ignore và quyền tệp 600:

```bash
grep -n "^.env$" .gitignore
chmod 600 .env
docker compose ps
```

![HÌNH 17. Lưu Tunnel Token vào .env; kiểm tra Git ignore và quyền tệp 600 (10:19, ngày 03/12/2026)](evidence/hinh/HINH-17.png)

*HÌNH 17. Lưu Tunnel Token vào .env; kiểm tra Git ignore và quyền tệp 600 (10:19, ngày 03/12/2026)*

Kết quả cho thấy .env đã được Git bỏ qua và đã giới hạn quyền truy cập tệp môi trường.

Cloudflare Tunnel được sử dụng để công khai dịch vụ mà không cần mở trực tiếp cổng máy chủ ra Internet. Tunnel Token được lưu trong tệp .env và được truyền cho container thông qua biến môi trường. Tệp .env được thêm vào .gitignore và thiết lập quyền truy cập hạn chế. Giá trị Token và mật khẩu thật không được ghi vào báo cáo hoặc đưa lên GitHub.

### 1.9. Hai website được triển khai

#### Website 1 – Trang đăng nhập

Website 1 được triển khai tại https://dwanqq.id.vn. Giao diện gồm biểu mẫu đăng nhập với trường Username, Password, nút Đăng nhập và khu vực hiển thị thông báo.

![HÌNH 19. Website 1 – đăng nhập thành công tại dwanqq.id.vn (00:01, ngày 04/12/2026)](evidence/BAI_1_REVIEW/06-website1-dang-nhap-thanh-cong.png)

*HÌNH 19. Website 1 – đăng nhập thành công tại dwanqq.id.vn (00:01, ngày 04/12/2026)*

Kết quả cho thấy Website 1 đăng nhập thành công tại dwanqq.id.vn.

Kiểm tra đăng nhập Website 1 trên tên miền công khai:

![HÌNH 24. Kiểm tra đăng nhập Website 1 trên tên miền công khai (15:28, ngày 03/12/2026)](evidence/hinh/HINH-24.png)

*HÌNH 24. Kiểm tra đăng nhập Website 1 trên tên miền công khai (15:28, ngày 03/12/2026)*

Kết quả cho thấy Website 1 đã truy cập được qua tên miền công khai. Theo phần mã nguồn đã rà soát trước đó, chức năng đăng nhập hiện mang tính mô phỏng, mới kiểm tra dữ liệu Username rỗng hay không; chưa có xác thực mật khẩu ở phía máy chủ, cơ sở dữ liệu tài khoản, phiên đăng nhập hoặc phân quyền. Vì vậy, báo cáo không xem đây là cơ chế xác thực an toàn để sử dụng thực tế.

#### Website 2 – Dashboard

Website 2 chạy trong container riêng, được truy cập qua đường dẫn /dashboard/ trên tên miền dwanqq.id.vn; Nginx cũng có cấu hình server_name dashboard.dwanqq.id.vn. Dashboard hiện hiển thị thông tin giới thiệu và mô hình hệ thống.

![HÌNH 20. Website 2 – giao diện Dashboard tại dwanqq.id.vn/dashboard/ (00:02, ngày 04/12/2026)](evidence/BAI_1_REVIEW/07-website2-dashboard.png)

*HÌNH 20. Website 2 – giao diện Dashboard tại dwanqq.id.vn/dashboard/ (00:02, ngày 04/12/2026)*

Kết quả cho thấy Website 2 hiển thị giao diện Dashboard tại dwanqq.id.vn/dashboard/.

Kiểm tra Website 2 Dashboard trên tên miền công khai:

![HÌNH 25. Kiểm tra Website 2 Dashboard trên tên miền công khai (15:28, ngày 03/12/2026)](evidence/hinh/HINH-25.png)

*HÌNH 25. Kiểm tra Website 2 Dashboard trên tên miền công khai (15:28, ngày 03/12/2026)*

Kết quả cho thấy Website 2 Dashboard đã truy cập được qua tên miền công khai. Tên miền phụ dashboard.dwanqq.id.vn đã được kiểm tra độc lập ngày 04/12/2026 và trả HTTP 200, chứng minh Website 2 hoạt động trên tên miền phụ riêng, không chỉ qua đường dẫn /dashboard/.

Truy cập tên miền phụ dashboard.dwanqq.id.vn:

![HÌNH 35. Truy cập dashboard.dwanqq.id.vn – tên miền phụ của Website 2 (00:03, ngày 04/12/2026)](evidence/BAI_1_REVIEW/08-subdomain-dashboard.png)

*HÌNH 35. Truy cập dashboard.dwanqq.id.vn – tên miền phụ của Website 2 (00:03, ngày 04/12/2026)*

Kết quả cho thấy Website 2 truy cập được qua tên miền phụ dashboard.dwanqq.id.vn, độc lập với đường dẫn /dashboard/.

Chưa có minh chứng cho các nghiệp vụ quản trị dữ liệu hoặc biểu đồ thống kê động trên Dashboard.

### 1.10. Kiểm thử Bài tập 1

| Hạng mục | Cách kiểm tra | Kết quả ghi nhận |
| :--- | :--- | :--- |
| Trạng thái dịch vụ | docker compose ps / docker ps | 07 dịch vụ Running; MariaDB Healthy. |
| Website 1 | Truy cập https://dwanqq.id.vn | Có ảnh giao diện và kết quả truy cập. |
| Website 2 | Truy cập https://dwanqq.id.vn/dashboard/ | Có ảnh giao diện Dashboard. |
| Nginx | docker exec running-nginx nginx -T | Hiển thị các server_name và location/proxy_pass. |
| Cloudflare Tunnel | Kiểm tra dashboard Tunnel và truy cập tên miền | Tunnel ở trạng thái Healthy trong bộ ảnh minh chứng. |
| Tên miền phụ thứ hai | Truy cập dashboard.dwanqq.id.vn | Đã kiểm tra độc lập ngày 04/12/2026: trả HTTP 200. |

### 1.11. Sự cố và bài học kinh nghiệm

Trong quá trình triển khai, một số lỗi phát sinh liên quan đến trùng tên container, cấu hình biến môi trường và kết nối giữa các container. Việc kiểm tra docker compose ps, docker inspect và nhật ký dịch vụ giúp xác định container nào đang chạy, thuộc mạng Docker nào và được gắn chính sách khởi động lại ra sao.

Một bài học quan trọng khác là phải bảo vệ Tunnel Token và mật khẩu cơ sở dữ liệu. Các giá trị này chỉ được lưu trong .env, không đưa vào README hoặc ảnh chụp công khai. Cần kiểm tra kỹ ảnh trước khi đưa vào repository Public.

### 1.12. Tổng kết Bài tập 1

Bài tập 1 đã triển khai được môi trường WSL2, Docker Compose, Nginx, hai Website, Node-RED, MariaDB, phpMyAdmin và Cloudflare Tunnel. Ảnh kiểm thử mới nhất cho thấy bảy dịch vụ đang chạy, MariaDB Healthy và các website đã có ảnh truy cập công khai. Việc cấu hình Nginx cho /api/ cũng tạo nền tảng để Bài tập 2 kế thừa.

Qua bài tập, sinh viên rút ra kinh nghiệm về quản lý container, đặt tên dịch vụ nhất quán, kiểm tra mạng Docker, cấu hình Reverse Proxy, quản lý biến môi trường và bảo mật thông tin.

---

## PHẦN II – BÀI TẬP 2

### XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

Bài tập 2 kế thừa hạ tầng của Bài tập 1. Sinh viên sử dụng Node-RED với các node HTTP In, Function và HTTP Response để xây dựng RESTful API có thuật toán xử lý dữ liệu do sinh viên thiết kế. API trả về JSON theo cấu trúc gồm trạng thái ok, thông báo msg và danh sách dssv. Nginx sử dụng location và proxy_pass để chuyển tiếp request đến Node-RED. Frontend dùng JavaScript Fetch API hoặc AJAX để gọi API và hiển thị dữ liệu.

### 2.1. Tạo luồng API trên Node-RED

Luồng API chính được tổ chức theo trình tự HTTP In → Function → HTTP Response. HTTP In tiếp nhận yêu cầu GET /api/tacke. Function tạo đối tượng dữ liệu JSON gồm hai phần tử mẫu. HTTP Response gửi dữ liệu về trình duyệt hoặc chương trình gọi API.

```
[HTTP In: GET /api/tacke]
          |
          v
[Function: tạo đối tượng JSON]
          |
          v
[HTTP Response: trả JSON]
```

![HÌNH 27. Giao diện Node-RED với luồng HTTP In – Function – HTTP Response; node MySQL là phần thử nghiệm riêng (00:37, ngày 04/12/2026)](evidence/BAI_2/09-nodered-flow-http-function-response.png)

*HÌNH 27. Giao diện Node-RED với luồng HTTP In – Function – HTTP Response; node MySQL là phần thử nghiệm riêng (00:37, ngày 04/12/2026)*

Kết quả cho thấy luồng HTTP In – Function – HTTP Response đã được tạo trên Node-RED. Node MySQL trong ảnh là phần thử nghiệm riêng, chưa phải một phần của API /api/tacke.

Cấu hình HTTP In: phương thức GET, đường dẫn URL /api/tacke.

### 2.2. Mã Function tạo dữ liệu JSON

Đoạn mã dưới đây tạo dữ liệu đúng cấu trúc JSON mà đề cương yêu cầu và phù hợp với kết quả đã quan sát khi kiểm thử endpoint:

```javascript
msg.payload = {
    ok: 1,
    msg: "thành công",
    dssv: [
        { name: "Cốp", money: 123 },
        { name: "David", money: 456 }
    ]
};

msg.headers = {
    "Content-Type": "application/json; charset=utf-8"
};

return msg;
```

Trong đó, ok = 1 biểu thị xử lý thành công theo ví dụ đề cương; msg chứa thông báo; dssv là mảng các đối tượng; name là tên và money là giá trị số đi kèm.

### 2.3. Cấu hình Nginx kết nối tới Node-RED

Để website và người dùng có thể gọi API qua cùng tên miền HTTPS, Nginx được cấu hình location /api/ và chuyển tiếp đến dịch vụ nodered trong mạng Docker:

```nginx
location /api/ {
    proxy_pass http://nodered:1880;
}
```

Lưu ý: proxy_pass không có dấu / ở cuối. Nếu thêm dấu / cuối, Nginx sẽ cắt phần /api/ khỏi đường dẫn và Node-RED nhận yêu cầu sai, API báo 404. Kiểm tra lại cấu hình:

```bash
docker compose exec nginx nginx -t
```

Ảnh kiểm tra cấu hình cho thấy Nginx có location /api/ với proxy_pass http://nodered:1880 (Hình 29).

### 2.4. Kiểm tra API

#### Kiểm tra tại Node-RED nội bộ

```
http://localhost:1880/api/tacke
```

![HÌNH 28. Kiểm thử endpoint nội bộ http://localhost:1880/api/tacke trả dữ liệu JSON (01:51, ngày 04/12/2026)](evidence/BAI_2/11-api-tacke-noi-bo-json.png)

*HÌNH 28. Kiểm thử endpoint nội bộ http://localhost:1880/api/tacke trả dữ liệu JSON (01:51, ngày 04/12/2026)*

Kết quả cho thấy trình duyệt trả về JSON gồm ok = 1, msg = thành công và hai phần tử trong mảng dssv: Cốp có money = 123; David có money = 456.

#### Kiểm tra qua tên miền công khai

```bash
curl -i https://dwanqq.id.vn/api/tacke
```

![HÌNH 29. Kiểm tra cấu hình Nginx: các server_name, location và proxy_pass (01:55, ngày 04/12/2026)](evidence/BAI_2/12-nginx-cau-hinh-proxy-api.png)

*HÌNH 29. Kiểm tra cấu hình Nginx: các server_name, location và proxy_pass (01:55, ngày 04/12/2026)*

Kết quả cho thấy Nginx có các server_name dwanqq.id.vn và dashboard.dwanqq.id.vn, location /api/ với proxy_pass http://nodered:1880.

![HÌNH 36. Gọi API qua tên miền công khai; phản hồi HTTP/2 200 và JSON (01:57, ngày 04/12/2026)](evidence/BAI_2/13-api-cong-khai-http2-200.png)

*HÌNH 36. Gọi API qua tên miền công khai; phản hồi HTTP/2 200 và JSON (01:57, ngày 04/12/2026)*

Kết quả kiểm tra ngày 04/12/2026 ghi nhận HTTP/2 200, Content-Type: application/json; charset=utf-8 và body JSON theo cấu trúc yêu cầu. Đây là bằng chứng cho thấy yêu cầu đã đi qua tên miền công khai, Cloudflare Tunnel và Nginx để đến Node-RED. Kiểm tra lại độc lập ngày 04/12/2026 cũng cho HTTP 200 với đúng nội dung JSON trên.

![HÌNH 37. Đối chiếu cấu hình Nginx và kết quả API công khai lần cuối (01:58, ngày 04/12/2026)](evidence/BAI_2/14-kiem-tra-cuoi-nginx-va-api.png)

*HÌNH 37. Đối chiếu cấu hình Nginx và kết quả API công khai lần cuối (01:58, ngày 04/12/2026)*

Kết quả cho thấy cấu hình Nginx và API công khai khớp nhau: request đi qua tên miền công khai, Cloudflare Tunnel và Nginx đến Node-RED.

| Thuộc tính | Giá trị |
| :--- | :--- |
| Phương thức | GET |
| Endpoint nội bộ đã kiểm tra | http://localhost:1880/api/tacke |
| Endpoint công khai đã kiểm tra | https://dwanqq.id.vn/api/tacke |
| Nền tảng Backend | Node-RED |
| Định dạng phản hồi | application/json; charset=utf-8 |

### 2.5. Tích hợp Frontend bằng JavaScript Fetch

Theo yêu cầu giảng viên, Frontend phải gọi API bằng Fetch hoặc AJAX và hiển thị dữ liệu lên giao diện. Mã dưới đây là đoạn tích hợp mẫu cần đặt trong trang HTML của Website 2; sau khi tích hợp phải chụp ảnh giao diện hiển thị danh sách dữ liệu và ảnh Network request để xác nhận.

```html
<div id="api-result"></div>
<button type="button" onclick="loadApiData()">Tải dữ liệu</button>

<script>
async function loadApiData() {
    const box = document.getElementById("api-result");
    try {
        const response = await fetch("/api/tacke");
        if (!response.ok) {
            throw new Error("HTTP " + response.status);
        }

        const data = await response.json();
        if (data.ok !== 1 || !Array.isArray(data.dssv)) {
            throw new Error(data.msg || "Dữ liệu không hợp lệ");
        }

        box.replaceChildren();
        data.dssv.forEach(item => {
            const row = document.createElement("p");
            row.textContent = item.name + ": " + item.money;
            box.appendChild(row);
        });
    } catch (error) {
        box.textContent = "Không tải được dữ liệu: " + error.message;
    }
}
</script>
```

Trạng thái Frontend: trong các ảnh và kết quả được cung cấp đến thời điểm lập báo cáo, đã có bằng chứng API hoạt động nội bộ và công khai, nhưng chưa có ảnh chứng minh JavaScript Fetch đã được gắn vào Website 2 và hiển thị danh sách dssv. Cần hoàn thiện bước này trước khi kết luận Bài tập 2 hoàn thành toàn bộ yêu cầu.

### 2.6. Lỗi kỹ thuật và cách khắc phục

Trong quá trình tạo Flow, một số lần kiểm thử xuất hiện lỗi missing path khi node HTTP In chưa có URL phù hợp; lỗi ENOTFOUND khi Node-RED chưa phân giải được tên máy chủ MariaDB; và lỗi ER_ACCESS_DENIED_ERROR khi node MySQL dùng thông tin xác thực không được chấp nhận. Các lỗi này cho thấy cần phân biệt lỗi định tuyến HTTP, lỗi DNS/mạng Docker và lỗi xác thực cơ sở dữ liệu. Sau khi cấu hình endpoint /api/tacke và kiểm tra lại Nginx, API đã trả dữ liệu JSON qua tên miền công khai.

### 2.7. Tổng kết Bài tập 2

Bài tập 2 đã xây dựng được endpoint GET /api/tacke trên Node-RED, tạo phản hồi JSON đúng cấu trúc đề cương và định tuyến qua Nginx. Kết quả đã được kiểm tra tại localhost:1880 và qua tên miền công khai https://dwanqq.id.vn/api/tacke với mã HTTP/2 200.

Sinh viên rút ra kinh nghiệm khi xây dựng API cần cấu hình chính xác HTTP method và URL của HTTP In, đảm bảo Function trả về msg, thiết lập Content-Type JSON, kiểm tra dữ liệu bằng trình duyệt/curl và cấu hình Nginx đúng tên dịch vụ trong mạng Docker. Phần Fetch ở Frontend vẫn cần được tích hợp và kiểm thử để đáp ứng đầy đủ yêu cầu.

---

## KẾT LUẬN CHUNG

Qua quá trình thực hiện, dự án đã xây dựng được nền tảng triển khai nhiều dịch vụ bằng Docker Compose, sử dụng Nginx làm Reverse Proxy, đưa website và API ra Internet qua Cloudflare Tunnel. Bảy dịch vụ được ghi nhận đang chạy; MariaDB ở trạng thái Healthy. Hai website đã có ảnh minh chứng truy cập công khai; API GET /api/tacke trả JSON đúng cấu trúc khi kiểm tra nội bộ và công khai.

Đối chiếu với đề cương, các nội dung cần hoàn thiện trước khi nộp chính thức gồm: tích hợp JavaScript Fetch vào giao diện Website 2 và chụp ảnh kết quả; rà soát lại xác thực MySQL nếu sử dụng node cơ sở dữ liệu; hoàn thiện README.md và thư mục evidence/ trên GitHub Public; xuất báo cáo PDF để in và đóng quyển theo yêu cầu.

---

## TÀI LIỆU THAM KHẢO

1. Đề bài tập lớn học phần Phát triển ứng dụng trên nền Web do giảng viên cung cấp (tệp “bài tập lớn - lập_trình_web.txt”).
2. Tài liệu mẫu “Final.pdf” – Bài tập lớn Phát triển ứng dụng trên nền Web; sử dụng để tham khảo bố cục trình bày và cách mô tả các bước thực hiện.
3. Tệp README.md của dự án BTL_Web_TranDinhQuang_K235480106057.
4. Tài liệu chính thức Docker Documentation – Docker Compose.
5. Tài liệu chính thức Nginx Documentation – Reverse Proxy.
6. Tài liệu chính thức Node-RED Documentation – HTTP In, Function và HTTP Response nodes.
7. Tài liệu Cloudflare – Cloudflare Tunnel.

---

## GHI CHÚ VỀ QUY CÁCH NỘP BÀI

Tệp Word này là bản báo cáo có thể chỉnh sửa và dùng để đối chiếu trước khi in. Theo đề bài, báo cáo chính thức còn phải được biên soạn dưới định dạng Markdown trong README.md; toàn bộ ảnh minh chứng lưu trong thư mục evidence/ cùng repository và nhúng bằng đường dẫn tương đối; mã nguồn, tệp cấu hình, README.md và thư mục ảnh phải được push lên GitHub ở chế độ Public. Bản in cần xuất PDF, đóng quyển bìa xanh, không sử dụng bìa bóng kính; trang bìa ghi rõ BÀI TẬP LỚN và trang 1 có thông tin cá nhân.

---

## CẤU TRÚC REPOSITORY

```
BT-LapTrinhWEB/
├── README.md
├── docker-compose.yml
├── Dockerfile
├── app.py
├── requirements.txt
├── nginx/
│   └── default.conf
├── website1/
├── website2/
└── evidence/
    ├── logo-tnut.png
    ├── BAI_1/            (05 ảnh: Docker, MariaDB, phpMyAdmin, system_status)
    ├── BAI_1_REVIEW/     (03 ảnh: Website 1, Website 2, subdomain)
    ├── BAI_2/            (06 ảnh: Node-RED, API, Nginx, kiểm thử công khai)
    └── hinh/             (23 ảnh HÌNH 01–18, 21–25 từ bản báo cáo Word)
```

> **Lưu ý bảo mật:** Tunnel Token và mật khẩu cơ sở dữ liệu chỉ lưu trong tệp `.env` (đã đưa vào `.gitignore`, quyền 600). Không ghi giá trị thật vào README, file cấu hình hay ảnh chụp công khai. Trước khi push lên GitHub Public, kiểm tra lại từng ảnh: 3 ảnh trong `BAI_1_REVIEW/` hiện một phần email tài khoản Cloudflare trên thanh tab trình duyệt.
