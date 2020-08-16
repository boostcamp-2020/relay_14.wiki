# Relay_14 Week3

## 역할분담
|배포|백엔드|프론트엔드|
|---|---|---|
|이도경, 김덕현, 조민재, 유진우|심재익, 전경윤, 조항래, 장규영, 이진우, 김석기|이준희, 이진영|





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
- 서버로부터 결과를 받으면 해당되는 회원의 이름과 회원가입 시 등록한 사진을 보여준다.
    - 결과가 없을 경우 매칭되는 유저가 없음을 표시한다.

[백엔드]

- 프론트엔드로부터 받은 이름을 이용해서 유저를 찾는다.
    - 해당 이름을 가진 유저가 존재하지 않을 경우 결과가 없음을 전달한다.
- 유저가 존재할 경우 해당 유저의 프로필 이미지 url을 받아온다.
- 이후 Azure Cognitive service를 이용해서 같은 인물인지 여부를 확인한다.
    1. (Face detect) 이름이 매칭된 유저의 프로필 이미지 url을 전송해 얼굴의 id값을 생성한다.
    2. (Face detect) 입력된 프로필 이미지 url을 전송해 얼굴의 id값을 생성한다.
    3. (Face verify) 위 두 과정에서 생성된 얼굴의 id값들을 전송해 유사도(0~1)를 측정한다.
- 유사도가 0.5 초과일 경우 해당 유저의 정보를 전달한다. 0.5 이하일 경우 유사하지 않은 사람으로 판단하여 결과 없음을 전달한다.

  ![1](https://user-images.githubusercontent.com/46799722/90331292-27226f00-dfee-11ea-9828-9170baf889a3.png)

  DB에는 lee라는 이름을 가진 유저가 존재한다. 썸네일은 아이유의 사진을 적용

  ![2](https://user-images.githubusercontent.com/46799722/90331294-28ec3280-dfee-11ea-926b-d69a8fb10f6b.png)

  친구 찾는 페이지 

  ![3](https://user-images.githubusercontent.com/46799722/90331297-2a1d5f80-dfee-11ea-9e23-c6c05caed8e7.png)

  이름과 사진 모두 매칭되는 유저가 있을 경우

  ![4](https://user-images.githubusercontent.com/46799722/90331300-2be72300-dfee-11ea-88ea-e70c20146a7d.png)

  이름이나 매칭되는 이미지가 없을 경우


---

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