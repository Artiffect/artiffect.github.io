---
title: JPA를 쓰는 이유
pubDatetime: 2026-11-30T16:00:00+09:00
description: SQL을 직접 쓰는 개발 방식의 문제와 객체·관계형 데이터베이스 사이의 패러다임 불일치, JPA가 이를 줄이는 방식과 Hibernate·Spring Data JPA와의 관계, 쓸 때 주의할 점을 정리합니다.
category: jpa
tags:
  - jpa
  - hibernate
  - spring-data-jpa
thumbnail: ./assets/why-jpa/thumb.svg
draft: false
---

지난 글에서는 `@Transactional` 메서드끼리 트랜잭션이 어떻게 이어지는지 봤습니다. 영속성 컨텍스트와 트랜잭션 전파 모두 JPA를 쓴다는 전제로 다뤘는데, 이번에는 한 걸음 물러나 SQL을 직접 쓰는 대신 JPA를 쓰는 이유를 보겠습니다.

## SQL을 직접 쓰는 코드

회원 한 명을 조회하는 코드를 `JdbcTemplate`으로 쓰면 이렇습니다.

```java file="MemberDao.java"
public Member findById(Long id) {
    String sql = "SELECT id, name, email FROM member WHERE id = ?";
    return jdbcTemplate.queryForObject(sql, (rs, rowNum) -> new Member(
            rs.getLong("id"),
            rs.getString("name"),
            rs.getString("email")), id);
}
```

커넥션을 얻고 닫는 코드는 `JdbcTemplate`이 맡아 주지만 SQL과 조회 결과를 객체에 옮겨 담는 코드는 그대로 남습니다. 저장, 수정, 삭제, 목록 조회도 테이블마다 비슷한 모양으로 다시 씁니다. 테이블이 20개면 거의 같은 CRUD 코드를 20벌 쓰게 됩니다.

필드를 하나 추가할 때 문제가 더 잘 드러납니다. 회원에 전화번호 `phone`을 넣으려면 `Member` 클래스에 필드를 만들고, INSERT와 UPDATE에 컬럼을 넣고, 이 테이블을 읽는 SELECT마다 컬럼을 추가하고, 매핑 코드에 `rs.getString("phone")`을 넣어야 합니다. 목록 조회 SELECT 한 곳을 빠뜨려도 컴파일은 되고, 목록 화면에서만 전화번호가 `null`로 나옵니다.

![phone 필드 하나를 추가할 때 SQL을 직접 쓰면 클래스, INSERT, UPDATE, SELECT 여러 곳, 매핑 코드를 모두 고쳐야 하고 한 곳을 빠뜨리면 null이 조회되지만, JPA에서는 엔티티에 필드만 추가하면 만들어지는 SQL에 컬럼이 함께 들어가는 비교](./assets/why-jpa/field-change.svg)

이런 코드가 쌓이면 비즈니스 로직보다 SQL과 매핑 코드를 맞추는 데 시간이 더 듭니다. 객체를 공들여 설계해도 실제로 쓸 수 있는 필드는 SQL이 어떤 컬럼을 가져오느냐에 따라 정해집니다.

## 객체와 테이블의 차이

반복 코드보다 근본적인 문제는 객체와 관계형 데이터베이스가 데이터를 표현하는 방식이 다르다는 점입니다. 이 차이를 패러다임 불일치라고 부릅니다.

### 상속

상품을 `Item`으로 두고 `Album`, `Book`, `Movie`가 상속하는 구조는 자바에서 흔합니다. 테이블에는 상속이 없어서 보통 공통 컬럼을 담은 `ITEM` 테이블과 `ALBUM`, `BOOK`, `MOVIE` 테이블을 따로 만들고 같은 ID로 잇습니다. 앨범 하나를 저장하려면 INSERT를 두 번 해야 하고, 조회하려면 두 테이블을 조인한 뒤 결과를 `Album` 객체로 조립해야 합니다. 여러 종류가 섞인 상품 목록을 읽을 때는 행마다 어떤 하위 클래스로 만들지 판단하는 코드도 필요합니다.

### 연관관계

객체는 참조로 다른 객체를 가리킵니다. `Member`에 `Team` 필드가 있으면 `member.getTeam()`으로 팀에 갈 수 있지만, `Team`에 회원 목록 필드가 없으면 팀에서 회원으로는 가지 못합니다. 테이블은 외래 키로 관계를 맺습니다. `MEMBER.TEAM_ID` 하나만 있으면 회원에서 팀으로도, 팀에서 회원으로도 조인할 수 있습니다.

![객체는 Member의 team 필드가 Team을 참조해 한 방향으로만 갈 수 있고, 테이블은 MEMBER의 TEAM_ID 외래 키로 TEAM과 조인해 양쪽 어디서든 오갈 수 있는 차이](./assets/why-jpa/reference-vs-fk.svg)

SQL로 매핑할 때는 이 차이를 매번 손으로 메웁니다. 조회 결과의 `TEAM_ID`로 `Team`을 찾아 `member.setTeam()`에 넣고, 저장할 때는 `member.getTeam().getId()`를 꺼내 INSERT에 넣습니다. 이 작업이 번거로워서 객체에 `Team team` 대신 `Long teamId`를 두기도 하는데, 그러면 객체가 테이블 모양을 그대로 따라가게 됩니다.

### 객체 그래프 탐색

객체는 `member.getTeam().getName()`이나 `order.getDelivery().getAddress()`처럼 참조를 따라 자유롭게 이동할 수 있어야 합니다. SQL을 직접 쓰면 어디까지 갈 수 있는지가 처음 실행한 SQL에서 정해집니다. `memberDao.findById()`가 `MEMBER`만 조회했다면 `getTeam()`은 `null`입니다. DAO 안의 SQL을 열어 보기 전에는 돌려받은 객체를 어디까지 믿고 써도 되는지 알 수 없고, 이를 피하려고 `findMemberWithTeam()`, `findMemberWithTeamAndOrders()` 같은 조회 메서드가 계속 늘어납니다.

### 같은 행을 두 번 조회할 때

```java file="MemberService.java"
Member a = memberDao.findById(1L);
Member b = memberDao.findById(1L);
// a == b → false
```

같은 행을 읽었지만 조회할 때마다 `new Member()`로 객체를 새로 만들기 때문에 두 객체는 서로 다른 인스턴스입니다. 자바 컬렉션에서 같은 키로 두 번 꺼내면 같은 객체가 나오는 것과 다릅니다. 한쪽에서 바꾼 값이 다른 쪽에는 보이지 않으니, 한 요청 안에서 같은 회원을 여러 곳에서 다루면 어느 객체가 최신인지 따져야 합니다.

## JPA가 대신하는 일

JPA에서는 객체와 테이블의 관계를 매핑 정보로 한 번 적어 둡니다. SQL을 만들고 결과를 객체로 옮기는 일은 JPA가 이 정보를 보고 처리합니다.

```java file="Member.java"
@Entity
public class Member {
    @Id @GeneratedValue
    private Long id;
    private String name;
    private String email;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "team_id")
    private Team team;
}
```

`em.find(Member.class, 1L)`을 부르면 이 매핑을 보고 SELECT를 만들어 실행한 뒤 `Member` 객체를 돌려줍니다. `phone` 필드를 추가하면 테이블에 컬럼을 만드는 일은 남지만, JPA가 만드는 INSERT, SELECT, UPDATE에는 컬럼이 저절로 들어갑니다. 연관관계는 `team` 필드에 `Team` 객체를 넣어 두면 저장할 때 그 ID를 `TEAM_ID`에 씁니다. 상속은 부모 클래스에 `@Inheritance(strategy = InheritanceType.JOINED)`를 붙이면 INSERT 두 번과 조회할 때의 조인을 JPA가 처리합니다.

나머지 차이는 앞의 글에서 본 영속성 컨텍스트가 줄여 줍니다. 같은 트랜잭션 안에서 같은 ID로 조회하면 1차 캐시에 있던 인스턴스를 그대로 돌려주므로 위의 `a == b`가 `true`가 됩니다. 지연 로딩 덕분에 `member.getTeam().getName()`처럼 탐색하면 팀을 실제로 쓰는 시점에 SELECT가 나갑니다. 값을 바꾸면 변경 감지가 UPDATE를 만들고, 쓰기 지연으로 모아 둔 SQL은 커밋할 때 flush로 한꺼번에 보냅니다.

## JPA, Hibernate, Spring Data JPA

JPA(Java Persistence API)는 자바 ORM 기술의 표준 명세입니다. `EntityManager` 같은 인터페이스와 `@Entity`, `@Id` 같은 애너테이션, JPQL 문법을 정해 둘 뿐 실제로 동작하는 코드는 들어 있지 않습니다. Jakarta EE로 넘어가면서 이름이 Jakarta Persistence로 바뀌었고, 3.0부터 패키지가 `javax.persistence`에서 `jakarta.persistence`로 옮겨졌습니다. 스프링 부트 3는 `jakarta.persistence`를 씁니다.

이 명세를 구현한 라이브러리가 Hibernate입니다. EclipseLink 같은 다른 구현체도 있지만, 스프링 부트에서 `spring-boot-starter-data-jpa`를 추가하면 Hibernate가 함께 들어옵니다. 코드는 JPA 인터페이스에 맞춰 쓰고, SQL을 만들어 실행하는 일은 Hibernate가 합니다.

Spring Data JPA는 JPA 위에 스프링이 얹은 추상화입니다. `JpaRepository<Member, Long>`을 상속한 인터페이스만 선언하면 스프링이 구현 객체를 만들어 주고, 그 객체가 안에서 `EntityManager`의 `persist()`, `find()` 같은 메서드를 부릅니다. `findByEmail(String email)`처럼 정해진 규칙으로 메서드 이름을 지으면 그에 맞는 쿼리도 만들어 줍니다. 그래서 `memberRepository.findById(1L)` 한 줄은 Spring Data JPA, JPA 인터페이스, Hibernate, JDBC를 차례로 거쳐 데이터베이스에 닿습니다.

## 데이터베이스 방언

SQL에는 표준이 있지만 데이터베이스마다 문법이 조금씩 다릅니다. 페이징은 MySQL에서 `LIMIT`으로 쓰고, 오라클에서는 버전에 따라 `ROWNUM`이나 `OFFSET ... FETCH`로 씁니다. 가변 길이 문자열 타입도 MySQL은 `VARCHAR`를 쓰고 오라클은 보통 `VARCHAR2`를 씁니다. SQL을 직접 쓰면 데이터베이스를 바꿀 때 이런 SQL을 모두 찾아 고쳐야 합니다.

Hibernate는 데이터베이스마다 다른 부분을 방언(Dialect) 클래스로 나눠 둡니다. `MySQLDialect`, `PostgreSQLDialect`, `OracleDialect` 같은 클래스가 있고, 같은 JPQL이라도 쓰고 있는 데이터베이스의 방언에 맞춰 SQL을 만듭니다. 방언을 따로 설정하지 않으면 JDBC 연결에서 데이터베이스 종류와 버전을 읽어 알맞은 방언을 고릅니다.

![Spring Data JPA가 JPA 표준 인터페이스를 부르고, 구현체인 Hibernate가 방언에 맞춰 MySQL에는 LIMIT, 오라클에는 OFFSET FETCH 구문으로 SQL을 만들어 JDBC로 실행하는 계층 구조](./assets/why-jpa/layers.svg)

방언이 바꿔 주는 것은 JPA가 만드는 SQL뿐입니다. 네이티브 쿼리나 특정 데이터베이스에만 있는 함수를 쓴 곳은 직접 고쳐야 합니다. 벤더를 바꾸기 쉬워진다는 말은 그런 코드가 적을 때 성립합니다.

## 단점과 주의점

JPA는 배울 것이 많습니다. 영속성 컨텍스트, flush 시점, 지연 로딩, 트랜잭션 범위를 모르고 쓰면 `save()`를 부르지 않았는데 UPDATE가 나가거나, 트랜잭션이 끝난 뒤 연관 엔티티에 접근하다 `LazyInitializationException`을 만나게 됩니다. SQL을 몰라도 된다는 뜻도 아닙니다. JPA가 만든 SQL이 적절한지 판단하려면 결국 SQL과 인덱스를 알아야 합니다.

모든 쿼리를 JPA로 풀 필요는 없습니다. 여러 테이블을 조인해 그룹별로 집계하는 통계 쿼리는 엔티티 단위로 다루는 JPA와 잘 맞지 않습니다. 단순한 조회는 JPQL로 쓰고, 검색 조건이 입력에 따라 바뀌는 동적 쿼리는 QueryDSL로 씁니다. 윈도 함수처럼 데이터베이스 기능에 기대는 쿼리는 네이티브 쿼리나 `JdbcTemplate`, MyBatis로 처리합니다. 한 프로젝트 안에서 JPA와 이런 도구를 섞어 쓰는 경우가 많습니다.

JPA가 만드는 SQL은 로그로 꼭 확인해야 합니다. 코드 한 줄이 SQL 여러 개가 되기도 하고, 예상과 다른 시점에 나가기도 합니다. 스프링 부트에서는 `spring.jpa.show-sql=true`로 SQL을 출력할 수 있지만 표준 출력으로 찍히므로 `logging.level.org.hibernate.SQL=debug`로 로거를 통해 남기는 편이 낫습니다. 회원 목록을 한 번 조회했는데 회원마다 팀을 조회하는 SELECT가 따로 나가는 N+1 문제도 이렇게 로그를 봐야 잡힙니다.

## 정리

SQL을 직접 쓰면 테이블마다 비슷한 CRUD와 매핑 코드를 반복하고, 필드 하나를 추가할 때도 여러 SQL을 함께 고쳐야 합니다. 그 밑에는 상속, 참조와 외래 키, 객체 그래프 탐색, 동일성처럼 객체와 테이블이 데이터를 다루는 방식의 차이가 있습니다. JPA는 엔티티 매핑으로 SQL 생성과 객체 변환을 맡고, 영속성 컨텍스트로 동일성 보장과 지연 로딩, 변경 감지를 제공하며, 방언으로 데이터베이스마다 다른 SQL을 맞춥니다. JPA는 명세이고 Hibernate가 이를 구현하며, Spring Data JPA는 그 위에서 리포지토리 코드를 줄여 줍니다. 대신 동작 방식을 알고 써야 하고, 복잡한 쿼리는 다른 도구와 함께 쓰며, 만들어진 SQL은 직접 확인해야 합니다.

다음 글에서는 JPA를 쓸 때 자주 만나는 N+1 문제를 보겠습니다.
