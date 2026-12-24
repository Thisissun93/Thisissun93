## 안녕하세요, 김태양입니다 👋

FC-BGA 기판 양산 라인에서 **6년간 공정·품질 엔지니어**로 일했습니다.
현장에서 겪은 문제를 데이터로 풀어 보는 도구를 만들고 있습니다.

> **English** — I worked 6 years as a process and quality engineer on an FC-BGA substrate production line. I build tools that solve real shop-floor problems with data. Each project below has a short English summary at the top of its page.

`공정·품질` · `MSA·SPC·Cpk` · `8D·SCAR` · `JMP` · `Python` · `Streamlit`
`OPC UA·FDC` · `FastAPI·PostgreSQL·Docker` · `사내 LLM·RAG` · `JavaScript 정적 웹앱`

---

### 🗂 포트폴리오

모든 프로젝트는 **합성 데이터**로 만든 시연이고, 설치 없이 브라우저에서 바로 실행됩니다.

<table>
<tr>
<td colspan="2" valign="top">

**[Line CAPA Simulator](https://github.com/Thisissun93/Line-CAPA-Simulator)** · 🆕
설비를 사기 전에 라인 전체로 CAPA(생산능력)·병목을 확인하고, 숨은 손실을 찾아 회의·개선·효과 확인까지 잇는 도구

<a href="https://github.com/Thisissun93/Line-CAPA-Simulator"><img src="https://raw.githubusercontent.com/Thisissun93/Line-CAPA-Simulator/main/docs/img/layout.png" alt="Line CAPA Simulator 공장 배치도" width="70%"></a>

| 화면 | 하는 일 |
|---|---|
| [① 공장·설비 교체](https://thisissun93.github.io/Line-CAPA-Simulator/#layout) | 설비·유닛 후보를 변경안에 담아 한 번에 적용/취소 · 병목 이동 경고 · 공장 전체 예산 최적 조합(효율 경계) |
| [② 라인 CAPA](https://thisissun93.github.io/Line-CAPA-Simulator/#line) | 동적 시뮬레이션(변동·고장·버퍼) · 손실 폭포 · 투자 비교 · 민감도(가정이 틀려도 1순위가 그대로인지, 바뀌는 지점) · 혼류(모델 구성에 따라 병목이 바뀌는 지점, 모델별 WIP·리드타임 시뮬레이션) · 월별 수요 → 부족한 달 → 설비 발주 마감 |
| [③ 설비 동작](https://thisissun93.github.io/Line-CAPA-Simulator/#seq) | 동작 Sequence 간트로 설비 안 병목 유닛 · 수작업/설비 문제 개선 아이디어 |
| [④ 손실 발굴](https://thisissun93.github.io/Line-CAPA-Simulator/#loss) | 경광등 상태 로그 → 짧은 정지·고장 수리 시간·타이머 여유·손실 담당 조직 · 원본 신호 변환 · 측정 가동률을 ②에 연결 |
| [⑤ 비가동](https://thisissun93.github.io/Line-CAPA-Simulator/#down) | 작업 지침 vs 실측 · SMED·Auto kit로 계획 정지 줄이기 |
| [⑥ 회의 자료](https://thisissun93.github.io/Line-CAPA-Simulator/#report) | 원인 TOP 3(풀면 라인이 늘어나는 양) → 안건 → 단계별 진척 → 개선 전/후 효과 통계 판정 · 시나리오(A안·B안) 파일 저장·불러오기·비교 |

- **업무 성과**: 병목 AOI만 바꾸면 그 설비는 +47,244 개/월이지만 라인은 인쇄기에서 막혀 +3,701 개/월뿐임을 투자 전에 보여 줌 · 같은 예산 800 백만원이면 쏘 + AOI 조합이 월 +56.5 백만원으로 가장 큼 · 가장 큰 손실 담당은 공정기술이 아닌 설비팀(44.9 %)(모두 합성 라인)
- **검증**: CAPA·Takt 산식 손계산 대조, 대기 원인 추정 정확도 100 %(생성기 실제 원인 대조), 원본 신호 → 상태 로그 왕복 일치, 테스트 178개 CI · 접근성 검사(axe) 위반 0건 · 휴대폰·키보드 사용 가능 · 처음 안내 3단계 · 오래 걸리는 계산은 진행률·남은 시간 표시
- **구성**: 설치 없는 정적 웹앱(JavaScript), 이산사건 시뮬레이션(Web Worker), Codex 자동 리뷰 후 Merge

[▶ 앱 실행](https://thisissun93.github.io/Line-CAPA-Simulator/) · [GitHub](https://github.com/Thisissun93/Line-CAPA-Simulator)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[Semiconductor Test Socket](https://github.com/Thisissun93/Semiconductor_Test_socket)**
반도체 러버 테스트 소켓 핀별 접촉저항(CRES) 분석
<a href="https://github.com/Thisissun93/Semiconductor_Test_socket"><img src="https://raw.githubusercontent.com/Thisissun93/Semiconductor_Test_socket/main/docs/img/pinmap.png" alt="Semiconductor Test Socket" width="70%"></a>
핀별 CRES 맵 → 불량 패턴 5종 판정(가장자리·중앙·군집·줄무늬·랜덤) → 원인 후보 공정 → LOT 설정값·실측값 대조 → 소켓 S/N에서 배합 배치·소재 로트 역추적과 커머널리티 → **라인 동적 시뮬레이션(계획 정지·고장 분리)으로 "계산 CAPA vs 실제 나오는 양" 비교 → 손실 폭포로 어디서 시간을 잃는지 → 개선안 투자 회수 기간**(🆕) → 축·장치 단위로 세분화한 설비 동작(동시 동작·겹침) 간트로 유닛 점유 병목 찾기·설계 점검 → **PM·모델 교체 지침 시간 배분과 실측 비교로 비가동 단축(수행 강화/지침 축소/외부 작업 전환/Auto kit)**(🆕) → 개선 기록(담당자·일자·업체) · 새 설비 설계 단계 권고 → 대형 패키지 휨에 따른 일체형 vs 모듈형 소켓 접촉 균일도
- **업무 성과**: 정적 CAPA는 수요 충족(39,326 개/월)이지만 산포·고장·버퍼를 넣은 시뮬레이션은 34,387 ± 681 개/월로 부족함을 드러내고, 병목 단계 손실(자재 대기 10.8 %·고장 10.3 %·재작업 5.0 %)을 쪼갠 뒤 투자 5 백만원짜리 버퍼 증설(정적 효과 0)이 +1,968 개/월로 1순위임을 찾음(합성 라인) · 소켓 120개 패턴 판정 약 0.12초 · 설계 권고 300개 동작 × 기록 2,000건 약 0.13초
- **검증**: 합성 패턴 6종 × 시드 10개 판정 60/60 일치, 변동 없을 때 시뮬레이션 = 정적 CAPA·Little 법칙·손실 폭포 합계·휨·설비 CT 손계산 대조, 테스트 113개 CI
- **구성**: 설치 없는 정적 웹앱(JavaScript), 관리한계(I-MR)와 규격(USL·내부 기준) 분리, BGA 볼 이름·윗면/아랫면 보기, CSV 업로드 검증, 배합 이력(소재 입고~배합~사용 타임라인, 정방향 영향 범위, 재고·발주점, 선입선출 판정), 이산사건 시뮬레이션(CT 감마 산포·MTBF/MTTR·버퍼 막힘·배치·재작업, Web Worker), 공통 난수 투자 비교, 설비 동작 분석(Sequence CSV·간트·임계 경로·도면 위 병목 표시, 개선 기록 저장·JSON 공유, 동의어 기반 과거 조치 검색, LLM용 질문문), 휨 화면(상온·시험 온도 보정 기준 비교, 모듈 수별 허용 휨, 발표용 요약)

[▶ 앱 실행](https://thisissun93.github.io/Semiconductor_Test_socket/) · [GitHub](https://github.com/Thisissun93/Semiconductor_Test_socket)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Material Quality Intelligence](https://github.com/Thisissun93/Material_Quality_Intelligence)**
반도체 패키징 소재(언더필) 품질 분석
<a href="https://github.com/Thisissun93/Material_Quality_Intelligence"><img src="https://raw.githubusercontent.com/Thisissun93/Material_Quality_Intelligence/main/docs/img/overview.png" alt="Material Quality Intelligence"></a>
장비 출력 파일 자동 인식 → MSA·Cpk·SPC·T² → 공급사 CoA 검증 → 데이터로 채운 8D·SCAR, 조치 추적 → 재시험이 최초 부적합을 덮지 못하게 막는 OOS 조사·출하 판정
- **업무 성과**: 클레임 로트 1건의 조사 자료(6개 시스템, 61건)를 0.2초 안에 모음. 수작업으로 반나절 가까이 걸리던 일 ([측정](https://github.com/Thisissun93/Material_Quality_Intelligence/blob/main/docs/benchmark_investigation.md))
- **검증**: Gage R&R·Cpk·EWMA·CUSUM·T² 등 28개 항목을 독립 계산과 대조해 모두 일치 ([검증표](https://github.com/Thisissun93/Material_Quality_Intelligence/blob/main/docs/stats_validation.md))
- **구성**: OPC UA 설비 수집·FDC, 전자서명 출하 승인·감사 추적, 사내 LLM 어시스턴트(34문항 21% → 76%), PostgreSQL·Docker, 테스트 108개 CI

[▶ 앱 실행](https://materialqualityintelligence-dknsnjemfstfko4zluzplu.streamlit.app/) · [GitHub](https://github.com/Thisissun93/Material_Quality_Intelligence)

</td>
<td width="50%" valign="top">

**[CMP Manufacturing Intelligence](https://github.com/Thisissun93/CMP-Manufacturing-Intelligence)**
CMP 슬러리 Batch 이탈 원인 조사
<a href="https://github.com/Thisissun93/CMP-Manufacturing-Intelligence"><img src="https://raw.githubusercontent.com/Thisissun93/CMP-Manufacturing-Intelligence/main/docs/images/02_ph_additive_lot.png" alt="CMP Manufacturing Intelligence"></a>
원료 LOT·공정·설비·QC 이력 연결 → 원인 후보 좁히기 → 영향 범위(출하분) 추적 → CAPA 효과 검증
- **업무 성과**: 이탈 Batch 1건에서 원인 후보 원료 LOT(pH 이탈 7건 100% 집중)과 그 LOT으로 만들어 이미 출하된 2건까지 약 0.07초 (CSV 6종 6,039행) ([측정](https://github.com/Thisissun93/CMP-Manufacturing-Intelligence/blob/main/docs/BENCHMARK.md))
- **검증**: 공정능력·회귀·Spearman·분산성분 23개 값을 pandas·scipy·statsmodels 독립 계산과 대조해 모두 일치 ([검증](https://github.com/Thisissun93/CMP-Manufacturing-Intelligence/blob/main/VALIDATION.md))
- **구성**: 설치 없는 정적 웹앱(JavaScript), 출하 판정 테스트와 독립 계산 대조를 커밋마다 CI 실행

[▶ 앱 실행](https://thisissun93.github.io/CMP-Manufacturing-Intelligence/) · [GitHub](https://github.com/Thisissun93/CMP-Manufacturing-Intelligence)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Real Manufacturing Intelligence](https://github.com/Thisissun93/Real_Manufacturing_AI)**
ABF 제조 이력 조사 · 예방보전
<a href="https://github.com/Thisissun93/Real_Manufacturing_AI"><img src="https://raw.githubusercontent.com/Thisissun93/Real_Manufacturing_AI/main/images/dashboard_main.png" alt="Real Manufacturing Intelligence"></a>
LOT 이력·온도 프로파일·AOI 불량 지도 → 원인 후보와 확인 시험 → Random Forest·SHAP 기반 예방보전, 8D·조사 보고서
- **업무 성과**: LOT ID 하나로 설비 이력 10건·AOI 1,600 유닛·동일 조건 LOT 74개를 대조해 원인 후보 4개까지 약 0.7초, 원인 유형 9종 시나리오 27/27 통과 ([측정](https://github.com/Thisissun93/Real_Manufacturing_AI/blob/main/docs/BENCHMARK.md))
- **검증**: ANOVA·Tukey·Cp/Cpk·Gage R&R·I-MR 164개 항목을 JMP 19 결과와 대조해 모두 일치 ([대조표](https://github.com/Thisissun93/Real_Manufacturing_AI/blob/main/docs/jmp_crosscheck.md))
- **구성**: 시간순 검증으로 학습·평가 누출 차단, 확인시험·검토 기록 게이트, 테스트 295개 CI

[▶ 앱 실행](https://realmanufacturingai-gqmhke2ybcjhdrsndjsh2e.streamlit.app/) · [GitHub](https://github.com/Thisissun93/Real_Manufacturing_AI)

</td>
<td width="50%" valign="top">

**[Semiconductor Wet Cleaning System](https://github.com/Thisissun93/semiconductor_wet_cleaning_system)**
반도체 습식 세정 공정 모니터링
<a href="https://github.com/Thisissun93/semiconductor_wet_cleaning_system"><img src="https://raw.githubusercontent.com/Thisissun93/semiconductor_wet_cleaning_system/main/images/dashboard_main.png" alt="Semiconductor Wet Cleaning System"></a>
MES 데이터 → 이상 감지·원인 분석·조치 추천 → SPC(I-MR, Cp/Cpk·Pp/Ppk) → 설비 이상 예측(SHAP), PDF 보고서
- **업무 성과**: LOT 120개 × 항목 17개(2,040건) 판정 → 원인 후보 → 조치 추천까지 약 0.15초 ([측정](https://github.com/Thisissun93/semiconductor_wet_cleaning_system/blob/main/docs/BENCHMARK.md))
- **검증**: SPC 84값·판정 등급 2,040건·예측 특징량 3,888값을 독립 재계산과 대조해 일치. 대조 중 등급 역전 8건을 찾아 수정 ([검증표](https://github.com/Thisissun93/semiconductor_wet_cleaning_system/blob/main/docs/stats_validation.md))
- **구성**: SQLite MES 스키마, 예측 모델 평가 한계(기준선 대비)를 수치로 공개, 테스트 45개 CI

[▶ 앱 실행](https://semiconductor-wet-cleaning-system.streamlit.app) · [GitHub](https://github.com/Thisissun93/semiconductor_wet_cleaning_system)

</td>
</tr>
</table>

---

### 💼 경력

**대덕전자** · FC-BGA / ABF Package Substrate 공정·품질 엔지니어 (2020 – 2026)
- 검사 협력사 Audit, FT-IR 라이브러리 구축 → 후이물 불량률 **1.1% → 0.4%**
- ABF Annealing을 Batch 오븐에서 Vertical Oven으로 전환, 투입·배출 자동화
- ABF 3rd Lamination Set-up
- 습식 전처리 약품 신규 평가·표준화 → 국내 2번째 Automotive向 양산 승인
- 고객 8D 대응(ABF Delamination etc), JMP 기반 DOE·ANOVA·SPC, 소재 Qualification
- 이물 설비 공통 제작 사양서, 양산 관리 규정, 클린룸/세정기 표준 제/개정
- FMEA, CP, OCAP, SOP 등 표준 제/개정

### 📜 자격
6시그마 Black Belt · Professional Scrum Master I

### 📫 연락
phaeton4890@gmail.com
