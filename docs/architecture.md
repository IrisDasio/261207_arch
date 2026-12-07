# 참조 아키텍처 도식

아래는 Route 53, CloudFront 및 S3를 통한 정적 콘텐츠 전달과 Amazon EKS 기반의 컨테이너 애플리케이션 운영 구조를 나타낸 참조 아키텍처입니다.

## 아키텍처 구성

- **DNS 및 정적 콘텐츠:** Route 53이 도메인 조회를 처리하고, CloudFront가 S3 버킷의 정적 파일을 사용자에게 전달합니다.
- **진입점:** 퍼블릭 서브넷의 Application Load Balancer(ALB)가 애플리케이션 HTTPS 트래픽을 수신합니다.
- **컨테이너 오케스트레이션:** Amazon EKS 관리형 컨트롤 플레인이 클러스터를 제어하고, 프라이빗 서브넷의 워커 노드 그룹에서 Kubernetes 워크로드를 실행합니다.
- **트래픽 라우팅:** AWS Load Balancer Controller가 Kubernetes Ingress 리소스를 감시해 ALB 구성을 관리합니다. Ingress 규칙은 Kubernetes Service로 연결되고, Service가 여러 애플리케이션 Pod로 요청을 분산합니다.
- **데이터 계층:** 애플리케이션 Pod는 RDS 주 DB에 읽기·쓰기 요청을 보내며, RDS Multi-AZ 구성의 대기 DB로 동기 복제합니다.

## Mermaid 다이어그램

```mermaid
flowchart LR
    User[사용자]
    Route53[Route 53]
    CloudFront[CloudFront]
    S3[S3 버킷]

    User -->|DNS 조회| Route53
    User -->|정적 파일 요청| CloudFront
    CloudFront -->|정적 파일 조회 및 제공| S3

    subgraph AWS[AWS 클라우드]
        direction LR

        EKSControl[EKS 관리형 컨트롤 플레인]

        subgraph VPC[VPC]
            direction LR

            subgraph PublicSubnet[퍼블릭 서브넷]
                ALB[Application Load Balancer]
            end

            subgraph PrivateSubnet[프라이빗 서브넷]
                subgraph EKSCluster[EKS 클러스터 · 워커 노드 그룹]
                    direction TB
                    LBController[AWS Load Balancer Controller]
                    Ingress[Kubernetes Ingress]
                    Service[Kubernetes Service]
                    subgraph NodeA[워커 노드 A]
                        PodA[웹 애플리케이션 Pod A]
                    end
                    subgraph NodeB[워커 노드 B]
                        PodB[웹 애플리케이션 Pod B]
                    end
                end
            end

            subgraph DBSubnet[데이터베이스 서브넷]
                PrimaryDB[(RDS 주 DB)]
                StandbyDB[(RDS 대기 DB)]
            end

            ALB -->|HTTPS 요청 라우팅| Service
            Service -->|요청 분산| PodA
            Service -->|요청 분산| PodB
            PodA -->|읽기·쓰기| PrimaryDB
            PodB -->|읽기·쓰기| PrimaryDB
            PrimaryDB -.->|동기 복제 · Multi-AZ| StandbyDB
            LBController -.->|Ingress 규칙 감시 및 ALB 구성| ALB
            Ingress -.->|라우팅 규칙으로 Service 연결| Service
        end

        EKSControl -.->|클러스터 제어 및 상태 관리| EKSCluster
    end

    User -->|HTTPS 요청| ALB
```

> 참고: 이 도식은 요청 흐름과 주요 관리 관계를 표현한 논리적 참조 아키텍처입니다. 실제 ALB 대상 그룹 등록 방식(IP 또는 인스턴스), 서브넷/AZ 배치, 네트워크 정책 및 EKS 엔드포인트 접근 방식은 배포 환경에 맞게 구체화해야 합니다.