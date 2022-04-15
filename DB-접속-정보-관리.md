## db 접속정보를 나누는 properties

- `application-[name].properties`를 통해 profiles를 설정할 수 있다.
    - 이를 통해 개발 버전과 배포 버전을 손쉽게 나누어 관리할 수 있다는 장점이 생긴다.
- application-h2.properties
    
    ```properties
    spring.datasource.driverClassName=org.h2.Driver
    
    # In-Memory mode
    spring.datasource.url=jdbc:h2:mem:test;DB_CLOSE_ON_EXIT=FALSE
    spring.datasource.username=sa
    spring.datasource.password=
    
    spring.h2.console.enabled=true
    spring.h2.console.path=/h2-console
    ```
    
- application-mysql.properties
    
    ```properties
    spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
    spring.datasource.url=jdbc:mysql://{주소}:3306/{Database명}?useSSL=false&useUnicode=true&allowPublicKeyRetrieval=true&serverTimezone=Asia/Seoul
    spring.datasource.username={db 접속 아이디}
    spring.datasource.password={비밀번호}
    ```
    

- application.properties
    
    ```properties
    # profiles: h2, mysql
    spring.profiles.active=mysql
    
    #logging - develop: debug, production: info
    logging.level.com.team05.todolist=debug
    ```
    
    - 개발시 logging level: `debug`
    - 배포시 logging level: `info`

<br><br>

## Spring boot 실행시 profile이 적용된 모습

![Untitled](https://user-images.githubusercontent.com/46119135/163510608-3bd534f7-dfaf-47b6-82cf-7c848a5d0ac2.png)


- 자세히 보면 “mysql” profile이 실행되었음을 알 수 있다.

<br><br>

### Reference

- Log : [https://velog.io/@jeon3029/Spring-boot-LoggingSlf4j-Logback](https://velog.io/@jeon3029/Spring-boot-LoggingSlf4j-Logback)
- properties : [https://learntutorials.net/ko/spring-boot/topic/6334/여러-application-properties-파일-작성-및-사용](https://learntutorials.net/ko/spring-boot/topic/6334/%EC%97%AC%EB%9F%AC-application-properties-%ED%8C%8C%EC%9D%BC-%EC%9E%91%EC%84%B1-%EB%B0%8F-%EC%82%AC%EC%9A%A9)