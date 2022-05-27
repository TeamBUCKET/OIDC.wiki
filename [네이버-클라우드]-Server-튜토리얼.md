## ACG의 생성
----
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fd2kS2a%2FbtrDlZhGrFg%2FGSXkFGBbvQJUEJVs1ZxTh0%2Fimg.png)

## Network Interface 생성
----
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fb41Udu%2FbtrDiTXMEDl%2F9TckoIvkk6Ndw70l3YrIjK%2Fimg.png)

## Server 생성
----
생성 자체는 그렇게 어렵지는 않다.

앞에서 생성한 네트워크 자원들을 잘 이어붙여주기만 하면 된다.

주의할 점으로 요금제가 `월정액`인지 `시간 단위`인지 확인이 필요하다. (월 단위의 경우, 저렴하지만 나가는 비용이 크다.)

Server의 종류도 기본이 `High CPU`인데, `Standard`와는 다음의 차이가 있다. (이름과 다르게 테스트를 위해서는 전자가 더 저렴한 옵션이다)

![Server_-_Compute_-_NAVER_Cloud_Platform_네이버_클라우드_플랫폼](https://user-images.githubusercontent.com/68116043/170739237-0876ae36-d0a6-4f58-82d3-85cc5a0cc22b.png)

## VPC 생성
----
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fdq4XOf%2FbtrDkBBAwNl%2F1ErWKkXea3a1VSXKGnHaOK%2Fimg.png)
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbT1U8Q%2FbtrDjOuVoiw%2F7Z9WKqCxzh1XxdoEeOWXxk%2Fimg.png)

## 기존에 생성된 Public IP 와 Server 연결
서버 생성 페이지에서는 바로 연결이 불가능하다.
생성 이후 사후적으로 연결해줘야 한다.

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fc7b8Ul%2FbtrDkaR3blr%2FuA0aSaPbFAhGVCqrrurWd1%2Fimg.png)

## 공인 IP를 통한 Server 접근
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcBObqq%2FbtrDi3sCRGF%2FrASEJUM3pIhayNXYbXZHG1%2Fimg.png)

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fv6U5l%2FbtrDkWyXWZN%2FfWYjso1TEsuKnrBxWcPRpk%2Fimg.png)

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbuS9qa%2FbtrDkw1B6gC%2FUFPOfCn1LWYCIAAn9TZ7F0%2Fimg.png)
```
관리자 비밀번호 변경
$ root@server-youngmki-for-testing:~# passwd
$ New password: 
$ Retype new password: 
$ passwd: password updated successfully
```