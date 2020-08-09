## Front-end : react.js  / Back-end : node.js + mongoDB

**주요 기능**

1. **회원 가입**
- 로그인 (완료)
- 회원가입 (완료)
(+) (개인정보 수정 페이지 <- 우선순위가 낮은 관계로 보류)

<br/>

<스키마>

User 테이블

<img src="https://user-images.githubusercontent.com/56837413/89737301-d3260080-daaa-11ea-9ee6-48d4bab7cc3c.png" width='70%' />

<br/>

**2. 친구 찾기**
- 알 수도 있는 사람 페이지 (완료)
- 검색 페이지 (완료)
- 팔로우 등록 (완료)
- 음성을 이용한 검색 (완료)
- 팔로우 기능 (완료)
<br/>

<스키마>
Follow 테이블

<img src="https://user-images.githubusercontent.com/56837413/89737432-f2715d80-daab-11ea-8930-0be78c79430a.png" width='40%' />

<br/><br/>

**3. 인공지능**

- 음성 -> 텍스트 (검색에 활용, 필터 및 태그 생성) (완료)
- 맞춤법 검사 (완료)

<br/><br/><br/>

**4. 페이지 구현**
1) LandingPage - 첫페이지로, 검색창에 졸업년도, 학교이름, 친구이름 등의 태그화될 정보를 입력받는다.

(ex 군자초 95년생 58기 출신인데 서울 사는 애 있을까)
<img src="https://lh6.googleusercontent.com/TzoYVuDvL7DlylOwOh_5-v9u_Dl9L4CNdpYvFih6LB_IORDtQBV7ETyJEM3kpcIxJgLH0Lz6QvlttP-pKmQSSdaGGi0TkGwlaTke340bDyoHq_KU7gUl9ANOYXcRqzpekMEGRx9w" width='70%' />


<br/><br/><br/><br/>


- 음성 data와 문장을 분석한 tag 자료를 전달
<img src="https://lh5.googleusercontent.com/r-jKHJvbgnxyX5x0zXNjMFeJzrmPbp9VRdYE4O5Hy3q1CTwIXwPeDtm_uylrJ46Au3aHUh1HYvyLQDtAUefj8NUMzABzMuTYV-mVmmyptUhuf1YsGNL6TbAEtB_APZL0lzTTPsOG" width='70%' />

<br/><br/><br/><br/>

2) SearchPage - 입력된 태그를 포함하는 사용자 리스트를 보여준다.
<img src="https://lh3.googleusercontent.com/BVxaPYDFOcbSjzS-ZsWx8ALOut2TmeLef8JjhWN4uskvqtAzRhRrjYAUqSP4vMhsCUg0_SSyGjZSi65z_cSa0L621uIl9_5jW44CkOC_nAiOSTVvhql-GUiWVXjaVV6vFpQsDWQ7" width='70%' />

<br/><br/><br/><br/>

3) 알수도 있는 사람 페이지 - 입력된 사용자의 개인정보를 토대로, 일정 정보가 중첩되는 사용자 리스트를 보여준다.
<img src="https://lh6.googleusercontent.com/2pYP0hDD6_8hzf10Sw1wbUnpKWq8_x963Ec9KATPbTHQNZ6n6WGQQ8Zr8APQlOUTDQBYG8MIj5sXRCvjPzXvdSKGMBy3V4ibHuiGopeYaRbBBHLf2Yw8iwk7H5g4QLspigfnp7Hg" width='70%' />


<br/><br/><br/><br/>

4) follow 기능

- follow 전
<img src="https://lh3.googleusercontent.com/jVu1bHgOiWxDv3KZGPIhwmzj3qWanrIOaTEQJLVAvxMggQn9kgiRw-ZAYPZSS0HMppcFkHjwZGKXCzlgNbNr7J_4bboDK4za_GYXi2QLZKx38yGLM_cEM1qcP2Ep7DefVUkt_1hJ" width='70%' />

<br/><br/><br/>

- follow 후
<img src="https://lh4.googleusercontent.com/8TEFuzu0-jqDPR_P6zb8XsT8ohWm6p_I72FfFgWpZv95a4TvnSvf0z4loc6fIzpJO9RR2EU52uotGZIAxGc4xbROC2acgHBa1YkgevNRgpSO1IysVbEkyG-S66OY0L5EPxN2ZB4E" width='70%' />

<br/><br/><br/>

 **미구현 사항**
- 필터 삭제 후 재 검색
- 맞춤법 검사 (구현은 하였으나 미사용)
- 개인정보 수정 불가
