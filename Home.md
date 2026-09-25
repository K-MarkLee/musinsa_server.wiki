# WIKI 소개
이 위키는 무신상(무신사 클론) 프로젝트의 설계, 테스트, 성능 개선, 트러블슈팅 과정을 단계별로 정리한 기록입니다.

<br>

## 목차
### Project Overview
- [프로젝트 개요](https://github.com/K-MarkLee/musinsa_server/wiki/프로젝트-개요)


### Test Code
- [테스트 코드](https://github.com/K-MarkLee/musinsa_server/wiki/테스트-코드)

### Load Testing
- [부하 테스트](https://github.com/K-MarkLee/musinsa_server/wiki/부하-테스트)

### Performance Improvements
- [조회](https://github.com/K-MarkLee/musinsa_server/wiki/조회)
- [상세조회](https://github.com/K-MarkLee/musinsa_server/wiki/상세조회)
- [검색](https://github.com/K-MarkLee/musinsa_server/wiki/검색)

### Trouble Shooting
- [트러블슈팅](https://github.com/K-MarkLee/musinsa_server/wiki/트러블슈팅)


```mermaid
flowchart LR
    A[상품 조회] --> B[목록·필터: MySQL 요약 DTO + keyset]
    A --> C[상세: MySQL 관계 조회 + Redis 사전]
    A --> D[검색: ES 옵션 문서 + 상품 collapse]
```
