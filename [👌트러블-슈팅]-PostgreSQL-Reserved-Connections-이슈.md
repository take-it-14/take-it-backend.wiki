**문제 상황**

- RDS 데이터베이스 연결 중, 아래 오류 발생
`FATAL: remaining connection slots are reserved for roles with privileges of the "pg_use_reserved_connections" role`

**원인**

- PostgreSQL에서 일반 사용자 커넥션 한도(max_connections)를 초과했기 때문에 발생하며, 남아 있는 커넥션은 pg_use_reserved_connections 권한이 있는 슈퍼유저 전용으로 예약되어 있기 때문

**해결**

1. 파라미터 값 조정 : RDS에서는 파라미터 그룹 메뉴에서 해당 파라미터를 관리 가능
    - max_connections는 보통 DB 인스턴스 메모리 리소스에 따라 비율로 설정함 (1~5%정도)
    - reserved_connections는 max_connections의 15% 정도로 설정함
2. DB 인스턴스 Scale Up
    - 비용 문제를 고려하여 초기에는 AWS RDS db.t4g.micro로 설정
    - 하나의 DB 인스턴스에 DB 스키마 7개를 생성하여 커넥션 수 부족
        
        → db.t4g.medium로 스펙 상향