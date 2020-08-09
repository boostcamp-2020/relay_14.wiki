# **<인공지능 관련 구현 자료>**

- 음성 검색 구현
- 형태소 분석 구현
- 맞춤법 검사 구현

**형태소분석 & 맞춤법검사 구현**

- 한국어 형태소분석기 konlpy라이브러리 사용
- 한국어 맞춤법검사&교정 라이브러리 사용
- flask로 rest api 서버 구현
- github 페이지 : [https://github.com/NukeStorm/relay_14/tree/master/week2/correct_sentence](https://github.com/NukeStorm/relay_14/tree/master/week2/correct_sentence)

### **문장 맞춤법검사 & 태그 추출 rest api 서버**

- flask로 구현
- 형태소분석기 라이브러리 konlpy사용

### **설치방법**

- java jdk 설치 및 환경변수 설정 필요
- 필요 라이브러리 설치 : pip install flask flask-cors konlpy

### **서버 실행방법**

local에서 접속시 server.py내 host변수값을 127.0.0.1로 변경

`python serever.py' 로 실행

### **현재 배포된 서버 주소**

[http://27.96.135.159:8080](http://27.96.135.159:8080/)

### **api 주소 및 사용법**

- 맞춤법검사: [http://27.96.135.159:8080/api/check/문장](http://27.96.135.159:8080/api/check/%EB%AC%B8%EC%9E%A5)
- 태그 생성 : [http://27.96.135.159:8080/api/tag/문장](http://27.96.135.159:8080/api/tag/%EB%AC%B8%EC%9E%A5)

### **맞춤법검사 : 리턴값**

ex)[http://27.96.135.159:8080/api/check/문장을](http://27.96.135.159:8080/api/check/%EB%AC%B8%EC%9E%A5%EC%9D%84) 실행했슴니다

- checked :맞춤법 수정한 문자
- errors : 에러 개수
- original : 원래문장
- result : 실행결과
- words : 띄워쓰기 기준 단어목록
- time : 수행시간

{
"checked": "문장을 실행했습니다",
"errors": 1,
"original": "문장을 실행했슴니다",
"result": true,
"time": 0.0400090217590332,
"words": {
"문장을": 0,
"실행했습니다": 1
}
}

### **태그생성 : 리턴값**

ex) [http://27.96.135.159:8080/api/tag/군자초%2095년생%2058기%20출신인데%20서울%20사는%20애%20있을까](http://27.96.135.159:8080/api/tag/%EA%B5%B0%EC%9E%90%EC%B4%88%2095%EB%85%84%EC%83%9D%2058%EA%B8%B0%20%EC%B6%9C%EC%8B%A0%EC%9D%B8%EB%8D%B0%20%EC%84%9C%EC%9A%B8%20%EC%82%AC%EB%8A%94%20%EC%95%A0%20%EC%9E%88%EC%9D%84%EA%B9%8C){

taglist: [
"군자초등학교",
"95년생",
"58기",
"출신",
"서울",
"애"
]
}