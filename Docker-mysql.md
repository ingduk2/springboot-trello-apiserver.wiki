* 외부접속이 안되서 헤매다가 mysql이 설치되어있는 것을 발견.(netstat!!)
* 지우자마자 원격접속 잘됨..

#### mysql image 설치 및 실행(5.7)
* docker pull mysql:5.7
* docker run --name {containerName} -e MYSQL_ROOT_PASSWORD={password} -d -p 3306:3306 mysql:5.7 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --lower_case_table_names=1
~~~
-d : 백그라운드 모드
-e : 컨테이너 내에서 사용할 환경변수 설정
-p : 포트 포워딩 host:container
--charset 이 latin1 인가로 default라서 변경 필요(내가한건 아니지만 신입때 변환하는법 만든 기억이..)
--lower_case_table_names = 1 이어야 대소문자 구분안함
~~~
* docker exec -it {containerName} bash
* mysql -u root -p -> password입력
* status charset 확인

#### Docker-compose 로 작성해보자
docker-comose.yml
~~~
version: "3"
services:
db:
image: mysql:5.7
container_name: mysql5.7
ports:
- "3306:3306"
environment:
MYSQL_ROOT_PASSWORD: "qwer1234"
command:
- --character-set-server=utf8mb4
- --collation-server=utf8mb4_unicode_ci
- --lower_case_table_names=1
~~~
#### 참조
* https://meetup.toast.com/posts/277
* https://jang8584.tistory.com/267
---
### mysql 외부접속 설정
* docker로 mysql container 띄우면 기본적으로 root 가 접속할 수 있게 되어있는듯
* 다른 계정 설정
* docker exec -it {containerName} bash
* mysql -u root -p -> password입력
~~~
MYSQL>SELECT Host,User,plugin,authentication_string FROM mysql.user;
(user 확인용 쿼리)
MYSQL>CREATE USER 'newid'@'%' identified by 'password';
(% : 모든 IP, 111.222.% : 대역으로도 가능)
MYSQL>GRANT ALL PRIVILEGES ON *.* to 'newid'@'%';
(*.* : 전체 DB, % : 모든 IP)
MYSQL>flush privileges;
~~~
#### 참조
* https://jang8584.tistory.com/267
* https://velog.io/@uoayop/ERROR-1045-28000-Access-denied-for-user-rootlocalhost-using-password-NO
* https://blog.naver.com/PostView.nhn?blogId=sung_mk1919&logNo=221814709903&parentCategoryNo=&categoryNo=234&viewDate=&isShowPopularPosts=false&from=postView