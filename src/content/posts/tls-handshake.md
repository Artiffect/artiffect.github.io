---
title: TLS(SSL) handshake
pubDatetime: 2026-11-30T09:00:00+09:00
description: HTTPS 연결을 시작할 때 TLS 1.2와 1.3이 주고받는 메시지, 인증서 검증, RSA와 ECDHE 키 교환과 전방 비밀성, 세션 키로 대칭키 암호화를 하는 이유를 정리합니다.
category: network
tags:
  - network
  - tls
  - https
thumbnail: ./assets/tls-handshake/thumb.svg
draft: false
---

지난 글에서 HTTPS는 HTTP와 TCP 사이에 TLS를 넣어 데이터를 암호화하고 인증서로 서버를 확인한다고 했습니다. 그러려면 데이터를 보내기 전에 브라우저와 서버가 쓸 암호 방식을 정하고 같은 세션 키를 나눠 가져야 합니다. 서버가 진짜인지도 이때 확인합니다. TCP 연결이 맺어지자마자 이 일을 하는 과정이 TLS handshake입니다. 이번에는 TLS 1.2의 메시지 흐름을 따라가 보고, TLS 1.3에서 무엇이 줄었는지 보겠습니다.

## SSL과 TLS

SSL은 넷스케이프가 1990년대 중반에 만든 프로토콜입니다. SSL 3.0 다음 버전을 IETF가 표준으로 정리하면서 1999년에 이름이 TLS 1.0으로 바뀌었고, 그 뒤로 1.1, 1.2(2008년), 1.3(2018년)이 나왔습니다. SSL은 2015년까지, TLS 1.0과 1.1은 2021년에 표준 문서로 폐기되어 지금은 TLS 1.2와 1.3을 씁니다. OpenSSL이나 Java의 `SSLContext`처럼 이름에 SSL이 남아 있어도 다루는 것은 TLS이고, SSL handshake라고 부르는 것도 TLS handshake입니다.

## TLS 1.2 handshake

TLS 1.2의 전체 handshake는 메시지 묶음을 네 번 주고받습니다. 키 교환은 지금 가장 많이 쓰는 ECDHE로 놓고 보겠습니다.

![TCP handshake 뒤 클라이언트가 ClientHello를 보내고, 서버가 ServerHello·Certificate·ServerKeyExchange·ServerHelloDone을 한 번에 보내고, 클라이언트가 ClientKeyExchange·ChangeCipherSpec·Finished를, 서버가 ChangeCipherSpec·Finished를 보낸 뒤에야 HTTP 요청이 나가서 TLS에 왕복 2번이 드는 흐름](./assets/tls-handshake/tls12-handshake.svg)

1. **ClientHello:** 클라이언트가 지원하는 TLS 버전과 32바이트 난수(client random), 쓸 수 있는 암호 스위트 목록을 보냅니다. 암호 스위트는 알고리즘 조합에 붙인 이름입니다. `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`은 ECDHE로 키를 정하고 RSA 인증서로 서버를 확인하고 AES-128-GCM으로 암호화한다는 뜻입니다. 접속할 도메인 이름(SNI)도 여기에 담깁니다.
2. **ServerHello부터 ServerHelloDone까지:** 서버는 목록에서 암호 스위트 하나를 골라 자기 난수(server random)와 함께 ServerHello로 알립니다. 이어서 Certificate로 서버 인증서와 중간 CA 인증서를 보내고, ServerKeyExchange로 이번 연결에 쓸 ECDHE 공개값을 보냅니다. 이 공개값에는 서버 개인키로 만든 서명이 붙습니다. ServerHelloDone은 서버 쪽 메시지가 끝났다는 표시입니다.
3. **ClientKeyExchange, ChangeCipherSpec, Finished:** 클라이언트는 인증서를 검증한 뒤 자기 ECDHE 공개값을 ClientKeyExchange로 보냅니다. 이제 양쪽은 같은 비밀 값(pre-master secret)을 계산할 수 있고, 여기에 두 난수를 섞어 master secret을 만든 다음 세션 키를 뽑아냅니다. ChangeCipherSpec은 지금부터 이 키로 암호화해서 보낸다는 신호입니다. 처음으로 암호화되어 나가는 메시지가 Finished이고, 지금까지 주고받은 handshake 메시지 전체의 해시로 만든 값이 들어 있습니다.
4. **서버의 ChangeCipherSpec, Finished:** 서버도 Finished를 보내고, 양쪽이 상대의 Finished를 검증하면 handshake가 끝납니다. 누군가 중간에서 ClientHello의 암호 스위트 목록을 약한 것만 남도록 고쳤다면 양쪽이 본 메시지가 달라서 여기서 검증이 실패합니다.

### 왕복 횟수

클라이언트는 서버의 Finished를 받은 뒤에야 HTTP 요청을 보냅니다. TLS 1.2 handshake에 왕복이 2번 들고 앞의 TCP handshake까지 더하면 요청 전에 3번을 왕복합니다. 서버까지 왕복 시간이 100ms라면 첫 요청은 300ms 뒤에 나가고 응답은 400ms에 도착합니다. keep-alive로 연결을 재사용하면 이 비용은 처음 한 번만 듭니다.

## 인증서 검증

Certificate 메시지를 받은 클라이언트는 지난 글에서 본 인증서 체인을 따라 서명을 검증해서 내장된 루트 CA까지 닿는지 봅니다. 접속한 도메인이 인증서의 SAN(Subject Alternative Name) 항목에 있는지도 봅니다. `*.example.com` 와일드카드 인증서는 `shop.example.com`에는 맞지만 `example.com`이나 `api.shop.example.com`에는 맞지 않습니다. 현재 시각이 유효 기간 안인지, CA가 폐기한 인증서는 아닌지도 확인합니다.

인증서가 통과해도 아직 끝이 아닙니다. 인증서는 공개된 정보라서 공격자도 진짜 서버의 인증서를 받아 그대로 보낼 수 있습니다. 서버는 인증서에 든 공개키의 짝인 개인키를 가졌다는 걸 따로 보여야 하고, ECDHE에서는 ServerKeyExchange의 서명이 그 증명입니다. 서명 대상에 이번 연결의 client random이 들어가기 때문에 예전 연결에서 엿본 서명을 다시 쓸 수도 없습니다.

`openssl s_client`로 서버와 handshake만 해 보면 협상 결과를 볼 수 있습니다.

```bash
$ openssl s_client -connect shop.example.com:443 -tls1_2 -brief
CONNECTION ESTABLISHED
Protocol version: TLSv1.2
Ciphersuite: ECDHE-RSA-AES128-GCM-SHA256
Peer certificate: CN=shop.example.com
Verification: OK
Peer Temp Key: X25519, 253 bits
```

`Verification: OK`는 체인과 유효 기간 검사를 통과했다는 뜻입니다. `s_client`는 도메인 검사를 기본으로 하지 않아서 `-verify_hostname shop.example.com`을 붙여야 SAN까지 확인합니다.

## RSA 키 교환과 ECDHE

TLS 1.2에서 많이 쓰는 키 교환 방식은 두 가지입니다. RSA 키 교환에서는 클라이언트가 48바이트 pre-master secret을 직접 만들고, 인증서에 든 서버의 RSA 공개키로 암호화해서 ClientKeyExchange에 담습니다. 서버는 개인키로 이 값을 풀어 냅니다. ServerKeyExchange는 보내지 않고, 개인키가 없으면 Finished를 맞출 수 없으니 서버 인증도 함께 됩니다.

이 방식에서는 모든 세션 키가 서버 개인키 하나에 묶입니다. 누군가 암호화된 통신을 몇 년 동안 녹화해 두었다가 나중에 서버 개인키를 손에 넣으면, 녹화본의 ClientKeyExchange를 풀어 pre-master secret을 얻고 세션 키를 전부 다시 계산할 수 있습니다.

ECDHE(Elliptic Curve Diffie-Hellman Ephemeral)에서는 양쪽이 연결마다 임시 키 쌍을 새로 만듭니다. 공개값만 주고받고, 각자 자기 임시 개인키와 상대 공개값으로 계산하면 같은 pre-master secret이 나옵니다. 오간 공개값만으로는 이 값을 계산할 수 없습니다. 서버의 인증서 개인키는 공개값에 서명하는 데만 씁니다.

![RSA 키 교환은 클라이언트가 만든 pre-master secret을 서버 공개키로 암호화해 보내서 서버 개인키가 유출되면 녹화한 통신도 풀리고, ECDHE는 양쪽이 임시 키로 공개값만 주고받아 각자 같은 값을 계산하고 임시 키를 버려서 지난 통신이 안전한 비교](./assets/tls-handshake/key-exchange.svg)

임시 개인키는 handshake가 끝나면 버립니다. 그래서 나중에 서버 개인키가 유출돼도 지난 통신은 풀리지 않습니다. 개인키를 훔친 공격자는 그 뒤로 서버를 사칭할 수는 있어도 이미 사라진 임시 키를 되살릴 수는 없습니다. 이런 성질을 전방 비밀성(forward secrecy)이라고 합니다. 앞의 openssl 출력에 보인 `Peer Temp Key`가 서버가 이번 연결을 위해 만든 임시 키입니다.

## 세션 키로 하는 대칭키 암호화

handshake가 끝나면 비대칭키 연산은 더 하지 않습니다. HTTP 요청과 응답은 세션 키로 AES-GCM이나 ChaCha20-Poly1305 같은 대칭키 암호화를 해서 주고받습니다. 비대칭키 연산은 대칭키보다 훨씬 느려서 수 MB짜리 응답을 매번 공개키로 암호화할 수는 없습니다. 대칭키 암호화에는 키를 안전하게 나누기 어렵다는 약점이 있었는데, 그 키를 handshake가 정해 줍니다. 두 방식을 섞어 쓰는 이유는 대칭키·비대칭키 암호화 글에서 정리했습니다. 세션 키는 master secret에서 방향별로 따로 뽑아서, 클라이언트가 보낼 때 쓰는 키와 서버가 보낼 때 쓰는 키가 다릅니다.

## TLS 1.3의 1-RTT handshake

TLS 1.3은 handshake를 왕복 한 번으로 줄였습니다. 1.2에서는 암호 스위트가 정해진 다음에야 클라이언트의 키 교환 값이 나갔지만, 1.3의 클라이언트는 ClientHello에 키 교환 공개값(key_share)을 미리 담아 보냅니다. 서버가 지원할 만한 곡선(X25519 등)을 짐작해서 만든 값입니다. 서버가 ServerHello에 자기 공개값을 담아 답하면 그 순간 양쪽이 키를 계산할 수 있습니다.

![TLS 1.2는 HTTP 요청을 보내기까지 왕복 2번이 걸리고, TLS 1.3은 ClientHello에 key_share를 담고 서버가 ServerHello 뒤 인증서부터 Finished까지 암호화해서 한 번에 보내서 왕복 1번 만에 요청이 나가는 비교](./assets/tls-handshake/tls12-vs-13.svg)

ServerHello 뒤로는 모두 암호화됩니다. 서버는 Certificate, 개인키를 가졌다는 서명인 CertificateVerify, Finished를 한 번에 보내고, 클라이언트는 이를 검증한 뒤 자기 Finished와 HTTP 요청을 바로 보냅니다. 왕복 시간이 100ms라면 첫 요청이 나가는 시점이 300ms에서 200ms로 당겨집니다. 서버가 클라이언트가 짐작한 곡선을 지원하지 않으면 HelloRetryRequest로 다른 곡선을 요청하고, 이때는 왕복이 한 번 늘어납니다.

RSA 키 교환은 1.3에서 없어졌습니다. 전체 handshake는 언제나 ECDHE 같은 임시 키 교환을 써서 전방 비밀성을 가집니다. 암호 스위트도 `TLS_AES_128_GCM_SHA256`처럼 대칭 암호와 해시만 고르는 다섯 개로 줄었습니다.

## 세션 재개

같은 서버에 다시 접속할 때마다 인증서 검증과 키 교환을 처음부터 하면 낭비입니다. TLS 1.2에서는 서버가 handshake 때 세션 ID나 세션 티켓을 주고, 클라이언트가 다음 ClientHello에 이를 담아 보내면 인증서와 키 교환을 건너뛰고 이전 master secret으로 새 세션 키를 만듭니다. 왕복도 1번으로 줄어듭니다. 세션 ID는 서버가 세션 정보를 저장해 두는 방식이고, 세션 티켓은 세션 정보를 암호화해 클라이언트에게 맡기는 방식입니다.

TLS 1.3에서는 handshake가 끝난 뒤 서버가 NewSessionTicket을 보내고, 다음 연결에서 이 티켓을 내밀면 인증서 검증 없이 PSK(pre-shared key)로 handshake를 마칩니다. 0-RTT를 켜면 첫 ClientHello에 HTTP 요청을 실어 보낼 수도 있습니다. 다만 0-RTT로 보낸 데이터는 공격자가 가로채 다시 보내도 서버가 막기 어려워서, 여러 번 처리돼도 괜찮은 요청에만 씁니다.

## 정리

TLS handshake는 데이터를 보내기 전에 암호 방식을 정하고 서버를 확인하고 세션 키를 나눠 갖는 과정입니다. TLS 1.2는 ClientHello부터 Finished까지 왕복 2번이 듭니다. 클라이언트는 인증서의 체인과 도메인, 유효 기간을 검증하고 서버는 서명으로 개인키를 가졌다는 걸 증명합니다. RSA 키 교환은 서버 개인키가 유출되면 녹화된 과거 통신까지 풀리고, 연결마다 임시 키를 쓰는 ECDHE는 전방 비밀성을 지킵니다. 정해진 세션 키로는 빠른 대칭키 암호화를 합니다. TLS 1.3은 ClientHello에 키 교환 값을 미리 실어 왕복을 1번으로 줄이고 RSA 키 교환을 없앴습니다.

다음 글에서는 GET과 POST의 차이를 보겠습니다.
