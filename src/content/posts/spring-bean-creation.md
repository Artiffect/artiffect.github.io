---
title: 스프링 빈의 생성 과정과 생명주기
pubDatetime: 2026-11-30T15:00:00+09:00
description: 스프링 컨테이너가 빈 정의를 등록하고 객체를 만들어 주입하고 초기화한 뒤, 종료할 때 소멸 콜백을 부르기까지의 순서와 각 단계에서 할 수 있는 일을 정리합니다.
category: spring
tags:
  - spring
  - bean
  - lifecycle
thumbnail: ./assets/spring-bean-creation/thumb.svg
draft: false
---

지난 글에서 빈을 등록하는 방법과 빈이 기본으로 싱글톤이라는 점을 정리했습니다. 이번에는 등록한 빈이 실제 객체가 되기까지 컨테이너 안에서 어떤 순서로 일이 일어나는지 보겠습니다. 객체를 만들고 의존성을 넣고 초기화하는 단계, 컨테이너가 끝날 때 정리하는 단계까지 따라갑니다.

## 전체 흐름

컨테이너가 시작되면 두 단계를 거칩니다. 처음에는 객체를 하나도 만들지 않고 빈 정의(`BeanDefinition`)만 모읍니다. 정의가 다 모이면 그때부터 빈마다 객체를 만들고 의존성을 넣고 초기화합니다. 이렇게 만든 빈은 애플리케이션이 도는 동안 쓰이다가, 컨테이너가 닫힐 때 소멸 콜백을 받고 정리됩니다.

![컨테이너가 시작되면 빈 정의 등록과 BeanFactoryPostProcessor를 거친 뒤, 빈마다 생성자 호출, 의존관계 주입, Aware 콜백, BeanPostProcessor 초기화 전 처리, 초기화 콜백, BeanPostProcessor 초기화 후 처리를 차례로 거쳐 사용되고, 컨테이너가 종료될 때 소멸 콜백이 호출되는 순서](./assets/spring-bean-creation/lifecycle-flow.svg)

## 빈 정의와 BeanFactoryPostProcessor

지난 글에서 본 것처럼 컨테이너는 `@Configuration` 클래스의 `@Bean` 메서드와 컴포넌트 스캔으로 찾은 클래스를 모두 `BeanDefinition`으로 바꿔 둡니다. 정의가 모이면 객체를 만들기 전에 `BeanFactoryPostProcessor`가 불립니다.

`BeanFactoryPostProcessor`는 빈 정의를 읽고 고칠 수 있는 확장 지점입니다. 예를 들어 `PropertySourcesPlaceholderConfigurer`는 빈 정의에 들어 있는 `${db.url}` 같은 자리표시자를 실제 설정값으로 바꿉니다. `@Configuration` 클래스를 읽어 빈 정의를 등록하는 일도 `ConfigurationClassPostProcessor`라는 `BeanFactoryPostProcessor`가 합니다. 이 단계에는 아직 빈 객체가 없으니 정의만 다룰 수 있습니다. 객체를 다루는 확장 지점은 뒤에 나오는 `BeanPostProcessor`입니다.

## 객체 생성과 의존관계 주입

정의가 준비되면 컨테이너는 빈마다 객체를 만듭니다. `@Component` 클래스라면 생성자를 호출하고, `@Bean`으로 등록했다면 그 메서드를 호출합니다. 객체가 생긴 다음 필드 주입이나 setter 주입으로 받는 의존성을 채웁니다.

생성자 주입이면 이 두 단계가 한 번에 끝납니다. `OrderService`가 생성자로 `DiscountPolicy`를 받는다면 컨테이너는 `discountPolicy` 빈을 먼저 만들고, 그 객체를 넘기면서 `OrderService`의 생성자를 호출합니다. 객체가 생기는 순간 의존성도 들어 있습니다.

필드 주입은 다릅니다. 컨테이너는 기본 생성자로 객체를 먼저 만들고, 그다음에 `@Autowired`가 붙은 필드에 값을 넣습니다. 그래서 생성자 안에서 그 필드를 쓰면 아직 `null`이라 `NullPointerException`이 납니다.

![생성자 주입은 discountPolicy 빈을 먼저 만든 뒤 생성자에 넘겨 생성과 주입이 한 번에 끝나고, 필드 주입은 객체를 먼저 만든 뒤 필드를 채우므로 생성자 안에서는 필드가 null인 모습](./assets/spring-bean-creation/injection-timing.svg)

생성자 주입끼리 서로를 필요로 하면, 예를 들어 A의 생성자가 B를 받고 B의 생성자가 A를 받으면 둘 다 먼저 만들 수 없어서 애플리케이션이 시작되지 않습니다. Spring Boot는 2.6부터 필드나 setter 주입으로 생긴 순환 참조도 기본으로 막습니다.

## Aware 콜백과 BeanPostProcessor

주입이 끝나면 빈이 `Aware` 인터페이스를 구현했는지 확인하고 해당 메서드를 불러 줍니다. `BeanNameAware`를 구현한 빈은 `setBeanName()`으로 자기 빈 이름을 받고, `ApplicationContextAware`를 구현한 빈은 `setApplicationContext()`로 컨테이너 자체를 받습니다. `ApplicationContextAware`처럼 컨테이너 기능을 넘겨주는 일부 Aware는 다음 단계의 `BeanPostProcessor`가 불러 주는데, 초기화 콜백보다 먼저 불린다는 점은 같습니다. 애플리케이션 코드에서 쓸 일은 드물고 주로 프레임워크나 라이브러리 코드에서 씁니다.

그다음은 `BeanPostProcessor` 차례입니다. `BeanPostProcessor`는 컨테이너가 만든 빈 객체를 초기화 전후에 한 번씩 받아서 손보거나 다른 객체로 바꿔 돌려줄 수 있습니다. 초기화 전에는 `postProcessBeforeInitialization()`, 초기화 후에는 `postProcessAfterInitialization()`이 불립니다. 다른 빈이 만들어지는 과정에 끼어들어야 하므로 `BeanPostProcessor`는 일반 빈보다 먼저 만들어집니다.

## 초기화 콜백

초기화 콜백은 의존성 주입까지 모두 끝난 뒤에 할 일을 넣는 자리입니다. 세 가지 방법이 있고, 한 빈에 모두 걸면 출력에 붙인 번호 순서로 불립니다.

```java file="ProductCache.java"
public class ProductCache implements InitializingBean {
    @PostConstruct
    void postConstruct() { System.out.println("1. @PostConstruct"); }

    @Override
    public void afterPropertiesSet() { System.out.println("2. afterPropertiesSet"); }

    void init() { System.out.println("3. initMethod"); }
}
```

```java file="CacheConfig.java"
@Configuration
public class CacheConfig {
    @Bean(initMethod = "init")
    public ProductCache productCache() {
        return new ProductCache();
    }
}
```

`@PostConstruct`는 Spring Boot 3부터 `jakarta.annotation` 패키지의 애너테이션을 씁니다. 스프링 인터페이스에 묶이지 않아서 직접 만든 클래스에는 보통 이 방법을 씁니다. 실제로 `@PostConstruct` 메서드를 불러 주는 것은 `CommonAnnotationBeanPostProcessor`이고, 초기화 전 처리 단계에서 실행됩니다. `InitializingBean`은 클래스가 스프링 인터페이스를 구현해야 해서 요즘은 잘 쓰지 않습니다. 소스를 고칠 수 없는 라이브러리 클래스라면 `@Bean(initMethod = "init")`처럼 메서드 이름을 지정합니다.

DB에서 상품 목록을 읽어 캐시를 채우는 것처럼 무거운 작업은 생성자 대신 초기화 콜백에 둡니다. 생성자가 실행될 때는 필드나 setter로 받는 의존성이 아직 비어 있을 수 있고, 초기화 콜백은 모든 주입과 Aware 콜백이 끝난 뒤에 불린다는 보장이 있습니다. 생성자에서는 객체를 만드는 일만 하면 테스트에서 `new`로 객체를 만들 때 DB에 붙을 필요도 없습니다.

## AOP 프록시가 만들어지는 시점

`@Transactional`이나 `@Aspect`로 부가 기능을 붙인 빈은 `postProcessAfterInitialization()` 단계에서 프록시로 바뀝니다. 자동 프록시 생성기라는 `BeanPostProcessor`가 초기화를 마친 원본 객체를 받아, 그 객체를 감싼 프록시를 만들어 대신 돌려줍니다. 컨테이너에 등록되고 다른 빈에 주입되는 것은 이 프록시입니다.

![OrderService 원본 객체가 초기화 콜백까지 마친 뒤 postProcessAfterInitialization에서 프록시로 감싸지고, 컨테이너에 등록되어 OrderController에 주입되는 것은 프록시이며 @PostConstruct는 프록시가 생기기 전 원본 객체에서 실행되는 모습](./assets/spring-bean-creation/proxy-timing.svg)

그래서 `@PostConstruct` 메서드 안에서 같은 클래스의 `@Transactional` 메서드를 불러도 트랜잭션이 걸리지 않습니다. 그 시점에는 프록시가 아직 없고, `this`는 원본 객체이기 때문입니다.

## 소멸 콜백

컨테이너가 닫히면 싱글톤 빈의 소멸 콜백이 불립니다. Spring Boot는 JVM 종료 훅을 등록해 두므로 애플리케이션을 정상 종료하면 컨테이너도 닫힙니다. 소멸 콜백도 세 가지이고 `@PreDestroy`, `DisposableBean.destroy()`, `@Bean(destroyMethod = "...")` 순서로 불립니다.

`@Bean`으로 등록한 빈은 `destroyMethod`를 적지 않아도 `close()`나 `shutdown()`이라는 public 메서드가 있으면 그 메서드를 소멸 메서드로 추론해 불러 줍니다. `HikariDataSource`를 `@Bean`으로 등록하면 종료할 때 `close()`가 불려 커넥션 풀이 닫히는 이유입니다. 다른 빈이 의존하는 빈은 의존하는 쪽이 먼저 정리된 뒤에 정리됩니다.

## 싱글톤 빈의 생성 시점

싱글톤 빈은 컨테이너가 시작될 때 미리 만들어집니다. 처음 요청이 들어올 때 만드는 게 아니어서 주입할 빈이 없거나 초기화 콜백에서 예외가 나면 애플리케이션이 아예 뜨지 않습니다. 설정 실수를 운영 중이 아닌 시작 시점에 알 수 있습니다. `@Lazy`를 붙이면 그 빈은 처음 주입되거나 조회될 때 만들어집니다.

## 정리

컨테이너는 시작할 때 빈 정의부터 모으고, `BeanFactoryPostProcessor`가 정의를 고칠 기회를 가집니다. 그다음 빈마다 생성자 호출, 의존관계 주입, Aware 콜백, `BeanPostProcessor`의 초기화 전 처리, 초기화 콜백, 초기화 후 처리를 거칩니다. 생성자 주입이면 생성과 주입이 한 번에 일어나고, AOP 프록시는 마지막 초기화 후 처리에서 만들어집니다. 무거운 초기화는 주입이 다 끝난 뒤 불리는 `@PostConstruct`에 두고, 정리 작업은 `@PreDestroy`나 `destroyMethod`에 둡니다. 싱글톤 빈은 이 과정을 컨테이너 시작 때 모두 마칩니다.

다음 글에서는 빈 스코프(Bean Scope)를 보겠습니다.
