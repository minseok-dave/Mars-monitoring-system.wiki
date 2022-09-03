# Location Controller, Equipment Controller

## 로그인

#### 필수

* 로컬 로그인
* 유효성 검사
  * 지정된 아이디만 허용 Mu001~Mu009
  * 8글자 이상만 허용
* 패스워드 `visible` and `hidden` 버튼

#### 선택

* 에러 핸들링

## 사이드 네비게이션바 이용

#### 필수

* 간편 네비게이션바 토글 기능
* 디테일 네비게이션바 토글 기능
* 권한
  * Equipment Controller만 `Admin 아이콘`이 표시 및 접근 가능 

## 탑 네비게이션바

#### 필수

* 유저가 보고 있는 페이지 경로 표시
* 로그아웃 버튼
* 권한
  * 이상징후 알람 메시지 수신

#### 선택

* 권한
  * 30초간 알람 표시
  * 실시간 이상징후 알람 메시지 수신

## Dash-Board

#### 필수

* 맵 기능
  * 장비의 위치가 구글 맵에 표시
  * 장비의 가동여부에 따라 색으로 맵에 표시
  * 클릭하면 장비의 이름이 표시
* 날씨 기능
  * 5일치가 표시
* 통계
  * 장비에 대한 Active, Online, BRP가 카운팅
  * 디바이스에 대한 Match, Battery, RSSI가 카운팅 

#### 선택

* 실시간 데이터 수신

## Equipment List

#### 필수

* 필터링
  * Equipment Type, Power Status, Device Status, Battery Status, Matched Status에 대해 `필터링`
* 모든 Staus는 Device와 `매칭된 Equipment만` 표시
* 페이지네이션 및 10개가 기본적으로 표시
* 각 장비를 클릭하면 상세 페이지로 이동
* 권한
  * Equipment Controller만 체크 박스와 `Delete` 버튼이 표시
  * Equipment Controller만 삭제 허용

#### 선택

* 페이지네이션 개수를 수정할 수 있도록 기능 구현

## Equipment Detail

#### 필수

* 상세 정보를 표시
* 장비의 마지막 위치 표시
* 이력관리 페이지네이션
* 권한
  * Equipment Controller만 `Edit 버튼`이 표시되고 `Edit`할 수 있다.
  * Equipment Controller만 `Unmatched 버튼`이 표시되고 `Unmatching` 할 수 있다.
  * Equipment Controller만 Add 버튼이 표시되고 이력 관리를 할 수 있다.

* 선택
  * 장비의 이동 경로가 표시
  * 이력관리 페이지네이션 개수를 수정할 수 있도록 구현 

## Device List

#### 필수

* 필터링
  * Battery Status, Company, Matched Status, Power Status에 대해 필터링
* Matching된 디바이스만 Matched 항목에 표시
* 페이지네이션 및 10개가 기본적으로 표시
* 각 디바이스를 클릭하면 상세 페이지로 이동
* 권한
  * Equipment Controller만 체크 박스와 `Delete` 버튼이 표시
  * Equipment Controller만 삭제 허용

#### 선택

* 페이지네이션 개수를 수정할 수 있도록 기능 구현

## Device Detail

#### 필수

* 상세 정보를 표시
* 이력관리 페이지네이션
* 권한
  * Equipment Controller만 `Edit 버튼`이 표시되고 `Edit`할 수 있다.
  * Equipment Controller만 `Unmatched 버튼`이 표시되고 `Unmatching` 할 수 있다.
  * Equipment Controller만 Add 버튼이 표시되고 이력 관리를 할 수 있다.

* 선택
  * 이력관리 페이지네이션 개수를 수정할 수 있도록 구현

## Admin Mapping

#### 필수

* Equipment
  * 등록된 모든 장비가 표시
  * Equipment Type, Company, Matched Status에 대해 필터링
  * 페이지 네이션 기능
  * 페이지네이션 및 10개가 기본적으로 표시
  * Add버튼을 통해 장비를 등록할 수 있다
* Device
  * 등록된 모든 디바이스가 표시
  * Matched Status에 대해 필터링
  * 페이지 네이션 기능
  * 페이지네이션 및 10개가 기본적으로 표시
  * Add버튼을 통해 디바이스를 등록할 수 있다
* 체크박스를 통해 장비, 디바이스를 각각 체크하면 Mapping을 할 수 있다.
  * Mapping이 성공하면 각 장비와 디바이스의 Matched Status가 변경된다.
  * Mapping이 성공하면 각 장비와 디바이스의 install 이력이 남는다.
  * Matched된 디바이스를 중복 Mapping하면 Matching된 장비가 해제된다.

#### 선택

* Matched된 디바이스는 표시 해제
* 페이지네이션 개수를 수정할 수 있도록 기능 구현