---
description: 'Spring Boot JPA 애플리케이션을 Spring Data Cosmos와 함께 Azure Cosmos DB를 사용하도록 변환하는 단계별 가이드'
applyTo: '**/*.java,**/pom.xml,**/build.gradle,**/application*.properties'
---

# Spring JPA 프로젝트를 Spring Data Cosmos로 변환

이 일반화된 가이드는 모든 JPA에서 Spring Data Cosmos DB 변환 프로젝트에 적용됩니다.

## 고수준 계획

1. 빌드 의존성 교체 (JPA 제거, Cosmos + Identity 추가).
2. `cosmos` 프로필과 속성 추가.
3. 적절한 Azure identity 인증으로 Cosmos 구성 추가.
4. 엔티티 변환 (ids → `String`, `@Container`와 `@PartitionKey` 추가, JPA 매핑 제거, 관계 조정).
5. 리포지토리 변환 (`JpaRepository` → `CosmosRepository`).
6. **관계 관리와 템플릿 호환성을 위한 서비스 레이어 생성**.
7. **중요**: String ID와 Cosmos 리포지토리와 함께 작동하도록 모든 테스트 파일 업데이트.
8. `CommandLineRunner`를 통한 데이터 시딩.
9. **중요**: 런타임 기능 테스트 및 템플릿 호환성 문제 수정.

## 단계별 가이드

### 1단계 — 빌드 의존성

- **Maven** (`pom.xml`):
  - `spring-boot-starter-data-jpa` 의존성 제거
  - 다른 곳에서 필요하지 않은 한 데이터베이스별 의존성(H2, MySQL, PostgreSQL) 제거
  - `com.azure:azure-spring-data-cosmos:5.17.0` 추가 (또는 최신 호환 버전)
  - `com.azure:azure-identity:1.15.4` 추가 (DefaultAzureCredential에 필요)
- **Gradle**: Gradle 구문에 동일한 의존성 변경 적용
- testcontainers와 JPA별 테스트 의존성 제거

### 2단계 — 속성 및 구성

- `src/main/resources/application-cosmos.properties` 생성:

  ```properties
  azure.cosmos.uri=${COSMOS_URI:https://localhost:8081}
  azure.cosmos.database=${COSMOS_DATABASE:petclinic}
  azure.cosmos.populate-query-metrics=false
  azure.cosmos.enable-multiple-write-locations=false
  ```

- `src/main/resources/application.properties` 업데이트:

  ```properties
  spring.profiles.active=cosmos
  ```

### 3단계 — Azure Identity를 사용한 구성 클래스

- `src/main/java/<rootpkg>/config/CosmosConfiguration.java` 생성:

  ```java
  @Configuration
  @EnableCosmosRepositories(basePackages = "<rootpkg>")
  public class CosmosConfiguration extends AbstractCosmosConfiguration {

    @Value("${azure.cosmos.uri}")
    private String uri;

    @Value("${azure.cosmos.database}")
    private String dbName;

    @Bean
    public CosmosClientBuilder getCosmosClientBuilder() {
      return new CosmosClientBuilder().endpoint(uri).credential(new DefaultAzureCredentialBuilder().build());
    }

    @Override
    protected String getDatabaseName() {
      return dbName;
    }

    @Bean
    public CosmosConfig cosmosConfig() {
      return CosmosConfig.builder().enableQueryMetrics(false).build();
    }
  }
  ```

- **중요**: 프로덕션 보안을 위해 키 기반 인증 대신 `DefaultAzureCredentialBuilder().build()` 사용

### 4단계 — 엔티티 변환

- JPA 어노테이션이 있는 모든 클래스를 대상으로 함 (`@Entity`, `@MappedSuperclass`, `@Embeddable`)
- **기본 엔티티 변경사항**:
  - `id` 필드 타입을 `Integer`에서 `String`으로 변경
  - `@Id`와 `@GeneratedValue` 어노테이션 추가
  - `@PartitionKey` 필드 추가 (일반적으로 `String partitionKey`)
  - 모든 `jakarta.persistence` 임포트 제거
- **중요 - Cosmos DB 직렬화 요구사항**:
  - **Cosmos DB에 지속되어야 하는 필드에서 모든 `@JsonIgnore` 어노테이션 제거**
  - **인증 엔티티(User, Authority)는 완전히 직렬화 가능해야 함** - password, authorities, 기타 지속 필드에 `@JsonIgnore` 없음
  - **데이터를 여전히 지속하면서 JSON 필드 이름을 제어해야 할 때 `@JsonIgnore` 대신 `@JsonProperty` 사용**
  - **일반적인 인증 직렬화 오류**: `Cannot pass null or empty values to constructor`는 보통 `@JsonIgnore`가 필수 필드 직렬화를 차단한다는 의미
- **엔티티별 변경사항**:
  - `@Entity`를 `@Container(containerName = "<복수-엔티티-이름>")`로 교체
  - `@Table`, `@Column`, `@JoinColumn` 등 제거
  - 관계 어노테이션 제거 (`@OneToMany`, `@ManyToOne`, `@ManyToMany`)
  - 관계의 경우:
    - 일대다에 컬렉션 임베드 (예: Owner의 `List<Pet> pets`)
    - 다대일에 참조 ID 사용 (예: Pet의 `String ownerId`)
    - **복잡한 관계의 경우**: ID를 저장하되 템플릿용 임시 속성 추가
  - 파티션 키를 설정하는 생성자 추가: `setPartitionKey("entityType")`

### 5단계 — 리포지토리 변환

- 모든 리포지토리 인터페이스 변경:
  - 변경 전: `extends JpaRepository<Entity, Integer>`
  - 변경 후: `extends CosmosRepository<Entity, String>`
- **쿼리 메서드 업데이트**:
  - 사용자 정의 쿼리에서 페이지네이션 매개변수 제거
  - `Page<Entity> findByX(String param, Pageable pageable)`를 `List<Entity> findByX(String param)`로 변경
  - Cosmos SQL 구문을 사용하도록 `@Query` 어노테이션 업데이트
  - **사용자 정의 메서드 이름 교체**: `findPetTypes()` → `findAllOrderByName()`
  - **컨트롤러와 포매터에서 변경된 메서드 이름에 대한 모든 참조 업데이트**

### 6단계 — 관계 관리와 템플릿 호환성을 위한 서비스 레이어 생성

- **중요**: Cosmos 문서 저장소와 기존 템플릿 기대치를 연결하는 서비스 클래스 생성
- **목적**: 관계 채우기 처리 및 템플릿 호환성 유지
- **관계가 있는 각 엔티티에 대한 서비스 패턴**:

  ```java
  @Service
  public class EntityService {

    private final EntityRepository entityRepository;
    private final RelatedRepository relatedRepository;

    public EntityService(EntityRepository entityRepository, RelatedRepository relatedRepository) {
      this.entityRepository = entityRepository;
      this.relatedRepository = relatedRepository;
    }

    public List<Entity> findAll() {
      List<Entity> entities = entityRepository.findAll();
      entities.forEach(this::populateRelationships);
      return entities;
    }

    public Optional<Entity> findById(String id) {
      Optional<Entity> entityOpt = entityRepository.findById(id);
      if (entityOpt.isPresent()) {
        Entity entity = entityOpt.get();
        populateRelationships(entity);
        return Optional.of(entity);
      }
      return Optional.empty();
    }

    private void populateRelationships(Entity entity) {
      if (entity.getRelatedIds() != null && !entity.getRelatedIds().isEmpty()) {
        List<Related> related = entity
          .getRelatedIds()
          .stream()
          .map(relatedRepository::findById)
          .filter(Optional::isPresent)
          .map(Optional::get)
          .collect(Collectors.toList());
        // 템플릿 액세스를 위한 임시 속성 설정
        entity.setRelated(related);
      }
    }
  }
  ```

### 7단계 — 테스트 파일 변환 (중요 섹션)

**이 단계는 종종 간과되지만 성공적인 변환에 필수적입니다**

#### A. **컴파일 확인 전략**

- **각 주요 변경 후 `mvn test-compile`을 실행하여 문제를 조기에 발견**
- **진행하기 전에 컴파일 오류를 체계적으로 수정**
- **IDE에 의존하지 말고 - Maven 컴파일이 모든 문제를 드러냄**

#### B. **모든 테스트 파일을 체계적으로 검색하고 업데이트**

**검색 도구를 사용하여 모든 발생을 찾고 업데이트:**

- 검색: `setId\(\d+\)` → 교체: `setId("test-id-X")`
- 검색: `findById\(\d+\)` → 교체: `findById("test-id-X")`
- 검색: `\.findPetTypes\(\)` → 교체: `.findAllOrderByName()`
- 검색: `\.findByLastNameStartingWith\(.*,.*Pageable` → 페이지네이션 매개변수 제거

#### C. 테스트 어노테이션과 임포트 업데이트

- `@DataJpaTest`를 `@SpringBootTest` 또는 적절한 슬라이스 테스트로 교체
- `@AutoConfigureTestDatabase` 어노테이션 제거
- 테스트에서 `@Transactional` 제거 (단일 파티션 작업이 아닌 경우)
- `org.springframework.orm` 패키지의 임포트 제거

### 8단계 — 런타임 테스팅 및 템플릿 호환성

#### **중요**: 컴파일 성공 후 실행 중인 애플리케이션 테스트

- **애플리케이션 시작**: `mvn spring-boot:run`
- **웹 인터페이스의 모든 페이지를 탐색**하여 런타임 오류 식별
- **변환 후 일반적인 런타임 문제**:
  - 더 이상 존재하지 않는 속성에 액세스하려는 템플릿 (예: `vet.specialties`)
  - 임시 관계 속성을 채우지 않는 서비스 레이어
  - 관계 로딩에 서비스 레이어를 사용하지 않는 컨트롤러

#### **템플릿 호환성 수정**

- **템플릿이 관계 속성에 액세스하는 경우** (예: `entity.relatedObjects`):
  - 적절한 getter/setter가 있는 엔티티에 임시 속성이 존재하는지 확인
  - 서비스 레이어가 이러한 임시 속성을 채우는지 확인
  - ID 목록 대신 임시 목록을 사용하도록 `getNrOfXXX()` 메서드 업데이트
- **로그에서 SpEL(Spring Expression Language) 오류 확인**:
  - `Property or field 'xxx' cannot be found` → 누락된 임시 속성 추가
  - `EL1008E` 오류 → 서비스 레이어가 관계를 채우지 않음

### 9단계 — 검증 체크리스트

변환 후 확인사항:

- [ ] **메인 애플리케이션 컴파일**: `mvn compile` 성공
- [ ] **모든 테스트 파일 컴파일**: `mvn test-compile` 성공
- [ ] **컴파일 오류 없음**: 모든 단일 컴파일 오류 해결
- [ ] **애플리케이션 성공적으로 시작**: 오류 없이 `mvn spring-boot:run`
- [ ] **모든 웹 페이지 로드**: 런타임 오류 없이 모든 애플리케이션 페이지 탐색
- [ ] **서비스 레이어가 관계 채움**: 임시 속성이 올바르게 설정됨
- [ ] **모든 템플릿 페이지가 오류 없이 렌더링**: 전체 애플리케이션 탐색
- [ ] **관계 데이터가 올바르게 표시**: 목록, 개수, 관련 객체가 제대로 표시됨
- [ ] **로그에 SpEL 템플릿 오류 없음**: 탐색 중 애플리케이션 로그 확인
- [ ] **임시 속성이 @JsonIgnore로 어노테이션됨**: JSON 직렬화 문제 방지
- [ ] **서비스 레이어가 일관되게 사용됨**: 템플릿 렌더링을 위한 컨트롤러에서 직접 리포지토리 액세스 없음
