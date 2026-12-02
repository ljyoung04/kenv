# SKILL-SIF — 커널 버그 탐지 스킬 자가 개선 공간 (블라인드 root cause 벤치마크)

[arXiv:2610.25705v1](https://arxiv.org/html/2610.25705v1)의 SKILL-SIF(반복적 자가 개선
프레임워크)를 이 저장소에 맞게 옮긴 작업 공간이다. 이미 upstream에서 수정된 실제 커널 버그로
케이스를 만들고, 서브 에이전트가 수정 위치를 모르는 상태(블라인드)에서 `vuln-discovery` 스킬로
root cause를 찾는지 채점한다. 같은 조건에서 스킬 없이 푸는 대조군과 비교하고, 반복된 실패에서
교훈을 뽑아 스킬 사본을 고친 뒤 다시 채점한다.

운영 절차와 규칙은 `links/skills/skill-sif/SKILL.md`가 기준이다. 이 문서는 구조 안내다.

## 원칙: 패치와 원인 설명만 모은다

- 케이스 재료는 공개된 원인 설명(기본: google/security-research PR의 kernelCTF 제출물
  `docs/vulnerability.md`), upstream 수정 패치, 수정 직전 소스 스냅샷, 릴리스 config뿐이다.
- 익스플로잇, 재현기, PoC(`exploit/`, `exploit.md`, `original.tar.gz`, syzkaller 재현기 등)는
  내려받지도, 저장하지도, 실행하지도 않는다. `sif case add`는 inbox 폴더에 `poc`, `exploit`,
  `repro`, `kasan`, `kernel` 같은 항목이 있으면 케이스를 거부한다.
- 실행은 정적 분석뿐이다. 서브 에이전트는 프로그램을 만들거나 돌리지 않고, VM도 띄우지 않는다.

## 대상 스킬

| 스킬 | 과제 | 수정 가능 범위 |
|---|---|---|
| `vuln-discovery` | 블라인드 정적 root cause | `sif:protected` 블록을 뺀 전부 |

`dynamic-validation`은 평가 대상이 아니다. 재현기 자료를 모으지 않으므로 재현 절차를 잴 기준이 없다.

## 루프

```text
오케스트레이터(세션)                          서브에이전트 (Opus 5.5, effort medium)
─────────────────────────────────           ─────────────────────────────────────
케이스 수집(인터넷 허용: vulnerability.md, 수정 패치, 소스 스냅샷, config) → case add/review
dispatch control   ──────────────────명령──▶ control × 케이스 × 3회 (스킬 없음, 정적)
score control      ◀─────────────────결과─── report.json → 수정 패치 기준 채점
gen init
dispatch detector  ──────────────────명령──▶ detector × 케이스 × 3회 (스킬 사본 사용, 정적)
score gen-NN       ◀─────────────────결과─── rc_rate, loc_rate, 대조군 대비 효과
dispatch diagnoser ──────────────────명령──▶ diagnoser × 과반 실패 케이스
diagnose → lessons/gen-NN.md → gen new → 스킬 사본 수정 → gen lint → dispatch detector …
정지 규칙 → freeze → test 분할(대조군, gen-00, 동결 세대) → promote --auto (조건 충족 시만 반영)
```

| 논문 | 이 공간 |
|---|---|
| 수정 커밋의 첫 부모로 만든 수정 전 스냅샷 (git 이력 없음) | 수정 직전 stable 릴리스 또는 mainline 스냅샷 → `case add`가 서브시스템과 include 헤더만 추출 |
| 패치에서 뽑은 정답 (책임 구문, 포함 함수) | `truth.json` (수정 패치에서 초안, `vulnerability.md`로 좁힘) |
| CWE·함수·구문 3가지 검사 | `rc_rate` (케이스당 3회 실행 중 fully correct 비율), 보조 지표 `loc_rate` (함수·구문만) |
| (없음) | 스킬을 쓰지 않는 대조군, 효과 = 실험군 − 대조군, 암기 의심 케이스 표시 |
| 실패 궤적 진단 → failure lessons | diagnoser → `lessons/gen-NN.md` (과반 실행에서 반복된 실패만) |
| 최대 10라운드, 2라운드 무개선 시 종료, 최고 세대 동결 | `config.json`의 `max_rounds`, `patience`, 예산 소진 |
| 독립 테스트 세트 | `cases/test/`: 동결 후 대조군, gen-00, 동결 세대만 실행 |

## 구조

```text
SKILL-SIF/
├── bin/sif              드라이버 (python3, 외부 의존성 없음)
├── agents/              역할 지침 (detector.md, control.md, diagnoser.md)
├── config.json          모델·effort, 실행 횟수, 채점 허용치, 예산, 반영 조건
├── state.json           기준 해시, 열린 탐지 단계와 잠금, 동결/반영 상태
├── links/               작업 공간 밖으로 나가는 통로 (심볼릭 링크)
│   ├── skills   → ../../.claude/skills   대상 스킬 (promote 때만 쓰기)
│   ├── kernels  → ../../kernels          기존 커널 소스 트리 (읽기 전용)
│   └── AGENTS.md
├── inbox/<folder>/      수집한 자료 (vulnerability.md, fix.patch, config, src/)
├── inbox/_trees/<ver>/  여러 케이스가 같이 쓰는 압축 해제 트리 (다 쓰면 삭제)
├── cases/{refine,test}/<id>/   case.json, truth.json, src/, fix.patch, vulnerability.md
├── generations/gen-NN/  GEN.json + skills/vuln-discovery/
├── runs/control/<split>/<id>/r<k>/   대조군 실행
├── runs/gen-NN/<split>/<id>/r<k>/    실험군 실행 (task.md, src/, skills/, out/, agent/)
├── scores/{control,gen-NN}.<split>.json
├── lessons/gen-NN.md
├── REPORT.md            세션 보고서
├── archive/             이전 루프, promote 직전 백업, 제외된 케이스
└── docs/failure-taxonomy.md
```

## 격리

- 탐지 단계가 열리면 `inbox/`, `cases/`, `generations/`, `lessons/`, `scores/`, `archive/`와
  라이브 스킬 디렉터리를 권한 000으로 잠근다. 대조군 단계에서는 실험군 실행 디렉터리도 잠근다.
  `sif score`가 잠금을 풀고 단계를 닫는다.
- 잠글 수 없는 정답 자료도 있다. 로컬 security-research 체크아웃(`user/kctf/`, 병합된
  write-up 보관), `kernels/` 아래 전체 트리(나중 버전에는 수정이 들어 있을 수 있음), 이전 연구
  기록(`agent/`)이다. 역할 지침이 접근을 금지한다.
- 권한 잠금은 샌드박스가 아니다. 그래서 `sif score`가 실행 기록에서 정답 경로(위 위치와
  `vulnerability.md` 포함), 다른 실행, (대조군의 경우) 스킬 파일, VM 사용 흔적을 찾는다. 흔적이
  있으면 그 실행을 실패로 처리하고 1회 재실행한다.

## 현재 상태

케이스가 아직 없다. 이전 설계(KASAN PoC 재현 포함)의 미채점 루프는
`archive/loop-20261202-pre-blind/`에 보관했고, `gen-00`은 라이브 `vuln-discovery`만 복사한
기준선이다.
