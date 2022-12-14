<h1>👨‍👩‍👦‍👦팀 undefined 소개</h1>
  <aside>
    ❗ 평균 나이 28세, 칙칙한 남정네들의 유쾌한 반란!
  </aside>

  <h2>🏛️ 팀 문화</h2>
  💡 우리 모두가 리더다.
  <br>

  - 리더가 있더라도, 모두가 참여하며 수평적으로 의사결정함. 리더라는 포지션은 말 그대로 책임과 리딩을 위함.
  - 의사결정의 논리와 근거에 대해 팀 모두가 알아야함.
  - 작업과 학습에 대해 적극적으로 공유.
  - 초기에는 공유하는 시간이 많고, 이후에 서로 익숙해지면 개인 작업 (공유는 필수)
  - 프로젝트 기간의 과정도 결과가 된다. 그러나 완결성이 완성도보다 중요하다.
  - 출근했다고 생각하면서 코어타임에 임하기

  <h2>👤 팀원 소개</h2>

  |[J022_김관경](https://github.com/vangona)|[J026_김대호](https://github.com/HodaeSsi)|[J069_문성현](https://github.com/SunghyeonMoon)|[J144_이승민](https://github.com/aaa22220304)|
  |-|-|-|-|
  |<img src="https://github.com/vangona.png" width="150" />|<img src="https://avatars.githubusercontent.com/u/30151603?v=4" width="150" />|<img src="https://github.com/SunghyeonMoon.png" width="150" />|<img src="https://github.com/aaa22220304.png" width="150" />|
  |👑 미드|⚔️ 탑|🏹 원딜|🌿 정글|
  |프로젝트 리딩|백엔드 진행 리딩|프론트엔드 진행 리딩|전체 일정 관리|
  |프론트엔드 코드 품질 담당|백엔드 기능 개발 담당|프론트엔드 기능 개발 담당|백엔드 코드 품질 담당|

  <h2>🚗 팀 복지 : 차량지원</h2>

  <img src="https://user-images.githubusercontent.com/69471032/202074041-da91a700-e87a-4ce9-a380-41eb96044131.png" width='500' />
  <br>  
  🚗 빠른 이동이 생산성을 높입니다.
  

# 와글와글 : **커뮤니티 소그룹 관리** 서비스

---
<img src="https://user-images.githubusercontent.com/75469212/207526494-0e124d29-186d-413c-b479-351656285aab.gif" width='500' />

<aside>
<h2>⚠️ 문제 인식</h2>

학교, 회사 등의 커뮤니티에 **같은 관심사를 가진 사람들의 소모임**이 별개로 있었다. 

slack 등 이미 만들어진 소모임을 운영하기 위한 서비스는 많았지만, 소모임을 만드는 과정에 집중한 서비스는 많지 않았고 **소모임을 만드는 UI와 UX가 좋지 않았다.**

</aside>

<aside>
<h2>🤔 문제 접근</h2>

**커뮤니티 내의 관심사**에 **실시간성을 보장** 하는 **인터랙티브한 데이터 시각화** 를 더해서 **소모임을 만드는 과정을 흥미롭게** 만들 수 있지 않을까?

</aside>

<aside>
<h2>🏗️ 해결 방법 제안</h2>

**중규모 커뮤니티(50 ~ 300명)** 에서의 **공통 관심사 시각화** 를 통한 **소그룹 관리** 서비스

</aside>

# 🎡 주요 기능

### ⚫ 데이터 시각화 - 물리엔진을 통한 2차원 버블차트 구현

---
<img src="https://user-images.githubusercontent.com/75469212/207526404-c9fb76aa-d6df-4ba3-b4eb-783003078275.gif" width='500' />

- 물리엔진를 통한 2차원 원형 배치, 버블차트
- Trie 자료구조를 이용하여, 자동완성을 지원하는 커뮤니티 내의 키워드 검색 기능
- short polling을 이용한 실시간 서비스

### 📋 관심사 키워드별 게시판 - 관심사 키워드 내의 커뮤니케이션

---
<img src="https://user-images.githubusercontent.com/75469212/207526382-bf61538a-8df6-46b8-a6d1-dc0dccb00406.gif" width='500' />

- 키워드 별 게시판 기능
- 게시판 별 실시간 유저 접속상태 확인 가능
- 게시글 읽기 / 작성 / 삭제 기능
- 댓글 읽기 / 작성 / 삭제 기능

### 🪢 키워드 추천 시스템 - 다른 유저들의 선호도를 기반으로 관심사 키워드 추천

---
<img src="https://user-images.githubusercontent.com/75469212/207526338-a234a200-bdc2-4e3a-873d-54a99cd54aee.gif" width='500' />

- 협업 필터링 알고리즘을 이용한 커뮤니티 내의 키워드 추천 시스템

### 🦸 관리자 페이지 - 유저와 키워드 게시판 관리

---
<img src="https://user-images.githubusercontent.com/75469212/207526247-24281492-8742-4fdc-b29c-034063f794fe.gif" width='500' />

- 가입 유저 목록 확인
- 키워드 게시판 병합 / 삭제 기능
- 다수의 게시판 병합 시, UX를 해치지 않도록 Soft delete와 Batch 프로그램 구현

### ✋ 소개 페이지 - 로그인과 스크롤 애니메이션

---
<img src="https://user-images.githubusercontent.com/75469212/207526108-26d4ef08-3405-4995-9600-44c49b2217e3.gif" width='500' />

- OAuth 유저 로그인 기능
- Intersection Observer를 이용한 인터랙티브한 스크롤 애니메이션
- dasharray와 dashoffset을 이용한 svg 애니메이션
- Parallex 스크롤 애니메이션을 이용한 몰입감 있는 소개 페이지
