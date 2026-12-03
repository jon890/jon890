# Byungtae Kim
AI Agent & Backend Engineer · 8년차 백엔드 개발자  
Java · Spring · Python | 에이전트 설계·평가·추적 | 문서 파싱·RAG 색인·OCR 운영
## What I build
| 분야 | 하는 일 |
| --- | --- |
| **돌봄 분석 에이전트** | Hermes Agent 기반 에이전트의 설계·개발을 주도. 모델은 관측 결과를 해석하고, 식별자 매핑과 상태 전이는 코드가 맡도록 책임을 나눴습니다. 고정 사례를 반복 실행하고 모델·도구 호출을 추적해 실패 지점을 찾습니다. |
| **RAG · 문서 파싱 · OCR** | 문서·메일 검색용 RAG 색인 파이프라인을 팀과 함께 구축. 중단 지점부터 재개하는 배치, 파서 회귀 검증과 품질 평가 분리, Kubernetes 위 OCR API 운영 |
| **에이전트용 업무 CLI** | 에이전트가 업무 시스템을 직접 다루도록 Dooray·NHN Cloud CLI를 만들어 공개 |
## AI Agents, by the numbers
| 집계 기간 | 처리 토큰 | 에이전트 작업 시간 | 스킬 |
| --- | ---: | ---: | ---: |
| 2026.10–2026.11 | 121.0B | 1088h | 36 |
Claude Code와 Codex 집계이며 토큰에는 캐시 읽기가 포함됩니다. 사람 1시간당 에이전트 작업 시간은 3.4시간입니다. 2026년 10~11월 에이전트 시간은 삭제된 세션을 제외하고 남아 있는 일부 기록만 집계한 값입니다.
### 월별 토큰 추이 (2026.07–2026.11)
![2026년 7~11월 월별 처리 토큰](https://raw.githubusercontent.com/jon890/jon890/b392c0d/agent-usage.svg)
| 월 | Claude Code | Codex | 합계 |
| --- | ---: | ---: | ---: |
| 2026.10 | 33.0B | 5.7B | 38.7B |
| 2026.11 | 66.3B | 16.0B | 82.3B |
## How I work with agents
```text
me ─ planning ─→ plans (1 plan = 1 PR)
                   │
            orch (coordinator)
   ┌───────────────┼───────────────┐
 worker          worker          worker
 (worktree)      (worktree)      (worktree)
 critic → build → review → PR
   └───────────────┼───────────────┘
          verify → merge → cleanup
```
**설계는 직접 합의하고, 실행은 여러 에이전트에 나눠 맡깁니다.** 작업을 PR 단위 계획으로 쪼개 Orca로 worker를 워크트리마다 띄우고, worker가 계획 검토부터 리뷰까지 거쳐 낸 PR을 코디네이터가 검증해 머지합니다.
## How I know it works
- **반복 평가:** 같은 입력을 3번 돌려 3번 모두 통과해야 합격
- **다른 심사자:** 실행한 모델이 아닌 모델이 버전 붙인 기준표로 채점
- **추적:** 모델·도구 호출을 한 기록으로 묶어 실패 지점을 찾음
- **운영 측정:** 로컬에서 30% 빨랐던 변경이 운영 GPU에선 1%여서, 성능은 운영에서 잽니다.
**에이전트가 낸 결과도, 에이전트가 짠 코드도 같은 기준으로 확인합니다.**
## Stack
Java · Spring · Python · TypeScript · NestJS · MySQL · Redis · Docker · Kubernetes · Grafana
## Built with this workflow
| 프로젝트 | 설명 |
| --- | --- |
| [dooray-cli](https://github.com/jon890/dooray-cli) | 사내 업무 도구를 에이전트가 다루도록 감싼 CLI |
| [fos-assistant](https://github.com/jon890/fos-assistant) | Hermes Agent 위에 올린 self-hosted 가족 비서. 다중 사용자 대화, 에이전트별 Memory 권한, 플러그인 승인 카드, 「내 브라우저」 조작 |
| [nhncloud-cli](https://github.com/jon890/nhncloud-cli) | 인스턴스, 클러스터 업그레이드, 로그 조회 자동화 |
