postgres DB
username: postgres // default
password: password // เรากำหนดเอง
value: "D:/Docker Store/postgreSQL" // กำหนดที่เก็บข้อมูลเอง

pgadmin (postgres DB management)
username: admin@example.com // กำหนดเอง
password: admin // กำหนดเอง
เข้าใช้งานโดย [localhost](http://localhost:5050/)

วิธีติดตั้ง
เปิด docker ให้พร้อมใช้งาน
เข้ามายัง folder นี้
สั่งใน terminal "docker compose -p postgres-service up -d"
เข้าใช้งาน pgadmin และเชื่อมต่อไป postgres db