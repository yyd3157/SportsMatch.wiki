# 로그인 화면

## 로그인 구현
### 1. 구글 로그인
+ 구글 OneTap, Legacy 방법을 이용하여 구현, 로그인 성공 알림은 Toast을 이용하여 구현
### 2. 자동 로그인 
+ 자동 로그인으로 사용할 기술 중 Shared Preferences와 Firebase Authentication중 사용해보지 않은 Firebase Authentication을 이용하여 자동 로그인 구현
+ Shared Preferences보다 안정적이고 확장 가능한 방법을 제공하여 이용하기 더 적합하다고 판단

# 계정 설정 화면

## 계정 설정 구현
### 1. 계정 정보 입력
+ Firebase Realtimebase에 저장(닉네임, 프로필 사진)
+ 닉네임과 프로필 사진을 저장하기 위해 Firebase의 Realtimedatabase, Storage를 이용하여 저장
+ Retrofit2의 Put을 이용하여 인증정보에 맞는 데이터 업데이트 구현
### 2. 계정 정보 불러오기
+ 계정 설정 화면 접속 시 Retrofit2의 Get을 이용하여 인증정보와 매칭되는 닉네임, 프로필 사진 정보를 불러오도록 구현
+ 닉네임과 프로필 사진(URL)을 Data class로 만들어 클래스 자체를 Response 하도록 함

 #특이사항
+ 로고 저작권 이슈로 삭제 (상업용 무료 아이콘이나 직접 만들 예정)
+ 상단의 원래 시간, 네트워크 연결 상태, 배터리 잔량 등 어떻게 처리할지 고민
+ NavigationGraph를 전체적으로 이용하고 페이지 재사용성을 위해 2개 Activity에 다수 Fragment로 구성
+ legacy로그인할 시 다음 Activity로 안넘어가지는 버그 발생 해결 중 Caller has been temporarily blocked due to too many canceled sign-in prompts.오류 다이얼러 앱으로 이동하여*#*#66382723#*#* 제출 해결
+ 프로필 이미지 동그라미로 표현하는 방법 Circlelmageview와 Drawable XML 파일을 이용하는 방법 중 다양한 라이브러리 경험하고 싶었고 Circlelmageview와 가 더 간단해 보여 사용