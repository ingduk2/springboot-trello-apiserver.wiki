### 도메인 분석 설계
* Member - Workspace - Board - List - Card 구조
* Invite 기능을 넣고싶음. (Workspace, Board)
  * 일단 조회로 가능한것만 보여주기. 후에 가능한것이 아니면 접근불가.
* 로그인 후 화면에서 workspace,board Dto 묶음
* board 누르면 list, card Dto 묶음
* card 누르면 Activy, Comment, Attachment Dto 묶음

#### 기능 목록
* Member 기능
  * Member SignUp [POST: /signup]
  * Member SignIn [POST: /signin]
  * Member 조회 및 검색(Invite용) 

* Workspace 기능
  * workspace 생성 [POST: /workspaces]
  * workspace 수정 [PUT: /workspaces/{workspaceId}]
     * 상세정보 수정 
  * workspace 삭제 [DELETE: /workspaces/{workspaceId}]
  * workspace 조회 
     * LogIn Member의 workspace 전체 조회 [GET: /workspaces]
     * Workspace의 상세정보 조회 [GET: /workspaces/{workspaceId}]
  * workspace 초대 [POST: /workspaces/{workspaceId}/invite]
     * workspace Board 권한도 가지고 있음.

* Board 기능
  * Board 생성 [POST: /boards]
  * Board 수정 [PUT: /boards/{boardId}]
    * 상세정보 수정 
  * Board 삭제 [DELETE: /boards/{boardId}]
  * Board 조회 [GET: /boards][GET: /boards/{boardId}]
    * 해당 Board 내의 List, Card 조회
  * Board 초대 [POST: /boards/{boardId}/invite]
    * workspace의 권한은 없고, Board안에서만 List, Card 기능 가능

* List 기능
  * List 생성 [POST: /lists]
  * List 수정 [PUT: /lists/{listId}]
    * 상세정보 수정
    * Board내에서 index 정보 수정 [PATCH: /lists/{listId}]
  * List 삭제 [DELETE: /lists{listId}]
    * 하위의 Card 관련정보 같이 삭제
  * List 조회 
    * 하위 Card 정보 조 회

* Card 기능
  * Card 생성 [POST: /cards]
  * Card 수정 [PUT: /cards/{cardId}]
    * 순서변경 [PATCH: /cards/{cardId}]
  * Card 삭제 [DELETE: /cards/{cardId}]
  * Card 조회 [GET: /cards/{cardId}]
  * Card 좋아요 기능 [POST: /cards/{cardId}/like]
  * Card 활동 이력(add, 파일첨부 등) 저장 및 조회(역순)

* Card Comment 기능
  * Comment 생성 [POST: /comments]
  * Comment 수정 [PUT: /comments/{commentId}]
  * Comment 삭제 [DELETE: /comments/{commentId}]
  * Comment 조회(역순)

* Attachment(파일첨부) 기능
  * file 생성 [POST: /attachments]
  * file 수정 [PUT: /attachments/{attachmentId}]
    * name
  * file 삭제 [DELETE: /attachments/{attachmentId}]
  * file 조회(역순) [GET: /attachments]