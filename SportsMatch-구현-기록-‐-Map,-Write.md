# 글쓰기 화면
### 1. 날짜 선택 및 시간 선택
+ Data Picker, Time Picker를 이용하여 선택하도록 구현
### 2. 카테고리 선택
+ SpinnerMode 옵션을 이용하여 구현
### 3. 장소 선택
+ Kakao Map Api를 연결하여 (장소+키워드) 검색 기능을 활용
+ 검색된 위치를 Maker를 이용하여 불러오도록 구현
+ Maker 클릭 시 Dialog로 정보를 나타내고 선택 시 입력 
### 4. 등록된 글 정보 확인
+ 등록된 정보 글 RecyclerView를 이용하여 구현
+ 등록된 장소 좌표 정보 Maker를 활용하여 정보 제공
+ RecyclerView 클릭 시 해당 지도로 줌인
### 5. 현재 위치 확인
+ 현재 위치 아이콘 클릭 시 위치 정보 수집을 허용하는지 알림
+ 허용 시 현재 위치로 지도 줌인

# 특이사항
+ 카카오 맵 api 라이브러리 등록 후 addView가 선언되지 않은 문제 발생, 이미지 뷰를 RelativeLayout으로 변경 해결
+ 지도 화면 오류 발생, 카카오 맵 api는 avd에서 동작x, 실물 기기로 확인
+ 장소 검색 후 결과 값을 마커로 표현하고 재 검색시 오류 발생 FATAL EXCEPTION: main Process: com.young.sportsmatch, PID: 2494 java.lang.IllegalStateException: The specified child already has a parent. You must call removeView() on the child's parent first.
mapView.addPOIItem(marker)가 여러번 호출되어 문제 발생 검색 시 이전에 추가한 Maker들을 mapView에서 제거하여 문제해결