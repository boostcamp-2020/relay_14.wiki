# Relay_14 Week3

## 1. 유해한 이미지 필터링하기

- 기능 A에서  구현된 회원가입 페이지에 프로필 이미지 항목을 추가하여 프로필 이미지 정보를 받는다.
    - **이미지 URL주소**를 입력한다.
- 이미지 URL주소를 서버에서 카카오 Vison REST API로 요청을 보낸 후 결과값을 json 형태로 받아 유해한지 여부를 판단 한다.
    - 결과값 : result : { normal , soft, adult}
    - (normal < 0.5) 인 경우, 유해한 이미지로 판단한다.
- 서버에서 유해한 이미지로 판단될 경우, 경고창을 출력하고, 적합한 이미지를 삽입할 시에 회원가입이 완료가 된다.

    ![1](https://user-images.githubusercontent.com/46799722/90311451-0dbdec00-df36-11ea-96a2-8e78e8526433.png)

- **사용 API**
    - 카카오 성인 이미지 판별 API
    - [https://developers.kakao.com/docs/latest/ko/vision/dev-guide#recog-face](https://developers.kakao.com/docs/latest/ko/vision/dev-guide#recog-face)
- Input 데이터
    - url: [https://gaijinpot.scdn3.secure.raxcdn.com/app/uploads/sites/4/2014/05/sumo-wrestler-1024x680.jpg](https://gaijinpot.scdn3.secure.raxcdn.com/app/uploads/sites/4/2014/05/sumo-wrestler-1024x680.jpg)
- Output 데이터

    ```jsx
    { 
    	"result": 
    	{ 
    		"normal": 0.047, 
    		"soft": 0.254, 
    		"adult": 0.699 
    	}
    }
    ```

- 성공하는 예시) [https://ibb.co/YZV6Bf0](https://ibb.co/YZV6Bf0)

    ![2](https://user-images.githubusercontent.com/46799722/90311453-0eef1900-df36-11ea-9d50-808267ec8cff.png)


## 2. 친구 찾기

[프론트엔드]

- 메인화면 상단 탭에서 '친구 찾기'를 클릭한다.
- 찾고자하는 회원의 이름/자신이 찾고 싶은 사진의 링크를 입력 후 submit 버튼을 누르면 해당 데이터를 서버로 전송한다.
- 서버로부터 결과를 받으면 해당되는 회원의 이름과 회원가입 시 등록한 사진을
- /bacekend 부분/
- (서버에서 데이터 처리후), 조건에 적합한 결과를 새로운 페이지에 출력한다.

- 마이크로소프트 Azure

---

## 3. 배포 서버 구축

서버는 모두 [heroku](www.heroku.com)를 이용해 배포하였습니다.

![3](https://user-images.githubusercontent.com/46799722/90311454-11517300-df36-11ea-8c73-e0d14fca8610.png)

### 3.1. 프론트엔드 서버

📌 Node.js 서버

- url :`https://relay14-client.herokuapp.com/`
- `create-react-app`을 사용했기 때문에 
heroku buildpack을 `mars/create-react-app`으로 변경해야 함

### 3.2. 백엔드 api 서버

📌 Node.js 서버

- url : `https://relay14-server.herokuapp.com/`
- Config Vars 에서 mongo uri, port 설정 필요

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