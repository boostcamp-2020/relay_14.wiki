# 수정 가이드

**실행 방법**

1. 저장소: [https://github.com/boostcamp-2020/relay_14](https://github.com/boostcamp-2020/relay_14) 에서 확인 가능
2. git clone https://github.com/boostcamp-2020/relay_14.git 로 로컬에 저장
3. `/relay_14` 폴더로 들어가서 `npm i` 실행
4. `cd client` 로 `/client` 폴더에 들어가서 `npm i` 실행 후 `cd ..` 로 빠져나옴.
5. `npm run dev` 명령으로 실행시키면 자동으로 웹 페이지 열림 (시간 소요).

<br/><br/>

**코드 수정 방법 (Front-end)**

1. `/relay_14/client/src/components/views` 에 구현된 모든 페이지들이 존재. 수정하고 싶은 페이지에 해당하는 폴더를 찾아 수정하거나 추가하고싶은 페이지 폴더 생성 후 .js 파일을 만들어 추가 가능.
2. 추가한 다음에는 `/relay_14/client/src/components/App.js`에서 `import`와 `route`로 연결.

<br/><br/>

**코드 수정 방법 (Back-end) -** 간략한 가이드

1. /relay_14/server/models 에 스키마를 선언하고
2. /relay_14/server/routes 에서 api 구현한 다음
3. /relay_14/server/index.js 에서 연결.

<br/><br/>

Front-end : react.js / Back-end : node.js + mongoDB

인공지능: Python 이용

<br/><br/>

# MongoDB cloud 연결 방법

[https://www.a-mean-blog.com/ko/blog/단편강좌/_/mongoDB-Atlas-가입-방법-무료-mongo-DB-클라우드-서비스](https://www.a-mean-blog.com/ko/blog/%EB%8B%A8%ED%8E%B8%EA%B0%95%EC%A2%8C/_/mongoDB-Atlas-%EA%B0%80%EC%9E%85-%EB%B0%A9%EB%B2%95-%EB%AC%B4%EB%A3%8C-mongo-DB-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EC%84%9C%EB%B9%84%EC%8A%A4)

위 링크의 게시글을 따라 아래와 같은 코드를 생성합니다.

<br/>

```jsx
mongodb+srv://test_username:test_password@cluster0-jfwrx.mongodb.net/test?retryWrites=true&w=majority
```

<br/>


이후 server/config/dev.js 에 해당 코드를 아래와 같은 양식으로 작성해 저장합니다.

<br/>

```jsx
module.exports = {
    mongoURI:'mongodb+srv://test_username:test_password@cluster0-jfwrx.mongodb.net/test?retryWrites=true&w=majority'
}
```

<br/>

<img src="https://user-images.githubusercontent.com/56837413/89737710-13d34900-daae-11ea-85f5-3bece7abc65a.png" width='70%' />