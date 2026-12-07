# 쇼핑몰 주문 웹 서비스 확장 단계별 AWS 설계

- 리전: **아시아 태평양(서울) `ap-northeast-2`**
- 서비스: 쇼핑몰 주문 웹 서비스
- 범위: 사용자 1명 규모의 최소 구성에서 약 1,000명 규모를 고려한 2단계 참조 설계
- 설계 성격: 논리 아키텍처 초안. 실제 인스턴스 크기·DB 클래스·처리량은 부하 테스트와 사용 패턴으로 결정한다.

> **규모 해석:** 여기서 1명/1,000명은 설계 단계 구분을 위한 사용자 규모 표현이다. 동시 접속자 수, 초당 요청 수(RPS), 주문량을 의미한다고 단정할 수 없으며, 이 도식만으로 1,000명 처리 성능을 보장하지 않는다.

## 1단계 — 사용자 1명: 최소 단일 AZ 구성

### 1. 병목과 장애 범위(단일 장애점)

- 웹 서버 EC2 한 대가 웹/API 요청을 모두 처리한다. CPU·메모리·네트워크·커넥션 풀이 한계에 도달하면 서비스 전체의 응답이 느려지거나 실패한다.
- EC2 인스턴스, 인스턴스가 위치한 가용 영역(AZ), 애플리케이션 프로세스 중 하나에 장애가 발생하면 웹 서비스 전체가 중단된다.
- RDS 단일 AZ DB 인스턴스가 주문·회원·상품 데이터의 단일 장애점이다. DB 장애나 AZ 장애 시 DB 복구가 완료될 때까지 주문 기능을 사용할 수 없다.
- EC2와 RDS가 동일 AZ에 있으므로 AZ 단위 장애에 함께 영향을 받는다. 단일 인스턴스의 수직 확장 외에 즉시 트래픽을 분산할 경로가 없다.
- EC2 또는 DB에 연결되는 네트워크·보안 그룹·스토리지 설정 오류도 서비스 전체에 영향을 줄 수 있다.

### 2. 바꿀 AWS 구성

- 서울 리전 내 VPC 1개와 단일 AZ를 사용한다.
- 퍼블릭 서브넷에 인터넷 게이트웨이(IGW) 경로를 둔 EC2 웹/API 서버 1대를 배치한다. 외부 트래픽은 EC2로 직접 들어온다.
- 프라이빗 DB 서브넷에 Amazon RDS 단일 AZ DB 인스턴스 1대를 배치한다. DB는 인터넷에서 직접 접근할 수 없게 한다.
- 보안 그룹은 웹 서버의 필요한 인바운드 포트만 허용하고, RDS 인바운드는 웹 서버 보안 그룹에서 오는 DB 포트로 제한한다.
- 정적 파일 저장·전달, 캐시, 큐, 백업 보존 정책 등은 실제 요구가 확인될 때 별도 도입한다. 이 최소 구성에는 포함하지 않는다.

### 3. 좋아지는 기둥과 늘어나는 비용·운영 부담

- **비용 최적화(Cost Optimization):** 로드 밸런서나 대기 DB 없이 시작하므로 고정 비용이 낮다.
- **성능 효율성(Performance Efficiency):** 단일 서버 자원을 서비스 규모에 맞춰 단순하게 조정할 수 있다.
- **운영 우수성(Operational Excellence):** 구성 요소가 적어 배포·장애 원인 파악이 비교적 단순하다.
- 반면 **안정성(Reliability)**은 낮다. 웹 서버 또는 DB의 단일 장애가 서비스 중단으로 이어진다.
- 단일 EC2와 RDS의 백업·패치·모니터링·복구 절차를 직접 확인해야 한다. 자동화가 부족하면 장애 복구 시간이 길어진다.
- 초기 비용은 낮지만, 단일 서버에 트래픽을 계속 늘리는 방식은 수직 확장 한계와 장애 위험을 키운다.

### 4. Mermaid flowchart LR 도식

```mermaid
flowchart LR
    User[사용자]
    Internet((인터넷))

    subgraph AWS["AWS 클라우드 · ap-northeast-2 서울 리전"]
        direction LR
        subgraph VPC["VPC · 단일 AZ 구성"]
            direction LR
            IGW[인터넷 게이트웨이]
            subgraph AZ1["가용 영역 A"]
                direction TB
                subgraph Public1["퍼블릭 서브넷"]
                    EC2[EC2 웹/API 서버 1대]
                end
                subgraph DB1["프라이빗 DB 서브넷"]
                    RDS[(Amazon RDS · 단일 AZ 주 DB)]
                end
            end
            IGW -->|인터넷 경로 전달| EC2
            EC2 -->|주문·회원·상품 SQL 읽기 및 쓰기| RDS
        end
    end

    User -->|웹 서비스 요청| Internet
    Internet -->|HTTP 또는 HTTPS 요청| IGW
```

### 5. draw.io AWS 아이콘 도식 고도화 메모

경계: **AWS 클라우드 → 서울 리전(ap-northeast-2) → VPC → 가용 영역 A → 퍼블릭 서브넷 및 프라이빗 DB 서브넷**; 구성 요소: **인터넷 사용자, Internet Gateway, EC2 웹/API 서버 1대, Amazon RDS 단일 AZ 주 DB, 보안 그룹**.

---

## 2단계 — 사용자 약 1,000명: 2개 AZ 웹 계층 + RDS Multi-AZ

### 1. 병목과 장애 범위(단일 장애점)

- 단일 EC2의 CPU·메모리·네트워크·애플리케이션 커넥션 병목을 두 AZ의 웹 서버로 분산한다. 다만 각 인스턴스 사양과 애플리케이션의 수평 확장 가능 여부가 충분하지 않으면 병목은 남는다.
- ALB는 여러 AZ의 정상 대상에 요청을 분산하고 비정상 대상을 헬스 체크로 제외한다. 단일 EC2 장애가 곧바로 전체 웹 서비스 중단으로 이어지는 구조를 완화한다.
- RDS Multi-AZ DB 인스턴스 배포는 다른 AZ에 동기식 대기 DB를 유지하고, 주 DB 또는 AZ 장애 시 관리형 장애 조치를 제공한다.
- **대기 DB는 읽기 트래픽을 처리하지 않는다.** 일반적인 Multi-AZ DB 인스턴스 배포의 대기 DB는 읽기 확장용이 아니며, 애플리케이션의 읽기·쓰기 요청은 현재 주 DB 엔드포인트로 보낸다.
- 남는 주요 위험은 애플리케이션 코드·배포 설정·공유 세션/파일 등 두 웹 서버가 함께 사용하는 계층의 결함, DB 자체의 처리량 한계, 잘못된 보안/네트워크 설정, 리전 단위 장애다. 두 AZ 구성은 리전 전체 장애를 해결하지 않는다.
- 웹 서버를 AZ마다 1대만 두면 한 AZ 상실 시 남은 1대가 전체 트래픽을 감당해야 한다. 장애 시 잔여 용량을 부하 테스트로 검증하고 필요하면 Auto Scaling으로 확장한다.

### 2. 바꿀 AWS 구성

- **VPC:** 서울 리전 내 VPC 1개를 두 AZ에 걸쳐 구성한다.
- **퍼블릭 서브넷:** 각 AZ에 퍼블릭 서브넷을 하나씩 두고 인터넷 연결형 Application Load Balancer(ALB)를 배치한다. ALB는 두 AZ의 정상 웹 서버 대상으로 요청을 분산한다.
- **웹 계층:** 각 AZ의 프라이빗 애플리케이션 서브넷에 EC2 웹/API 서버를 최소 1대씩 배치한다. 외부에서 EC2로 직접 접근하지 못하게 하고, EC2 보안 그룹 인바운드는 ALB 보안 그룹에서 오는 애플리케이션 포트만 허용한다.
- **확장:** 두 EC2를 EC2 Auto Scaling 그룹에 등록하고 최소/희망 용량을 AZ 간 분산하도록 구성하는 것을 권장한다. 본 도식의 두 서버는 초기 최소 배치 예시이며, 실제 증감 기준은 CPU·요청 수·응답 지연·큐 길이 등 측정 가능한 지표로 정한다.
- **DB 계층:** 프라이빗 DB 서브넷을 두 AZ에 마련하고 RDS Multi-AZ **DB 인스턴스 배포(주 DB 1대 + 동기식 대기 DB 1대)**를 활성화한다. 애플리케이션은 RDS의 DB 엔드포인트를 통해 주 DB에 연결한다.
- **네트워크 보안:** DB 보안 그룹은 웹 서버 보안 그룹에서 오는 DB 포트만 허용한다. 퍼블릭 서브넷의 ALB만 인터넷 진입점으로 노출한다.
- 프라이빗 EC2의 패키지 다운로드·외부 API 등 아웃바운드 인터넷 연결이 필요하다면 AZ별 NAT Gateway 또는 필요한 VPC 엔드포인트를 검토한다. NAT Gateway는 비용 항목이므로 실제 아웃바운드 요구와 가용성 목표에 따라 선택한다.

### 3. 좋아지는 기둥과 늘어나는 비용·운영 부담

- **안정성(Reliability):** ALB가 정상 웹 서버로 요청을 분산하고, RDS Multi-AZ가 다른 AZ의 동기식 대기 DB와 자동 장애 조치를 제공해 단일 AZ/인스턴스 장애의 영향을 줄인다.
- **성능 효율성(Performance Efficiency):** 웹 요청을 두 EC2로 분산하고 필요 시 Auto Scaling으로 웹 계층 용량을 조정할 수 있다. 단, RDS Multi-AZ 대기 DB는 읽기 부하 분산에 사용할 수 없다.
- **보안(Security):** 웹 서버와 DB를 프라이빗 서브넷에 배치하고 ALB·EC2·RDS 보안 그룹 간 허용 경로를 제한해 계층별 접근 통제를 강화한다.
- **운영 우수성(Operational Excellence):** ALB 헬스 체크, EC2 상태 모니터링, Auto Scaling 정책, RDS 장애 조치 이벤트와 경보를 운영 절차에 포함할 수 있다.
- **비용 최적화(Cost Optimization):** 단일 구성보다 ALB 시간/용량 비용, EC2 2대 이상 운영비, RDS Multi-AZ의 대기 인스턴스 비용, 데이터 전송 비용이 증가한다. NAT Gateway를 AZ별로 두면 추가 고정비와 처리 데이터 비용도 발생한다.
- **운영 부담:** 배포 동기화, 헬스 체크 경로, 세션 공유/외부화, 로그·메트릭 통합, 용량 계획, 장애 조치 테스트, DB 연결 재시도와 커넥션 풀 관리가 필요하다. RDS Multi-AZ는 동기 복제로 인해 단일 AZ보다 쓰기/커밋 지연이 증가할 수 있다.
- **비용 증가가 곧 1,000명 처리 보장을 의미하지는 않는다.** 실제 동시 사용자·RPS·주문 트랜잭션·상품 조회 비율·피크 시간대 데이터를 기반으로 부하 테스트를 수행하고 EC2/DB 크기를 결정해야 한다.

### 4. Mermaid flowchart LR 도식

```mermaid
flowchart LR
    User[사용자]
    Internet((인터넷))

    subgraph AWS["AWS 클라우드 · ap-northeast-2 서울 리전"]
        direction LR
        subgraph VPC["VPC · 2개 AZ"]
            direction LR
            IGW[인터넷 게이트웨이]
            subgraph AZA["가용 영역 A"]
                direction TB
                subgraph PublicA["퍼블릭 서브넷 A"]
                    ALB[Application Load Balancer]
                end
                subgraph AppA["프라이빗 애플리케이션 서브넷 A"]
                    WebA[EC2 웹/API 서버 A]
                end
                subgraph DBA["프라이빗 DB 서브넷 A"]
                    Primary[(RDS 주 DB)]
                end
            end
            subgraph AZB["가용 영역 B"]
                direction TB
                subgraph PublicB["퍼블릭 서브넷 B"]
                    ALBNodeB[ALB 노드 · AZ B]
                end
                subgraph AppB["프라이빗 애플리케이션 서브넷 B"]
                    WebB[EC2 웹/API 서버 B]
                end
                subgraph DBB["프라이빗 DB 서브넷 B"]
                    Standby[(RDS 대기 DB · 읽기 요청 미처리)]
                end
            end
            IGW -->|인터넷 진입 경로| ALB
            IGW -->|인터넷 진입 경로 · AZ B ALB 노드| ALBNodeB
            ALB -->|헬스 체크 통과 대상에 요청 분산| WebA
            ALB -->|헬스 체크 통과 대상에 요청 분산| WebB
            WebA -->|주문·회원·상품 읽기 및 쓰기| Primary
            WebB -->|주문·회원·상품 읽기 및 쓰기| Primary
            Primary -.->|Multi-AZ 동기 복제 · 읽기 트래픽 미전달| Standby
        end
    end

    User -->|HTTPS 서비스 요청| Internet
    Internet -->|HTTPS 연결| IGW
```

### 5. draw.io AWS 아이콘 도식 고도화 메모

경계: **AWS 클라우드 → 서울 리전(ap-northeast-2) → VPC → 가용 영역 A/B → AZ별 퍼블릭 ALB 서브넷·프라이빗 애플리케이션 서브넷·프라이빗 DB 서브넷**; 구성 요소: **인터넷 사용자, Internet Gateway, 다중 AZ Application Load Balancer, EC2 웹/API 서버 A·B(EC2 Auto Scaling 그룹), Amazon RDS Multi-AZ 주 DB·대기 DB, 보안 그룹, 선택적 AZ별 NAT Gateway/VPC 엔드포인트**.

---

## 공통 설계·검증 메모

1. **RDS Multi-AZ 유형을 명시한다.** 이 문서의 DB 구성은 읽기 전용 복제본을 제공하는 Multi-AZ DB 클러스터가 아니라, 주 DB와 읽기 요청을 처리하지 않는 동기식 대기 DB로 구성되는 Multi-AZ DB 인스턴스 배포다.
2. **애플리케이션은 DB 장애 조치를 견뎌야 한다.** DB 연결 끊김, DNS 재조회, 연결 재시도(지수 백오프와 상한), 트랜잭션 중복 방지, 커넥션 풀 재생성을 테스트한다.
3. **웹 계층은 무상태(stateless)를 지향한다.** 로그인 세션을 EC2 로컬 메모리에만 저장하거나 업로드 파일을 로컬 디스크에만 저장하면 두 서버 사이에서 일관성이 깨질 수 있다. 필요 시 관리형 세션 저장소와 S3 같은 공유 저장소를 별도 검토한다.
4. **관측 가능성을 확보한다.** ALB 요청 수·오류율·응답 시간·대상 헬스, EC2 CPU/메모리/네트워크, RDS CPU·메모리·스토리지·커넥션·지연·장애 조치 이벤트를 모니터링한다.
5. **복구 목표를 검증한다.** 백업 보존 및 시점 복구(PITR), 복구 테스트, 배포 롤백, AZ 장애 시 잔여 웹 서버 용량을 점검한다.
6. **1,000명 단계는 출발점이다.** 트래픽 증가 시 읽기 병목은 캐시·읽기 전용 복제본(별도 구성)·쿼리 최적화로, 비동기 작업은 큐로 분리하는 방안을 측정 결과에 따라 검토한다. Multi-AZ 대기 DB를 읽기 복제본처럼 사용하지 않는다.

## 참고한 AWS 공식 문서

- [Plan your VPC — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-getting-started.html): 리전/AZ, 서브넷, 다중 AZ 배포 및 인터넷 연결 설계
- [Example: VPC for web and database servers — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-web-database-servers.html): ALB와 EC2 웹 서버, 다중 AZ 배치
- [Multi-AZ DB instance deployments for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html): 동기식 대기 복제, 자동 장애 조치, 대기 DB의 읽기 미지원 및 지연 영향
- [REL10-BP01 Deploy the workload to multiple locations — AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_fault_isolation_multiaz_region_system.html): 다중 위치 배포와 로드 밸런서 기반 장애 격리
