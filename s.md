## Git 사용 실습
### GitHub란?
<img src="https://code.sdsdev.co.kr/storage/user/1891/files/0adf4414-39d5-11e9-89b4-a575cf2d0782" width="300px" height="100px">

Git 기반 프로젝트 공유 및 관리 등을 지원하는 온라인 플랫폼 (Remote Repository).  
전 세계 오픈소스 프로젝트의 코드들이 주로 Github에 공유됩니다.  
코드 리뷰, 프로젝트 관리, 팀 관리 등 다양한 기능들을 제공합니다.  

사내 Github 주소 : https://code.sdsdev.co.kr

___

## 팀 빌딩
### 개발리더  
- 팀 전용 브랜치를 생성한다.  
- Pull Request 발생 시 Merge를 수행한다.  
### 개발자  
- Feature 브랜치를 생성한다.  
- Pull Request를 생성한다. (팀원 중 타 개발자를 Reviewer로, 개발리더를 Assigner로 할당한다.)  
- 동료의 Pull Request를 코드 리뷰한다.  

___

## 환경 설정 (Proxy)

1. git 명령어을 통한 설정
```
git config --global http.proxy=http://70.10.15.10:8080
git config --global https.proxy=http://70.10.15.10:8080
git config --global http.sslverify=false
```

2. IDE(Eclipse)를 통한 설정   
Eclipse 상단 Windows->Prefarences 클릭    
좌측 Search Box에 git 검색후 Configuration 하위 메뉴 클릭    
하단과 같이 Proxy 및 User 정보 설정  
<img src="https://code.sdsdev.co.kr/storage/user/1891/files/192bb656-39d5-11e9-84ca-8b1041fa7135" width="500px" height="400px">

___

## 개발 리더 역할
### 1. GitHub 홈페이지에 접속하여 Remote Repository에 브랜치를 생성합니다.  
브랜치 명명 규칙 : team-<팀 이름>-dev  
※이 때 브랜치는 master 브랜치로부터 생성합니다.   
<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/22f8257a-39d5-11e9-9105-383d8cf83c90" width="500px" height="300px" border="1">

___

### 2. 팀원이 생성한 리뷰가 끝난 Pull Request를 Merge합니다.
2명 이상의 리뷰어가 승인한 PR을 **Merge pull request** 버튼을 클릭하여 베이스 브랜치에 Merge합니다.  
<br/>  
<img src="https://code.sdsdev.co.kr/storage/user/1891/files/2ae82c1c-39d5-11e9-9437-210866e68610" width="450px" height="400px"  border="1">


___

## 개발자 역할
### 1. GitHub 홈페이지에 접속하여 Feature 브랜치를 생성합니다.  
브랜치 명명 규칙 : team-<팀 이름>-feature-<본인 이름>  
※이 때 브랜치는 팀 개발리더가 생성한 dev 브랜치로부터 생성합니다.  
<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/38806cb8-39d5-11e9-9ed1-3eeea3032603" width="700px" height="400px" border="1">  

___

### 2. IDE(Eclipse)에서 원격 저장소 clone 후 본인의 브랜치로 checkout 합니다.  
<img src="https://code.sdsdev.co.kr/storage/user/1891/files/3feca746-39d5-11e9-9218-7146dcfa6fa7" width="500px" height="300px" border="1">

A. Package Explorer에서 마우스 우클릭 후 Import 클릭  

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/47d779cc-39d5-11e9-86c2-832ce78f34e3" width="500px" height="350px" border="1">

B. Projects from Git 선택 후 Next 버튼 클릭  

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/4dcc59ec-39d5-11e9-8105-dbf2f8c050fa" width="500px" height="350px" border="1">

C. Clone URI 선택 후 Next 버튼 클릭  

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/53f17960-39d5-11e9-9ac3-10e93d2c54eb" width="500px" height="450px" border="1">

D. GitHub에서 Clone or Download 버튼 클릭 후 URI 복사  

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/5a30fcba-39d5-11e9-83e6-3bb21e521f2d" width="500px" height="400px" border="1">

E. 복사한 URI 입력, 본인의 GitHub 계정정보 입력 후 Next 버튼 클릭    

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/624c8072-39d5-11e9-9667-ac653b3ffe5b" width="500px" height="400px" border="1">

F. 본인이 생성한 Branch 체크 후 Next 버튼 클릭  

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/299a4c6c-39d7-11e9-9ae4-f31ae7907970" width="500px" height="400px" border="1">

G. Import using the Next Project wizard 선택 후 Finish 버튼 클릭  

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/35817686-39d7-11e9-8b31-659852910f20" width="500px" height="400px" border="1">

H. Java Project 선택 후 Next 버튼 클릭  

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/425c5128-39d7-11e9-9733-2551cf525a8c" width="500px" height="600px" border="1">

I. Project name 입력 후, Use default location 체크 해제, Location에 Clone 받은 경로 지정 후 Finish 버튼 클릭  

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/4916025c-39d7-11e9-9b01-6c2050e2b9a3" width="500px" height="150px" border="1">

J. 프로젝트 생성 및 Git Repository와 연동된 상태  

___

### 3. 클래스 생성  
클래스 생성 위치 : &lt;자신 팀 명&gt;의 패키지 생성 후 그 안에 생성  
클래스 명명 규칙 : &lt;자신 팀 명&gt; + &lt;자신 이름&gt;.java로 생성  
클래스의 내용은 자유롭게 작성  

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/50b114c0-39d7-11e9-82c4-b511ebdd3838" width="500px" height="150px" border="1">

___

### 4. Commit & Push
<img src="https://code.sdsdev.co.kr/storage/user/1891/files/57600880-39d7-11e9-87ea-19c41cd6eaf3" width="500px" height="300px" border="1">

A. Package Explorer에서 프로젝트 선택 후 마우스 우 클릭 Team -> Commit 클릭  

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/5d59db4e-39d7-11e9-8cf9-76a06858cf39" width="700px" height="300px" border="1">

B. Unstaged Changes에서 생성한 파일을 Staged Changes로 드래그앤드랍 (git add)  
C. Commit Message 작성 후 Commit and Push 버튼 클릭 (git commit & git push)  

___

### 5. Pull Request 생성  (Github)
<img src="https://code.sdsdev.co.kr/storage/user/1891/files/64c9328a-39d7-11e9-8620-5ad8e5930945" width="500px" height="300px" border="1">

A.GitHub 홈페이지에서 Pull requests 탭 클릭, New pull request 버튼 클릭  

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/6a41a152-39d7-11e9-82ca-89fa48cbd7fe" width="500px" height="350px" border="1">

B. base 셀렉박스에서 team base branch 선택  
C. compare 셀렉박스에서 본인이 생성한 branch 선택  
D. create pull request 버튼 클릭  

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/71fadcb0-39d7-11e9-9573-8a1e5a1119f4" width="500px" height="350px" border="1">

E. Write영역에 Pull Request로 반영할 내용을 상세히 작성  
F. Reviewers에 같은 팀 개발자 2명 지정, Assignees에 개발리더 지정  
G. 하단의 Create Pull Request 버튼 클릭  

___

### 6. 리뷰어로 지정된 PR 코드 리뷰  (Github)
<img src="https://code.sdsdev.co.kr/storage/user/1891/files/794dda76-39d7-11e9-8e0c-9d830270f237" width="600px" height="400px" border="1">
  
A. PR화면 이동 후 Files changed 탭 클릭  
B. 리뷰 하고자 하는 라인의 '+' 클릭  
C. 리뷰 의견 작성 후 Start a review 버튼 클릭 및 Approve 버튼 클릭  

※ 리뷰어로 지정 될 시 녹스 계정에 알림 메일이 전송 됨.
___

### 7. git fetch 명령어로 Remote Repository 정보 내려 받기

프로젝트 우클릭 후 Team -> Fetch from Upstream 클릭 (git fetch)

<br/> 

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/7ed129da-39d7-11e9-88ad-46fac70e9a22" width="450px" height="300px" border="1">

___

### 8. 로컬 브랜치 생성 및 checkout
<img src="https://code.sdsdev.co.kr/storage/user/1891/files/84999532-39d7-11e9-928b-ba55097441ab" width="500px" height="350px" border="1">

A. Package Explorer에서 프로젝트 우클릭 후 Team -> Switch To -> New Branch 클릭 (git branch)

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/8a32fe84-39d7-11e9-93d9-6dad3bde07d2" width="450px" height="350px" border="1">

B. Select 버튼 클릭

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/914f038e-39d7-11e9-9ad3-d0bb9c32c84d" width="450px" height="350px" border="1">

C. Remote Tracking에서 팀 개발리더가 생성한 브랜치 선택

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/9700dbfe-39d7-11e9-850a-6ab8fc674a39" width="450px" height="350px" border="1">

D. Configure upstream or push and pull 체크  
E. Check out new branch 체크  
F. Finish 버튼 클릭  

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/9e5b09a6-39d7-11e9-97f2-37ea9f810057" width="350px" height="250px" border="1">

G. 팀 개발리더가 생성한 브랜치에 연결된 모습 확인

___

### 9. pull 명령을 통해 최신 데이터 내려 받기
<img src="https://code.sdsdev.co.kr/storage/user/1891/files/a3df21dc-39d7-11e9-896d-a59e3d9db39a" width="500px" height="350px" border="1">

A. Package Explorer에서 프로젝트 우클릭 후 Team -> Pull 클릭

<br/>

<img src="https://code.sdsdev.co.kr/storage/user/1891/files/a9cc4ebc-39d7-11e9-9219-e238f324bebf" width="400px" height="250px" border="1">

B. 팀원들이 생성한 클래스가 조회되는 모습 확인