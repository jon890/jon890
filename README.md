# Byungtae Kim
AI Agent & Backend Engineer · 8년차 백엔드 개발자  
Java · Spring · Python | 에이전트 설계·평가·추적 | 문서 파싱·RAG 색인·OCR 운영
## What I build
### 돌봄 분석 에이전트
- 돌봄 관측 데이터를 해석하는 Hermes Agent 기반 에이전트의 설계·개발을 주도했습니다.
- NVIDIA B200에서 에이전트에 쓰이는 오픈웨이트 LLM을 서빙하고 추론 성능을 최적화했습니다.
- 고정된 사례를 반복 실행하고, 모델 응답과 도구 호출을 추적해 실패 지점을 찾았습니다.
### Dooray 검색용 RAG 파이프라인
- Spring Batch로 사내 업무 도구인 Dooray의 문서와 메일을 배치 처리하고, OpenSearch에 색인했습니다. 배치가 중단되면 중단 지점부터 재개하도록 구현했습니다.
- Docling과 OCR로 문서를 파싱하고, OCR API를 Kubernetes에서 운영했습니다.
- 파서 변경으로 기존 동작이 깨지는지 확인하는 회귀 검증과 파싱 결과의 품질 평가를 분리했습니다.
### 에이전트용 업무 CLI
- 에이전트가 Dooray의 업무·위키·메일을 다룰 수 있도록 `dooray-cli`를 개발하고 공개했습니다.
- NHN Cloud의 인스턴스·Kubernetes 클러스터·로그를 다룰 수 있도록 `nhncloud-cli`를 개발하고 공개했습니다.
## AI Agents, by the numbers
| 집계 기간 | 처리 토큰 | 에이전트 작업 시간 | 사람 1시간당 에이전트 작업 시간 |
| --- | ---: | ---: | ---: |
| 2026.10–2026.11 | 121.0B | 1088h | 3.4시간 |
Claude Code와 Codex 집계이며 토큰에는 캐시 읽기가 포함됩니다. 2026년 10~11월 에이전트 시간은 삭제된 세션을 제외하고 남아 있는 일부 기록만 집계한 값입니다.
### 월별 토큰 추이 (2026.07–2026.11)
![2026년 7~11월 월별 처리 토큰](https://raw.githubusercontent.com/jon890/jon890/b392c0d/agent-usage.svg)
| 월 | Claude Code | Codex | 합계 |
| --- | ---: | ---: | ---: |
| 2026.10 | 33.0B | 5.7B | 38.7B |
| 2026.11 | 66.3B | 16.0B | 82.3B |
## How I work with agents
**제품 결정은 직접 하고, 단계 인계와 실행은 [orch](https://github.com/jon890/fos-skills/tree/main/skills/orch)로 조율합니다.** 코디네이터가 범위와 완료 기준을 정리하고, 독립적인 작업은 Orca로 워크트리별 워커에게 맡깁니다.
```mermaid
---
config:
  look: handDrawn
  handDrawnSeed: 42
  theme: base
  themeVariables:
    lineColor: '#64748b'
    fontFamily: 'system-ui, sans-serif'
---
flowchart TD
    A["새 기능"] --> B["스펙 → 기술 설계 → 계획"]
    B --> C["구현 → 독립 검증 → 문서 후보 추출"]
    D["작은 수정"] --> E["전체 기능 루프 없이 구현"]
    E --> F["변경 검증"]
    C --> G["PR 준비"]
    F --> G
    G --> H["코디네이터 확인"]
    H --> I["머지 큐"]
    I --> J["작업 공간 정리"]
    classDef feature fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef small fill:#ccfbf1,stroke:#0f766e,color:#134e4a;
    classDef shared fill:#ffedd5,stroke:#c2410c,color:#7c2d12;
    class A,B,C feature;
    class D,E,F small;
    class G,H,I,J shared;
```
## How I know it works
- **실제 실행:** 스키마·권한·상태 전이처럼 판정이 명확한 조건은 코드로 검사하고, 실제 사용자 경로를 확인합니다.
- **독립 검증:** 구현 결과는 보고만 믿지 않고 인수 조건과 대조합니다. 동일 커밋의 CI 결과를 재사용하고 CI 밖 검사는 별도로 실행합니다.
- **에이전트 평가:** 고정 사례를 반복 실행하고, 필요한 경우 별도 평가 기준으로 판단합니다. 모델과 도구 호출을 추적해 실패 지점을 찾습니다.
## Stack
![Java, Spring, Python, FastAPI, Kafka, TypeScript, NestJS, MySQL, Redis, Docker, Kubernetes, Grafana](https://skillicons.dev/icons?i=java,spring,python,fastapi,kafka,typescript,nestjs,mysql,redis,docker,kubernetes,grafana&theme=dark&perline=6)
**Backend:** Spring Batch · JPA
## Built with this workflow
| 프로젝트 | 설명 |
| --- | --- |
| [fos-skills](https://github.com/jon890/fos-skills) | 스펙·설계·구현·검증을 연결하는 개발 스킬 모음. orch가 Orca 워커와 단계 인계, PR 머지·정리를 조율합니다. |
| [fos-assistant](https://github.com/jon890/fos-assistant) | Hermes Agent 기반 셀프호스팅 Control Plane과 웹 앱. 사용자별 기억 접근 권한과 외부 서비스 연결을 분리하고, 외부 쓰기 승인과 사용량 집계를 관리합니다. |
| [dooray-cli](https://github.com/jon890/dooray-cli) | Dooray 업무·위키·메일 등을 터미널과 AI 에이전트에서 다루는 CLI |
| [nhncloud-cli](https://github.com/jon890/nhncloud-cli) | 인스턴스·Kubernetes·로그·배포를 다루는 비공식 NHN Cloud CLI |
