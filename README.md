# Docker Environment cho Warehouse Project

Môi trường Docker này được cấu hình cho:
- **Backend**: Laravel 12 với PHP 8.2
- **Frontend**: Vue.js 3 + Tailwind CSS
- **Database**: PostgreSQL 16
- **Cache**: Redis 7
- **Web Server**: Nginx

## Cấu trúc

```
docker/
├── docker-compose.yml      # Cấu hình chính cho tất cả services
├── backend/
│   └── Dockerfile          # Dockerfile cho Laravel backend
├── frontend/
│   └── Dockerfile          # Dockerfile cho Vue.js frontend
├── nginx/
│   ├── nginx.conf          # Cấu hình Nginx chính
│   └── default.conf        # Cấu hình virtual host
└── README.md               # File này
```

## Cài đặt

### 1. Tạo file .env trong thư mục docker

Tạo file `docker/.env` từ file `docker/.env.example`:

```bash
cd docker
cp .env.example .env
```

Sau đó chỉnh sửa file `.env` với thông tin database của bạn:

```env
# Application Environment
APP_ENV=local
APP_DEBUG=true

# Database Configuration (PostgreSQL)
DB_CONNECTION=pgsql
DB_HOST=your-database-host
DB_PORT=5432
DB_DATABASE=your-database-name
DB_USERNAME=your-database-user
DB_PASSWORD=your-database-password

# Redis Configuration
REDIS_HOST=redis
REDIS_PORT=6379

# Cache & Session
CACHE_DRIVER=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis

# Ports
BACKEND_PORT=8000
FRONTEND_PORT=5173
NGINX_PORT=80
DB_PORT=5432
REDIS_PORT=6379

# Frontend API URL
# For Docker development: http://backend:8000
# For production/VPS: https://your-domain.com or http://your-vps-ip:8000
VITE_API_URL=http://backend:8000
```

### 2. Tạo file .env cho frontend (tùy chọn)

**Trong development (Docker)**: Không cần thiết, frontend sẽ tự động dùng Vite proxy.

**Trong production/VPS**: Tạo file `frontend/.env` từ `.env.example`:

```bash
cd ../frontend
cp .env.example .env
```

Chỉnh sửa `frontend/.env`:
```env
# For production/VPS:
# Nếu backend và frontend cùng domain (qua nginx):
VITE_API_URL=/api

# Nếu backend ở domain/IP khác:
# VITE_API_URL=https://your-domain.com/api
# or
# VITE_API_URL=http://your-vps-ip:8000/api
```

**Lưu ý**: 
- File `frontend/.env` có thể override `VITE_API_URL` từ `docker/.env`
- Trong development, nếu không có file này, frontend sẽ dùng Vite proxy (mặc định)

### 3. Khởi động các services

```bash
cd docker
docker-compose up -d
```

### 4. Chạy migrations và seeders (nếu cần)

```bash
docker-compose exec backend php artisan migrate
docker-compose exec backend php artisan db:seed
```

## Các Services

### Backend (Laravel)
- **Container**: `warehouse_backend`
- **Port**: 8000
- **URL**: http://localhost:8000

### Frontend (Vue.js)
- **Container**: `warehouse_frontend`
- **Port**: 5173
- **URL**: http://localhost:5173

### PostgreSQL
- **Container**: `warehouse_postgres`
- **Port**: 5432
- **Database**: warehouse
- **User**: warehouse_user

### Redis
- **Container**: `warehouse_redis`
- **Port**: 6379

### Nginx
- **Container**: `warehouse_nginx`
- **Port**: 80
- **URL**: http://localhost

## Cấu hình kết nối Frontend và Backend

### Cách hoạt động

Frontend có thể kết nối tới backend qua 2 cách:

1. **Development (Docker)**: Sử dụng Vite proxy để forward requests từ `/api` tới backend
2. **Production/VPS**: Sử dụng biến môi trường `VITE_API_URL` để chỉ định URL backend

### Cấu hình cho Development (Docker)

#### 1. Cấu hình `docker/.env`:
```env
# Frontend API URL - trong Docker dùng service name
# Không cần thiết trong development, nhưng có thể set để override
VITE_API_URL=http://nginx
# hoặc
VITE_API_URL=http://backend:8000
```

**Lưu ý**: Trong development, frontend sẽ tự động sử dụng Vite proxy (`/api`) để forward requests tới backend. Biến `VITE_API_URL` chỉ cần thiết nếu bạn muốn override.

#### 2. Cấu hình `frontend/.env` (tùy chọn):
```env
# Development: để trống hoặc không tạo file này
# Frontend sẽ tự động dùng proxy (/api)
```

**Cách hoạt động**:
- Frontend gọi API với path `/api/...` (ví dụ: `/api/warehouse-permissions/me`)
- Vite proxy trong `vite.config.ts` sẽ forward request này tới `http://backend:8000/api/...`
- Hoặc nếu có `VITE_API_URL`, sẽ dùng URL đó

### Cấu hình cho Production/VPS

#### 1. Cập nhật `docker/.env`:
```env
# Database từ hosting
DB_HOST=your-database-host
DB_DATABASE=your-database-name
DB_USERNAME=your-database-user
DB_PASSWORD=your-database-password

# Frontend API URL - domain của bạn
# Nếu dùng nginx reverse proxy (cùng domain):
VITE_API_URL=http://nginx
# Hoặc nếu backend expose trực tiếp:
VITE_API_URL=https://your-domain.com
# hoặc
VITE_API_URL=http://your-vps-ip:8000
```

#### 2. Cập nhật `frontend/.env`:
```env
# Production URL - full URL hoặc relative path
# Nếu dùng nginx reverse proxy (cùng domain):
VITE_API_URL=/api
# Hoặc nếu backend ở domain/IP khác:
VITE_API_URL=https://your-domain.com/api
# hoặc
VITE_API_URL=http://your-vps-ip:8000/api
```

**Lưu ý**: 
- Nếu `VITE_API_URL` kết thúc bằng `/api`, frontend sẽ dùng trực tiếp
- Nếu không kết thúc bằng `/api`, frontend sẽ tự động thêm `/api`
- Nếu `VITE_API_URL` là `http://nginx` hoặc `http://backend:8000`, frontend sẽ dùng relative path `/api` (proxy)

### Cấu hình cho Domain có Path Prefix (ví dụ: api.dailongfood.com/warehouse/api)

Nếu domain của bạn có path prefix như `api.dailongfood.com/warehouse/api`:

#### 1. Cấu hình Nginx (đã được cấu hình sẵn trong `docker/nginx/default.conf`):
```nginx
# Nginx đã được cấu hình để:
# - Nhận request từ domain api.dailongfood.com
# - Route /warehouse/api/* tới backend container
# - Tự động remove /warehouse prefix trước khi forward
```

#### 2. Cập nhật `frontend/.env`:
```env
# Với domain có path prefix /warehouse/api
VITE_API_URL=https://api.dailongfood.com/warehouse/api
```

**Lưu ý quan trọng**:
- Nginx sẽ tự động remove `/warehouse` prefix và forward `/api/...` tới backend
- Frontend chỉ cần set `VITE_API_URL` đầy đủ với path prefix
- Backend vẫn nhận request với path `/api/...` (không có `/warehouse` prefix)

#### 3. Test cấu hình:
```bash
# Test API với path prefix
curl -H "X-User-Id: 1" https://api.dailongfood.com/warehouse/api/warehouse-permissions/me

# Nginx sẽ forward tới backend: /api/warehouse-permissions/me
```

#### 4. Rebuild frontend sau khi thay đổi:
```bash
cd docker
docker-compose restart frontend
# hoặc rebuild hoàn toàn
docker-compose build frontend --no-cache
docker-compose up -d frontend
```

### Kiểm tra kết nối

Sau khi cấu hình, kiểm tra kết nối:

1. **Kiểm tra frontend có thể gọi API**:
   - Mở browser console (F12)
   - Xem Network tab khi frontend load
   - Các request tới `/api/...` phải trả về 200 (không phải CORS error)

2. **Kiểm tra CORS**:
   - Nếu thấy CORS error, đảm bảo backend đã cấu hình CORS đúng (file `backend/config/cors.php`)
   - Nginx cũng đã được cấu hình CORS headers trong `docker/nginx/default.conf`

3. **Test API trực tiếp**:
   ```bash
   # Test từ nginx (standard path)
   curl -H "X-User-Id: 1" http://localhost/api/warehouse-permissions/me
   
   # Test từ nginx (với path prefix /warehouse/api)
   curl -H "X-User-Id: 1" http://localhost/warehouse/api/warehouse-permissions/me
   
   # Test từ backend trực tiếp
   curl -H "X-User-Id: 1" http://localhost:8000/api/warehouse-permissions/me
   
   # Test với domain production (nếu đã cấu hình)
   curl -H "X-User-Id: 1" https://api.dailongfood.com/warehouse/api/warehouse-permissions/me
   ```

## Các lệnh thường dùng

### Khởi động services
```bash
docker-compose up -d
```

### Dừng services
```bash
docker-compose stop
```

### Xem logs
```bash
# Tất cả services
docker-compose logs -f

# Chỉ backend
docker-compose logs -f backend

# Chỉ frontend
docker-compose logs -f frontend
```

### Vào container
```bash
# Backend
docker-compose exec backend bash

# Frontend
docker-compose exec frontend sh

# PostgreSQL
docker-compose exec postgres psql -U warehouse_user -d warehouse
```

### Chạy Artisan commands
```bash
docker-compose exec backend php artisan migrate
docker-compose exec backend php artisan cache:clear
docker-compose exec backend php artisan config:clear
```

### Rebuild containers
```bash
docker-compose build --no-cache
docker-compose up -d
```

### Xóa tất cả (bao gồm volumes)
```bash
docker-compose down -v
```

## Troubleshooting

### Backend không kết nối được database
- Kiểm tra PostgreSQL đã khởi động: `docker-compose ps`
- Kiểm tra biến môi trường trong `.env`
- Đảm bảo `DB_HOST=postgres` (tên service trong docker-compose)

### Frontend không kết nối được API

#### Kiểm tra cấu hình:
1. **Kiểm tra biến môi trường**:
   ```bash
   # Kiểm tra VITE_API_URL trong docker-compose
   docker-compose exec frontend env | grep VITE_API_URL
   ```

2. **Kiểm tra frontend/.env**:
   - File `frontend/.env` có thể override `VITE_API_URL` từ docker-compose
   - Nếu không có file này, sẽ dùng giá trị từ `docker/.env` hoặc mặc định

3. **Kiểm tra Vite proxy**:
   - Mở `frontend/vite.config.ts`
   - Đảm bảo proxy config đúng: `target` phải là `http://backend:8000` hoặc `http://nginx`
   - Trong development, proxy sẽ forward `/api/*` tới backend

4. **Kiểm tra request URL**:
   - Mở browser console (F12) → Network tab
   - Xem request URL: phải là `/api/...` (relative path)
   - Nếu là absolute URL (http://...), kiểm tra lại `VITE_API_URL` trong `.env`

#### Lỗi CORS:
- Đảm bảo backend có file `backend/config/cors.php` với `supports_credentials: true`
- Kiểm tra nginx config (`docker/nginx/default.conf`) có CORS headers
- Restart backend và nginx sau khi thay đổi:
  ```bash
  docker-compose restart backend nginx
  docker-compose exec backend php artisan config:clear
  ```

#### Các lỗi thường gặp:
- **CORS error**: Backend chưa cấu hình CORS hoặc nginx chưa forward headers đúng
- **404 Not Found**: API endpoint không tồn tại hoặc route chưa được đăng ký
- **500 Internal Server Error**: Lỗi backend, kiểm tra logs: `docker-compose logs backend`
- **Network Error**: Frontend không thể kết nối tới backend, kiểm tra backend đang chạy: `docker-compose ps`

### Permission errors
```bash
docker-compose exec backend chown -R www-data:www-data /var/www/html/storage
docker-compose exec backend chmod -R 775 /var/www/html/storage
```

## Cấu trúc kết nối Frontend-Backend

### Development (Docker)

```
Browser (localhost:5173)
    ↓
Frontend Container (Vite Dev Server)
    ↓ (proxy /api →)
Backend Container (Laravel :8000)
    ↓
PostgreSQL Container
```

**Cách hoạt động**:
1. User truy cập `http://localhost:5173`
2. Frontend render, gọi API với path `/api/warehouse-permissions/me`
3. Vite proxy trong `vite.config.ts` forward request tới `http://backend:8000/api/warehouse-permissions/me`
4. Backend xử lý và trả về response
5. Frontend nhận response và render

### Production (VPS) - Standard Path

```
Browser (your-domain.com)
    ↓
Nginx Container (:80)
    ↓ (proxy / →)
Frontend Container (Vite Build)
    ↓ (API requests /api →)
Nginx Container
    ↓ (proxy /api →)
Backend Container (Laravel :8000)
    ↓
PostgreSQL (Hosting)
```

**Cách hoạt động**:
1. User truy cập `https://your-domain.com`
2. Nginx serve frontend build (static files)
3. Frontend gọi API với path `/api/...`
4. Nginx forward request `/api/...` tới backend container
5. Backend xử lý và trả về response
6. Nginx trả về response cho frontend

### Production (VPS) - Với Path Prefix (api.dailongfood.com/warehouse/api)

```
Browser (api.dailongfood.com/warehouse/api/...)
    ↓
Nginx Container (:80)
    ↓ (remove /warehouse prefix)
Backend Container (Laravel :8000)
    ↓ (receive /api/...)
PostgreSQL (Hosting)
```

**Cách hoạt động**:
1. User truy cập `https://api.dailongfood.com/warehouse/api/warehouse-permissions/me`
2. Nginx nhận request với path `/warehouse/api/warehouse-permissions/me`
3. Nginx tự động remove `/warehouse` prefix và forward `/api/warehouse-permissions/me` tới backend
4. Backend nhận request với path `/api/warehouse-permissions/me` (không có `/warehouse`)
5. Backend xử lý và trả về response
6. Nginx trả về response cho client

### Files cấu hình quan trọng

1. **`frontend/vite.config.ts`**: 
   - Cấu hình Vite proxy cho development
   - Đọc `VITE_API_URL` từ environment để config proxy target

2. **`frontend/src/utils/request.ts`**:
   - Xử lý baseURL cho axios requests
   - Đọc `VITE_API_URL` từ `.env` hoặc dùng proxy `/api` trong development

3. **`docker/nginx/default.conf`**:
   - Cấu hình reverse proxy cho API requests
   - Cấu hình CORS headers cho cross-origin requests
   - Hỗ trợ path prefix `/warehouse/api` (tự động remove prefix trước khi forward)
   - Hỗ trợ multiple server_name (localhost, api.dailongfood.com)

4. **`backend/config/cors.php`**:
   - Cấu hình CORS cho Laravel backend
   - Cho phép requests từ frontend origin

## Notes

- `vendor` và `node_modules` được mount trực tiếp ra máy thật (thư mục `backend/vendor`, `backend/node_modules`, `frontend/node_modules`)
- Các thư mục này sẽ được tạo tự động khi chạy `composer install` hoặc `npm install` trong container
- Nếu gặp vấn đề về quyền, có thể cần chạy:
  ```bash
  docker-compose exec backend chown -R www-data:www-data /var/www/html/vendor
  docker-compose exec backend chmod -R 755 /var/www/html/vendor
  ```
- Database và Redis sử dụng named volumes, dữ liệu sẽ tồn tại ngay cả khi xóa containers
- Để xóa hoàn toàn dữ liệu database, sử dụng `docker-compose down -v`
- Backend và Frontend đều sử dụng volume mounts để code được sync real-time

### Về VITE_API_URL

- **Development**: Có thể để trống hoặc set `VITE_API_URL=http://nginx` - frontend sẽ dùng Vite proxy
- **Production**: Phải set `VITE_API_URL` trong `frontend/.env` để build frontend với đúng API URL
- **Lưu ý**: Sau khi thay đổi `VITE_API_URL`, cần rebuild frontend container để áp dụng thay đổi

