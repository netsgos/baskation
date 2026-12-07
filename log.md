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

## [2026-12-07] bootstrap | 모그라미 제품개발 담당자 서브에이전트 추가
- 생성: [[.claude/agents/mogrami-product-dev]] (`mogrami-product-dev`)
- 업무 범위: 신제품 기획·컨셉 / 소싱·OEM 검토 / 리뷰·VOC 기반 개선 / 광고 소구점(HSO·GEM) 연계
- 저장 규칙: 제품 기획 → `wiki/제품/`, VOC 분석 → `wiki/학습-노트/` (사용자 요청 시에만)
- 갱신: [[index.md]] (담당자 섹션 신설)
