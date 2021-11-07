### 도메인 분석 설계
* Member - Workspace - Board - List - Card 구조
* Invite 기능을 넣고싶음. (Workspace, Board)
#### 기능 목록
* Member 기능
  * Member SignUp
  * Member SignIn
  * Member 조회 및 검색(Invite용)

* Workspace 기능
  * workspace 생성
  * workspace 수정
     * 상세정보 수정
  * workspace 삭제
  * workspace 조회
     * Member의 workspace 전체 조회
     * Workspace의 상세정보 조회

* Board 기능
  * Board 생성
  * Board 수정
    * 상세정보 수정
  * Board 삭제
  * Board 조회
    * 해당 Board 내의 List, Card 조회

* List 기능
  * List 생성
  * List 수정
    * 상세정보 수정
    * Board내에서 index 정보 수정
  * List 삭제
    * 하위의 Card 관련정보 같이 삭제
  * List 조회
    * 하위 Card 정보 조회

* Card 기능
  * Card 생성
  * Card 수정
  * Card 삭제
  * Card 조회
  * Card 좋아요 기능
  * Card 활동 이력(add, 파일첨부 등) 저장 및 조회(역순)

* Card Comment 기능
  * Comment 생성
  * Comment 수정
  * Comment 삭제
  * Comment 조회 (역순)