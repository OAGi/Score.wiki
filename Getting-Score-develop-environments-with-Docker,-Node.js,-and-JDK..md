Here's simple step-by-step guide to getting Score develop environments with Docker, Node.js, JDK, and Visual Studio Code.

### Docker
1. Install Docker Desktop with default settings for MySQL and Redis.

   https://www.docker.com/products/docker-desktop

2. Pulling `srt-repo` (MySQL 5.7 with an initial data) and `redis` images down.

   ```shell
   $ docker image pull oagi1docker/srt-repo:1.3.0
   1.3.0: Pulling from oagi1docker/srt-repo
   ...

   $ docker image pull redis:4
   4: Pulling from library/redis
   ...
   ```

3. Run `srt-repo` and `redis` containers

   ```shell
   $ docker run --name srt-repo -d -p 3306:3306 oagi1docker/srt-repo:1.3.0
   ...

   $ docker run --name redis -d -p 6379:6379 redis:4
   ...
   ```

### Node.js
1. Install Node.js with default settings for `score-web`.
   
   https://nodejs.org/en/download/

2. Execute `npm install` command on `score-web`.

   ```shell
   score-web $ npm install
   ⸨ ░░░░░░░░░░░░░░░░░⸩ ⠋ preinstall:score-web: info lifecycle score-web@1.3.1-rc1~preinstall: score-web@1.3.1-rc1
   ...
   ```

3. Run `npm start` for deploying a server.
   ```shell
   score-web $ npm start
   ...
   ```

### JDK
1. Install AdoptOpenJDK 11+ with default settings for `score-http`.

   https://adoptopenjdk.net/

2. Add JDK to `PATH` environment.

   - Windows:

     System dialog > Advanced system settings > Environment Variables

     1. Add or Edit `JAVA_HOME`

     `JAVA_HOME` = `<AdoptOpenJDK path>`

     2. Edit `PATH`

     `PATH` = `%PATH%;%JAVA_HOME%\bin`

   - Linux/Mac OS:

     ```shell
     cat << EOF >> ~/.bash_profile
     # Add AdoptOpenJDK
     export JAVA_HOME="<AdoptOpenJDK path>"
     export PATH="\$PATH:\$JAVA_HOME/bin"
     EOF
     ```

3. Run `mvnw spring-boot:run` for deploying a server.
   ```shell
   score-http $ ./mvnw spring-boot:run
   ...
   ```