## 버전 

## 개요
* openssl 기반 TLS 서버, 클라이언트 예제
* json 형식으로 메세지 구성
* epoll 방식을 적용하여 다중 연결 관리를 하면서 쓰레드로 병렬 처리

## 참고 (인증서 및 키 생성)
* 서버 및 클라이언트 TLS 통신용 스크립트 파일 및 명령어, 테스트용 파일 
### RSA 생성
1. 개인키 생성
* openssl genrsa -out private_key.pem 2048
2. CSR 생성
* openssl req -new -key private_key.pem -out certificate.csr -subj "/C=KR/ST=Seoul/L=Seoul/O=MyCompany/CN=keycloak.local"
3. 자체서명 인증서 생성
* openssl x509 -req -days 365 -in certificate.csr -signkey private_key.pem -out certificate.pem

### EC 생성
1. 개인키 생성
* openssl ecparam -genkey -name prime256v1 -out ec_private.pem
2. CSR 생성
* openssl req -new -key ec_private.pem -out ec.csr -subj "/C=KR/ST=Seoul/L=Seoul/O=MyCompany/CN=ec-key"
3. 자체서명 인증서 생성
* openssl x509 -req -days 365 -in ec.csr -signkey ec_private.pem -out ec_cert.pem
