# 학교 수업

[← 프로필과 전체 프로젝트](https://github.com/hye-one-05) · [과목별 프로젝트](#과목별-프로젝트) · [전공 과제와 실습](#전공-과제와-실습)

## 과목별 프로젝트

| 프로젝트 | 시기 | 작업 내용과 담당 범위 | 결과물 |
|---|---|---|---|
| [뇌교종 XAI](https://github.com/hye-one-05/glioma-xai) | 2026년 2학기, 11월 분석 | 임상 특성만 사용한 모델과 유전자 변이를 추가한 모델을 비교하고 SHAP으로 예측 근거를 살폈습니다. 같은 시험 표본 168건에서 ROC-AUC는 각각 0.8141과 0.9265였습니다. | [기본 분석 노트북](https://github.com/hye-one-05/glioma-xai/blob/main/notebooks/Glioma_XAI_Analysis.ipynb) · [심화 분석 노트북](https://github.com/hye-one-05/glioma-xai/blob/main/notebooks/Glioma_XAI_Extended.ipynb) |
| [EYES · 시각장애인 상품 구매 보조](https://github.com/hye-one-05/eyes-shopping) | 2026년 2학기 | 상품 표시 정보를 사용자의 알레르기·기피 성분과 대조해 음성으로 안내하는 웹서비스를 구현했습니다. 공개 예시는 API 키 없이 실행할 수 있습니다. | [설치와 실행](https://github.com/hye-one-05/eyes-shopping#빠른-실행) · [서비스 코드](https://github.com/hye-one-05/eyes-shopping/blob/main/app.py) |
| [졸업요건 챗봇용 규정 검색](course-projects/graduation-search/README.md) | 2026년 2학기 | 질문과 가상 규정에서 일치하는 두 글자 쌍의 비율로 조항을 정렬했습니다. 공개 코드는 근거 조항 검색까지 다룹니다. | [검색 코드](course-projects/graduation-search/src/search.py) · [가상 규정](course-projects/graduation-search/examples/rules.json) |
| [IMAD-Net · 영상 이상행동 탐지](course-projects/imad-net/README.md) | 2026.06 | 팀의 최종 발표를 맡아 영상 구간별 이상 점수로 경보 시점을 찾는 과정과 탐지하지 못한 사례를 설명했습니다. | [점수 후처리 코드](course-projects/imad-net/src/demo.py) · [가상 구간 점수](course-projects/imad-net/examples/segments.csv) |
| [Steam 게임 흥행 요인 분석](course-projects/steam-analysis/README.md) | 2025년 1학기 | **R 수업 팀 프로젝트**로 게임 가격·장르·리뷰의 관계를 분석했습니다. 리뷰 수를 흥행 지표로 삼고 장르별 긍정 리뷰 비율을 비교했습니다. | [R 분석 코드](course-projects/steam-analysis/src/demo.R) · [가상 게임 데이터](course-projects/steam-analysis/examples/games.csv) |
| [NEST · 육아 친화 주거 기획](course-projects/family-housing/README.md) | 2024년 2학기 | 자녀의 성장 단계에 따라 공동 주거 가구의 돌봄·이주 지원과 기존 주거 가구의 교육비 지원을 비교했습니다. | [주거안 비교 화면 HTML](course-projects/family-housing/index.html) |

## 전공 과제와 실습

| 과제 | 시기 | 구현 내용 | 결과물 |
|---|---|---|---|
| [생성형 AI 관련 한국어 댓글 분석](assignments-and-labs/comment-cleaning/README.md) | 2026년 2학기 | 댓글에서 HTML 태그와 URL을 제거하고 문장부호를 보존했습니다. | [전처리 코드](assignments-and-labs/comment-cleaning/src/clean_comments.py) · [가상 댓글](assignments-and-labs/comment-cleaning/examples/comments.json) |
| [분기별 가스 생산량 예측](assignments-and-labs/seasonal-forecast/README.md) | 2026년 2학기 | 호주 분기별 가스 생산량을 계절 ARIMA와 ETS로 예측하고 학습에서 제외한 마지막 8분기의 오차를 비교했습니다. | [예측 코드](assignments-and-labs/seasonal-forecast/src/demo.py) · [합성 데이터](assignments-and-labs/seasonal-forecast/examples/quarters.csv) |
| [와인 품질 분류](assignments-and-labs/wine-quality/README.md) | 2026년 1학기 | 품질 점수 6점을 기준으로 등급을 나누고 로지스틱 회귀로 와인의 특성과 등급 간 관계를 분석했습니다. | [분류 코드](assignments-and-labs/wine-quality/src/demo.py) · [합성 데이터](assignments-and-labs/wine-quality/examples/wine.csv) |
| [스마트폰 움직임 분류용 특징 추출](assignments-and-labs/motion-features/README.md) | 2026년 1학기 | 3축 가속도의 크기를 구하고 미리 지정한 구간별로 평균, RMS, RSS를 계산했습니다. | [특징 계산 코드](assignments-and-labs/motion-features/src/features.py) · [가상 센서 기록](assignments-and-labs/motion-features/examples/motion.csv) |
| [매장 결제 키오스크](assignments-and-labs/checkout-kiosk/README.md) | 2025년 1학기 | 성인·학생 인원, 결제 수단, 예약금 납부 여부를 반영해 최종 결제액을 계산했습니다. | [결제 프로그램](assignments-and-labs/checkout-kiosk/src/checkout.py) |
| [PHROG · 개구리 점프 게임](assignments-and-labs/phrog-game/README.md) | 2024년 1학기 | 공개 Scratch 게임을 활용한 팀 과제에서 점수 처리와 재시작 동작을 다뤘습니다. | [Scratch 게임 파일](assignments-and-labs/phrog-game/PHROG.sb3) · [원작과 이용 조건](assignments-and-labs/phrog-game/README.md#출처와-이용-조건) |
| [배송 위치 군집화](assignments-and-labs/delivery-clusters/README.md) | 2024년 1학기 | Orange에서 좌표를 k-means로 묶고 산점도와 지도에서 배송 지점의 분포를 살폈습니다. | [Orange 워크플로](assignments-and-labs/delivery-clusters/src/workflow.ows) · [가상 좌표](assignments-and-labs/delivery-clusters/examples/locations.csv) |
