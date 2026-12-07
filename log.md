# Log

위키의 시간순 작업 이력. **append-only**.

> 항목 prefix: `## [YYYY-MM-DD] {ingest | query | lint | bootstrap} | 제목`

---

## [2026-05-09] bootstrap | 위키 초기화

- [[CLAUDE.md]] 작성 — 위키 운영 스키마 (Karpathy LLM Wiki 패턴 기반, 바스케이션 도메인 맞춤)
- [[핵심-맥락.md]] 확정 — 브랜드·카피·이미지·금기 캐논
- [[index.md]] 시드
- 브랜드 엔티티 페이지 4종 시드:
  - [[wiki/브랜드/천비누솝]]
  - [[wiki/브랜드/Skinism]]
  - [[wiki/브랜드/Zero-Panty]]
  - [[wiki/브랜드/달콤라이프]]
- 다음 단계: 사용자가 `raw/광고-리포트/`, `raw/고객-리뷰/`, `raw/경쟁사-소재/` 등에 첫 소스 투입

## [2026-12-07] bootstrap | 소재 기획 서브에이전트 추가

- `.claude/agents/meta-ad-planner.md` 생성 — 브리프 정리 → 위키 근거 수집 → 3안 앵글 설계 → HSO·GEM·이미지 프롬프트 → §11 자가 검증 → A/B 설계
- [[CLAUDE.md]] §4에 에이전트 사용 안내 추가
