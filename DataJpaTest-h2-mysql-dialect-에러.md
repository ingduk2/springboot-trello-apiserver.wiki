### DataJpaTest save 테스트시 exception 발생.
~~~
Caused by: org.h2.jdbc.JdbcSQLSyntaxErrorException: Syntax error in SQL statement "
    CREATE TABLE BOARD (
       BOARD_ID BIGINT NOT NULL AUTO_INCREMENT,
        TITLE VARCHAR(255),
        WORKSPACE_ID BIGINT,
        PRIMARY KEY (BOARD_ID)
    ) ENGINE=[*]INNODB"; expected "identifier"; SQL statement:
~~~
* test/resource의 yml설정과 다르게 Starting embedded database: url='jdbc:h2:mem:c990e0d7-116c-4eb8-ae32-3d4bdc5b93ef;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=false' 로 실행..
* @DataJpaTest -> @AutoConfigureTestDatabase -> EmbeddedDatabaseConnection 안에서 H2 이면 설정을 정해준다
* MODE=MYSQL이 빠져버림..
### 해결책
~~~
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
~~~
#### 참조
* https://itdar.tistory.com/366
* https://velog.io/@jwkim/spring-boot-datajpatest-error
* https://kangwoojin.github.io/programing/auto-configure-test-database/
---
### yml 설정
* 2.1.10 이후로는 이전보다 설정 추가 필요
 * org.hibernate.dialect.MySQL5Dialect 는 storage_engine을 사용하지 않으면 MyISAM 으로 쿼리 수행된다고함.
 * MySQL57Dialect 사용
#### 참조
* https://github.com/jojoldu/freelec-springboot2-webservice/issues/67