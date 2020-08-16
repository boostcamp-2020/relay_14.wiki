## 3. 배포 서버 구축

서버는 모두 [heroku](www.heroku.com)를 이용해 배포하였습니다.

![3](https://user-images.githubusercontent.com/46799722/90311454-11517300-df36-11ea-8c73-e0d14fca8610.png)

### 3.1. 프론트엔드 서버

📌 Node.js 서버

- url :`https://relay14-client.herokuapp.com/`
- `create-react-app`을 사용했기 때문에 heroku buildpack을 `mars/create-react-app`으로 변경해야 함

### 3.2. 백엔드 api 서버

📌 Node.js 서버

- url : `https://relay14-server.herokuapp.com/`
- Config Vars 에서 mongo uri, port 설정

### 3.3. 자연어 처리 api 서버

→ 배포 했지만 메모리 사용량이 많아서 계속 서버가 다운되어 사용하지 않았습니다 ㅜㅜ

📌 Flask + gunicorn 서버를 새로 배포

- url : `https://relay14-nlp-server.herokuapp.com/`

📌 배포 때문에 추가된 파일들

- pom.xml
- Procfile
- requirements.txt
- runtime.txt

📌 배포 과정

- `heroku login`
- `git init`
- `git add .`
- `git commit`
- `heroku create`
- `heroku buildpacks:add --index 2 heroku/java` → java buildpack 추가
- `git push heroku master`
- 참고 : [https://stackoverrun.com/ko/q/12218215](https://stackoverrun.com/ko/q/12218215)