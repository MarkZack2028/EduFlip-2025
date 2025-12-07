# Docker Deployment - EduFlip

## ✅ Status Deployment

**Semua containers berhasil berjalan TANPA ERROR!**

```
✓ Web Server (eduflip-web) - Running
✓ Database (eduflip-db)    - Healthy
```

---

## 📌 Quick Start

### 1. Build & Run

```powershell
docker-compose up -d --build
```

### 2. Check Status

```powershell
docker-compose ps
```

### 3. Access Website

```
http://localhost
```

### 4. Stop

```powershell
docker-compose down
```

---

## 📋 Services

| Service                       | Port | Status     |
| ----------------------------- | ---- | ---------- |
| Web Server (Apache + PHP 8.2) | 80   | ✅ Running |
| MySQL 8.0                     | 3306 | ✅ Healthy |

---

## 🔑 Database Credentials

```
Host: localhost (dari host machine) atau db (dari container)
Port: 3306
Database: eduflipdb
User: eduflip
Password: eduflip2025
```

---

## 📁 File Struktur (Clean & Minimal)

```
eduflip/
├── Dockerfile              # Config Docker image
├── docker-compose.yml      # Config services
├── .env                    # Environment variables
├── .env.example            # Template .env
├── .dockerignore           # Files to ignore
├── database/
│   └── init.sql           # Database initialization
├── web/
│   ├── public/            # Main entry point
│   ├── includes/
│   │   └── config.php     # Database config
│   └── ...
└── ...
```

---

## ⚡ Tips Penting

1. **Jangan commit `.env`** ke Git - hanya `.env.example`
2. **Database auto-initialized** dari `database/init.sql`
3. **Development mode** - perubahan code langsung terlihat
4. **Reset database** dengan: `docker-compose down -v && docker-compose up -d`

---

## 🛠️ Troubleshooting

### Container tidak start?

```powershell
docker-compose logs
```

### Port 80 sudah dipakai?

Edit `docker-compose.yml`:

```yaml
ports:
  - "8080:80" # Ubah ke port lain
```

### Database error?

```powershell
docker-compose down -v
docker-compose up -d
```

---

## ✨ Selesai!

Docker Anda sudah siap untuk deployment. Nikmati! 🎉
