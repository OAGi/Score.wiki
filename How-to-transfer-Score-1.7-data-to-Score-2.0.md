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

![transfer-import](https://user-images.githubusercontent.com/10194354/101513364-16558a80-394a-11eb-90bb-6c5b9ec45946.png)
![transfer-namespace](https://user-images.githubusercontent.com/10194354/101513368-16ee2100-394a-11eb-870b-84912739db66.png)
![transfer-upload](https://user-images.githubusercontent.com/10194354/101513370-1786b780-394a-11eb-96c8-721d7b0c83a0.png)
![transfer-destination](https://user-images.githubusercontent.com/10194354/101513371-1786b780-394a-11eb-96e0-a6bd781ab42e.png)
![transfer-export](https://user-images.githubusercontent.com/10194354/101513374-1786b780-394a-11eb-8fe5-d6bec8ea608b.png)
![transfer-source](https://user-images.githubusercontent.com/10194354/101513376-181f4e00-394a-11eb-8dd8-169c790e28f7.png)

