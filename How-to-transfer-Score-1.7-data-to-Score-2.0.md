### 1. Copy and create new docker-compose file.

Add a Transfer service to the existing Score 1.7 services and save it as `docker-compose-1-7.yml`.

```
version: "3.1"
services:
  frontend:
    image: oagi1docker/srt-web:1.7.0.2
    ports:
      - 80:80
    links:
      - backend
    environment:
      - GATEWAY_HOST=backend
      - GATEWAY_PORT=8080
    depends_on:
      - backend

  backend:
    image: oagi1docker/srt-http-gateway:1.7.0.2
    ports:
      - 8080:8080
    links:
      - db
      - redis
    environment:
      - DB_HOST=db
      - DB_PORT=3306
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    depends_on:
      - db
      - redis

  transfer:
    image: oagi1docker/srt-transfer:1.0
    ports:
      - 5000:5000
    links:
      - db
    depends_on:
      - db

  db:
    image: oagi1docker/srt-repo:1.7.0
    ports:
      - 3306:3306
    volumes:
      - db-volume:/var/lib/mysql

  redis:
    image: redis:4
    ports:
      - 6379:6379
    volumes:
      - redis-volume:/data

volumes:
  db-volume:
  redis-volume:
```

The default port for the Score transfer service is 5000.

The network where Score 1.7 is being serviced must be accessible as port 5000.
Or change it to an available port.

### 2. Stop current running Score 1.7 and restart with the `docker-compose-1-7.yml`.

`docker-compose stop`

`docker-conpose -f docker-compose-1-7.yml up`

### 3. Score 1.7 data export.
You can now access http://{your host name}:{your port number} through a browser.

Based on localhost, the connection address is http://localhost:5000.

![Transfer source page](https://drive.google.com/file/d/1iy5qO5eFMBUmgkdXP-iP-8eNwpxGw4mP/preview)
![Transfer export page](https://drive.google.com/file/d/107sTw5dWLraCspKAiSg-Z9E2_CYQwTje/preview)
![Transfer destination page](https://drive.google.com/file/d/1F5BenTgT_SwWo9yJueD5nXKn5itKycMr/preview)
![Transfer upload page](https://drive.google.com/file/d/1awaTcb9LVXcehzCgtGVhI2EBfyVXC5J1/preview)
![Transfer namespace page](https://drive.google.com/file/d/1WbIdO5Zr4LGySVRfItD5jK8FWkJTUuJv/preview)
![Transfer download page](https://drive.google.com/file/d/18dtQ830FVvapNTATE9vt58R859Fl9S-w/preview)
