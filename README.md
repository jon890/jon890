<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a2980,100:26d0ce&height=200&section=header&text=Byungtae%20Kim&fontSize=64&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=AI%20Agent%20%26%20Backend%20Engineer&descAlignY=56&descSize=18" width="100%" />
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=26D0CE&center=true&vCenter=true&width=560&lines=8y+backend+%C2%B7+Java+%7C+Spring+%7C+Python;Agent+design+%C2%B7+Evaluation+%C2%B7+Tracing;Document+Parsing+%C2%B7+RAG+Indexing+%C2%B7+OCR+Ops" alt="typing" />
</div>
<br />
<div align="center">
### What I build
</div>
| | |
|:--|:--|
| **돌봄 분석 에이전트** | Hermes Agent 기반 에이전트의 설계·개발을 주도. 모델은 관측 결과를 해석하고, 식별자 매핑과 상태 전이는 코드가 맡도록 책임을 나눴습니다. 고정 사례를 반복 실행하고 모델·도구 호출을 추적해 실패 지점을 찾습니다 |
| **RAG · 문서 파싱 · OCR** | 문서·메일 검색용 RAG 색인 파이프라인을 팀과 함께 구축. 중단 지점부터 재개하는 배치, 파서 회귀 검증과 품질 평가 분리, Kubernetes 위 OCR API 운영 |
| **에이전트용 업무 CLI** | 에이전트가 업무 시스템을 직접 다루도록 Dooray·NHN Cloud CLI 를 만들어 공개 |
<br />
<div align="center">
### AI Agents, by the numbers
<img src="https://img.shields.io/badge/Tokens-121.0B-26d0ce" alt="Tokens" />
<img src="https://img.shields.io/badge/Agent%20hours-1088h-7b61ff" alt="Agent hours" />
<img src="https://img.shields.io/badge/Skills-36-f97316?style=for-the-badge&labelColor=0d1117" />
<sub>최근 2개월(2026.10~2026.11) 동안 Claude Code와 Codex가 처리한 토큰은 121.0B(캐시 읽기 포함), 에이전트가 일한 시간은 1088h(사람 1시간당 에이전트 3.4시간)입니다. 2026년 10~11월 에이전트 시간은 삭제된 세션 기록을 제외하고, 남아 있는 일부 기록만 집계한 값입니다.</sub>
<br /><br />
<img src="./agent-usage.svg" width="760" alt="Monthly tokens and agent hours" />
</div>
<br />
<table align="center">
<tr>
<td width="50%" valign="top">
#### 🔁 How I work with agents
```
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
**설계는 직접 합의하고, 실행은 여러 에이전트에 나눠 맡깁니다.**
작업을 PR 단위 계획으로 쪼개 Orca 로 worker 를 워크트리마다 띄우고,
worker 가 계획 검토부터 리뷰까지 거쳐 낸 PR 을 코디네이터가 검증해 머지합니다.
</td>
<td width="50%" valign="top">
#### ✅ How I know it works
`반복 평가` 같은 입력을 3번 돌려 3번 모두 통과해야 합격
`다른 심사자` 실행한 모델이 아닌 모델이 버전 붙인 기준표로 채점
`추적` 모델·도구 호출을 한 기록으로 묶어 실패 지점을 찾음
`운영 측정` 로컬에서 30% 빨랐던 변경이 운영 GPU에선 1%여서, 성능은 운영에서 잰다
**에이전트가 낸 결과도, 에이전트가 짠 코드도**
**같은 기준으로 확인합니다.**
</td>
</tr>
</table>
<br />
<div align="center">
### Stack
<img src="https://skillicons.dev/icons?i=java,spring,python,typescript,nestjs,mysql,redis,docker,kubernetes,grafana&theme=dark" />
</div>
<br />
<div align="center">
### Built with this workflow
| | |
|:--|:--|
| **[dooray-cli](https://github.com/jon890/dooray-cli)** | 사내 업무 도구를 에이전트가 다루도록 감싼 CLI |
| **[fos-assistant](https://github.com/jon890/fos-assistant)** | Hermes Agent 위에 올린 self-hosted 가족 비서. 다중 사용자 대화, 에이전트별 Memory 권한, 플러그인 승인 카드, 「내 브라우저」 조작 |
| **[nhncloud-cli](https://github.com/jon890/nhncloud-cli)** | 인스턴스, 클러스터 업그레이드, 로그 조회 자동화 |
</div>
<br />
<div align="center">
<img src="https://streak-stats.demolab.com/?user=jon890&theme=dark&hide_border=true&background=0D1117&ring=26D0CE&fire=7B61FF&currStreakLabel=26D0CE&sideLabels=C9D1D9&dates=8B949E" height="170" />
</div>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:26d0ce,100:1a2980&height=110&section=footer" width="100%" />
</div>
