# สร้างและรันทั้งหมด
docker-compose up -d

# ดู container ที่รันอยู่
docker-compose ps

# ดู log
docker-compose logs -f app

# หยุดและลบ container + network + volume
docker-compose down
