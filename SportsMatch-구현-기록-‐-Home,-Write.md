# 홈 화면
### 1. Navigation 설계
+ JetPack Navigation을 이용하여 Bottom Navigation 선택 시 연결된 Fragment로 연결 

# 글쓰기 화면
### 1. 지도
+ Kakao Map API 이용, Map 불러오기
+ 검색시 질의어에서 인식된 지역의 리스트, 질의어에서 지역 정보를 제외한 키워드, 인식된 지역 리스트 중 현재 검색에 사용된 지역 정보를 추출해 검색된 데이터를 반환
+ 검색된 좌표 정보 마커로 표시, 마커 선택시 선택, 취소 버튼을 제공 선택시 해당 마커의 좌표와 정보가 전달
+ 일정 선택은 Date Picker Dialog 형태를 이용하여 선택
+ 카테고리 및 글 목적(type)선택은 Spinner의 DropDown을 이용하여 구현
+ 현재 유저 정보를 같이 저장하기 위해 적합한 데이터 클래스 생성(글내용 + 유저 + 장소)
+ 글 데이터 Firebase Realtimebase에 저장

# 특이사항
+ Hitl 적용중error: [Hilt]Unsupported metadata version. Check that your Kotlin version is >= 1.0: java.lang.IllegalStateException: Unsupported metadata version. Check that your Kotlin version is >= 1.0 에러 발생
  + 사용하는 라이브러리와 gradle에서 사용하는 Hilt플러그인 버전을 맞춰주고, 플러그인으로 설치된 Kotlin 버전과 동일한 버전을 사용했지만 실패
   + https://heegs.tistory.com/126
  + Hilt 최신 버전으로 업데이트하니 문제 해결
   + https://dagger.dev/hilt/gradle-setup

+ 카카오 맵 api 라이브러리 등록 후 addView가 선언되지않은 문제 발생이미지뷰를 
RelativeLayout으로 변경 해결

+ 지도 화면 오류 발생 : 카카오 맵 api는 avd에서 동작x, 실물 기기로 확인
  + https://devtalk.kakao.com/t/can-t-load-daummapengineapi-so-file/65740/5

+ 장소 검색 후 결과 값을 마커로 표현하고 재 검색시 오류발생 FATAL EXCEPTION: main Process: com.young.sportsmatch, PID: 2494 java.lang.IllegalStateException: The specified child already has a parent. You must call removeView() on the child's parent first.
  + mapView.addPOIItem(marker)가 여러번 호출되어 문제 발생, 검색시 이전에 추가한 마커들을 mapView에서 제거하여 문제해결
