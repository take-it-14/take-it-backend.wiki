<html>
<body>
<!--StartFragment--><p>RDS 사용</p>
<p>연결 안 됨 이슈 (오류 메시지)</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/6d1523a7-17c2-4b56-924e-4dd44e69025e/image.png" alt="image.png"></p>
<p>RDS → 파라미터 그룹 → 파라미터 → max_connections, reserved_connections</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/4f1644f9-0c61-4d9e-82e2-9e3e2d263b9f/image.png" alt="image.png"></p>

max_connections | LEAST({DBInstanceClassMemory/9531392},5000) |  
-- | -- | --
reserved_connections | 2 |  


<p>db.t4g.micro → db.t4g.medium</p>
<p>해결방안 : 스케일업</p>
<p>이 오류는 PostgreSQL에서 **일반 사용자 커넥션 한도(max_connections)**를 초과했기 때문에 발생하며, 남아 있는 커넥션은 pg_use_reserved_connections 권한이 있는 슈퍼유저 전용으로 예약되어 있기 때문입니다.</p>
<p><strong>🔎 오류 원인</strong></p>
<p>FATAL: remaining connection slots are reserved for roles with privileges of the &quot;pg_use_reserved_connections&quot; role</p>
<p>•	<strong>일반 사용자</strong>가 사용할 수 있는 연결 슬롯이 모두 사용 중입니다.</p>
<p>•	PostgreSQL은 비상 상황을 대비해 일부 연결 슬롯을 슈퍼유저 전용으로 예약합니다.</p>
<p><strong>✅ 해결 방법</strong></p>
<p><strong>1️⃣ 현재 연결 현황 확인 및 불필요한 연결 종료</strong></p>
<ol>
<li><strong>슈퍼유저로 접속</strong></li>
</ol>
<p>•	만약 슈퍼유저 계정이 있다면 접속합니다.</p>
<p>psql -h <a href="http://takeit-db.cp4qcs0a08b2.ap-northeast-2.rds.amazonaws.com">takeit-db.cp4qcs0a08b2.ap-northeast-2.rds.amazonaws.com</a> -U postgres -d postgres -p 5432</p>
<ol start="2">
<li><strong>현재 연결 확인</strong></li>
</ol>
<p>SELECT pid, usename, application_name, client_addr, state</p>
<p>FROM pg_stat_activity</p>
<p>WHERE state = 'active';</p>
<ol start="3">
<li><strong>불필요한 연결 종료</strong></li>
</ol>
<p>•	불필요한 연결을 pg_terminate_backend()로 종료합니다.</p>
<p>SELECT pg_terminate_backend(pid)</p>
<p>FROM pg_stat_activity</p>
<p>WHERE usename = 'takeit_auth';</p>
<p><strong>2️⃣ max_connections 값 증가</strong></p>
<ol>
<li>
<p><strong>RDS 콘솔</strong> → <strong>Parameter Group</strong>으로 이동</p>
</li>
<li>
<p>연결된 <strong>파라미터 그룹</strong>에서 max_connections 값을 증가시킵니다.</p>
</li>
</ol>
<p>•	예: 100 → 200</p>
<ol start="3">
<li><strong>DB 인스턴스 재시작</strong> 필요</li>
</ol>
<p>•	<strong>변경 사항</strong>을 적용하려면 인스턴스를 재시작해야 합니다.</p>
<p><strong>3️⃣ 커넥션 풀링 사용 (추천)</strong></p>
<p>•	<strong>RDS Proxy</strong> 또는 <strong>PgBouncer</strong>로 커넥션을 효율적으로 관리하여 커넥션 수를 최적화합니다.</p>
<p><strong>4️⃣ 자동 연결 해제 설정</strong></p>
<p>비활성 세션을 자동으로 종료하도록 설정합니다.</p>
<p>ALTER SYSTEM SET idle_in_transaction_session_timeout = '5min';</p>
<p><strong>비활성 세션</strong>이 5분 이상 지속되면 자동으로 연결을 끊습니다.</p>
<p><strong>🚨 긴급 조치</strong></p>
<ol>
<li><strong>RDS 콘솔</strong> → <strong>Modify</strong> → <strong>Failover</strong></li>
</ol>
<p>•	장애조치(Failover)로 강제 재시작 가능</p>
<ol start="2">
<li><strong>서버 재시작</strong></li>
</ol>
<p>•	AWS 콘솔에서 RDS 인스턴스를 재시작합니다.</p>
<p><strong>💡 예방 조치</strong></p>
<ol>
<li>
<p>max_connections 값을 트래픽에 맞게 조정</p>
</li>
<li>
<p><strong>커넥션 풀링</strong> 도입 (RDS Proxy, PgBouncer)</p>
</li>
<li>
<p><strong>세션 타임아웃</strong> 설정 (idle_in_transaction_session_timeout)</p>
</li>
<li>
<p><strong>애플리케이션 연결 관리 최적화</strong></p>
</li>
</ol>
<p>reserved_connections는 <strong>RDS PostgreSQL</strong>에서 슈퍼유저 및 유지보수 작업을 위해 예약해두는 커넥션 수를 설정하는 파라미터입니다. 이 값을 적절히 설정해야 시스템이 안정적으로 운영되고, 장애 시에도 접근이 가능합니다.</p>
<p><strong>🔎 기본값</strong></p>
<p>•	<strong>RDS PostgreSQL 기본값:</strong> 5</p>
<p>•	전체 커넥션 수(max_connections)에서 이 수만큼은 슈퍼유저가 사용하도록 예약됨.</p>
<p><strong>📊 적절한 설정 기준</strong></p>
<ol>
<li>**전체 연결 수(max_connections)**와 비율에 맞게 설정</li>
</ol>
<p>•	일반적으로 <strong>1~5%</strong> 정도를 예약합니다.</p>
<ol start="2">
<li><strong>DB 인스턴스 크기 및 트래픽</strong>을 고려</li>
</ol>
<p>•	<strong>소형 인스턴스</strong> → 적게 (5~10)</p>
<p>•	<strong>중대형 인스턴스</strong> → 비율로 설정 (예: 전체 커넥션의 1~2%)</p>
<ol start="3">
<li><strong>운영 환경 유지보수 고려</strong></li>
</ol>
<p>•	모니터링, 백업, 장애 조치 등을 위해 여유 있게 설정.</p>
<p><strong>📝 추천 설정값</strong></p>
<p><strong>DB 인스턴스 유형</strong>	<strong>max_connections</strong>	<strong>추천 reserved_connections</strong></p>
<p><strong>t3.small</strong>	100	5~10</p>
<p><strong>t3.medium</strong>	200	10~15</p>
<p><strong>m5.large</strong>	500	10~20</p>
<p><strong>m5.xlarge</strong>	1000	20~30</p>
<p><strong>r5.2xlarge</strong>	2000	30~50</p>
<p><strong>r5.4xlarge 이상</strong>	5000+	50~100</p>
<p><strong>🛠️ 설정 방법</strong></p>
<ol>
<li>
<p><strong>AWS Console</strong> → <strong>RDS</strong> → <strong>파라미터 그룹</strong></p>
</li>
<li>
<p>PostgreSQL 파라미터 그룹에서 reserved_connections 검색</p>
</li>
<li>
<p>적절한 값으로 수정 후 <strong>저장</strong></p>
</li>
<li>
<p>파라미터 그룹을 인스턴스에 연결 후 <strong>재시작</strong></p>
</li>
</ol>
<p><strong>✅ 설정 예시</strong></p>
<p>•	<strong>max_connections</strong>: 500</p>
<p>•	<strong>reserved_connections</strong>: 15 (3%)</p>
<p>reserved_connections = 15</p>
<p><strong>🚨 주의사항</strong></p>
<p>•	너무 <strong>작게</strong> 설정하면 장애 시 DB 접근이 불가할 수 있습니다.</p>
<p>•	너무 <strong>크게</strong> 설정하면 일반 커넥션이 제한되어 성능 저하가 발생할 수 있습니다.</p>
<p>•	<strong>자동화/모니터링 툴</strong>(예: CloudWatch, Datadog)도 슈퍼유저 연결을 사용할 수 있으니 여유롭게 잡는 것이 좋습니다.</p>
<p>궁금한 점이 있으면 언제든지 물어봐! 😊</p>
<!-- notionvc: aa1d7216-fe62-4814-ad03-1da8ea41f567 --><!--EndFragment-->
</body>
</html>RDS 사용

연결 안 됨 이슈 (오류 메시지)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/6d1523a7-17c2-4b56-924e-4dd44e69025e/image.png)

RDS → 파라미터 그룹 → 파라미터 → max_connections, reserved_connections

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/4f1644f9-0c61-4d9e-82e2-9e3e2d263b9f/image.png)

| max_connections | LEAST({DBInstanceClassMemory/9531392},5000) |  |
| --- | --- | --- |
| reserved_connections | 2 |  |

db.t4g.micro → db.t4g.medium

해결방안 : 스케일업

이 오류는 PostgreSQL에서 **일반 사용자 커넥션 한도(max_connections)**를 초과했기 때문에 발생하며, 남아 있는 커넥션은 pg_use_reserved_connections 권한이 있는 슈퍼유저 전용으로 예약되어 있기 때문입니다.

**🔎 오류 원인**

FATAL: remaining connection slots are reserved for roles with privileges of the "pg_use_reserved_connections" role

•	**일반 사용자**가 사용할 수 있는 연결 슬롯이 모두 사용 중입니다.

•	PostgreSQL은 비상 상황을 대비해 일부 연결 슬롯을 슈퍼유저 전용으로 예약합니다.

**✅ 해결 방법**

**1️⃣ 현재 연결 현황 확인 및 불필요한 연결 종료**

1.	**슈퍼유저로 접속**

•	만약 슈퍼유저 계정이 있다면 접속합니다.

psql -h [takeit-db.cp4qcs0a08b2.ap-northeast-2.rds.amazonaws.com](http://takeit-db.cp4qcs0a08b2.ap-northeast-2.rds.amazonaws.com/) -U postgres -d postgres -p 5432

2.	**현재 연결 확인**

SELECT pid, usename, application_name, client_addr, state

FROM pg_stat_activity

WHERE state = 'active';

3.	**불필요한 연결 종료**

•	불필요한 연결을 pg_terminate_backend()로 종료합니다.

SELECT pg_terminate_backend(pid)

FROM pg_stat_activity

WHERE usename = 'takeit_auth';

**2️⃣ max_connections 값 증가**

1.	**RDS 콘솔** → **Parameter Group**으로 이동

2.	연결된 **파라미터 그룹**에서 max_connections 값을 증가시킵니다.

•	예: 100 → 200

3.	**DB 인스턴스 재시작** 필요

•	**변경 사항**을 적용하려면 인스턴스를 재시작해야 합니다.

**3️⃣ 커넥션 풀링 사용 (추천)**

•	**RDS Proxy** 또는 **PgBouncer**로 커넥션을 효율적으로 관리하여 커넥션 수를 최적화합니다.

**4️⃣ 자동 연결 해제 설정**

비활성 세션을 자동으로 종료하도록 설정합니다.

ALTER SYSTEM SET idle_in_transaction_session_timeout = '5min';

**비활성 세션**이 5분 이상 지속되면 자동으로 연결을 끊습니다.

**🚨 긴급 조치**

1.	**RDS 콘솔** → **Modify** → **Failover**

•	장애조치(Failover)로 강제 재시작 가능

2.	**서버 재시작**

•	AWS 콘솔에서 RDS 인스턴스를 재시작합니다.

**💡 예방 조치**

1.	max_connections 값을 트래픽에 맞게 조정

2.	**커넥션 풀링** 도입 (RDS Proxy, PgBouncer)

3.	**세션 타임아웃** 설정 (idle_in_transaction_session_timeout)

4.	**애플리케이션 연결 관리 최적화**

reserved_connections는 **RDS PostgreSQL**에서 슈퍼유저 및 유지보수 작업을 위해 예약해두는 커넥션 수를 설정하는 파라미터입니다. 이 값을 적절히 설정해야 시스템이 안정적으로 운영되고, 장애 시에도 접근이 가능합니다.

**🔎 기본값**

•	**RDS PostgreSQL 기본값:** 5

•	전체 커넥션 수(max_connections)에서 이 수만큼은 슈퍼유저가 사용하도록 예약됨.

**📊 적절한 설정 기준**

1.	**전체 연결 수(max_connections)**와 비율에 맞게 설정

•	일반적으로 **1~5%** 정도를 예약합니다.

2.	**DB 인스턴스 크기 및 트래픽**을 고려

•	**소형 인스턴스** → 적게 (5~10)

•	**중대형 인스턴스** → 비율로 설정 (예: 전체 커넥션의 1~2%)

3.	**운영 환경 유지보수 고려**

•	모니터링, 백업, 장애 조치 등을 위해 여유 있게 설정.

**📝 추천 설정값**

**DB 인스턴스 유형**	**max_connections**	**추천 reserved_connections**

**t3.small**	100	5~10

**t3.medium**	200	10~15

**m5.large**	500	10~20

**m5.xlarge**	1000	20~30

**r5.2xlarge**	2000	30~50

**r5.4xlarge 이상**	5000+	50~100

**🛠️ 설정 방법**

1.	**AWS Console** → **RDS** → **파라미터 그룹**

2.	PostgreSQL 파라미터 그룹에서 reserved_connections 검색

3.	적절한 값으로 수정 후 **저장**

4.	파라미터 그룹을 인스턴스에 연결 후 **재시작**

**✅ 설정 예시**

•	**max_connections**: 500

•	**reserved_connections**: 15 (3%)

reserved_connections = 15

**🚨 주의사항**

•	너무 **작게** 설정하면 장애 시 DB 접근이 불가할 수 있습니다.

•	너무 **크게** 설정하면 일반 커넥션이 제한되어 성능 저하가 발생할 수 있습니다.

•	**자동화/모니터링 툴**(예: CloudWatch, Datadog)도 슈퍼유저 연결을 사용할 수 있으니 여유롭게 잡는 것이 좋습니다.

궁금한 점이 있으면 언제든지 물어봐! 😊