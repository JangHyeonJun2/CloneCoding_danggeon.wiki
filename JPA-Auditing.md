# Spring Auditing 이란?

- Java에서 ORM 기술인 JPA를 사용하여 도메인을 관계형 데이터베이스 테이블에 매핑할 때 공통적으로 도메인들이 가지고 있는 필드나 컬럼들이 존재합니다. 대표적으로 생성일자, 수정일자, 식별자 같은 필드 및 컬럼이 있다.

  도메인마다 공통으로 존재한다는 의미는 결국 코드가 중복된다는 말과 일맥상통한다.
  데이터베이스에서 `누가, 언제`하였는지 기록을 잘 남겨놓아야 합니다. 그렇기 때문에 생성일, 수정일 컬럼은 대단히 중요한 데이터이다.

  그래서 JPA에서는 `Audit`이라는 기능을 제공하고 있습니다. Spring Data JPA에서 시간에 대해서 자동으로 값을 넣어주는 기능입니다. 도메인을 영속성 컨텍스트에 저장하거나 조회를 수행한 후에 update를 하는 경우 매번 시간 데이터를 입력하여 주어야 하는데, audit을 이용하면 자동으로 시간을 매핑하여 데이터베이스의 테이블에 넣어주게 됩니다.

- Auditing을 실행하려면

  ```
  compile('org.springframework.boot:spring-boot-starter-data-jpa')
  ```

  의존성을 넣어야한다.

*참고로 자바 1.8 이상부터는 기존의 문제가 있던 Date, Calander 클래스를 사용하지 않고 LocalDate, LocalDateTime 클래스를 사용합니다. 또한 LocalDateTime 객체와 테이블 사이의 매핑이 안되던 이슈는 하이버네이트 5.2 버전부터 해결이 되었습니다.*



### Timestamped.java

```java
@Getter
@MappedSuperclass // Entity가 자동으로 컬럼으로 인식합니다.
@EntityListeners(AuditingEntityListener.class) // 생성/변경 시간을 자동으로 업데이트합니다.
public abstract class Timestamped {

    @CreatedDate
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime modifiedAt;
}		
```



| 어노테이션                                    | 설명                                                         |
| --------------------------------------------- | ------------------------------------------------------------ |
| @MappedSuperclass                             | JPA Entity 클래스들이 해당 추상 클래스를 상속할 경우 createDate, modifiedDate를 컬럼으로 인식 |
| @EntityListeners(AuditingEntityListener.class | 해당 클래스에 Auditing 기능을 포함                           |
| @CreatedDate                                  | Entity가 생성되어 저장될 때 시간이 자동 저장                 |
| @LastModifiedDate                             | 조회한 Entity의 값을 변경할 때 시간이 자동 저장              |



### User.java 엔티티에 상속

```java
@Entity
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class User extends Timestamped {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    @Column(name = "USER_ID")
    private Long id;

    @Column(nullable = false)
    private String username;

    @Column(nullable = false)
    private String password;

    @Column(nullable = false)
    private String email;

    @Lob
    private String profile_img;

    public User(UserLoginRequestDto requestDto) {
        this.username = requestDto.getUsername();
        this.password = requestDto.getPassword();
    }

    public User(String username,String password, String email) {
        this.username = username;
        this.password = password;
        this.email = email;
    }
}
```



### Auditing 활성화

```java
@EnableJpaAuditing
@SpringBootApplication
public class DanggeonApplication {

    public static void main(String[] args) {
        SpringApplication.run(DanggeonApplication.class, args);
    }
    @Bean
    public EncryptHelper encryptConfig() {
        return new BcryptImpl();
    }

}
```

- User클래스가 `@MappedSuperclass`가 적용된 BaseTimeEntity 추상 클래스를 상속하기 때문에 JPA가 생성일자, 수정일자 컬럼을 인식하게 됩니다. 그리고 영속성 컨텍스트에 저장 후 BaseTimeEntity 클래스의 Auditing 기능으로 인해서 트랜잭션 커밋 시점에 플러시가 호출할 때 하이버네이트가 자동으로 시간 값을 채워주는것을 확인 할 수가 있습니다.