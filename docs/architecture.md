# 참조 아키텍처 도식

아래는 사용자 요청을 Route 53, CloudFront 및 VPC 내부의 웹·데이터베이스 계층으로 전달하는 참조 아키텍처입니다.

```mermaid
flowchart LR
    User[사용자]
    Route53[Route 53]
    CloudFront[CloudFront]
    S3[S3 버킷]

    User -->|DNS 조회| Route53
    User -->|정적 파일 요청| CloudFront
    CloudFront -->|정적 파일 조회 및 제공| S3

    subgraph VPC[VPC]
        direction LR
        subgraph PublicSubnet[퍼블릭 서브넷]
            ALB[ALB]
        end

        subgraph PrivateSubnet[프라이빗 서브넷]
            WebA[EC2 웹 서버 A]
            WebB[EC2 웹 서버 B]
        end

        subgraph DBSubnet[데이터베이스 서브넷]
            PrimaryDB[(RDS 주 DB)]
            StandbyDB[(RDS 대기 DB)]
        end

        ALB -->|HTTPS 요청 전달| WebA
        ALB -->|HTTPS 요청 전달| WebB
        WebA -->|읽기·쓰기| PrimaryDB
        WebB -->|읽기·쓰기| PrimaryDB
        PrimaryDB -.->|동기 복제| StandbyDB
    end

    User -->|HTTPS 요청| ALB
```
