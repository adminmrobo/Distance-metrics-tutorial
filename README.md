**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 하루의 실험실 : 시아와 모아는 얼마나 멀까 (거리 척도 9가지)

**AHNBOAT LAB · 조수 하루의 3차원 실험실 · EP.04** — 랩타운 2층 실험 방의 실험대 (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

실험조수 하루가 시아와 모아 사이의 거리를 아홉 가지 자로 재고, 숫자와 그림으로 설명합니다. 두 편으로 나눴습니다.

- **1부 · 공간 속 거리** (공개): https://adminmrobo.github.io/Distance-metrics-tutorial/
- **2부 · 같은 것인가** (공개): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — 해밍 · 자카드 · 쇠렌센-다이스 + AI 모델
- 연구실 홈: https://www.ahnboat.xyz/

![1부 표지](images/cover_part1.webp)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 1부에서 무엇을 하나

질문은 하나입니다. **시아와 모아는 얼마나 멀까?** 답은 자를 바꿀 때마다 달라집니다.

| 장면 | 자 | 데이터 | 값 |
|---|---|---|---:|
| 어디에 있나 | 유클리드 | 시아 (4, 0, 10), 모아 (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | 맨해튼 | 축을 따라 꺾어 걷기 | 16 |
| | 체비쇼프 | 가장 많이 움직인 축 | 8 |
| | 민코프스키 | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| 무엇을 말했나 | 코사인 | 하루 피규어 후기의 낱말 횟수 (표정, 도색, 배송): 시아 (2, 1, 0), 모아 (6, 2, 0) | **0.990** (각도 8.1°, 끝과 끝 유클리드 4.123) |
| 어디에 사나 | 하버사인 | 서울 (37.5665, 126.9780), 런던 (51.5072, −0.1276), 반지름 6,371 km | **8,857 km** (지구 속 직선 8,161 km) |

핵심 숫자는 **9.899 · 0.990 · 8,857 km**입니다. 같은 두 사람 사이라도 늘 체비쇼프 ≤ 유클리드 ≤ 맨해튼이고, 민코프스키 거리는 p를 키울수록 줄어 체비쇼프 8에 다가갑니다.

후기 여섯 개는 하루 연구실 가상 상품(하루 2등신 미니 피규어)의 예시 후기입니다. 코사인으로 재면 표정(시아·모아 0.990), 도색(초파리·박사 0.894), 배송(주판봇·X1 0.894) 세 묶음으로 모입니다.

## 페이지 구성 (1부: 만화 + 10개 파트, 대사 35개)

0. 만화로 보는 상황 (4장 → 마지막 장에서 좌표 방으로 전환) · 1. 인트로: 답이 여섯 개 · 2. 곧게 재기: 유클리드 (3D) · 3. 다른 자: 맨해튼·체비쇼프 (3D) · 4. 자의 모양: 민코프스키 (3D, 거리가 1인 면) · 5. 무엇을 말했나: 코사인 (3D) · 6. 비슷한 후기 묶기 (3D + 코사인 행렬) · 7. 둥근 땅: 하버사인 (3D 지구본) · 8. 코드: 자마다 한 줄 · 9. 결과: 여섯 개의 답 · 10. 정리와 대가 → **1부 CLEAR!** (자 카드 6장 획득, 남은 3장은 '2부에서 열려요', 2부로 가기 버튼)

3D 장면은 x(오른쪽, `#e4572e`)·y(위, `#2a9d6f`)·z(`#1f8fd6`) 오른손 좌표계 위에 캔버스로 직접 그립니다. 민코프스키 곡선과 '거리가 1인 면', 지구본 위 호는 같은 숫자로 페이지 안에서 계산합니다.

## 2부에서 무엇을 하나

질문은 **시아와 모아가 가져온 것이 같은 것인가?** 입니다.

| 장면 | 자 | 데이터 | 값 |
|---|---|---|---:|
| 쉬운 판 도장 | 해밍 | 박사 얼굴 도장(캐릭터 팩 박사 E13) → 흑백 32 × 32 = 1,024점. 모아 위작은 흰 앞머리 줄이 빠짐 | 시아 13점 · 모아 67점 |
| 어려운 판 도장 | 해밍 | 진품 인쇄 400장(누르는 힘·번짐·잉크 빠짐) vs 위작 400장(새김 1px 어긋남), 학습 600 · 시험 200 | 기준선 26점 → 정확도 **0.900** |
| | AI 모델 | 로지스틱 회귀(C = 0.5), 입력 = '더 묻은 점'·'빠진 점' 지도 2,048개 | 정확도 **1.000** (200장 중 200장) |
| | | 시아 진품 30점(해밍은 위작 판정) · 모아 위작 19점(해밍은 진품 판정) | 위작 확률 0.070 · 0.974 |
| | 학습 곡선 | 학습 장 수 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| 피규어 | 자카드 · 다이스 | 하루 2등신 미니 피규어 블록 모형 24 × 24 × 24 (공식 1,204블록) | 모아 정품 0.996 · 0.998 / 시아 해적판 0.705 · **0.827** |

2부도 만화 4장(박사가 하루 포스터에 얼굴 도장을 찍음 → 시아·모아가 각자 진품이라며 들고 옴 → 돋보기로 비교 → AI 모델 홀로그램)으로 상황을 먼저 보여 주고 좌표 방으로 넘어갑니다.

끝까지 보면 **EP.04 CLEAR!** 이벤트가 열립니다. 먼저 '완주 인증서'에 박사 도장(등록 원본 인영, 원본과 다른 점 0점)이 쾅 찍히고, 이어서 자 아홉 개 카드(값은 실험 기록에서)가 한 장씩 뒤집히고, 처음부터 · 1부 다시 보기 · 2층 실험실로 가는 버튼이 나옵니다.

핵심 숫자는 **0.900 · 1.000 · 0.827**입니다. 피규어는 하루 연구실 가상 상품입니다.

## 폴더

| 경로 | 내용 |
|---|---|
| `index.html` | 1부 완성 페이지 (한 파일) |
| `part2/index.html` | 2부 완성 페이지 (한 파일) |
| `images/` | 표지(1부·2부), 홈 카드 썸네일 (WebP, 960px) |
| `data/distance_run.json` | 실험 기록 (1부·2부 공통): 위치 거리, 후기 벡터·코사인 행렬, 도장 인영, 피규어 블록 겹침, 지구 위 거리 |
| `data/haru_lines_part1.json` | 1부 하루 대사 [화면용, 읽기용] |
| `data/haru_exp_part1.json` | 1부 대사별 표정 키 |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | 2부 대사와 표정 키 (36개) |
| `data/comic_part1.json` · `data/comic_part2.json` | 0번 파트 만화 4장: 그림 이름, 말하는 사람, 대사 |
| `images/comic/` | 만화 그림(`p1_01_room.webp` …). 없는 그림은 그 편 표지로 대신 보여 줌 |
| `data/sprites.json` | 하루 표정 7장(216px) + 시아·모아 얼굴(96px) |
| `tools/experiment.py` | 재현 코드 (numpy·Pillow·scikit-learn, 시드 4). 두 번 돌려도 같은 파일 |
| `tools/sprites.py` | 캐릭터 팩에서 그림 만들기 |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | 1부 페이지 틀과 장면 |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | 2부 페이지 틀과 장면 (도장 돋을새김, 다른 점 기둥, 해밍 분포, 가중치 기둥, 피규어 블록) |
| `tools/comic.js` | 0번 파트 만화 장면과 좌표 방 전환 (1부·2부 공통) |
| `tools/end.js` | 마지막 대사 뒤 클리어 이벤트: 픽셀 색종이, 자 카드가 한 장씩 뒤집힘, 다음 길 버튼 (1부·2부 공통) |
| `tools/build_page.py` | 틀 + 데이터 → `index.html`, `part2/index.html` |

다시 만들기 (저장소 맨 위 폴더, 옆에 `../fruitfly-lab-expressions`가 있을 때):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 출처

- 아이디어: 거리 척도 9가지(Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice)를 한 장에 모은 인포그래픽 'Distance metrics'(@mathemetica 표기). 원본 그림과 숫자는 쓰지 않았고, 시아·모아의 좌표·후기·도시를 새로 정해 다시 계산했습니다.
- 그림: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) 캐릭터 팩. 하루 표정 E07 설명, E01 기쁨, E08 안내, E04 놀람, E09 생각, E12 응원, E10 확인, 시아·모아 E01 기쁨. 표지는 캐릭터 팩 원형을 바탕으로 만든 16비트 픽셀아트입니다.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: How Far Apart Are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — the experiment room on the second floor of Lab Town, lab bench (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Assistant Haru measures the distance between Sia and Moa with nine kinds of rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address keeps that version.
- Append `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

There is one question: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk along the axes | 16 |
| | Chebyshev | Largest axis | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts from Haru's figure reviews (expression, paint, delivery): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, endpoint-to-endpoint Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews for Haru's lab virtual product (a 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia and Moa 0.990), paint (Fruit Fly Researcher and Doctor 0.894), and delivery (AbaBot and X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. The situation in comic form (4 panels → the last panel moves into the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan and Chebyshev (3D) · 4. The shape of the ruler: Minkowski (3D, the surface where distance is 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: Haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (six ruler cards earned; the remaining three say 'opens in Part 2', with a button to Part 2)

The 3D scenes are drawn directly on a canvas in a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), and z (`#1f8fd6`). The Minkowski curve, the 'surface where distance is 1', and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Doctor's face stamp (character pack Doctor E13) → black-and-white 32 × 32 = 1,024 points. Moa's forgery is missing the white bangs line. | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (pressure, smudging, ink loss) vs 400 forgeries (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Logistic regression (C = 0.5), input = 2,048 'extra' and 'missing' ink maps | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming calls it a forgery) · Moa's forgery 19 points (Hamming calls it genuine) | Forgery probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Haru chibi figure block model 24 × 24 × 24 (official 1,204 blocks) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also opens with the four-panel comic (the Doctor stamps Haru's poster with his face → Sia and Moa each bring one, insisting it is genuine → comparison with a magnifier → AI model hologram), then moves into the coordinate room.

Read to the end and the **EP.04 CLEAR!** event opens. First the Doctor's stamp (registered original impression, 0 points of difference) slams onto the 'completion certificate', then the nine ruler cards (values taken from the experiment records) flip over one by one, and buttons appear for Start over, Replay Part 1, and Go to the second-floor lab.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Content |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Part 1 & 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 & 2): position distances, review vectors and cosine matrix, stamp impressions, figure block overlaps, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for screen reading] |
| `data/haru_exp_part1.json` | Expression keys per Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression keys (36 lines) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). If a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Seven Haru expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy · Pillow · scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and the move into the coordinate room (shared by Parts 1 & 2) |
| `tools/end.js` | Clear event after the final line: pixel confetti, ruler cards flipping one by one, next-path buttons (shared by Parts 1 & 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (from the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Sources

- Idea: an infographic 'Distance metrics' collecting nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia's and Moa's coordinates, reviews, and cities were newly chosen and recalculated.
- Pictures: from the [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheering, E10 confirmation, and Sia and Moa E01 joy. The cover is 16-bit pixel art based on the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru's Lab: How far are Xia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — Experiment desk in the 2nd floor lab of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Xia and Moa with nine rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and 6 foreign-language editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address stays as is.
- Append `?lang=en` (etc.) to the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

One question: **How far apart are Xia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Where it lives | 欧氏 | Xia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | 曼哈顿 | Walking along the axes | 16 |
| | 切比雪夫 | 最大的轴 | 8 |
| | 闵可夫斯基 | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | 余弦 | Word counts in Haru's figure reviews (expression, paint, shipping): Xia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | 哈弗辛 | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through Earth 8,161 km) |

Key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and Minkowski distance shrinks as p grows, approaching Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Xia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comic (4 panels → transitions to the coordinate room at the last panel) · 1. Intro: six answers · 2. Straight measuring: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, surface at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance-1 surface', and arcs on the globe are calculated on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Xia and Moa brought the same?**

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Easy panel stamp | 汉明 | 博士脸部印章（角色包 博士 E13）→ 黑白 32 × 32 = 1,024点。茉雅伪造品缺少白色刘海线条 | Xia 13 points · Moa 67 points |
| Hard panel stamp | 汉明 | 400 genuine prints (pressure, smudge, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI 模型 | 逻辑回归（C = 0.5），输入 = “多出的点”“缺失的点”两张地图共2,048个 | Accuracy **1.000** (200 of 200) |
| | | Xia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学习曲线 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | 小助手2头身迷你手办积木模型 24 × 24 × 24（官方1,204块） | Moa genuine 0.996 · 0.998 / Xia bootleg 0.705 · **0.827** |

Part 2 also starts with the 4-panel comic (Dr. stamps his face on Haru's poster → Xia and Moa each bring one claiming it's genuine → compare with a magnifying glass → AI model hologram), then moves to the coordinate room.

Watch to the end to unlock the **EP.04 CLEAR!** event. First the 'completion certificate' gets stamped with Dr.'s seal (registered original impression, 0 difference from original), then nine ruler cards (values from the lab records) flip one by one, and buttons for Start over · Replay Part 1 · Go to 2nd floor lab appear.

Key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 complete page (single file) |
| `part2/index.html` | Part 2 complete page (single file) |
| `images/` | Covers (Part 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (common to Part 1·2): position distances, review vectors·cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for screen, reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures show the part cover instead |
| `data/sprites.json` | Haru 7 expression images (216px) + Xia·Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (common to Part 1·2) |
| `tools/end.js` | Clear event after final line: pixel confetti, ruler cards flip one by one, next-path buttons (common to Part 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (in the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出处

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figure and numbers were not used; Xia and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Xia·Moa E01 joy. Cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# Haru's Lab: How far apart are Shia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — the experiment table in the second-floor lab room of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Experiment assistant Haru measures the distance between Shia and Moa with nine kinds of rulers and explains with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What we do in Part 1

There is one question: **How far apart are Shia and Moa?** The answer changes each time the ruler changes.

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Where it lives | ユークリッド | Shia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | マンハッタン | Walking bent along the axes | 16 |
| | チェビシェフ | いちばん大きく動いた軸 | 8 |
| | ミンコフスキー | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | コサイン | Word counts from Haru's figure reviews (expression, paint, shipping): Shia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, Euclidean between the tips 4.123) |
| Where they live | ハーサイン | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine they group into three clusters: expression (Shia·Moa 0.990), paint (fruit fly·Hakase 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. Situation in comic (4 panels → last panel moves to the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, the remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over an x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`) right-handed coordinate system. The Minkowski curves, the 'faces at distance 1', and the arcs on the globe are computed on the page from the same numbers.

## What we do in Part 2

The question is **Are the things Shia and Moa brought the same?**

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Easy version stamp | ハミング | 博士の顔スタンプ(キャラクターパック 博士 E13) → 白黒 32 × 32 = 1,024点。モアの贋作は白い前髪の線が抜けている | Shia 13 points · Moa 67 points |
| Hard version stamp | ハミング | 400 genuine prints (pressure, smearing, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AIモデル | ロジスティック回帰(C = 0.5)、入力 = 「余分に付いた点」「抜けた点」のマップ 2,048枚 | Accuracy **1.000** (200 out of 200) |
| | | Shia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学習曲線 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | ハル 2頭身ミニフィギュア ブロック模型 24 × 24 × 24(公式 1,204ブロック) | Moa genuine 0.996 · 0.998 / Shia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in a 4-panel comic (Hakase stamps his face on Haru's poster → Shia and Moa each bring one claiming it is genuine → compare with a magnifying glass → AI model hologram) and then moves to the coordinate room.

Watch to the end to open the **EP.04 CLEAR!** event. First, Hakase's seal (registered original impression, 0 differences from the original) stamps the completion certificate, then the nine ruler cards (values from the experiment records) flip over one by one, and buttons for start over · replay Part 1 · go to the second-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Parts 1 and 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 and 2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on the Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for display, for reading] |
| `data/haru_exp_part1.json` | Expression key for each Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression key (36 items) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Where a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Haru's 7 expressions (216px) + Shia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scene and transition to the coordinate room (shared by Parts 1 and 2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1 and 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (the top folder of the repository, with `../fruitfly-lab-expressions` next to it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出典

- Idea: an infographic 'Distance metrics' (notation by @mathemetica) gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet. The original pictures and numbers were not used; Shia's and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru's expressions E07 explaining, E01 joy, E08 guiding, E04 surprise, E09 thinking, E12 cheering, E10 confirming, Shia·Moa E01 joy. The cover is 16-bit pixel art made from the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: Sia va Moa qanchalik uzoqda (9 xil masofa o‘lchovi)

**AHNBOAT LAB · yordamchi Haruning 3D laboratoriyasi · EP.04** — labtown 2-qavat tajriba xonasidagi stol (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru Sia va Moa orasidagi masofani to‘qqiz xil o‘q bilan o‘lchaydi, raqamlar va rasmlar bilan tushuntiradi. Ikki qismga bo‘lingan.

- **1-qism · Fazodagi masofa** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html
- **2-qism · Bir xilmi** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Xemming · Jakkard · Sørensen–Dice + AI model
- Laboratoriya bosh sahifasi: https://www.ahnboat.xyz/

![1-qism muqovasi](images/cover_part1.webp)

## Til

Bu seriyani koreyscha asl nusxada va 6 ta chet el tilida ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qismda nima qilamiz

Savol bitta: **Sia va Moa qanchalik uzoqda?** Javob o‘lchovni almashtirganda har safar boshqacha bo‘ladi.

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Qayerda turishadi | Evklid | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manxetten | O‘qlar bo‘ylab burilib yurish | 16 |
| | Chebishev | Eng koʻp siljigan oʻq | 8 |
| | Minkovskiy | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Nima deyishdi | Kosinus | Haru figura sharhlaridagi so‘zlar soni (ifoda, bo‘yoq, yetkazib berish): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (burchak 8.1°, uchlari orasidagi Evklid 4.123) |
| Qayerda yashashadi | Garsinus | Seul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (Yer ichidagi to‘g‘ri chiziq 8,161 km) |

Asosiy raqamlar **9.899 · 0.990 · 8,857 km**. Bir xil ikki kishi orasida ham doim Chebyshev ≤ Evklid ≤ Manxetten, Minkovskiy masofasi p oshgani sayin kamayib Chebyshev 8 ga yaqinlashadi.

Oltita sharh Haru laboratoriyasining virtual mahsuloti (Haru 2 boshli mini figura) uchun namunaviy sharhlar. Kosinus bilan o‘lchansa ular uchta guruhga yig‘iladi: ifoda (Sia·Moa 0.990), bo‘yoq (qo‘ng‘iz·doktor 0.894), yetkazib berish (abacus·X1 0.894).

## Sahifa tuzilishi (1-qism: komiks + 10 ta qism, 35 ta replika)

0. Komiksda vaziyat (4 kadr → oxirgi kadrda koordinatalar xonasiga o‘tish) · 1. Kirish: javoblar oltita · 2. To‘g‘ri o‘lchash: Evklid (3D) · 3. Boshqa o‘lchov: Manxetten, Chebyshev (3D) · 4. O‘lchov shakli: Minkovskiy (3D, masofasi 1 bo‘lgan sirt) · 5. Nima deyishdi: kosinus (3D) · 6. O‘xshash sharhlarni guruhlash (3D + kosinus matritsasi) · 7. Yumaloq yer: Havesin (3D globus) · 8. Kod: har bir o‘lchov uchun bir qator · 9. Natija: oltita javob · 10. Xulosa va narx → **1-qism CLEAR!** (6 ta o‘lchov kartasi olinadi, qolgan 3 tasi “2-qismda ochiladi”, 2-qismga o‘tish tugmasi)

3D sahna x (o‘ngga, `#e4572e`), y (yuqoriga, `#2a9d6f`), z (`#1f8fd6`) o‘ng qo‘l koordinatalar tizimida to‘g‘ridan-to‘g‘ri canvasda chiziladi. Minkovskiy egri chizig‘i va ‘masofasi 1 bo‘lgan sirt’, globusdagi yoy bir xil raqamlar bilan sahifa ichida hisoblanadi.

## 2-qismda nima qilamiz

Savol: **Sia va Moa olib kelgan narsalar bir xilmi?**

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Oson sinov muhri | Xemming | Doktor yuz muhri (xarakter to‘plami Doktor E13) → qora-oq 32 × 32 = 1 024 nuqta. Moaning soxta nusxasida oq old chiziq tushib qolgan | Sia 13 nuqta · Moa 67 nuqta |
| Qiyin sinov muhri | Xemming | Original bosma 400 dona (bosim, bo‘yalish, siyoh yetishmasligi) va soxta 400 dona (o‘yma 1px siljigan), o‘rganish 600 · sinov 200 | Boshlang‘ich chiziq 26 nuqta → aniqlik **0.900** |
| | AI modeli | Logistik regressiya (C = 0.5), kirish = «ortiqcha nuqtalar» va «yetishmayotgan nuqtalar» xaritalarining 2 048 ta qiymati | Aniqlik **1.000** (200 tadan 200 ta) |
| | | Sia originali 30 nuqta (Xemming soxta deb baholagan) · Moa soxtasi 19 nuqta (Xemming original deb baholagan) | Soxta ehtimoli 0.070 · 0.974 |
| | Oʻrganish egri chizigʻi | O‘rganish soni 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figura | Jakkard · Dice | Haru 2-proporsiyali mini-figurka blok modeli 24 × 24 × 24 (rasmiy 1 204 blok) | Moa originali 0.996 · 0.998 / Sia nusxasi 0.705 · **0.827** |

2-qism ham komiks 4 kadr bilan boshlanadi (doktor Haru posteriga yuz muhri bosadi → Sia va Moa har biri o‘zini original deb olib keladi → lupa bilan solishtirish → AI model golografiyasi), keyin koordinatalar xonasiga o‘tiladi.

Oxirigacha o‘qisangiz **EP.04 CLEAR!** tadbiri ochiladi. Avval ‘tugallash sertifikati’ga doktor muhri (ro‘yxatdagi asl muhr, asl nusxadan farq 0 ball) bosiladi, keyin o‘qlar kartalari (qiymatlar tajriba yozuvlaridan) bir-bir ochiladi, so‘ng boshidan · 1-qismni qayta ko‘rish · 2-qavat laboratoriyasiga o‘tish tugmalari chiqadi.

Asosiy raqamlar **0.900 · 1.000 · 0.827**. Figura Haru laboratoriyasining virtual mahsulotidir.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | 1-qism tayyor sahifa (bitta fayl) |
| `part2/index.html` | 2-qism tayyor sahifa (bitta fayl) |
| `images/` | Muqovalar (1-qism va 2-qism), bosh sahifa kartasi rasmlari (WebP, 960px) |
| `data/distance_run.json` | Tajriba yozuvlari (1 va 2-qism umumiy): masofa, sharh vektorlari va kosinus matritsasi, muhr ko‘rinishi, figura bloklari ustma-ustligi, Yer ustidagi masofa |
| `data/haru_lines_part1.json` | 1-qism Haru replikalari [ekran uchun, o‘qish uchun] |
| `data/haru_exp_part1.json` | 1-qism har bir replika uchun ifoda kaliti |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | 2-qism replikalari va ifoda kaliti (36 ta) |
| `data/comic_part1.json` · `data/comic_part2.json` | 0-qism komiksining 4 kadri: rasm nomi, gapiruvchi, replika |
| `images/comic/` | Komiks rasmlari (`p1_01_room.webp` …). Rasm yo‘q bo‘lsa, shu qism muqovasi ko‘rsatiladi |
| `data/sprites.json` | Haru 7 ifoda rasmi (216px) + Sia va Moa yuzlari (96px) |
| `tools/experiment.py` | Qayta yaratish kodi (numpy·Pillow·scikit-learn, seed 4). Ikki marta ishga tushirilsa ham bir xil fayl chiqadi |
| `tools/sprites.py` | Xarakter to‘plamidan rasm yaratish |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | 1-qism sahifa shabloni va sahnalari |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | 2-qism sahifa shabloni va sahnalari (muhr bo‘rtma tasviri, ortiqcha nuqtalar ustuni, Xemming taqsimoti, og‘irlik ustuni, figura bloklari) |
| `tools/comic.js` | 0-qism komiks sahnalari va koordinatalar xonasiga o‘tish (1 va 2-qism umumiy) |
| `tools/end.js` | Oxirgi replikadan keyingi tugallash tadbiri: piksel qog‘oz parchalari, o‘lchov kartalari birma-bir ochiladi, keyingi yo‘l tugmasi (1 va 2-qism umumiy) |
| `tools/build_page.py` | Shablon + ma’lumot → `index.html`, `part2/index.html` |

Qayta yaratish (repozitoriyning yuqori papkasida, yonida `../fruitfly-lab-expressions` bo‘lsa):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Manba

- G‘oya: 9 ta masofa o‘lchovi (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) bitta rasmda to‘plangan ‘Distance metrics’ infografikasi (@mathemetica yozuvi). Asl rasm va raqamlar ishlatilmadi, Sia va Moaning koordinatalari, sharhlari va shaharlari yangidan belgilanib qayta hisoblandi.
- Rasmlar: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter to‘plami. Haru ifodalari E07 tushuntirish, E01 quvonch, E08 yo‘riqnoma, E04 hayrat, E09 o‘ylash, E12 ruhlantirish, E10 tasdiqlash, Sia·Moa E01 quvonch. Muqova xarakter to‘plami asosida yaratilgan 16-bit piksel san’at.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: как далеко Сия и Моа (9 метрик расстояния)

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.04** — лабораторный стол (5, 0, 5) во 2-м этаже лабораторного городка: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару измеряет расстояние между Сией и Моа девятью линейками и объясняет это цифрами и рисунками. Материал разделён на две части.

- **Часть 1 · Расстояние в пространстве** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html
- **Часть 2 · Одно ли это** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Хэмминг · Жаккар · Соренсен–Dice + модель ИИ
- Главная лаборатории: https://www.ahnboat.xyz/

![Обложка части 1](images/cover_part1.webp)

## Язык

Этот цикл доступен на корейском оригинале и на 6 языках перевода.

- Выбрать можно в меню вверху страницы (🌐 поле выбора языка) или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на нём. Если вы открыли адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делаем в части 1

Вопрос один: **насколько далеко Сия и Моа?** Ответ меняется при каждой смене линейки.

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Где находятся | Евклидово | Сия (4, 0, 10), Моа (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Манхэттенское | Путь по осям зигзагом | 16 |
| | Чебышёвское | Самая большая ось | 8 |
| | Минковский | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Что они сказали | Косинус | Счёт слов в отзывах Хару о фигурке (выражение, покраска, доставка): Сия (2, 1, 0), Моа (6, 2, 0) | **0,990** (угол 8,1°, расстояние между концами по евклиду 4,123) |
| Где живут | Гаверсинус | Сеул (37,5665, 126,9780), Лондон (51,5072, −0,1276), радиус 6 371 км | **8 857 км** (прямая сквозь Землю 8 161 км) |

Главные числа — **9.899 · 0.990 · 8 857 км**. Для одной и той же пары всегда Чебышёв ≤ евклидово ≤ манхэттенское, а расстояние Минковского с ростом p уменьшается и приближается к чебышёвскому 8.

Шесть отзывов — примеры отзывов на вымышленный товар лаборатории Хару (миниатюрная фигурка Хару в два роста). Измеренные косинусом, они собираются в три группы: выражение лица (Сия и Моа, 0,990), окраска (Жук-дрозофила и доктор, 0,894) и доставка (АбаБот и X1, 0,894).

## Структура страницы (часть 1: комикс + 10 частей, 35 реплик)

0. Ситуация в комиксе (4 кадра → в последнем переход в комнату координат) · 1. Введение: шесть ответов · 2. Прямая линейка: Евклид (3D) · 3. Другие линейки: Манхэттен и Чебышёв (3D) · 4. Форма линейки: Минковский (3D, поверхность расстояния 1) · 5. Что сказали: косинус (3D) · 6. Группировка похожих отзывов (3D + матрица косинусов) · 7. Круглая Земля: гаверсин (3D глобус) · 8. Код: по строке на метрику · 9. Итог: шесть ответов · 10. Вывод и цена → **ЧАСТЬ 1 ПРОЙДЕНА!** (получено 6 карточек линеек, оставшиеся 3 «откроются во второй части», кнопка перехода ко второй части)

3D-сцены рисуются прямо на холсте в правосторонней системе координат: x (вправо, `#e4572e`), y (вверх, `#2a9d6f`), z (`#1f8fd6`). Кривая Минковского, «поверхность расстояния 1» и дуга на глобусе считаются на странице по тем же числам.

## Что делаем в части 2

Вопрос: **одно ли то, что принесли Сия и Моа?**

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Простой тест печатей | Хэмминг | Штамп-печать доктора (карточка персонажа доктор E13) → 32 × 32 = 1 024 чёрно-белые точки. У поддельной Моа пропала полоса белой чёлки | Сия 13 · Моа 67 |
| Сложный тест печатей | Хэмминг | 400 настоящих оттисков (сила нажима, размытие, потеря краски) против 400 подделок (резьба сдвинута на 1 px), обучение 600 · проверка 200 | Порог 26 точек → точность **0.900** |
| | Модель ИИ | Логистическая регрессия (C = 0,5), вход = карты «лишних» и «недостающих» точек, всего 2 048 значений | Точность **1.000** (200 из 200) |
| | | Настоящие печати Сии 30 точек (Хэмминг считает подделкой) · подделки Моа 19 точек (Хэмминг считает настоящей) | Вероятность подделки 0.070 · 0.974 |
| | Кривая обучения | Число примеров обучения 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Фигурка | Жаккар · Dice | Блочная модель миниатюрной фигурки Хару в два роста 24 × 24 × 24 (официально 1 204 блока) | Подлинная Моа 0.996 · 0.998 / пиратская Сия 0.705 · **0.827** |

Часть 2 тоже начинается с комикса в 4 кадрах (Доктор ставит печать на плакат Хару → Сия и Моа приносят свои плакаты → сравнение через лупу → голограмма ИИ-модели), затем переход в комнату координат.

Пройдите до конца — откроется событие **EP.04 CLEAR!** Сначала на «сертификат о прохождении» с грохотом ставится печать Доктора (эталонный оттиск, отличий от оригинала 0), затем по одной переворачиваются девять карточек линеек (значения из записи эксперимента), затем появляются кнопки «С начала», «Повторить часть 1» и «На 2-й этаж лаборатории».

Главные числа — **0.900 · 1.000 · 0.827**. Фигурка — вымышленный товар лаборатории Хару.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница части 1 (один файл) |
| `part2/index.html` | Готовая страница части 2 (один файл) |
| `images/` | Обложки (части 1 и 2), миниатюры на главной (WebP, 960 px) |
| `data/distance_run.json` | Запись экспериментов (общая для частей 1 и 2): положения и расстояния, векторы отзывов и матрица косинусов, оттиски печатей, наложение блоков фигурки, расстояния по Земле |
| `data/haru_lines_part1.json` | Реплики Хару в части 1 [для экрана, для чтения] |
| `data/haru_exp_part1.json` | Ключи выражений по репликам части 1 |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Реплики части 2 и ключи выражений (36 штук) |
| `data/comic_part1.json` · `data/comic_part2.json` | Комикс части 0 из 4 кадров: имя картинки, говорящий, реплика |
| `images/comic/` | Картинки комикса (`p1_01_room.webp` …). Если картинки нет, показывается обложка части |
| `data/sprites.json` | 7 выражений Хару (216 px) + лица Сии и Моа (96 px) |
| `tools/experiment.py` | Код воспроизведения (numpy, Pillow, scikit-learn, seed 4). Два запуска дают одни и те же файлы |
| `tools/sprites.py` | Как сделать картинки из набора персонажей |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Каркас страницы и сцены части 1 |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Каркас страницы и сцены части 2 (рельеф печати, столбики лишних точек, распределение Хэмминга, столбики весов, блоки фигурки) |
| `tools/comic.js` | Сцены комикса части 0 и переход в комнату координат (части 1 и 2) |
| `tools/end.js` | Событие после последней реплики: пиксельное конфетти, карточки линеек переворачиваются по одной, кнопка следующего пути (части 1 и 2) |
| `tools/build_page.py` | Каркас + данные → `index.html`, `part2/index.html` |

Пересборка (из корневой папки репозитория, рядом должна быть `../fruitfly-lab-expressions`):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Источник

- Идея: девять метрик расстояния (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) собраны на одной инфографике «Distance metrics» (обозначения @mathemetica). Исходные рисунки и числа не использованы: координаты, отзывы и города Сии и Моа выбраны заново и пересчитаны.
- Картинки: набор персонажей [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Выражения Хару: E07 объяснение, E01 радость, E08 подсказка, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение; Сия и Моа — E01 радость. Обложка — пиксельная графика в 16 бит на основе исходного набора персонажей.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Haru's lab: How far apart are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — Experiment desk on the 2nd floor of the lab town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Sia and Moa with nine rulers, explained with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on first visiting the Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

The question is one: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk bent along the axes | 16 |
| | Chebyshev | The axis moved the most | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts in Haru's figure reviews (expression, paint, shipping): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (AbaBot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comics (4 panels → transition to the coordinate room in the last panel) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of the ruler: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance 1' faces, and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Con dấu mặt Tiến sĩ (thẻ nhân vật Tiến sĩ E13) → đen trắng 32 × 32 = 1.024 điểm. Hàng giả của Moa thiếu hàng tóc mái trắng | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (press pressure, smudge, ink loss) vs 400 counterfeits (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Hồi quy logistic (C = 0,5), đầu vào = 2.048 giá trị của bản đồ 'điểm thừa' và 'điểm thiếu' | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming judges counterfeit) · Moa's counterfeit 19 points (Hamming judges genuine) | Counterfeit probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Mô hình khối figure chibi 2 đầu của Haru 24 × 24 × 24 (chính thức 1.204 khối) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in 4 comic panels (Dr. stamps his face on Haru's poster → Sia and Moa each bring one claiming to be genuine → compare with a magnifier → AI model hologram), then moves to the coordinate room.

If you read to the end, the **EP.04 CLEAR!** event opens. First the completion certificate is stamped with Dr.'s seal (registered original impression, 0 difference from original), then the nine ruler cards (values from the experiment log) flip one by one, and buttons for start over · replay Part 1 · go to the 2nd-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Nội dung |
|---|---|
| `index.html` | Part 1 finished page (one file) |
| `part2/index.html` | Part 2 finished page (one file) |
| `images/` | Covers (Parts 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment log (shared by Parts 1·2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for display, for reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures are replaced by that episode's cover |
| `data/sprites.json` | Haru's 7 expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp embossing, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (shared by Parts 1·2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

To rebuild (in the top folder of the repository, when `../fruitfly-lab-expressions` is beside it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Nguồn

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia and Moa's coordinates, reviews and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expression E07 explanation, E01 joy, E08 guide, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Sia and Moa E01 joy. The cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Haru's Lab: How Far Apart Are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — the experiment room on the second floor of Lab Town, lab bench (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Assistant Haru measures the distance between Sia and Moa with nine kinds of rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address keeps that version.
- Append `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

There is one question: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk along the axes | 16 |
| | Chebyshev | Largest axis | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts from Haru's figure reviews (expression, paint, delivery): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, endpoint-to-endpoint Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews for Haru's lab virtual product (a 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia and Moa 0.990), paint (Fruit Fly Researcher and Doctor 0.894), and delivery (AbaBot and X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. The situation in comic form (4 panels → the last panel moves into the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan and Chebyshev (3D) · 4. The shape of the ruler: Minkowski (3D, the surface where distance is 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: Haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (six ruler cards earned; the remaining three say 'opens in Part 2', with a button to Part 2)

The 3D scenes are drawn directly on a canvas in a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), and z (`#1f8fd6`). The Minkowski curve, the 'surface where distance is 1', and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Doctor's face stamp (character pack Doctor E13) → black-and-white 32 × 32 = 1,024 points. Moa's forgery is missing the white bangs line. | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (pressure, smudging, ink loss) vs 400 forgeries (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Logistic regression (C = 0.5), input = 2,048 'extra' and 'missing' ink maps | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming calls it a forgery) · Moa's forgery 19 points (Hamming calls it genuine) | Forgery probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Haru chibi figure block model 24 × 24 × 24 (official 1,204 blocks) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also opens with the four-panel comic (the Doctor stamps Haru's poster with his face → Sia and Moa each bring one, insisting it is genuine → comparison with a magnifier → AI model hologram), then moves into the coordinate room.

Read to the end and the **EP.04 CLEAR!** event opens. First the Doctor's stamp (registered original impression, 0 points of difference) slams onto the 'completion certificate', then the nine ruler cards (values taken from the experiment records) flip over one by one, and buttons appear for Start over, Replay Part 1, and Go to the second-floor lab.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Content |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Part 1 & 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 & 2): position distances, review vectors and cosine matrix, stamp impressions, figure block overlaps, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for screen reading] |
| `data/haru_exp_part1.json` | Expression keys per Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression keys (36 lines) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). If a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Seven Haru expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy · Pillow · scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and the move into the coordinate room (shared by Parts 1 & 2) |
| `tools/end.js` | Clear event after the final line: pixel confetti, ruler cards flipping one by one, next-path buttons (shared by Parts 1 & 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (from the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Sources

- Idea: an infographic 'Distance metrics' collecting nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia's and Moa's coordinates, reviews, and cities were newly chosen and recalculated.
- Pictures: from the [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheering, E10 confirmation, and Sia and Moa E01 joy. The cover is 16-bit pixel art based on the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: How Far Apart Are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — the experiment room on the second floor of Lab Town, lab bench (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Assistant Haru measures the distance between Sia and Moa with nine kinds of rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address keeps that version.
- Append `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

There is one question: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk along the axes | 16 |
| | Chebyshev | Largest axis | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts from Haru's figure reviews (expression, paint, delivery): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, endpoint-to-endpoint Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews for Haru's lab virtual product (a 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia and Moa 0.990), paint (Fruit Fly Researcher and Doctor 0.894), and delivery (AbaBot and X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. The situation in comic form (4 panels → the last panel moves into the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan and Chebyshev (3D) · 4. The shape of the ruler: Minkowski (3D, the surface where distance is 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: Haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (six ruler cards earned; the remaining three say 'opens in Part 2', with a button to Part 2)

The 3D scenes are drawn directly on a canvas in a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), and z (`#1f8fd6`). The Minkowski curve, the 'surface where distance is 1', and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Doctor's face stamp (character pack Doctor E13) → black-and-white 32 × 32 = 1,024 points. Moa's forgery is missing the white bangs line. | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (pressure, smudging, ink loss) vs 400 forgeries (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Logistic regression (C = 0.5), input = 2,048 'extra' and 'missing' ink maps | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming calls it a forgery) · Moa's forgery 19 points (Hamming calls it genuine) | Forgery probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Haru chibi figure block model 24 × 24 × 24 (official 1,204 blocks) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also opens with the four-panel comic (the Doctor stamps Haru's poster with his face → Sia and Moa each bring one, insisting it is genuine → comparison with a magnifier → AI model hologram), then moves into the coordinate room.

Read to the end and the **EP.04 CLEAR!** event opens. First the Doctor's stamp (registered original impression, 0 points of difference) slams onto the 'completion certificate', then the nine ruler cards (values taken from the experiment records) flip over one by one, and buttons appear for Start over, Replay Part 1, and Go to the second-floor lab.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Content |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Part 1 & 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 & 2): position distances, review vectors and cosine matrix, stamp impressions, figure block overlaps, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for screen reading] |
| `data/haru_exp_part1.json` | Expression keys per Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression keys (36 lines) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). If a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Seven Haru expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy · Pillow · scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and the move into the coordinate room (shared by Parts 1 & 2) |
| `tools/end.js` | Clear event after the final line: pixel confetti, ruler cards flipping one by one, next-path buttons (shared by Parts 1 & 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (from the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Sources

- Idea: an infographic 'Distance metrics' collecting nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia's and Moa's coordinates, reviews, and cities were newly chosen and recalculated.
- Pictures: from the [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheering, E10 confirmation, and Sia and Moa E01 joy. The cover is 16-bit pixel art based on the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru's Lab: How far are Xia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — Experiment desk in the 2nd floor lab of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Xia and Moa with nine rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and 6 foreign-language editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address stays as is.
- Append `?lang=en` (etc.) to the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

One question: **How far apart are Xia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Where it lives | 欧氏 | Xia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | 曼哈顿 | Walking along the axes | 16 |
| | 切比雪夫 | 最大的轴 | 8 |
| | 闵可夫斯基 | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | 余弦 | Word counts in Haru's figure reviews (expression, paint, shipping): Xia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | 哈弗辛 | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through Earth 8,161 km) |

Key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and Minkowski distance shrinks as p grows, approaching Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Xia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comic (4 panels → transitions to the coordinate room at the last panel) · 1. Intro: six answers · 2. Straight measuring: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, surface at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance-1 surface', and arcs on the globe are calculated on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Xia and Moa brought the same?**

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Easy panel stamp | 汉明 | 博士脸部印章（角色包 博士 E13）→ 黑白 32 × 32 = 1,024点。茉雅伪造品缺少白色刘海线条 | Xia 13 points · Moa 67 points |
| Hard panel stamp | 汉明 | 400 genuine prints (pressure, smudge, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI 模型 | 逻辑回归（C = 0.5），输入 = “多出的点”“缺失的点”两张地图共2,048个 | Accuracy **1.000** (200 of 200) |
| | | Xia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学习曲线 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | 小助手2头身迷你手办积木模型 24 × 24 × 24（官方1,204块） | Moa genuine 0.996 · 0.998 / Xia bootleg 0.705 · **0.827** |

Part 2 also starts with the 4-panel comic (Dr. stamps his face on Haru's poster → Xia and Moa each bring one claiming it's genuine → compare with a magnifying glass → AI model hologram), then moves to the coordinate room.

Watch to the end to unlock the **EP.04 CLEAR!** event. First the 'completion certificate' gets stamped with Dr.'s seal (registered original impression, 0 difference from original), then nine ruler cards (values from the lab records) flip one by one, and buttons for Start over · Replay Part 1 · Go to 2nd floor lab appear.

Key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 complete page (single file) |
| `part2/index.html` | Part 2 complete page (single file) |
| `images/` | Covers (Part 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (common to Part 1·2): position distances, review vectors·cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for screen, reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures show the part cover instead |
| `data/sprites.json` | Haru 7 expression images (216px) + Xia·Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (common to Part 1·2) |
| `tools/end.js` | Clear event after final line: pixel confetti, ruler cards flip one by one, next-path buttons (common to Part 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (in the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出处

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figure and numbers were not used; Xia and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Xia·Moa E01 joy. Cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# Haru's Lab: How far apart are Shia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — the experiment table in the second-floor lab room of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Experiment assistant Haru measures the distance between Shia and Moa with nine kinds of rulers and explains with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What we do in Part 1

There is one question: **How far apart are Shia and Moa?** The answer changes each time the ruler changes.

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Where it lives | ユークリッド | Shia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | マンハッタン | Walking bent along the axes | 16 |
| | チェビシェフ | いちばん大きく動いた軸 | 8 |
| | ミンコフスキー | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | コサイン | Word counts from Haru's figure reviews (expression, paint, shipping): Shia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, Euclidean between the tips 4.123) |
| Where they live | ハーサイン | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine they group into three clusters: expression (Shia·Moa 0.990), paint (fruit fly·Hakase 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. Situation in comic (4 panels → last panel moves to the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, the remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over an x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`) right-handed coordinate system. The Minkowski curves, the 'faces at distance 1', and the arcs on the globe are computed on the page from the same numbers.

## What we do in Part 2

The question is **Are the things Shia and Moa brought the same?**

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Easy version stamp | ハミング | 博士の顔スタンプ(キャラクターパック 博士 E13) → 白黒 32 × 32 = 1,024点。モアの贋作は白い前髪の線が抜けている | Shia 13 points · Moa 67 points |
| Hard version stamp | ハミング | 400 genuine prints (pressure, smearing, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AIモデル | ロジスティック回帰(C = 0.5)、入力 = 「余分に付いた点」「抜けた点」のマップ 2,048枚 | Accuracy **1.000** (200 out of 200) |
| | | Shia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学習曲線 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | ハル 2頭身ミニフィギュア ブロック模型 24 × 24 × 24(公式 1,204ブロック) | Moa genuine 0.996 · 0.998 / Shia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in a 4-panel comic (Hakase stamps his face on Haru's poster → Shia and Moa each bring one claiming it is genuine → compare with a magnifying glass → AI model hologram) and then moves to the coordinate room.

Watch to the end to open the **EP.04 CLEAR!** event. First, Hakase's seal (registered original impression, 0 differences from the original) stamps the completion certificate, then the nine ruler cards (values from the experiment records) flip over one by one, and buttons for start over · replay Part 1 · go to the second-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Parts 1 and 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 and 2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on the Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for display, for reading] |
| `data/haru_exp_part1.json` | Expression key for each Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression key (36 items) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Where a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Haru's 7 expressions (216px) + Shia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scene and transition to the coordinate room (shared by Parts 1 and 2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1 and 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (the top folder of the repository, with `../fruitfly-lab-expressions` next to it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出典

- Idea: an infographic 'Distance metrics' (notation by @mathemetica) gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet. The original pictures and numbers were not used; Shia's and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru's expressions E07 explaining, E01 joy, E08 guiding, E04 surprise, E09 thinking, E12 cheering, E10 confirming, Shia·Moa E01 joy. The cover is 16-bit pixel art made from the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: Sia va Moa qanchalik uzoqda (9 xil masofa o‘lchovi)

**AHNBOAT LAB · yordamchi Haruning 3D laboratoriyasi · EP.04** — labtown 2-qavat tajriba xonasidagi stol (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru Sia va Moa orasidagi masofani to‘qqiz xil o‘q bilan o‘lchaydi, raqamlar va rasmlar bilan tushuntiradi. Ikki qismga bo‘lingan.

- **1-qism · Fazodagi masofa** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html
- **2-qism · Bir xilmi** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Xemming · Jakkard · Sørensen–Dice + AI model
- Laboratoriya bosh sahifasi: https://www.ahnboat.xyz/

![1-qism muqovasi](images/cover_part1.webp)

## Til

Bu seriyani koreyscha asl nusxada va 6 ta chet el tilida ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qismda nima qilamiz

Savol bitta: **Sia va Moa qanchalik uzoqda?** Javob o‘lchovni almashtirganda har safar boshqacha bo‘ladi.

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Qayerda turishadi | Evklid | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manxetten | O‘qlar bo‘ylab burilib yurish | 16 |
| | Chebishev | Eng koʻp siljigan oʻq | 8 |
| | Minkovskiy | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Nima deyishdi | Kosinus | Haru figura sharhlaridagi so‘zlar soni (ifoda, bo‘yoq, yetkazib berish): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (burchak 8.1°, uchlari orasidagi Evklid 4.123) |
| Qayerda yashashadi | Garsinus | Seul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (Yer ichidagi to‘g‘ri chiziq 8,161 km) |

Asosiy raqamlar **9.899 · 0.990 · 8,857 km**. Bir xil ikki kishi orasida ham doim Chebyshev ≤ Evklid ≤ Manxetten, Minkovskiy masofasi p oshgani sayin kamayib Chebyshev 8 ga yaqinlashadi.

Oltita sharh Haru laboratoriyasining virtual mahsuloti (Haru 2 boshli mini figura) uchun namunaviy sharhlar. Kosinus bilan o‘lchansa ular uchta guruhga yig‘iladi: ifoda (Sia·Moa 0.990), bo‘yoq (qo‘ng‘iz·doktor 0.894), yetkazib berish (abacus·X1 0.894).

## Sahifa tuzilishi (1-qism: komiks + 10 ta qism, 35 ta replika)

0. Komiksda vaziyat (4 kadr → oxirgi kadrda koordinatalar xonasiga o‘tish) · 1. Kirish: javoblar oltita · 2. To‘g‘ri o‘lchash: Evklid (3D) · 3. Boshqa o‘lchov: Manxetten, Chebyshev (3D) · 4. O‘lchov shakli: Minkovskiy (3D, masofasi 1 bo‘lgan sirt) · 5. Nima deyishdi: kosinus (3D) · 6. O‘xshash sharhlarni guruhlash (3D + kosinus matritsasi) · 7. Yumaloq yer: Havesin (3D globus) · 8. Kod: har bir o‘lchov uchun bir qator · 9. Natija: oltita javob · 10. Xulosa va narx → **1-qism CLEAR!** (6 ta o‘lchov kartasi olinadi, qolgan 3 tasi “2-qismda ochiladi”, 2-qismga o‘tish tugmasi)

3D sahna x (o‘ngga, `#e4572e`), y (yuqoriga, `#2a9d6f`), z (`#1f8fd6`) o‘ng qo‘l koordinatalar tizimida to‘g‘ridan-to‘g‘ri canvasda chiziladi. Minkovskiy egri chizig‘i va ‘masofasi 1 bo‘lgan sirt’, globusdagi yoy bir xil raqamlar bilan sahifa ichida hisoblanadi.

## 2-qismda nima qilamiz

Savol: **Sia va Moa olib kelgan narsalar bir xilmi?**

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Oson sinov muhri | Xemming | Doktor yuz muhri (xarakter to‘plami Doktor E13) → qora-oq 32 × 32 = 1 024 nuqta. Moaning soxta nusxasida oq old chiziq tushib qolgan | Sia 13 nuqta · Moa 67 nuqta |
| Qiyin sinov muhri | Xemming | Original bosma 400 dona (bosim, bo‘yalish, siyoh yetishmasligi) va soxta 400 dona (o‘yma 1px siljigan), o‘rganish 600 · sinov 200 | Boshlang‘ich chiziq 26 nuqta → aniqlik **0.900** |
| | AI modeli | Logistik regressiya (C = 0.5), kirish = «ortiqcha nuqtalar» va «yetishmayotgan nuqtalar» xaritalarining 2 048 ta qiymati | Aniqlik **1.000** (200 tadan 200 ta) |
| | | Sia originali 30 nuqta (Xemming soxta deb baholagan) · Moa soxtasi 19 nuqta (Xemming original deb baholagan) | Soxta ehtimoli 0.070 · 0.974 |
| | Oʻrganish egri chizigʻi | O‘rganish soni 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figura | Jakkard · Dice | Haru 2-proporsiyali mini-figurka blok modeli 24 × 24 × 24 (rasmiy 1 204 blok) | Moa originali 0.996 · 0.998 / Sia nusxasi 0.705 · **0.827** |

2-qism ham komiks 4 kadr bilan boshlanadi (doktor Haru posteriga yuz muhri bosadi → Sia va Moa har biri o‘zini original deb olib keladi → lupa bilan solishtirish → AI model golografiyasi), keyin koordinatalar xonasiga o‘tiladi.

Oxirigacha o‘qisangiz **EP.04 CLEAR!** tadbiri ochiladi. Avval ‘tugallash sertifikati’ga doktor muhri (ro‘yxatdagi asl muhr, asl nusxadan farq 0 ball) bosiladi, keyin o‘qlar kartalari (qiymatlar tajriba yozuvlaridan) bir-bir ochiladi, so‘ng boshidan · 1-qismni qayta ko‘rish · 2-qavat laboratoriyasiga o‘tish tugmalari chiqadi.

Asosiy raqamlar **0.900 · 1.000 · 0.827**. Figura Haru laboratoriyasining virtual mahsulotidir.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | 1-qism tayyor sahifa (bitta fayl) |
| `part2/index.html` | 2-qism tayyor sahifa (bitta fayl) |
| `images/` | Muqovalar (1-qism va 2-qism), bosh sahifa kartasi rasmlari (WebP, 960px) |
| `data/distance_run.json` | Tajriba yozuvlari (1 va 2-qism umumiy): masofa, sharh vektorlari va kosinus matritsasi, muhr ko‘rinishi, figura bloklari ustma-ustligi, Yer ustidagi masofa |
| `data/haru_lines_part1.json` | 1-qism Haru replikalari [ekran uchun, o‘qish uchun] |
| `data/haru_exp_part1.json` | 1-qism har bir replika uchun ifoda kaliti |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | 2-qism replikalari va ifoda kaliti (36 ta) |
| `data/comic_part1.json` · `data/comic_part2.json` | 0-qism komiksining 4 kadri: rasm nomi, gapiruvchi, replika |
| `images/comic/` | Komiks rasmlari (`p1_01_room.webp` …). Rasm yo‘q bo‘lsa, shu qism muqovasi ko‘rsatiladi |
| `data/sprites.json` | Haru 7 ifoda rasmi (216px) + Sia va Moa yuzlari (96px) |
| `tools/experiment.py` | Qayta yaratish kodi (numpy·Pillow·scikit-learn, seed 4). Ikki marta ishga tushirilsa ham bir xil fayl chiqadi |
| `tools/sprites.py` | Xarakter to‘plamidan rasm yaratish |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | 1-qism sahifa shabloni va sahnalari |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | 2-qism sahifa shabloni va sahnalari (muhr bo‘rtma tasviri, ortiqcha nuqtalar ustuni, Xemming taqsimoti, og‘irlik ustuni, figura bloklari) |
| `tools/comic.js` | 0-qism komiks sahnalari va koordinatalar xonasiga o‘tish (1 va 2-qism umumiy) |
| `tools/end.js` | Oxirgi replikadan keyingi tugallash tadbiri: piksel qog‘oz parchalari, o‘lchov kartalari birma-bir ochiladi, keyingi yo‘l tugmasi (1 va 2-qism umumiy) |
| `tools/build_page.py` | Shablon + ma’lumot → `index.html`, `part2/index.html` |

Qayta yaratish (repozitoriyning yuqori papkasida, yonida `../fruitfly-lab-expressions` bo‘lsa):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Manba

- G‘oya: 9 ta masofa o‘lchovi (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) bitta rasmda to‘plangan ‘Distance metrics’ infografikasi (@mathemetica yozuvi). Asl rasm va raqamlar ishlatilmadi, Sia va Moaning koordinatalari, sharhlari va shaharlari yangidan belgilanib qayta hisoblandi.
- Rasmlar: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter to‘plami. Haru ifodalari E07 tushuntirish, E01 quvonch, E08 yo‘riqnoma, E04 hayrat, E09 o‘ylash, E12 ruhlantirish, E10 tasdiqlash, Sia·Moa E01 quvonch. Muqova xarakter to‘plami asosida yaratilgan 16-bit piksel san’at.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: как далеко Сия и Моа (9 метрик расстояния)

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.04** — лабораторный стол (5, 0, 5) во 2-м этаже лабораторного городка: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару измеряет расстояние между Сией и Моа девятью линейками и объясняет это цифрами и рисунками. Материал разделён на две части.

- **Часть 1 · Расстояние в пространстве** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html
- **Часть 2 · Одно ли это** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Хэмминг · Жаккар · Соренсен–Dice + модель ИИ
- Главная лаборатории: https://www.ahnboat.xyz/

![Обложка части 1](images/cover_part1.webp)

## Язык

Этот цикл доступен на корейском оригинале и на 6 языках перевода.

- Выбрать можно в меню вверху страницы (🌐 поле выбора языка) или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на нём. Если вы открыли адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делаем в части 1

Вопрос один: **насколько далеко Сия и Моа?** Ответ меняется при каждой смене линейки.

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Где находятся | Евклидово | Сия (4, 0, 10), Моа (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Манхэттенское | Путь по осям зигзагом | 16 |
| | Чебышёвское | Самая большая ось | 8 |
| | Минковский | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Что они сказали | Косинус | Счёт слов в отзывах Хару о фигурке (выражение, покраска, доставка): Сия (2, 1, 0), Моа (6, 2, 0) | **0,990** (угол 8,1°, расстояние между концами по евклиду 4,123) |
| Где живут | Гаверсинус | Сеул (37,5665, 126,9780), Лондон (51,5072, −0,1276), радиус 6 371 км | **8 857 км** (прямая сквозь Землю 8 161 км) |

Главные числа — **9.899 · 0.990 · 8 857 км**. Для одной и той же пары всегда Чебышёв ≤ евклидово ≤ манхэттенское, а расстояние Минковского с ростом p уменьшается и приближается к чебышёвскому 8.

Шесть отзывов — примеры отзывов на вымышленный товар лаборатории Хару (миниатюрная фигурка Хару в два роста). Измеренные косинусом, они собираются в три группы: выражение лица (Сия и Моа, 0,990), окраска (Жук-дрозофила и доктор, 0,894) и доставка (АбаБот и X1, 0,894).

## Структура страницы (часть 1: комикс + 10 частей, 35 реплик)

0. Ситуация в комиксе (4 кадра → в последнем переход в комнату координат) · 1. Введение: шесть ответов · 2. Прямая линейка: Евклид (3D) · 3. Другие линейки: Манхэттен и Чебышёв (3D) · 4. Форма линейки: Минковский (3D, поверхность расстояния 1) · 5. Что сказали: косинус (3D) · 6. Группировка похожих отзывов (3D + матрица косинусов) · 7. Круглая Земля: гаверсин (3D глобус) · 8. Код: по строке на метрику · 9. Итог: шесть ответов · 10. Вывод и цена → **ЧАСТЬ 1 ПРОЙДЕНА!** (получено 6 карточек линеек, оставшиеся 3 «откроются во второй части», кнопка перехода ко второй части)

3D-сцены рисуются прямо на холсте в правосторонней системе координат: x (вправо, `#e4572e`), y (вверх, `#2a9d6f`), z (`#1f8fd6`). Кривая Минковского, «поверхность расстояния 1» и дуга на глобусе считаются на странице по тем же числам.

## Что делаем в части 2

Вопрос: **одно ли то, что принесли Сия и Моа?**

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Простой тест печатей | Хэмминг | Штамп-печать доктора (карточка персонажа доктор E13) → 32 × 32 = 1 024 чёрно-белые точки. У поддельной Моа пропала полоса белой чёлки | Сия 13 · Моа 67 |
| Сложный тест печатей | Хэмминг | 400 настоящих оттисков (сила нажима, размытие, потеря краски) против 400 подделок (резьба сдвинута на 1 px), обучение 600 · проверка 200 | Порог 26 точек → точность **0.900** |
| | Модель ИИ | Логистическая регрессия (C = 0,5), вход = карты «лишних» и «недостающих» точек, всего 2 048 значений | Точность **1.000** (200 из 200) |
| | | Настоящие печати Сии 30 точек (Хэмминг считает подделкой) · подделки Моа 19 точек (Хэмминг считает настоящей) | Вероятность подделки 0.070 · 0.974 |
| | Кривая обучения | Число примеров обучения 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Фигурка | Жаккар · Dice | Блочная модель миниатюрной фигурки Хару в два роста 24 × 24 × 24 (официально 1 204 блока) | Подлинная Моа 0.996 · 0.998 / пиратская Сия 0.705 · **0.827** |

Часть 2 тоже начинается с комикса в 4 кадрах (Доктор ставит печать на плакат Хару → Сия и Моа приносят свои плакаты → сравнение через лупу → голограмма ИИ-модели), затем переход в комнату координат.

Пройдите до конца — откроется событие **EP.04 CLEAR!** Сначала на «сертификат о прохождении» с грохотом ставится печать Доктора (эталонный оттиск, отличий от оригинала 0), затем по одной переворачиваются девять карточек линеек (значения из записи эксперимента), затем появляются кнопки «С начала», «Повторить часть 1» и «На 2-й этаж лаборатории».

Главные числа — **0.900 · 1.000 · 0.827**. Фигурка — вымышленный товар лаборатории Хару.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница части 1 (один файл) |
| `part2/index.html` | Готовая страница части 2 (один файл) |
| `images/` | Обложки (части 1 и 2), миниатюры на главной (WebP, 960 px) |
| `data/distance_run.json` | Запись экспериментов (общая для частей 1 и 2): положения и расстояния, векторы отзывов и матрица косинусов, оттиски печатей, наложение блоков фигурки, расстояния по Земле |
| `data/haru_lines_part1.json` | Реплики Хару в части 1 [для экрана, для чтения] |
| `data/haru_exp_part1.json` | Ключи выражений по репликам части 1 |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Реплики части 2 и ключи выражений (36 штук) |
| `data/comic_part1.json` · `data/comic_part2.json` | Комикс части 0 из 4 кадров: имя картинки, говорящий, реплика |
| `images/comic/` | Картинки комикса (`p1_01_room.webp` …). Если картинки нет, показывается обложка части |
| `data/sprites.json` | 7 выражений Хару (216 px) + лица Сии и Моа (96 px) |
| `tools/experiment.py` | Код воспроизведения (numpy, Pillow, scikit-learn, seed 4). Два запуска дают одни и те же файлы |
| `tools/sprites.py` | Как сделать картинки из набора персонажей |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Каркас страницы и сцены части 1 |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Каркас страницы и сцены части 2 (рельеф печати, столбики лишних точек, распределение Хэмминга, столбики весов, блоки фигурки) |
| `tools/comic.js` | Сцены комикса части 0 и переход в комнату координат (части 1 и 2) |
| `tools/end.js` | Событие после последней реплики: пиксельное конфетти, карточки линеек переворачиваются по одной, кнопка следующего пути (части 1 и 2) |
| `tools/build_page.py` | Каркас + данные → `index.html`, `part2/index.html` |

Пересборка (из корневой папки репозитория, рядом должна быть `../fruitfly-lab-expressions`):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Источник

- Идея: девять метрик расстояния (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) собраны на одной инфографике «Distance metrics» (обозначения @mathemetica). Исходные рисунки и числа не использованы: координаты, отзывы и города Сии и Моа выбраны заново и пересчитаны.
- Картинки: набор персонажей [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Выражения Хару: E07 объяснение, E01 радость, E08 подсказка, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение; Сия и Моа — E01 радость. Обложка — пиксельная графика в 16 бит на основе исходного набора персонажей.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Haru's lab: How far apart are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — Experiment desk on the 2nd floor of the lab town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Sia and Moa with nine rulers, explained with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on first visiting the Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

The question is one: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk bent along the axes | 16 |
| | Chebyshev | The axis moved the most | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts in Haru's figure reviews (expression, paint, shipping): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (AbaBot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comics (4 panels → transition to the coordinate room in the last panel) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of the ruler: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance 1' faces, and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Con dấu mặt Tiến sĩ (thẻ nhân vật Tiến sĩ E13) → đen trắng 32 × 32 = 1.024 điểm. Hàng giả của Moa thiếu hàng tóc mái trắng | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (press pressure, smudge, ink loss) vs 400 counterfeits (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Hồi quy logistic (C = 0,5), đầu vào = 2.048 giá trị của bản đồ 'điểm thừa' và 'điểm thiếu' | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming judges counterfeit) · Moa's counterfeit 19 points (Hamming judges genuine) | Counterfeit probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Mô hình khối figure chibi 2 đầu của Haru 24 × 24 × 24 (chính thức 1.204 khối) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in 4 comic panels (Dr. stamps his face on Haru's poster → Sia and Moa each bring one claiming to be genuine → compare with a magnifier → AI model hologram), then moves to the coordinate room.

If you read to the end, the **EP.04 CLEAR!** event opens. First the completion certificate is stamped with Dr.'s seal (registered original impression, 0 difference from original), then the nine ruler cards (values from the experiment log) flip one by one, and buttons for start over · replay Part 1 · go to the 2nd-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Nội dung |
|---|---|
| `index.html` | Part 1 finished page (one file) |
| `part2/index.html` | Part 2 finished page (one file) |
| `images/` | Covers (Parts 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment log (shared by Parts 1·2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for display, for reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures are replaced by that episode's cover |
| `data/sprites.json` | Haru's 7 expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp embossing, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (shared by Parts 1·2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

To rebuild (in the top folder of the repository, when `../fruitfly-lab-expressions` is beside it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Nguồn

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia and Moa's coordinates, reviews and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expression E07 explanation, E01 joy, E08 guide, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Sia and Moa E01 joy. The cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Haru's Lab: How far are Xia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — Experiment desk in the 2nd floor lab of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Xia and Moa with nine rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and 6 foreign-language editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address stays as is.
- Append `?lang=en` (etc.) to the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

One question: **How far apart are Xia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Where it lives | 欧氏 | Xia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | 曼哈顿 | Walking along the axes | 16 |
| | 切比雪夫 | 最大的轴 | 8 |
| | 闵可夫斯基 | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | 余弦 | Word counts in Haru's figure reviews (expression, paint, shipping): Xia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | 哈弗辛 | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through Earth 8,161 km) |

Key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and Minkowski distance shrinks as p grows, approaching Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Xia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comic (4 panels → transitions to the coordinate room at the last panel) · 1. Intro: six answers · 2. Straight measuring: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, surface at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance-1 surface', and arcs on the globe are calculated on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Xia and Moa brought the same?**

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Easy panel stamp | 汉明 | 博士脸部印章（角色包 博士 E13）→ 黑白 32 × 32 = 1,024点。茉雅伪造品缺少白色刘海线条 | Xia 13 points · Moa 67 points |
| Hard panel stamp | 汉明 | 400 genuine prints (pressure, smudge, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI 模型 | 逻辑回归（C = 0.5），输入 = “多出的点”“缺失的点”两张地图共2,048个 | Accuracy **1.000** (200 of 200) |
| | | Xia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学习曲线 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | 小助手2头身迷你手办积木模型 24 × 24 × 24（官方1,204块） | Moa genuine 0.996 · 0.998 / Xia bootleg 0.705 · **0.827** |

Part 2 also starts with the 4-panel comic (Dr. stamps his face on Haru's poster → Xia and Moa each bring one claiming it's genuine → compare with a magnifying glass → AI model hologram), then moves to the coordinate room.

Watch to the end to unlock the **EP.04 CLEAR!** event. First the 'completion certificate' gets stamped with Dr.'s seal (registered original impression, 0 difference from original), then nine ruler cards (values from the lab records) flip one by one, and buttons for Start over · Replay Part 1 · Go to 2nd floor lab appear.

Key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 complete page (single file) |
| `part2/index.html` | Part 2 complete page (single file) |
| `images/` | Covers (Part 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (common to Part 1·2): position distances, review vectors·cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for screen, reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures show the part cover instead |
| `data/sprites.json` | Haru 7 expression images (216px) + Xia·Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (common to Part 1·2) |
| `tools/end.js` | Clear event after final line: pixel confetti, ruler cards flip one by one, next-path buttons (common to Part 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (in the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出处

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figure and numbers were not used; Xia and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Xia·Moa E01 joy. Cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: How Far Apart Are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — the experiment room on the second floor of Lab Town, lab bench (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Assistant Haru measures the distance between Sia and Moa with nine kinds of rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address keeps that version.
- Append `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

There is one question: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk along the axes | 16 |
| | Chebyshev | Largest axis | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts from Haru's figure reviews (expression, paint, delivery): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, endpoint-to-endpoint Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews for Haru's lab virtual product (a 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia and Moa 0.990), paint (Fruit Fly Researcher and Doctor 0.894), and delivery (AbaBot and X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. The situation in comic form (4 panels → the last panel moves into the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan and Chebyshev (3D) · 4. The shape of the ruler: Minkowski (3D, the surface where distance is 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: Haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (six ruler cards earned; the remaining three say 'opens in Part 2', with a button to Part 2)

The 3D scenes are drawn directly on a canvas in a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), and z (`#1f8fd6`). The Minkowski curve, the 'surface where distance is 1', and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Doctor's face stamp (character pack Doctor E13) → black-and-white 32 × 32 = 1,024 points. Moa's forgery is missing the white bangs line. | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (pressure, smudging, ink loss) vs 400 forgeries (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Logistic regression (C = 0.5), input = 2,048 'extra' and 'missing' ink maps | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming calls it a forgery) · Moa's forgery 19 points (Hamming calls it genuine) | Forgery probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Haru chibi figure block model 24 × 24 × 24 (official 1,204 blocks) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also opens with the four-panel comic (the Doctor stamps Haru's poster with his face → Sia and Moa each bring one, insisting it is genuine → comparison with a magnifier → AI model hologram), then moves into the coordinate room.

Read to the end and the **EP.04 CLEAR!** event opens. First the Doctor's stamp (registered original impression, 0 points of difference) slams onto the 'completion certificate', then the nine ruler cards (values taken from the experiment records) flip over one by one, and buttons appear for Start over, Replay Part 1, and Go to the second-floor lab.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Content |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Part 1 & 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 & 2): position distances, review vectors and cosine matrix, stamp impressions, figure block overlaps, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for screen reading] |
| `data/haru_exp_part1.json` | Expression keys per Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression keys (36 lines) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). If a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Seven Haru expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy · Pillow · scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and the move into the coordinate room (shared by Parts 1 & 2) |
| `tools/end.js` | Clear event after the final line: pixel confetti, ruler cards flipping one by one, next-path buttons (shared by Parts 1 & 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (from the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Sources

- Idea: an infographic 'Distance metrics' collecting nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia's and Moa's coordinates, reviews, and cities were newly chosen and recalculated.
- Pictures: from the [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheering, E10 confirmation, and Sia and Moa E01 joy. The cover is 16-bit pixel art based on the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru's Lab: How far are Xia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — Experiment desk in the 2nd floor lab of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Xia and Moa with nine rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and 6 foreign-language editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address stays as is.
- Append `?lang=en` (etc.) to the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

One question: **How far apart are Xia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Where it lives | 欧氏 | Xia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | 曼哈顿 | Walking along the axes | 16 |
| | 切比雪夫 | 最大的轴 | 8 |
| | 闵可夫斯基 | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | 余弦 | Word counts in Haru's figure reviews (expression, paint, shipping): Xia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | 哈弗辛 | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through Earth 8,161 km) |

Key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and Minkowski distance shrinks as p grows, approaching Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Xia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comic (4 panels → transitions to the coordinate room at the last panel) · 1. Intro: six answers · 2. Straight measuring: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, surface at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance-1 surface', and arcs on the globe are calculated on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Xia and Moa brought the same?**

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Easy panel stamp | 汉明 | 博士脸部印章（角色包 博士 E13）→ 黑白 32 × 32 = 1,024点。茉雅伪造品缺少白色刘海线条 | Xia 13 points · Moa 67 points |
| Hard panel stamp | 汉明 | 400 genuine prints (pressure, smudge, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI 模型 | 逻辑回归（C = 0.5），输入 = “多出的点”“缺失的点”两张地图共2,048个 | Accuracy **1.000** (200 of 200) |
| | | Xia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学习曲线 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | 小助手2头身迷你手办积木模型 24 × 24 × 24（官方1,204块） | Moa genuine 0.996 · 0.998 / Xia bootleg 0.705 · **0.827** |

Part 2 also starts with the 4-panel comic (Dr. stamps his face on Haru's poster → Xia and Moa each bring one claiming it's genuine → compare with a magnifying glass → AI model hologram), then moves to the coordinate room.

Watch to the end to unlock the **EP.04 CLEAR!** event. First the 'completion certificate' gets stamped with Dr.'s seal (registered original impression, 0 difference from original), then nine ruler cards (values from the lab records) flip one by one, and buttons for Start over · Replay Part 1 · Go to 2nd floor lab appear.

Key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 complete page (single file) |
| `part2/index.html` | Part 2 complete page (single file) |
| `images/` | Covers (Part 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (common to Part 1·2): position distances, review vectors·cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for screen, reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures show the part cover instead |
| `data/sprites.json` | Haru 7 expression images (216px) + Xia·Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (common to Part 1·2) |
| `tools/end.js` | Clear event after final line: pixel confetti, ruler cards flip one by one, next-path buttons (common to Part 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (in the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出处

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figure and numbers were not used; Xia and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Xia·Moa E01 joy. Cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# Haru's Lab: How far apart are Shia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — the experiment table in the second-floor lab room of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Experiment assistant Haru measures the distance between Shia and Moa with nine kinds of rulers and explains with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What we do in Part 1

There is one question: **How far apart are Shia and Moa?** The answer changes each time the ruler changes.

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Where it lives | ユークリッド | Shia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | マンハッタン | Walking bent along the axes | 16 |
| | チェビシェフ | いちばん大きく動いた軸 | 8 |
| | ミンコフスキー | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | コサイン | Word counts from Haru's figure reviews (expression, paint, shipping): Shia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, Euclidean between the tips 4.123) |
| Where they live | ハーサイン | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine they group into three clusters: expression (Shia·Moa 0.990), paint (fruit fly·Hakase 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. Situation in comic (4 panels → last panel moves to the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, the remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over an x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`) right-handed coordinate system. The Minkowski curves, the 'faces at distance 1', and the arcs on the globe are computed on the page from the same numbers.

## What we do in Part 2

The question is **Are the things Shia and Moa brought the same?**

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Easy version stamp | ハミング | 博士の顔スタンプ(キャラクターパック 博士 E13) → 白黒 32 × 32 = 1,024点。モアの贋作は白い前髪の線が抜けている | Shia 13 points · Moa 67 points |
| Hard version stamp | ハミング | 400 genuine prints (pressure, smearing, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AIモデル | ロジスティック回帰(C = 0.5)、入力 = 「余分に付いた点」「抜けた点」のマップ 2,048枚 | Accuracy **1.000** (200 out of 200) |
| | | Shia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学習曲線 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | ハル 2頭身ミニフィギュア ブロック模型 24 × 24 × 24(公式 1,204ブロック) | Moa genuine 0.996 · 0.998 / Shia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in a 4-panel comic (Hakase stamps his face on Haru's poster → Shia and Moa each bring one claiming it is genuine → compare with a magnifying glass → AI model hologram) and then moves to the coordinate room.

Watch to the end to open the **EP.04 CLEAR!** event. First, Hakase's seal (registered original impression, 0 differences from the original) stamps the completion certificate, then the nine ruler cards (values from the experiment records) flip over one by one, and buttons for start over · replay Part 1 · go to the second-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Parts 1 and 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 and 2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on the Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for display, for reading] |
| `data/haru_exp_part1.json` | Expression key for each Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression key (36 items) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Where a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Haru's 7 expressions (216px) + Shia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scene and transition to the coordinate room (shared by Parts 1 and 2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1 and 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (the top folder of the repository, with `../fruitfly-lab-expressions` next to it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出典

- Idea: an infographic 'Distance metrics' (notation by @mathemetica) gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet. The original pictures and numbers were not used; Shia's and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru's expressions E07 explaining, E01 joy, E08 guiding, E04 surprise, E09 thinking, E12 cheering, E10 confirming, Shia·Moa E01 joy. The cover is 16-bit pixel art made from the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: Sia va Moa qanchalik uzoqda (9 xil masofa o‘lchovi)

**AHNBOAT LAB · yordamchi Haruning 3D laboratoriyasi · EP.04** — labtown 2-qavat tajriba xonasidagi stol (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru Sia va Moa orasidagi masofani to‘qqiz xil o‘q bilan o‘lchaydi, raqamlar va rasmlar bilan tushuntiradi. Ikki qismga bo‘lingan.

- **1-qism · Fazodagi masofa** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html
- **2-qism · Bir xilmi** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Xemming · Jakkard · Sørensen–Dice + AI model
- Laboratoriya bosh sahifasi: https://www.ahnboat.xyz/

![1-qism muqovasi](images/cover_part1.webp)

## Til

Bu seriyani koreyscha asl nusxada va 6 ta chet el tilida ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qismda nima qilamiz

Savol bitta: **Sia va Moa qanchalik uzoqda?** Javob o‘lchovni almashtirganda har safar boshqacha bo‘ladi.

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Qayerda turishadi | Evklid | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manxetten | O‘qlar bo‘ylab burilib yurish | 16 |
| | Chebishev | Eng koʻp siljigan oʻq | 8 |
| | Minkovskiy | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Nima deyishdi | Kosinus | Haru figura sharhlaridagi so‘zlar soni (ifoda, bo‘yoq, yetkazib berish): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (burchak 8.1°, uchlari orasidagi Evklid 4.123) |
| Qayerda yashashadi | Garsinus | Seul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (Yer ichidagi to‘g‘ri chiziq 8,161 km) |

Asosiy raqamlar **9.899 · 0.990 · 8,857 km**. Bir xil ikki kishi orasida ham doim Chebyshev ≤ Evklid ≤ Manxetten, Minkovskiy masofasi p oshgani sayin kamayib Chebyshev 8 ga yaqinlashadi.

Oltita sharh Haru laboratoriyasining virtual mahsuloti (Haru 2 boshli mini figura) uchun namunaviy sharhlar. Kosinus bilan o‘lchansa ular uchta guruhga yig‘iladi: ifoda (Sia·Moa 0.990), bo‘yoq (qo‘ng‘iz·doktor 0.894), yetkazib berish (abacus·X1 0.894).

## Sahifa tuzilishi (1-qism: komiks + 10 ta qism, 35 ta replika)

0. Komiksda vaziyat (4 kadr → oxirgi kadrda koordinatalar xonasiga o‘tish) · 1. Kirish: javoblar oltita · 2. To‘g‘ri o‘lchash: Evklid (3D) · 3. Boshqa o‘lchov: Manxetten, Chebyshev (3D) · 4. O‘lchov shakli: Minkovskiy (3D, masofasi 1 bo‘lgan sirt) · 5. Nima deyishdi: kosinus (3D) · 6. O‘xshash sharhlarni guruhlash (3D + kosinus matritsasi) · 7. Yumaloq yer: Havesin (3D globus) · 8. Kod: har bir o‘lchov uchun bir qator · 9. Natija: oltita javob · 10. Xulosa va narx → **1-qism CLEAR!** (6 ta o‘lchov kartasi olinadi, qolgan 3 tasi “2-qismda ochiladi”, 2-qismga o‘tish tugmasi)

3D sahna x (o‘ngga, `#e4572e`), y (yuqoriga, `#2a9d6f`), z (`#1f8fd6`) o‘ng qo‘l koordinatalar tizimida to‘g‘ridan-to‘g‘ri canvasda chiziladi. Minkovskiy egri chizig‘i va ‘masofasi 1 bo‘lgan sirt’, globusdagi yoy bir xil raqamlar bilan sahifa ichida hisoblanadi.

## 2-qismda nima qilamiz

Savol: **Sia va Moa olib kelgan narsalar bir xilmi?**

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Oson sinov muhri | Xemming | Doktor yuz muhri (xarakter to‘plami Doktor E13) → qora-oq 32 × 32 = 1 024 nuqta. Moaning soxta nusxasida oq old chiziq tushib qolgan | Sia 13 nuqta · Moa 67 nuqta |
| Qiyin sinov muhri | Xemming | Original bosma 400 dona (bosim, bo‘yalish, siyoh yetishmasligi) va soxta 400 dona (o‘yma 1px siljigan), o‘rganish 600 · sinov 200 | Boshlang‘ich chiziq 26 nuqta → aniqlik **0.900** |
| | AI modeli | Logistik regressiya (C = 0.5), kirish = «ortiqcha nuqtalar» va «yetishmayotgan nuqtalar» xaritalarining 2 048 ta qiymati | Aniqlik **1.000** (200 tadan 200 ta) |
| | | Sia originali 30 nuqta (Xemming soxta deb baholagan) · Moa soxtasi 19 nuqta (Xemming original deb baholagan) | Soxta ehtimoli 0.070 · 0.974 |
| | Oʻrganish egri chizigʻi | O‘rganish soni 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figura | Jakkard · Dice | Haru 2-proporsiyali mini-figurka blok modeli 24 × 24 × 24 (rasmiy 1 204 blok) | Moa originali 0.996 · 0.998 / Sia nusxasi 0.705 · **0.827** |

2-qism ham komiks 4 kadr bilan boshlanadi (doktor Haru posteriga yuz muhri bosadi → Sia va Moa har biri o‘zini original deb olib keladi → lupa bilan solishtirish → AI model golografiyasi), keyin koordinatalar xonasiga o‘tiladi.

Oxirigacha o‘qisangiz **EP.04 CLEAR!** tadbiri ochiladi. Avval ‘tugallash sertifikati’ga doktor muhri (ro‘yxatdagi asl muhr, asl nusxadan farq 0 ball) bosiladi, keyin o‘qlar kartalari (qiymatlar tajriba yozuvlaridan) bir-bir ochiladi, so‘ng boshidan · 1-qismni qayta ko‘rish · 2-qavat laboratoriyasiga o‘tish tugmalari chiqadi.

Asosiy raqamlar **0.900 · 1.000 · 0.827**. Figura Haru laboratoriyasining virtual mahsulotidir.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | 1-qism tayyor sahifa (bitta fayl) |
| `part2/index.html` | 2-qism tayyor sahifa (bitta fayl) |
| `images/` | Muqovalar (1-qism va 2-qism), bosh sahifa kartasi rasmlari (WebP, 960px) |
| `data/distance_run.json` | Tajriba yozuvlari (1 va 2-qism umumiy): masofa, sharh vektorlari va kosinus matritsasi, muhr ko‘rinishi, figura bloklari ustma-ustligi, Yer ustidagi masofa |
| `data/haru_lines_part1.json` | 1-qism Haru replikalari [ekran uchun, o‘qish uchun] |
| `data/haru_exp_part1.json` | 1-qism har bir replika uchun ifoda kaliti |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | 2-qism replikalari va ifoda kaliti (36 ta) |
| `data/comic_part1.json` · `data/comic_part2.json` | 0-qism komiksining 4 kadri: rasm nomi, gapiruvchi, replika |
| `images/comic/` | Komiks rasmlari (`p1_01_room.webp` …). Rasm yo‘q bo‘lsa, shu qism muqovasi ko‘rsatiladi |
| `data/sprites.json` | Haru 7 ifoda rasmi (216px) + Sia va Moa yuzlari (96px) |
| `tools/experiment.py` | Qayta yaratish kodi (numpy·Pillow·scikit-learn, seed 4). Ikki marta ishga tushirilsa ham bir xil fayl chiqadi |
| `tools/sprites.py` | Xarakter to‘plamidan rasm yaratish |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | 1-qism sahifa shabloni va sahnalari |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | 2-qism sahifa shabloni va sahnalari (muhr bo‘rtma tasviri, ortiqcha nuqtalar ustuni, Xemming taqsimoti, og‘irlik ustuni, figura bloklari) |
| `tools/comic.js` | 0-qism komiks sahnalari va koordinatalar xonasiga o‘tish (1 va 2-qism umumiy) |
| `tools/end.js` | Oxirgi replikadan keyingi tugallash tadbiri: piksel qog‘oz parchalari, o‘lchov kartalari birma-bir ochiladi, keyingi yo‘l tugmasi (1 va 2-qism umumiy) |
| `tools/build_page.py` | Shablon + ma’lumot → `index.html`, `part2/index.html` |

Qayta yaratish (repozitoriyning yuqori papkasida, yonida `../fruitfly-lab-expressions` bo‘lsa):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Manba

- G‘oya: 9 ta masofa o‘lchovi (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) bitta rasmda to‘plangan ‘Distance metrics’ infografikasi (@mathemetica yozuvi). Asl rasm va raqamlar ishlatilmadi, Sia va Moaning koordinatalari, sharhlari va shaharlari yangidan belgilanib qayta hisoblandi.
- Rasmlar: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter to‘plami. Haru ifodalari E07 tushuntirish, E01 quvonch, E08 yo‘riqnoma, E04 hayrat, E09 o‘ylash, E12 ruhlantirish, E10 tasdiqlash, Sia·Moa E01 quvonch. Muqova xarakter to‘plami asosida yaratilgan 16-bit piksel san’at.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: как далеко Сия и Моа (9 метрик расстояния)

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.04** — лабораторный стол (5, 0, 5) во 2-м этаже лабораторного городка: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару измеряет расстояние между Сией и Моа девятью линейками и объясняет это цифрами и рисунками. Материал разделён на две части.

- **Часть 1 · Расстояние в пространстве** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html
- **Часть 2 · Одно ли это** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Хэмминг · Жаккар · Соренсен–Dice + модель ИИ
- Главная лаборатории: https://www.ahnboat.xyz/

![Обложка части 1](images/cover_part1.webp)

## Язык

Этот цикл доступен на корейском оригинале и на 6 языках перевода.

- Выбрать можно в меню вверху страницы (🌐 поле выбора языка) или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на нём. Если вы открыли адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делаем в части 1

Вопрос один: **насколько далеко Сия и Моа?** Ответ меняется при каждой смене линейки.

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Где находятся | Евклидово | Сия (4, 0, 10), Моа (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Манхэттенское | Путь по осям зигзагом | 16 |
| | Чебышёвское | Самая большая ось | 8 |
| | Минковский | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Что они сказали | Косинус | Счёт слов в отзывах Хару о фигурке (выражение, покраска, доставка): Сия (2, 1, 0), Моа (6, 2, 0) | **0,990** (угол 8,1°, расстояние между концами по евклиду 4,123) |
| Где живут | Гаверсинус | Сеул (37,5665, 126,9780), Лондон (51,5072, −0,1276), радиус 6 371 км | **8 857 км** (прямая сквозь Землю 8 161 км) |

Главные числа — **9.899 · 0.990 · 8 857 км**. Для одной и той же пары всегда Чебышёв ≤ евклидово ≤ манхэттенское, а расстояние Минковского с ростом p уменьшается и приближается к чебышёвскому 8.

Шесть отзывов — примеры отзывов на вымышленный товар лаборатории Хару (миниатюрная фигурка Хару в два роста). Измеренные косинусом, они собираются в три группы: выражение лица (Сия и Моа, 0,990), окраска (Жук-дрозофила и доктор, 0,894) и доставка (АбаБот и X1, 0,894).

## Структура страницы (часть 1: комикс + 10 частей, 35 реплик)

0. Ситуация в комиксе (4 кадра → в последнем переход в комнату координат) · 1. Введение: шесть ответов · 2. Прямая линейка: Евклид (3D) · 3. Другие линейки: Манхэттен и Чебышёв (3D) · 4. Форма линейки: Минковский (3D, поверхность расстояния 1) · 5. Что сказали: косинус (3D) · 6. Группировка похожих отзывов (3D + матрица косинусов) · 7. Круглая Земля: гаверсин (3D глобус) · 8. Код: по строке на метрику · 9. Итог: шесть ответов · 10. Вывод и цена → **ЧАСТЬ 1 ПРОЙДЕНА!** (получено 6 карточек линеек, оставшиеся 3 «откроются во второй части», кнопка перехода ко второй части)

3D-сцены рисуются прямо на холсте в правосторонней системе координат: x (вправо, `#e4572e`), y (вверх, `#2a9d6f`), z (`#1f8fd6`). Кривая Минковского, «поверхность расстояния 1» и дуга на глобусе считаются на странице по тем же числам.

## Что делаем в части 2

Вопрос: **одно ли то, что принесли Сия и Моа?**

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Простой тест печатей | Хэмминг | Штамп-печать доктора (карточка персонажа доктор E13) → 32 × 32 = 1 024 чёрно-белые точки. У поддельной Моа пропала полоса белой чёлки | Сия 13 · Моа 67 |
| Сложный тест печатей | Хэмминг | 400 настоящих оттисков (сила нажима, размытие, потеря краски) против 400 подделок (резьба сдвинута на 1 px), обучение 600 · проверка 200 | Порог 26 точек → точность **0.900** |
| | Модель ИИ | Логистическая регрессия (C = 0,5), вход = карты «лишних» и «недостающих» точек, всего 2 048 значений | Точность **1.000** (200 из 200) |
| | | Настоящие печати Сии 30 точек (Хэмминг считает подделкой) · подделки Моа 19 точек (Хэмминг считает настоящей) | Вероятность подделки 0.070 · 0.974 |
| | Кривая обучения | Число примеров обучения 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Фигурка | Жаккар · Dice | Блочная модель миниатюрной фигурки Хару в два роста 24 × 24 × 24 (официально 1 204 блока) | Подлинная Моа 0.996 · 0.998 / пиратская Сия 0.705 · **0.827** |

Часть 2 тоже начинается с комикса в 4 кадрах (Доктор ставит печать на плакат Хару → Сия и Моа приносят свои плакаты → сравнение через лупу → голограмма ИИ-модели), затем переход в комнату координат.

Пройдите до конца — откроется событие **EP.04 CLEAR!** Сначала на «сертификат о прохождении» с грохотом ставится печать Доктора (эталонный оттиск, отличий от оригинала 0), затем по одной переворачиваются девять карточек линеек (значения из записи эксперимента), затем появляются кнопки «С начала», «Повторить часть 1» и «На 2-й этаж лаборатории».

Главные числа — **0.900 · 1.000 · 0.827**. Фигурка — вымышленный товар лаборатории Хару.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница части 1 (один файл) |
| `part2/index.html` | Готовая страница части 2 (один файл) |
| `images/` | Обложки (части 1 и 2), миниатюры на главной (WebP, 960 px) |
| `data/distance_run.json` | Запись экспериментов (общая для частей 1 и 2): положения и расстояния, векторы отзывов и матрица косинусов, оттиски печатей, наложение блоков фигурки, расстояния по Земле |
| `data/haru_lines_part1.json` | Реплики Хару в части 1 [для экрана, для чтения] |
| `data/haru_exp_part1.json` | Ключи выражений по репликам части 1 |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Реплики части 2 и ключи выражений (36 штук) |
| `data/comic_part1.json` · `data/comic_part2.json` | Комикс части 0 из 4 кадров: имя картинки, говорящий, реплика |
| `images/comic/` | Картинки комикса (`p1_01_room.webp` …). Если картинки нет, показывается обложка части |
| `data/sprites.json` | 7 выражений Хару (216 px) + лица Сии и Моа (96 px) |
| `tools/experiment.py` | Код воспроизведения (numpy, Pillow, scikit-learn, seed 4). Два запуска дают одни и те же файлы |
| `tools/sprites.py` | Как сделать картинки из набора персонажей |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Каркас страницы и сцены части 1 |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Каркас страницы и сцены части 2 (рельеф печати, столбики лишних точек, распределение Хэмминга, столбики весов, блоки фигурки) |
| `tools/comic.js` | Сцены комикса части 0 и переход в комнату координат (части 1 и 2) |
| `tools/end.js` | Событие после последней реплики: пиксельное конфетти, карточки линеек переворачиваются по одной, кнопка следующего пути (части 1 и 2) |
| `tools/build_page.py` | Каркас + данные → `index.html`, `part2/index.html` |

Пересборка (из корневой папки репозитория, рядом должна быть `../fruitfly-lab-expressions`):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Источник

- Идея: девять метрик расстояния (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) собраны на одной инфографике «Distance metrics» (обозначения @mathemetica). Исходные рисунки и числа не использованы: координаты, отзывы и города Сии и Моа выбраны заново и пересчитаны.
- Картинки: набор персонажей [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Выражения Хару: E07 объяснение, E01 радость, E08 подсказка, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение; Сия и Моа — E01 радость. Обложка — пиксельная графика в 16 бит на основе исходного набора персонажей.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Haru's lab: How far apart are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — Experiment desk on the 2nd floor of the lab town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Sia and Moa with nine rulers, explained with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on first visiting the Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

The question is one: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk bent along the axes | 16 |
| | Chebyshev | The axis moved the most | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts in Haru's figure reviews (expression, paint, shipping): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (AbaBot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comics (4 panels → transition to the coordinate room in the last panel) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of the ruler: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance 1' faces, and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Con dấu mặt Tiến sĩ (thẻ nhân vật Tiến sĩ E13) → đen trắng 32 × 32 = 1.024 điểm. Hàng giả của Moa thiếu hàng tóc mái trắng | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (press pressure, smudge, ink loss) vs 400 counterfeits (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Hồi quy logistic (C = 0,5), đầu vào = 2.048 giá trị của bản đồ 'điểm thừa' và 'điểm thiếu' | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming judges counterfeit) · Moa's counterfeit 19 points (Hamming judges genuine) | Counterfeit probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Mô hình khối figure chibi 2 đầu của Haru 24 × 24 × 24 (chính thức 1.204 khối) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in 4 comic panels (Dr. stamps his face on Haru's poster → Sia and Moa each bring one claiming to be genuine → compare with a magnifier → AI model hologram), then moves to the coordinate room.

If you read to the end, the **EP.04 CLEAR!** event opens. First the completion certificate is stamped with Dr.'s seal (registered original impression, 0 difference from original), then the nine ruler cards (values from the experiment log) flip one by one, and buttons for start over · replay Part 1 · go to the 2nd-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Nội dung |
|---|---|
| `index.html` | Part 1 finished page (one file) |
| `part2/index.html` | Part 2 finished page (one file) |
| `images/` | Covers (Parts 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment log (shared by Parts 1·2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for display, for reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures are replaced by that episode's cover |
| `data/sprites.json` | Haru's 7 expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp embossing, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (shared by Parts 1·2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

To rebuild (in the top folder of the repository, when `../fruitfly-lab-expressions` is beside it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Nguồn

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia and Moa's coordinates, reviews and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expression E07 explanation, E01 joy, E08 guide, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Sia and Moa E01 joy. The cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Haru's Lab: How far apart are Shia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — the experiment table in the second-floor lab room of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Experiment assistant Haru measures the distance between Shia and Moa with nine kinds of rulers and explains with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What we do in Part 1

There is one question: **How far apart are Shia and Moa?** The answer changes each time the ruler changes.

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Where it lives | ユークリッド | Shia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | マンハッタン | Walking bent along the axes | 16 |
| | チェビシェフ | いちばん大きく動いた軸 | 8 |
| | ミンコフスキー | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | コサイン | Word counts from Haru's figure reviews (expression, paint, shipping): Shia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, Euclidean between the tips 4.123) |
| Where they live | ハーサイン | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine they group into three clusters: expression (Shia·Moa 0.990), paint (fruit fly·Hakase 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. Situation in comic (4 panels → last panel moves to the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, the remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over an x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`) right-handed coordinate system. The Minkowski curves, the 'faces at distance 1', and the arcs on the globe are computed on the page from the same numbers.

## What we do in Part 2

The question is **Are the things Shia and Moa brought the same?**

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Easy version stamp | ハミング | 博士の顔スタンプ(キャラクターパック 博士 E13) → 白黒 32 × 32 = 1,024点。モアの贋作は白い前髪の線が抜けている | Shia 13 points · Moa 67 points |
| Hard version stamp | ハミング | 400 genuine prints (pressure, smearing, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AIモデル | ロジスティック回帰(C = 0.5)、入力 = 「余分に付いた点」「抜けた点」のマップ 2,048枚 | Accuracy **1.000** (200 out of 200) |
| | | Shia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学習曲線 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | ハル 2頭身ミニフィギュア ブロック模型 24 × 24 × 24(公式 1,204ブロック) | Moa genuine 0.996 · 0.998 / Shia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in a 4-panel comic (Hakase stamps his face on Haru's poster → Shia and Moa each bring one claiming it is genuine → compare with a magnifying glass → AI model hologram) and then moves to the coordinate room.

Watch to the end to open the **EP.04 CLEAR!** event. First, Hakase's seal (registered original impression, 0 differences from the original) stamps the completion certificate, then the nine ruler cards (values from the experiment records) flip over one by one, and buttons for start over · replay Part 1 · go to the second-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Parts 1 and 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 and 2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on the Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for display, for reading] |
| `data/haru_exp_part1.json` | Expression key for each Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression key (36 items) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Where a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Haru's 7 expressions (216px) + Shia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scene and transition to the coordinate room (shared by Parts 1 and 2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1 and 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (the top folder of the repository, with `../fruitfly-lab-expressions` next to it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出典

- Idea: an infographic 'Distance metrics' (notation by @mathemetica) gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet. The original pictures and numbers were not used; Shia's and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru's expressions E07 explaining, E01 joy, E08 guiding, E04 surprise, E09 thinking, E12 cheering, E10 confirming, Shia·Moa E01 joy. The cover is 16-bit pixel art made from the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: How Far Apart Are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — the experiment room on the second floor of Lab Town, lab bench (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Assistant Haru measures the distance between Sia and Moa with nine kinds of rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address keeps that version.
- Append `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

There is one question: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk along the axes | 16 |
| | Chebyshev | Largest axis | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts from Haru's figure reviews (expression, paint, delivery): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, endpoint-to-endpoint Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews for Haru's lab virtual product (a 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia and Moa 0.990), paint (Fruit Fly Researcher and Doctor 0.894), and delivery (AbaBot and X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. The situation in comic form (4 panels → the last panel moves into the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan and Chebyshev (3D) · 4. The shape of the ruler: Minkowski (3D, the surface where distance is 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: Haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (six ruler cards earned; the remaining three say 'opens in Part 2', with a button to Part 2)

The 3D scenes are drawn directly on a canvas in a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), and z (`#1f8fd6`). The Minkowski curve, the 'surface where distance is 1', and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Doctor's face stamp (character pack Doctor E13) → black-and-white 32 × 32 = 1,024 points. Moa's forgery is missing the white bangs line. | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (pressure, smudging, ink loss) vs 400 forgeries (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Logistic regression (C = 0.5), input = 2,048 'extra' and 'missing' ink maps | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming calls it a forgery) · Moa's forgery 19 points (Hamming calls it genuine) | Forgery probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Haru chibi figure block model 24 × 24 × 24 (official 1,204 blocks) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also opens with the four-panel comic (the Doctor stamps Haru's poster with his face → Sia and Moa each bring one, insisting it is genuine → comparison with a magnifier → AI model hologram), then moves into the coordinate room.

Read to the end and the **EP.04 CLEAR!** event opens. First the Doctor's stamp (registered original impression, 0 points of difference) slams onto the 'completion certificate', then the nine ruler cards (values taken from the experiment records) flip over one by one, and buttons appear for Start over, Replay Part 1, and Go to the second-floor lab.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Content |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Part 1 & 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 & 2): position distances, review vectors and cosine matrix, stamp impressions, figure block overlaps, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for screen reading] |
| `data/haru_exp_part1.json` | Expression keys per Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression keys (36 lines) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). If a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Seven Haru expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy · Pillow · scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and the move into the coordinate room (shared by Parts 1 & 2) |
| `tools/end.js` | Clear event after the final line: pixel confetti, ruler cards flipping one by one, next-path buttons (shared by Parts 1 & 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (from the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Sources

- Idea: an infographic 'Distance metrics' collecting nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia's and Moa's coordinates, reviews, and cities were newly chosen and recalculated.
- Pictures: from the [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheering, E10 confirmation, and Sia and Moa E01 joy. The cover is 16-bit pixel art based on the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru's Lab: How far are Xia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — Experiment desk in the 2nd floor lab of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Xia and Moa with nine rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and 6 foreign-language editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address stays as is.
- Append `?lang=en` (etc.) to the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

One question: **How far apart are Xia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Where it lives | 欧氏 | Xia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | 曼哈顿 | Walking along the axes | 16 |
| | 切比雪夫 | 最大的轴 | 8 |
| | 闵可夫斯基 | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | 余弦 | Word counts in Haru's figure reviews (expression, paint, shipping): Xia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | 哈弗辛 | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through Earth 8,161 km) |

Key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and Minkowski distance shrinks as p grows, approaching Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Xia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comic (4 panels → transitions to the coordinate room at the last panel) · 1. Intro: six answers · 2. Straight measuring: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, surface at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance-1 surface', and arcs on the globe are calculated on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Xia and Moa brought the same?**

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Easy panel stamp | 汉明 | 博士脸部印章（角色包 博士 E13）→ 黑白 32 × 32 = 1,024点。茉雅伪造品缺少白色刘海线条 | Xia 13 points · Moa 67 points |
| Hard panel stamp | 汉明 | 400 genuine prints (pressure, smudge, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI 模型 | 逻辑回归（C = 0.5），输入 = “多出的点”“缺失的点”两张地图共2,048个 | Accuracy **1.000** (200 of 200) |
| | | Xia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学习曲线 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | 小助手2头身迷你手办积木模型 24 × 24 × 24（官方1,204块） | Moa genuine 0.996 · 0.998 / Xia bootleg 0.705 · **0.827** |

Part 2 also starts with the 4-panel comic (Dr. stamps his face on Haru's poster → Xia and Moa each bring one claiming it's genuine → compare with a magnifying glass → AI model hologram), then moves to the coordinate room.

Watch to the end to unlock the **EP.04 CLEAR!** event. First the 'completion certificate' gets stamped with Dr.'s seal (registered original impression, 0 difference from original), then nine ruler cards (values from the lab records) flip one by one, and buttons for Start over · Replay Part 1 · Go to 2nd floor lab appear.

Key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 complete page (single file) |
| `part2/index.html` | Part 2 complete page (single file) |
| `images/` | Covers (Part 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (common to Part 1·2): position distances, review vectors·cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for screen, reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures show the part cover instead |
| `data/sprites.json` | Haru 7 expression images (216px) + Xia·Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (common to Part 1·2) |
| `tools/end.js` | Clear event after final line: pixel confetti, ruler cards flip one by one, next-path buttons (common to Part 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (in the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出处

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figure and numbers were not used; Xia and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Xia·Moa E01 joy. Cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# Haru's Lab: How far apart are Shia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — the experiment table in the second-floor lab room of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Experiment assistant Haru measures the distance between Shia and Moa with nine kinds of rulers and explains with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What we do in Part 1

There is one question: **How far apart are Shia and Moa?** The answer changes each time the ruler changes.

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Where it lives | ユークリッド | Shia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | マンハッタン | Walking bent along the axes | 16 |
| | チェビシェフ | いちばん大きく動いた軸 | 8 |
| | ミンコフスキー | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | コサイン | Word counts from Haru's figure reviews (expression, paint, shipping): Shia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, Euclidean between the tips 4.123) |
| Where they live | ハーサイン | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine they group into three clusters: expression (Shia·Moa 0.990), paint (fruit fly·Hakase 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. Situation in comic (4 panels → last panel moves to the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, the remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over an x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`) right-handed coordinate system. The Minkowski curves, the 'faces at distance 1', and the arcs on the globe are computed on the page from the same numbers.

## What we do in Part 2

The question is **Are the things Shia and Moa brought the same?**

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Easy version stamp | ハミング | 博士の顔スタンプ(キャラクターパック 博士 E13) → 白黒 32 × 32 = 1,024点。モアの贋作は白い前髪の線が抜けている | Shia 13 points · Moa 67 points |
| Hard version stamp | ハミング | 400 genuine prints (pressure, smearing, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AIモデル | ロジスティック回帰(C = 0.5)、入力 = 「余分に付いた点」「抜けた点」のマップ 2,048枚 | Accuracy **1.000** (200 out of 200) |
| | | Shia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学習曲線 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | ハル 2頭身ミニフィギュア ブロック模型 24 × 24 × 24(公式 1,204ブロック) | Moa genuine 0.996 · 0.998 / Shia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in a 4-panel comic (Hakase stamps his face on Haru's poster → Shia and Moa each bring one claiming it is genuine → compare with a magnifying glass → AI model hologram) and then moves to the coordinate room.

Watch to the end to open the **EP.04 CLEAR!** event. First, Hakase's seal (registered original impression, 0 differences from the original) stamps the completion certificate, then the nine ruler cards (values from the experiment records) flip over one by one, and buttons for start over · replay Part 1 · go to the second-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Parts 1 and 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 and 2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on the Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for display, for reading] |
| `data/haru_exp_part1.json` | Expression key for each Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression key (36 items) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Where a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Haru's 7 expressions (216px) + Shia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scene and transition to the coordinate room (shared by Parts 1 and 2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1 and 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (the top folder of the repository, with `../fruitfly-lab-expressions` next to it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出典

- Idea: an infographic 'Distance metrics' (notation by @mathemetica) gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet. The original pictures and numbers were not used; Shia's and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru's expressions E07 explaining, E01 joy, E08 guiding, E04 surprise, E09 thinking, E12 cheering, E10 confirming, Shia·Moa E01 joy. The cover is 16-bit pixel art made from the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: Sia va Moa qanchalik uzoqda (9 xil masofa o‘lchovi)

**AHNBOAT LAB · yordamchi Haruning 3D laboratoriyasi · EP.04** — labtown 2-qavat tajriba xonasidagi stol (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru Sia va Moa orasidagi masofani to‘qqiz xil o‘q bilan o‘lchaydi, raqamlar va rasmlar bilan tushuntiradi. Ikki qismga bo‘lingan.

- **1-qism · Fazodagi masofa** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html
- **2-qism · Bir xilmi** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Xemming · Jakkard · Sørensen–Dice + AI model
- Laboratoriya bosh sahifasi: https://www.ahnboat.xyz/

![1-qism muqovasi](images/cover_part1.webp)

## Til

Bu seriyani koreyscha asl nusxada va 6 ta chet el tilida ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qismda nima qilamiz

Savol bitta: **Sia va Moa qanchalik uzoqda?** Javob o‘lchovni almashtirganda har safar boshqacha bo‘ladi.

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Qayerda turishadi | Evklid | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manxetten | O‘qlar bo‘ylab burilib yurish | 16 |
| | Chebishev | Eng koʻp siljigan oʻq | 8 |
| | Minkovskiy | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Nima deyishdi | Kosinus | Haru figura sharhlaridagi so‘zlar soni (ifoda, bo‘yoq, yetkazib berish): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (burchak 8.1°, uchlari orasidagi Evklid 4.123) |
| Qayerda yashashadi | Garsinus | Seul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (Yer ichidagi to‘g‘ri chiziq 8,161 km) |

Asosiy raqamlar **9.899 · 0.990 · 8,857 km**. Bir xil ikki kishi orasida ham doim Chebyshev ≤ Evklid ≤ Manxetten, Minkovskiy masofasi p oshgani sayin kamayib Chebyshev 8 ga yaqinlashadi.

Oltita sharh Haru laboratoriyasining virtual mahsuloti (Haru 2 boshli mini figura) uchun namunaviy sharhlar. Kosinus bilan o‘lchansa ular uchta guruhga yig‘iladi: ifoda (Sia·Moa 0.990), bo‘yoq (qo‘ng‘iz·doktor 0.894), yetkazib berish (abacus·X1 0.894).

## Sahifa tuzilishi (1-qism: komiks + 10 ta qism, 35 ta replika)

0. Komiksda vaziyat (4 kadr → oxirgi kadrda koordinatalar xonasiga o‘tish) · 1. Kirish: javoblar oltita · 2. To‘g‘ri o‘lchash: Evklid (3D) · 3. Boshqa o‘lchov: Manxetten, Chebyshev (3D) · 4. O‘lchov shakli: Minkovskiy (3D, masofasi 1 bo‘lgan sirt) · 5. Nima deyishdi: kosinus (3D) · 6. O‘xshash sharhlarni guruhlash (3D + kosinus matritsasi) · 7. Yumaloq yer: Havesin (3D globus) · 8. Kod: har bir o‘lchov uchun bir qator · 9. Natija: oltita javob · 10. Xulosa va narx → **1-qism CLEAR!** (6 ta o‘lchov kartasi olinadi, qolgan 3 tasi “2-qismda ochiladi”, 2-qismga o‘tish tugmasi)

3D sahna x (o‘ngga, `#e4572e`), y (yuqoriga, `#2a9d6f`), z (`#1f8fd6`) o‘ng qo‘l koordinatalar tizimida to‘g‘ridan-to‘g‘ri canvasda chiziladi. Minkovskiy egri chizig‘i va ‘masofasi 1 bo‘lgan sirt’, globusdagi yoy bir xil raqamlar bilan sahifa ichida hisoblanadi.

## 2-qismda nima qilamiz

Savol: **Sia va Moa olib kelgan narsalar bir xilmi?**

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Oson sinov muhri | Xemming | Doktor yuz muhri (xarakter to‘plami Doktor E13) → qora-oq 32 × 32 = 1 024 nuqta. Moaning soxta nusxasida oq old chiziq tushib qolgan | Sia 13 nuqta · Moa 67 nuqta |
| Qiyin sinov muhri | Xemming | Original bosma 400 dona (bosim, bo‘yalish, siyoh yetishmasligi) va soxta 400 dona (o‘yma 1px siljigan), o‘rganish 600 · sinov 200 | Boshlang‘ich chiziq 26 nuqta → aniqlik **0.900** |
| | AI modeli | Logistik regressiya (C = 0.5), kirish = «ortiqcha nuqtalar» va «yetishmayotgan nuqtalar» xaritalarining 2 048 ta qiymati | Aniqlik **1.000** (200 tadan 200 ta) |
| | | Sia originali 30 nuqta (Xemming soxta deb baholagan) · Moa soxtasi 19 nuqta (Xemming original deb baholagan) | Soxta ehtimoli 0.070 · 0.974 |
| | Oʻrganish egri chizigʻi | O‘rganish soni 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figura | Jakkard · Dice | Haru 2-proporsiyali mini-figurka blok modeli 24 × 24 × 24 (rasmiy 1 204 blok) | Moa originali 0.996 · 0.998 / Sia nusxasi 0.705 · **0.827** |

2-qism ham komiks 4 kadr bilan boshlanadi (doktor Haru posteriga yuz muhri bosadi → Sia va Moa har biri o‘zini original deb olib keladi → lupa bilan solishtirish → AI model golografiyasi), keyin koordinatalar xonasiga o‘tiladi.

Oxirigacha o‘qisangiz **EP.04 CLEAR!** tadbiri ochiladi. Avval ‘tugallash sertifikati’ga doktor muhri (ro‘yxatdagi asl muhr, asl nusxadan farq 0 ball) bosiladi, keyin o‘qlar kartalari (qiymatlar tajriba yozuvlaridan) bir-bir ochiladi, so‘ng boshidan · 1-qismni qayta ko‘rish · 2-qavat laboratoriyasiga o‘tish tugmalari chiqadi.

Asosiy raqamlar **0.900 · 1.000 · 0.827**. Figura Haru laboratoriyasining virtual mahsulotidir.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | 1-qism tayyor sahifa (bitta fayl) |
| `part2/index.html` | 2-qism tayyor sahifa (bitta fayl) |
| `images/` | Muqovalar (1-qism va 2-qism), bosh sahifa kartasi rasmlari (WebP, 960px) |
| `data/distance_run.json` | Tajriba yozuvlari (1 va 2-qism umumiy): masofa, sharh vektorlari va kosinus matritsasi, muhr ko‘rinishi, figura bloklari ustma-ustligi, Yer ustidagi masofa |
| `data/haru_lines_part1.json` | 1-qism Haru replikalari [ekran uchun, o‘qish uchun] |
| `data/haru_exp_part1.json` | 1-qism har bir replika uchun ifoda kaliti |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | 2-qism replikalari va ifoda kaliti (36 ta) |
| `data/comic_part1.json` · `data/comic_part2.json` | 0-qism komiksining 4 kadri: rasm nomi, gapiruvchi, replika |
| `images/comic/` | Komiks rasmlari (`p1_01_room.webp` …). Rasm yo‘q bo‘lsa, shu qism muqovasi ko‘rsatiladi |
| `data/sprites.json` | Haru 7 ifoda rasmi (216px) + Sia va Moa yuzlari (96px) |
| `tools/experiment.py` | Qayta yaratish kodi (numpy·Pillow·scikit-learn, seed 4). Ikki marta ishga tushirilsa ham bir xil fayl chiqadi |
| `tools/sprites.py` | Xarakter to‘plamidan rasm yaratish |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | 1-qism sahifa shabloni va sahnalari |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | 2-qism sahifa shabloni va sahnalari (muhr bo‘rtma tasviri, ortiqcha nuqtalar ustuni, Xemming taqsimoti, og‘irlik ustuni, figura bloklari) |
| `tools/comic.js` | 0-qism komiks sahnalari va koordinatalar xonasiga o‘tish (1 va 2-qism umumiy) |
| `tools/end.js` | Oxirgi replikadan keyingi tugallash tadbiri: piksel qog‘oz parchalari, o‘lchov kartalari birma-bir ochiladi, keyingi yo‘l tugmasi (1 va 2-qism umumiy) |
| `tools/build_page.py` | Shablon + ma’lumot → `index.html`, `part2/index.html` |

Qayta yaratish (repozitoriyning yuqori papkasida, yonida `../fruitfly-lab-expressions` bo‘lsa):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Manba

- G‘oya: 9 ta masofa o‘lchovi (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) bitta rasmda to‘plangan ‘Distance metrics’ infografikasi (@mathemetica yozuvi). Asl rasm va raqamlar ishlatilmadi, Sia va Moaning koordinatalari, sharhlari va shaharlari yangidan belgilanib qayta hisoblandi.
- Rasmlar: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter to‘plami. Haru ifodalari E07 tushuntirish, E01 quvonch, E08 yo‘riqnoma, E04 hayrat, E09 o‘ylash, E12 ruhlantirish, E10 tasdiqlash, Sia·Moa E01 quvonch. Muqova xarakter to‘plami asosida yaratilgan 16-bit piksel san’at.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: как далеко Сия и Моа (9 метрик расстояния)

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.04** — лабораторный стол (5, 0, 5) во 2-м этаже лабораторного городка: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару измеряет расстояние между Сией и Моа девятью линейками и объясняет это цифрами и рисунками. Материал разделён на две части.

- **Часть 1 · Расстояние в пространстве** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html
- **Часть 2 · Одно ли это** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Хэмминг · Жаккар · Соренсен–Dice + модель ИИ
- Главная лаборатории: https://www.ahnboat.xyz/

![Обложка части 1](images/cover_part1.webp)

## Язык

Этот цикл доступен на корейском оригинале и на 6 языках перевода.

- Выбрать можно в меню вверху страницы (🌐 поле выбора языка) или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на нём. Если вы открыли адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делаем в части 1

Вопрос один: **насколько далеко Сия и Моа?** Ответ меняется при каждой смене линейки.

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Где находятся | Евклидово | Сия (4, 0, 10), Моа (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Манхэттенское | Путь по осям зигзагом | 16 |
| | Чебышёвское | Самая большая ось | 8 |
| | Минковский | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Что они сказали | Косинус | Счёт слов в отзывах Хару о фигурке (выражение, покраска, доставка): Сия (2, 1, 0), Моа (6, 2, 0) | **0,990** (угол 8,1°, расстояние между концами по евклиду 4,123) |
| Где живут | Гаверсинус | Сеул (37,5665, 126,9780), Лондон (51,5072, −0,1276), радиус 6 371 км | **8 857 км** (прямая сквозь Землю 8 161 км) |

Главные числа — **9.899 · 0.990 · 8 857 км**. Для одной и той же пары всегда Чебышёв ≤ евклидово ≤ манхэттенское, а расстояние Минковского с ростом p уменьшается и приближается к чебышёвскому 8.

Шесть отзывов — примеры отзывов на вымышленный товар лаборатории Хару (миниатюрная фигурка Хару в два роста). Измеренные косинусом, они собираются в три группы: выражение лица (Сия и Моа, 0,990), окраска (Жук-дрозофила и доктор, 0,894) и доставка (АбаБот и X1, 0,894).

## Структура страницы (часть 1: комикс + 10 частей, 35 реплик)

0. Ситуация в комиксе (4 кадра → в последнем переход в комнату координат) · 1. Введение: шесть ответов · 2. Прямая линейка: Евклид (3D) · 3. Другие линейки: Манхэттен и Чебышёв (3D) · 4. Форма линейки: Минковский (3D, поверхность расстояния 1) · 5. Что сказали: косинус (3D) · 6. Группировка похожих отзывов (3D + матрица косинусов) · 7. Круглая Земля: гаверсин (3D глобус) · 8. Код: по строке на метрику · 9. Итог: шесть ответов · 10. Вывод и цена → **ЧАСТЬ 1 ПРОЙДЕНА!** (получено 6 карточек линеек, оставшиеся 3 «откроются во второй части», кнопка перехода ко второй части)

3D-сцены рисуются прямо на холсте в правосторонней системе координат: x (вправо, `#e4572e`), y (вверх, `#2a9d6f`), z (`#1f8fd6`). Кривая Минковского, «поверхность расстояния 1» и дуга на глобусе считаются на странице по тем же числам.

## Что делаем в части 2

Вопрос: **одно ли то, что принесли Сия и Моа?**

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Простой тест печатей | Хэмминг | Штамп-печать доктора (карточка персонажа доктор E13) → 32 × 32 = 1 024 чёрно-белые точки. У поддельной Моа пропала полоса белой чёлки | Сия 13 · Моа 67 |
| Сложный тест печатей | Хэмминг | 400 настоящих оттисков (сила нажима, размытие, потеря краски) против 400 подделок (резьба сдвинута на 1 px), обучение 600 · проверка 200 | Порог 26 точек → точность **0.900** |
| | Модель ИИ | Логистическая регрессия (C = 0,5), вход = карты «лишних» и «недостающих» точек, всего 2 048 значений | Точность **1.000** (200 из 200) |
| | | Настоящие печати Сии 30 точек (Хэмминг считает подделкой) · подделки Моа 19 точек (Хэмминг считает настоящей) | Вероятность подделки 0.070 · 0.974 |
| | Кривая обучения | Число примеров обучения 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Фигурка | Жаккар · Dice | Блочная модель миниатюрной фигурки Хару в два роста 24 × 24 × 24 (официально 1 204 блока) | Подлинная Моа 0.996 · 0.998 / пиратская Сия 0.705 · **0.827** |

Часть 2 тоже начинается с комикса в 4 кадрах (Доктор ставит печать на плакат Хару → Сия и Моа приносят свои плакаты → сравнение через лупу → голограмма ИИ-модели), затем переход в комнату координат.

Пройдите до конца — откроется событие **EP.04 CLEAR!** Сначала на «сертификат о прохождении» с грохотом ставится печать Доктора (эталонный оттиск, отличий от оригинала 0), затем по одной переворачиваются девять карточек линеек (значения из записи эксперимента), затем появляются кнопки «С начала», «Повторить часть 1» и «На 2-й этаж лаборатории».

Главные числа — **0.900 · 1.000 · 0.827**. Фигурка — вымышленный товар лаборатории Хару.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница части 1 (один файл) |
| `part2/index.html` | Готовая страница части 2 (один файл) |
| `images/` | Обложки (части 1 и 2), миниатюры на главной (WebP, 960 px) |
| `data/distance_run.json` | Запись экспериментов (общая для частей 1 и 2): положения и расстояния, векторы отзывов и матрица косинусов, оттиски печатей, наложение блоков фигурки, расстояния по Земле |
| `data/haru_lines_part1.json` | Реплики Хару в части 1 [для экрана, для чтения] |
| `data/haru_exp_part1.json` | Ключи выражений по репликам части 1 |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Реплики части 2 и ключи выражений (36 штук) |
| `data/comic_part1.json` · `data/comic_part2.json` | Комикс части 0 из 4 кадров: имя картинки, говорящий, реплика |
| `images/comic/` | Картинки комикса (`p1_01_room.webp` …). Если картинки нет, показывается обложка части |
| `data/sprites.json` | 7 выражений Хару (216 px) + лица Сии и Моа (96 px) |
| `tools/experiment.py` | Код воспроизведения (numpy, Pillow, scikit-learn, seed 4). Два запуска дают одни и те же файлы |
| `tools/sprites.py` | Как сделать картинки из набора персонажей |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Каркас страницы и сцены части 1 |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Каркас страницы и сцены части 2 (рельеф печати, столбики лишних точек, распределение Хэмминга, столбики весов, блоки фигурки) |
| `tools/comic.js` | Сцены комикса части 0 и переход в комнату координат (части 1 и 2) |
| `tools/end.js` | Событие после последней реплики: пиксельное конфетти, карточки линеек переворачиваются по одной, кнопка следующего пути (части 1 и 2) |
| `tools/build_page.py` | Каркас + данные → `index.html`, `part2/index.html` |

Пересборка (из корневой папки репозитория, рядом должна быть `../fruitfly-lab-expressions`):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Источник

- Идея: девять метрик расстояния (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) собраны на одной инфографике «Distance metrics» (обозначения @mathemetica). Исходные рисунки и числа не использованы: координаты, отзывы и города Сии и Моа выбраны заново и пересчитаны.
- Картинки: набор персонажей [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Выражения Хару: E07 объяснение, E01 радость, E08 подсказка, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение; Сия и Моа — E01 радость. Обложка — пиксельная графика в 16 бит на основе исходного набора персонажей.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Haru's lab: How far apart are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — Experiment desk on the 2nd floor of the lab town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Sia and Moa with nine rulers, explained with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on first visiting the Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

The question is one: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk bent along the axes | 16 |
| | Chebyshev | The axis moved the most | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts in Haru's figure reviews (expression, paint, shipping): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (AbaBot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comics (4 panels → transition to the coordinate room in the last panel) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of the ruler: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance 1' faces, and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Con dấu mặt Tiến sĩ (thẻ nhân vật Tiến sĩ E13) → đen trắng 32 × 32 = 1.024 điểm. Hàng giả của Moa thiếu hàng tóc mái trắng | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (press pressure, smudge, ink loss) vs 400 counterfeits (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Hồi quy logistic (C = 0,5), đầu vào = 2.048 giá trị của bản đồ 'điểm thừa' và 'điểm thiếu' | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming judges counterfeit) · Moa's counterfeit 19 points (Hamming judges genuine) | Counterfeit probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Mô hình khối figure chibi 2 đầu của Haru 24 × 24 × 24 (chính thức 1.204 khối) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in 4 comic panels (Dr. stamps his face on Haru's poster → Sia and Moa each bring one claiming to be genuine → compare with a magnifier → AI model hologram), then moves to the coordinate room.

If you read to the end, the **EP.04 CLEAR!** event opens. First the completion certificate is stamped with Dr.'s seal (registered original impression, 0 difference from original), then the nine ruler cards (values from the experiment log) flip one by one, and buttons for start over · replay Part 1 · go to the 2nd-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Nội dung |
|---|---|
| `index.html` | Part 1 finished page (one file) |
| `part2/index.html` | Part 2 finished page (one file) |
| `images/` | Covers (Parts 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment log (shared by Parts 1·2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for display, for reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures are replaced by that episode's cover |
| `data/sprites.json` | Haru's 7 expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp embossing, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (shared by Parts 1·2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

To rebuild (in the top folder of the repository, when `../fruitfly-lab-expressions` is beside it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Nguồn

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia and Moa's coordinates, reviews and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expression E07 explanation, E01 joy, E08 guide, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Sia and Moa E01 joy. The cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Haru laboratoriyasi: Sia va Moa qanchalik uzoqda (9 xil masofa o‘lchovi)

**AHNBOAT LAB · yordamchi Haruning 3D laboratoriyasi · EP.04** — labtown 2-qavat tajriba xonasidagi stol (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru Sia va Moa orasidagi masofani to‘qqiz xil o‘q bilan o‘lchaydi, raqamlar va rasmlar bilan tushuntiradi. Ikki qismga bo‘lingan.

- **1-qism · Fazodagi masofa** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html
- **2-qism · Bir xilmi** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Xemming · Jakkard · Sørensen–Dice + AI model
- Laboratoriya bosh sahifasi: https://www.ahnboat.xyz/

![1-qism muqovasi](images/cover_part1.webp)

## Til

Bu seriyani koreyscha asl nusxada va 6 ta chet el tilida ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qismda nima qilamiz

Savol bitta: **Sia va Moa qanchalik uzoqda?** Javob o‘lchovni almashtirganda har safar boshqacha bo‘ladi.

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Qayerda turishadi | Evklid | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manxetten | O‘qlar bo‘ylab burilib yurish | 16 |
| | Chebishev | Eng koʻp siljigan oʻq | 8 |
| | Minkovskiy | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Nima deyishdi | Kosinus | Haru figura sharhlaridagi so‘zlar soni (ifoda, bo‘yoq, yetkazib berish): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (burchak 8.1°, uchlari orasidagi Evklid 4.123) |
| Qayerda yashashadi | Garsinus | Seul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (Yer ichidagi to‘g‘ri chiziq 8,161 km) |

Asosiy raqamlar **9.899 · 0.990 · 8,857 km**. Bir xil ikki kishi orasida ham doim Chebyshev ≤ Evklid ≤ Manxetten, Minkovskiy masofasi p oshgani sayin kamayib Chebyshev 8 ga yaqinlashadi.

Oltita sharh Haru laboratoriyasining virtual mahsuloti (Haru 2 boshli mini figura) uchun namunaviy sharhlar. Kosinus bilan o‘lchansa ular uchta guruhga yig‘iladi: ifoda (Sia·Moa 0.990), bo‘yoq (qo‘ng‘iz·doktor 0.894), yetkazib berish (abacus·X1 0.894).

## Sahifa tuzilishi (1-qism: komiks + 10 ta qism, 35 ta replika)

0. Komiksda vaziyat (4 kadr → oxirgi kadrda koordinatalar xonasiga o‘tish) · 1. Kirish: javoblar oltita · 2. To‘g‘ri o‘lchash: Evklid (3D) · 3. Boshqa o‘lchov: Manxetten, Chebyshev (3D) · 4. O‘lchov shakli: Minkovskiy (3D, masofasi 1 bo‘lgan sirt) · 5. Nima deyishdi: kosinus (3D) · 6. O‘xshash sharhlarni guruhlash (3D + kosinus matritsasi) · 7. Yumaloq yer: Havesin (3D globus) · 8. Kod: har bir o‘lchov uchun bir qator · 9. Natija: oltita javob · 10. Xulosa va narx → **1-qism CLEAR!** (6 ta o‘lchov kartasi olinadi, qolgan 3 tasi “2-qismda ochiladi”, 2-qismga o‘tish tugmasi)

3D sahna x (o‘ngga, `#e4572e`), y (yuqoriga, `#2a9d6f`), z (`#1f8fd6`) o‘ng qo‘l koordinatalar tizimida to‘g‘ridan-to‘g‘ri canvasda chiziladi. Minkovskiy egri chizig‘i va ‘masofasi 1 bo‘lgan sirt’, globusdagi yoy bir xil raqamlar bilan sahifa ichida hisoblanadi.

## 2-qismda nima qilamiz

Savol: **Sia va Moa olib kelgan narsalar bir xilmi?**

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Oson sinov muhri | Xemming | Doktor yuz muhri (xarakter to‘plami Doktor E13) → qora-oq 32 × 32 = 1 024 nuqta. Moaning soxta nusxasida oq old chiziq tushib qolgan | Sia 13 nuqta · Moa 67 nuqta |
| Qiyin sinov muhri | Xemming | Original bosma 400 dona (bosim, bo‘yalish, siyoh yetishmasligi) va soxta 400 dona (o‘yma 1px siljigan), o‘rganish 600 · sinov 200 | Boshlang‘ich chiziq 26 nuqta → aniqlik **0.900** |
| | AI modeli | Logistik regressiya (C = 0.5), kirish = «ortiqcha nuqtalar» va «yetishmayotgan nuqtalar» xaritalarining 2 048 ta qiymati | Aniqlik **1.000** (200 tadan 200 ta) |
| | | Sia originali 30 nuqta (Xemming soxta deb baholagan) · Moa soxtasi 19 nuqta (Xemming original deb baholagan) | Soxta ehtimoli 0.070 · 0.974 |
| | Oʻrganish egri chizigʻi | O‘rganish soni 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figura | Jakkard · Dice | Haru 2-proporsiyali mini-figurka blok modeli 24 × 24 × 24 (rasmiy 1 204 blok) | Moa originali 0.996 · 0.998 / Sia nusxasi 0.705 · **0.827** |

2-qism ham komiks 4 kadr bilan boshlanadi (doktor Haru posteriga yuz muhri bosadi → Sia va Moa har biri o‘zini original deb olib keladi → lupa bilan solishtirish → AI model golografiyasi), keyin koordinatalar xonasiga o‘tiladi.

Oxirigacha o‘qisangiz **EP.04 CLEAR!** tadbiri ochiladi. Avval ‘tugallash sertifikati’ga doktor muhri (ro‘yxatdagi asl muhr, asl nusxadan farq 0 ball) bosiladi, keyin o‘qlar kartalari (qiymatlar tajriba yozuvlaridan) bir-bir ochiladi, so‘ng boshidan · 1-qismni qayta ko‘rish · 2-qavat laboratoriyasiga o‘tish tugmalari chiqadi.

Asosiy raqamlar **0.900 · 1.000 · 0.827**. Figura Haru laboratoriyasining virtual mahsulotidir.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | 1-qism tayyor sahifa (bitta fayl) |
| `part2/index.html` | 2-qism tayyor sahifa (bitta fayl) |
| `images/` | Muqovalar (1-qism va 2-qism), bosh sahifa kartasi rasmlari (WebP, 960px) |
| `data/distance_run.json` | Tajriba yozuvlari (1 va 2-qism umumiy): masofa, sharh vektorlari va kosinus matritsasi, muhr ko‘rinishi, figura bloklari ustma-ustligi, Yer ustidagi masofa |
| `data/haru_lines_part1.json` | 1-qism Haru replikalari [ekran uchun, o‘qish uchun] |
| `data/haru_exp_part1.json` | 1-qism har bir replika uchun ifoda kaliti |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | 2-qism replikalari va ifoda kaliti (36 ta) |
| `data/comic_part1.json` · `data/comic_part2.json` | 0-qism komiksining 4 kadri: rasm nomi, gapiruvchi, replika |
| `images/comic/` | Komiks rasmlari (`p1_01_room.webp` …). Rasm yo‘q bo‘lsa, shu qism muqovasi ko‘rsatiladi |
| `data/sprites.json` | Haru 7 ifoda rasmi (216px) + Sia va Moa yuzlari (96px) |
| `tools/experiment.py` | Qayta yaratish kodi (numpy·Pillow·scikit-learn, seed 4). Ikki marta ishga tushirilsa ham bir xil fayl chiqadi |
| `tools/sprites.py` | Xarakter to‘plamidan rasm yaratish |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | 1-qism sahifa shabloni va sahnalari |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | 2-qism sahifa shabloni va sahnalari (muhr bo‘rtma tasviri, ortiqcha nuqtalar ustuni, Xemming taqsimoti, og‘irlik ustuni, figura bloklari) |
| `tools/comic.js` | 0-qism komiks sahnalari va koordinatalar xonasiga o‘tish (1 va 2-qism umumiy) |
| `tools/end.js` | Oxirgi replikadan keyingi tugallash tadbiri: piksel qog‘oz parchalari, o‘lchov kartalari birma-bir ochiladi, keyingi yo‘l tugmasi (1 va 2-qism umumiy) |
| `tools/build_page.py` | Shablon + ma’lumot → `index.html`, `part2/index.html` |

Qayta yaratish (repozitoriyning yuqori papkasida, yonida `../fruitfly-lab-expressions` bo‘lsa):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Manba

- G‘oya: 9 ta masofa o‘lchovi (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) bitta rasmda to‘plangan ‘Distance metrics’ infografikasi (@mathemetica yozuvi). Asl rasm va raqamlar ishlatilmadi, Sia va Moaning koordinatalari, sharhlari va shaharlari yangidan belgilanib qayta hisoblandi.
- Rasmlar: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter to‘plami. Haru ifodalari E07 tushuntirish, E01 quvonch, E08 yo‘riqnoma, E04 hayrat, E09 o‘ylash, E12 ruhlantirish, E10 tasdiqlash, Sia·Moa E01 quvonch. Muqova xarakter to‘plami asosida yaratilgan 16-bit piksel san’at.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: How Far Apart Are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — the experiment room on the second floor of Lab Town, lab bench (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Assistant Haru measures the distance between Sia and Moa with nine kinds of rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address keeps that version.
- Append `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

There is one question: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk along the axes | 16 |
| | Chebyshev | Largest axis | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts from Haru's figure reviews (expression, paint, delivery): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, endpoint-to-endpoint Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews for Haru's lab virtual product (a 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia and Moa 0.990), paint (Fruit Fly Researcher and Doctor 0.894), and delivery (AbaBot and X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. The situation in comic form (4 panels → the last panel moves into the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan and Chebyshev (3D) · 4. The shape of the ruler: Minkowski (3D, the surface where distance is 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: Haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (six ruler cards earned; the remaining three say 'opens in Part 2', with a button to Part 2)

The 3D scenes are drawn directly on a canvas in a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), and z (`#1f8fd6`). The Minkowski curve, the 'surface where distance is 1', and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Doctor's face stamp (character pack Doctor E13) → black-and-white 32 × 32 = 1,024 points. Moa's forgery is missing the white bangs line. | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (pressure, smudging, ink loss) vs 400 forgeries (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Logistic regression (C = 0.5), input = 2,048 'extra' and 'missing' ink maps | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming calls it a forgery) · Moa's forgery 19 points (Hamming calls it genuine) | Forgery probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Haru chibi figure block model 24 × 24 × 24 (official 1,204 blocks) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also opens with the four-panel comic (the Doctor stamps Haru's poster with his face → Sia and Moa each bring one, insisting it is genuine → comparison with a magnifier → AI model hologram), then moves into the coordinate room.

Read to the end and the **EP.04 CLEAR!** event opens. First the Doctor's stamp (registered original impression, 0 points of difference) slams onto the 'completion certificate', then the nine ruler cards (values taken from the experiment records) flip over one by one, and buttons appear for Start over, Replay Part 1, and Go to the second-floor lab.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Content |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Part 1 & 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 & 2): position distances, review vectors and cosine matrix, stamp impressions, figure block overlaps, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for screen reading] |
| `data/haru_exp_part1.json` | Expression keys per Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression keys (36 lines) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). If a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Seven Haru expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy · Pillow · scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and the move into the coordinate room (shared by Parts 1 & 2) |
| `tools/end.js` | Clear event after the final line: pixel confetti, ruler cards flipping one by one, next-path buttons (shared by Parts 1 & 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (from the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Sources

- Idea: an infographic 'Distance metrics' collecting nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia's and Moa's coordinates, reviews, and cities were newly chosen and recalculated.
- Pictures: from the [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheering, E10 confirmation, and Sia and Moa E01 joy. The cover is 16-bit pixel art based on the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru's Lab: How far are Xia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — Experiment desk in the 2nd floor lab of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Xia and Moa with nine rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and 6 foreign-language editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address stays as is.
- Append `?lang=en` (etc.) to the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

One question: **How far apart are Xia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Where it lives | 欧氏 | Xia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | 曼哈顿 | Walking along the axes | 16 |
| | 切比雪夫 | 最大的轴 | 8 |
| | 闵可夫斯基 | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | 余弦 | Word counts in Haru's figure reviews (expression, paint, shipping): Xia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | 哈弗辛 | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through Earth 8,161 km) |

Key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and Minkowski distance shrinks as p grows, approaching Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Xia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comic (4 panels → transitions to the coordinate room at the last panel) · 1. Intro: six answers · 2. Straight measuring: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, surface at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance-1 surface', and arcs on the globe are calculated on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Xia and Moa brought the same?**

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Easy panel stamp | 汉明 | 博士脸部印章（角色包 博士 E13）→ 黑白 32 × 32 = 1,024点。茉雅伪造品缺少白色刘海线条 | Xia 13 points · Moa 67 points |
| Hard panel stamp | 汉明 | 400 genuine prints (pressure, smudge, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI 模型 | 逻辑回归（C = 0.5），输入 = “多出的点”“缺失的点”两张地图共2,048个 | Accuracy **1.000** (200 of 200) |
| | | Xia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学习曲线 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | 小助手2头身迷你手办积木模型 24 × 24 × 24（官方1,204块） | Moa genuine 0.996 · 0.998 / Xia bootleg 0.705 · **0.827** |

Part 2 also starts with the 4-panel comic (Dr. stamps his face on Haru's poster → Xia and Moa each bring one claiming it's genuine → compare with a magnifying glass → AI model hologram), then moves to the coordinate room.

Watch to the end to unlock the **EP.04 CLEAR!** event. First the 'completion certificate' gets stamped with Dr.'s seal (registered original impression, 0 difference from original), then nine ruler cards (values from the lab records) flip one by one, and buttons for Start over · Replay Part 1 · Go to 2nd floor lab appear.

Key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 complete page (single file) |
| `part2/index.html` | Part 2 complete page (single file) |
| `images/` | Covers (Part 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (common to Part 1·2): position distances, review vectors·cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for screen, reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures show the part cover instead |
| `data/sprites.json` | Haru 7 expression images (216px) + Xia·Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (common to Part 1·2) |
| `tools/end.js` | Clear event after final line: pixel confetti, ruler cards flip one by one, next-path buttons (common to Part 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (in the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出处

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figure and numbers were not used; Xia and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Xia·Moa E01 joy. Cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# Haru's Lab: How far apart are Shia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — the experiment table in the second-floor lab room of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Experiment assistant Haru measures the distance between Shia and Moa with nine kinds of rulers and explains with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What we do in Part 1

There is one question: **How far apart are Shia and Moa?** The answer changes each time the ruler changes.

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Where it lives | ユークリッド | Shia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | マンハッタン | Walking bent along the axes | 16 |
| | チェビシェフ | いちばん大きく動いた軸 | 8 |
| | ミンコフスキー | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | コサイン | Word counts from Haru's figure reviews (expression, paint, shipping): Shia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, Euclidean between the tips 4.123) |
| Where they live | ハーサイン | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine they group into three clusters: expression (Shia·Moa 0.990), paint (fruit fly·Hakase 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. Situation in comic (4 panels → last panel moves to the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, the remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over an x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`) right-handed coordinate system. The Minkowski curves, the 'faces at distance 1', and the arcs on the globe are computed on the page from the same numbers.

## What we do in Part 2

The question is **Are the things Shia and Moa brought the same?**

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Easy version stamp | ハミング | 博士の顔スタンプ(キャラクターパック 博士 E13) → 白黒 32 × 32 = 1,024点。モアの贋作は白い前髪の線が抜けている | Shia 13 points · Moa 67 points |
| Hard version stamp | ハミング | 400 genuine prints (pressure, smearing, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AIモデル | ロジスティック回帰(C = 0.5)、入力 = 「余分に付いた点」「抜けた点」のマップ 2,048枚 | Accuracy **1.000** (200 out of 200) |
| | | Shia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学習曲線 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | ハル 2頭身ミニフィギュア ブロック模型 24 × 24 × 24(公式 1,204ブロック) | Moa genuine 0.996 · 0.998 / Shia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in a 4-panel comic (Hakase stamps his face on Haru's poster → Shia and Moa each bring one claiming it is genuine → compare with a magnifying glass → AI model hologram) and then moves to the coordinate room.

Watch to the end to open the **EP.04 CLEAR!** event. First, Hakase's seal (registered original impression, 0 differences from the original) stamps the completion certificate, then the nine ruler cards (values from the experiment records) flip over one by one, and buttons for start over · replay Part 1 · go to the second-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Parts 1 and 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 and 2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on the Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for display, for reading] |
| `data/haru_exp_part1.json` | Expression key for each Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression key (36 items) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Where a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Haru's 7 expressions (216px) + Shia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scene and transition to the coordinate room (shared by Parts 1 and 2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1 and 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (the top folder of the repository, with `../fruitfly-lab-expressions` next to it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出典

- Idea: an infographic 'Distance metrics' (notation by @mathemetica) gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet. The original pictures and numbers were not used; Shia's and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru's expressions E07 explaining, E01 joy, E08 guiding, E04 surprise, E09 thinking, E12 cheering, E10 confirming, Shia·Moa E01 joy. The cover is 16-bit pixel art made from the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: Sia va Moa qanchalik uzoqda (9 xil masofa o‘lchovi)

**AHNBOAT LAB · yordamchi Haruning 3D laboratoriyasi · EP.04** — labtown 2-qavat tajriba xonasidagi stol (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru Sia va Moa orasidagi masofani to‘qqiz xil o‘q bilan o‘lchaydi, raqamlar va rasmlar bilan tushuntiradi. Ikki qismga bo‘lingan.

- **1-qism · Fazodagi masofa** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html
- **2-qism · Bir xilmi** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Xemming · Jakkard · Sørensen–Dice + AI model
- Laboratoriya bosh sahifasi: https://www.ahnboat.xyz/

![1-qism muqovasi](images/cover_part1.webp)

## Til

Bu seriyani koreyscha asl nusxada va 6 ta chet el tilida ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qismda nima qilamiz

Savol bitta: **Sia va Moa qanchalik uzoqda?** Javob o‘lchovni almashtirganda har safar boshqacha bo‘ladi.

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Qayerda turishadi | Evklid | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manxetten | O‘qlar bo‘ylab burilib yurish | 16 |
| | Chebishev | Eng koʻp siljigan oʻq | 8 |
| | Minkovskiy | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Nima deyishdi | Kosinus | Haru figura sharhlaridagi so‘zlar soni (ifoda, bo‘yoq, yetkazib berish): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (burchak 8.1°, uchlari orasidagi Evklid 4.123) |
| Qayerda yashashadi | Garsinus | Seul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (Yer ichidagi to‘g‘ri chiziq 8,161 km) |

Asosiy raqamlar **9.899 · 0.990 · 8,857 km**. Bir xil ikki kishi orasida ham doim Chebyshev ≤ Evklid ≤ Manxetten, Minkovskiy masofasi p oshgani sayin kamayib Chebyshev 8 ga yaqinlashadi.

Oltita sharh Haru laboratoriyasining virtual mahsuloti (Haru 2 boshli mini figura) uchun namunaviy sharhlar. Kosinus bilan o‘lchansa ular uchta guruhga yig‘iladi: ifoda (Sia·Moa 0.990), bo‘yoq (qo‘ng‘iz·doktor 0.894), yetkazib berish (abacus·X1 0.894).

## Sahifa tuzilishi (1-qism: komiks + 10 ta qism, 35 ta replika)

0. Komiksda vaziyat (4 kadr → oxirgi kadrda koordinatalar xonasiga o‘tish) · 1. Kirish: javoblar oltita · 2. To‘g‘ri o‘lchash: Evklid (3D) · 3. Boshqa o‘lchov: Manxetten, Chebyshev (3D) · 4. O‘lchov shakli: Minkovskiy (3D, masofasi 1 bo‘lgan sirt) · 5. Nima deyishdi: kosinus (3D) · 6. O‘xshash sharhlarni guruhlash (3D + kosinus matritsasi) · 7. Yumaloq yer: Havesin (3D globus) · 8. Kod: har bir o‘lchov uchun bir qator · 9. Natija: oltita javob · 10. Xulosa va narx → **1-qism CLEAR!** (6 ta o‘lchov kartasi olinadi, qolgan 3 tasi “2-qismda ochiladi”, 2-qismga o‘tish tugmasi)

3D sahna x (o‘ngga, `#e4572e`), y (yuqoriga, `#2a9d6f`), z (`#1f8fd6`) o‘ng qo‘l koordinatalar tizimida to‘g‘ridan-to‘g‘ri canvasda chiziladi. Minkovskiy egri chizig‘i va ‘masofasi 1 bo‘lgan sirt’, globusdagi yoy bir xil raqamlar bilan sahifa ichida hisoblanadi.

## 2-qismda nima qilamiz

Savol: **Sia va Moa olib kelgan narsalar bir xilmi?**

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Oson sinov muhri | Xemming | Doktor yuz muhri (xarakter to‘plami Doktor E13) → qora-oq 32 × 32 = 1 024 nuqta. Moaning soxta nusxasida oq old chiziq tushib qolgan | Sia 13 nuqta · Moa 67 nuqta |
| Qiyin sinov muhri | Xemming | Original bosma 400 dona (bosim, bo‘yalish, siyoh yetishmasligi) va soxta 400 dona (o‘yma 1px siljigan), o‘rganish 600 · sinov 200 | Boshlang‘ich chiziq 26 nuqta → aniqlik **0.900** |
| | AI modeli | Logistik regressiya (C = 0.5), kirish = «ortiqcha nuqtalar» va «yetishmayotgan nuqtalar» xaritalarining 2 048 ta qiymati | Aniqlik **1.000** (200 tadan 200 ta) |
| | | Sia originali 30 nuqta (Xemming soxta deb baholagan) · Moa soxtasi 19 nuqta (Xemming original deb baholagan) | Soxta ehtimoli 0.070 · 0.974 |
| | Oʻrganish egri chizigʻi | O‘rganish soni 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figura | Jakkard · Dice | Haru 2-proporsiyali mini-figurka blok modeli 24 × 24 × 24 (rasmiy 1 204 blok) | Moa originali 0.996 · 0.998 / Sia nusxasi 0.705 · **0.827** |

2-qism ham komiks 4 kadr bilan boshlanadi (doktor Haru posteriga yuz muhri bosadi → Sia va Moa har biri o‘zini original deb olib keladi → lupa bilan solishtirish → AI model golografiyasi), keyin koordinatalar xonasiga o‘tiladi.

Oxirigacha o‘qisangiz **EP.04 CLEAR!** tadbiri ochiladi. Avval ‘tugallash sertifikati’ga doktor muhri (ro‘yxatdagi asl muhr, asl nusxadan farq 0 ball) bosiladi, keyin o‘qlar kartalari (qiymatlar tajriba yozuvlaridan) bir-bir ochiladi, so‘ng boshidan · 1-qismni qayta ko‘rish · 2-qavat laboratoriyasiga o‘tish tugmalari chiqadi.

Asosiy raqamlar **0.900 · 1.000 · 0.827**. Figura Haru laboratoriyasining virtual mahsulotidir.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | 1-qism tayyor sahifa (bitta fayl) |
| `part2/index.html` | 2-qism tayyor sahifa (bitta fayl) |
| `images/` | Muqovalar (1-qism va 2-qism), bosh sahifa kartasi rasmlari (WebP, 960px) |
| `data/distance_run.json` | Tajriba yozuvlari (1 va 2-qism umumiy): masofa, sharh vektorlari va kosinus matritsasi, muhr ko‘rinishi, figura bloklari ustma-ustligi, Yer ustidagi masofa |
| `data/haru_lines_part1.json` | 1-qism Haru replikalari [ekran uchun, o‘qish uchun] |
| `data/haru_exp_part1.json` | 1-qism har bir replika uchun ifoda kaliti |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | 2-qism replikalari va ifoda kaliti (36 ta) |
| `data/comic_part1.json` · `data/comic_part2.json` | 0-qism komiksining 4 kadri: rasm nomi, gapiruvchi, replika |
| `images/comic/` | Komiks rasmlari (`p1_01_room.webp` …). Rasm yo‘q bo‘lsa, shu qism muqovasi ko‘rsatiladi |
| `data/sprites.json` | Haru 7 ifoda rasmi (216px) + Sia va Moa yuzlari (96px) |
| `tools/experiment.py` | Qayta yaratish kodi (numpy·Pillow·scikit-learn, seed 4). Ikki marta ishga tushirilsa ham bir xil fayl chiqadi |
| `tools/sprites.py` | Xarakter to‘plamidan rasm yaratish |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | 1-qism sahifa shabloni va sahnalari |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | 2-qism sahifa shabloni va sahnalari (muhr bo‘rtma tasviri, ortiqcha nuqtalar ustuni, Xemming taqsimoti, og‘irlik ustuni, figura bloklari) |
| `tools/comic.js` | 0-qism komiks sahnalari va koordinatalar xonasiga o‘tish (1 va 2-qism umumiy) |
| `tools/end.js` | Oxirgi replikadan keyingi tugallash tadbiri: piksel qog‘oz parchalari, o‘lchov kartalari birma-bir ochiladi, keyingi yo‘l tugmasi (1 va 2-qism umumiy) |
| `tools/build_page.py` | Shablon + ma’lumot → `index.html`, `part2/index.html` |

Qayta yaratish (repozitoriyning yuqori papkasida, yonida `../fruitfly-lab-expressions` bo‘lsa):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Manba

- G‘oya: 9 ta masofa o‘lchovi (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) bitta rasmda to‘plangan ‘Distance metrics’ infografikasi (@mathemetica yozuvi). Asl rasm va raqamlar ishlatilmadi, Sia va Moaning koordinatalari, sharhlari va shaharlari yangidan belgilanib qayta hisoblandi.
- Rasmlar: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter to‘plami. Haru ifodalari E07 tushuntirish, E01 quvonch, E08 yo‘riqnoma, E04 hayrat, E09 o‘ylash, E12 ruhlantirish, E10 tasdiqlash, Sia·Moa E01 quvonch. Muqova xarakter to‘plami asosida yaratilgan 16-bit piksel san’at.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: как далеко Сия и Моа (9 метрик расстояния)

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.04** — лабораторный стол (5, 0, 5) во 2-м этаже лабораторного городка: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару измеряет расстояние между Сией и Моа девятью линейками и объясняет это цифрами и рисунками. Материал разделён на две части.

- **Часть 1 · Расстояние в пространстве** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html
- **Часть 2 · Одно ли это** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Хэмминг · Жаккар · Соренсен–Dice + модель ИИ
- Главная лаборатории: https://www.ahnboat.xyz/

![Обложка части 1](images/cover_part1.webp)

## Язык

Этот цикл доступен на корейском оригинале и на 6 языках перевода.

- Выбрать можно в меню вверху страницы (🌐 поле выбора языка) или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на нём. Если вы открыли адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делаем в части 1

Вопрос один: **насколько далеко Сия и Моа?** Ответ меняется при каждой смене линейки.

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Где находятся | Евклидово | Сия (4, 0, 10), Моа (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Манхэттенское | Путь по осям зигзагом | 16 |
| | Чебышёвское | Самая большая ось | 8 |
| | Минковский | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Что они сказали | Косинус | Счёт слов в отзывах Хару о фигурке (выражение, покраска, доставка): Сия (2, 1, 0), Моа (6, 2, 0) | **0,990** (угол 8,1°, расстояние между концами по евклиду 4,123) |
| Где живут | Гаверсинус | Сеул (37,5665, 126,9780), Лондон (51,5072, −0,1276), радиус 6 371 км | **8 857 км** (прямая сквозь Землю 8 161 км) |

Главные числа — **9.899 · 0.990 · 8 857 км**. Для одной и той же пары всегда Чебышёв ≤ евклидово ≤ манхэттенское, а расстояние Минковского с ростом p уменьшается и приближается к чебышёвскому 8.

Шесть отзывов — примеры отзывов на вымышленный товар лаборатории Хару (миниатюрная фигурка Хару в два роста). Измеренные косинусом, они собираются в три группы: выражение лица (Сия и Моа, 0,990), окраска (Жук-дрозофила и доктор, 0,894) и доставка (АбаБот и X1, 0,894).

## Структура страницы (часть 1: комикс + 10 частей, 35 реплик)

0. Ситуация в комиксе (4 кадра → в последнем переход в комнату координат) · 1. Введение: шесть ответов · 2. Прямая линейка: Евклид (3D) · 3. Другие линейки: Манхэттен и Чебышёв (3D) · 4. Форма линейки: Минковский (3D, поверхность расстояния 1) · 5. Что сказали: косинус (3D) · 6. Группировка похожих отзывов (3D + матрица косинусов) · 7. Круглая Земля: гаверсин (3D глобус) · 8. Код: по строке на метрику · 9. Итог: шесть ответов · 10. Вывод и цена → **ЧАСТЬ 1 ПРОЙДЕНА!** (получено 6 карточек линеек, оставшиеся 3 «откроются во второй части», кнопка перехода ко второй части)

3D-сцены рисуются прямо на холсте в правосторонней системе координат: x (вправо, `#e4572e`), y (вверх, `#2a9d6f`), z (`#1f8fd6`). Кривая Минковского, «поверхность расстояния 1» и дуга на глобусе считаются на странице по тем же числам.

## Что делаем в части 2

Вопрос: **одно ли то, что принесли Сия и Моа?**

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Простой тест печатей | Хэмминг | Штамп-печать доктора (карточка персонажа доктор E13) → 32 × 32 = 1 024 чёрно-белые точки. У поддельной Моа пропала полоса белой чёлки | Сия 13 · Моа 67 |
| Сложный тест печатей | Хэмминг | 400 настоящих оттисков (сила нажима, размытие, потеря краски) против 400 подделок (резьба сдвинута на 1 px), обучение 600 · проверка 200 | Порог 26 точек → точность **0.900** |
| | Модель ИИ | Логистическая регрессия (C = 0,5), вход = карты «лишних» и «недостающих» точек, всего 2 048 значений | Точность **1.000** (200 из 200) |
| | | Настоящие печати Сии 30 точек (Хэмминг считает подделкой) · подделки Моа 19 точек (Хэмминг считает настоящей) | Вероятность подделки 0.070 · 0.974 |
| | Кривая обучения | Число примеров обучения 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Фигурка | Жаккар · Dice | Блочная модель миниатюрной фигурки Хару в два роста 24 × 24 × 24 (официально 1 204 блока) | Подлинная Моа 0.996 · 0.998 / пиратская Сия 0.705 · **0.827** |

Часть 2 тоже начинается с комикса в 4 кадрах (Доктор ставит печать на плакат Хару → Сия и Моа приносят свои плакаты → сравнение через лупу → голограмма ИИ-модели), затем переход в комнату координат.

Пройдите до конца — откроется событие **EP.04 CLEAR!** Сначала на «сертификат о прохождении» с грохотом ставится печать Доктора (эталонный оттиск, отличий от оригинала 0), затем по одной переворачиваются девять карточек линеек (значения из записи эксперимента), затем появляются кнопки «С начала», «Повторить часть 1» и «На 2-й этаж лаборатории».

Главные числа — **0.900 · 1.000 · 0.827**. Фигурка — вымышленный товар лаборатории Хару.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница части 1 (один файл) |
| `part2/index.html` | Готовая страница части 2 (один файл) |
| `images/` | Обложки (части 1 и 2), миниатюры на главной (WebP, 960 px) |
| `data/distance_run.json` | Запись экспериментов (общая для частей 1 и 2): положения и расстояния, векторы отзывов и матрица косинусов, оттиски печатей, наложение блоков фигурки, расстояния по Земле |
| `data/haru_lines_part1.json` | Реплики Хару в части 1 [для экрана, для чтения] |
| `data/haru_exp_part1.json` | Ключи выражений по репликам части 1 |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Реплики части 2 и ключи выражений (36 штук) |
| `data/comic_part1.json` · `data/comic_part2.json` | Комикс части 0 из 4 кадров: имя картинки, говорящий, реплика |
| `images/comic/` | Картинки комикса (`p1_01_room.webp` …). Если картинки нет, показывается обложка части |
| `data/sprites.json` | 7 выражений Хару (216 px) + лица Сии и Моа (96 px) |
| `tools/experiment.py` | Код воспроизведения (numpy, Pillow, scikit-learn, seed 4). Два запуска дают одни и те же файлы |
| `tools/sprites.py` | Как сделать картинки из набора персонажей |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Каркас страницы и сцены части 1 |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Каркас страницы и сцены части 2 (рельеф печати, столбики лишних точек, распределение Хэмминга, столбики весов, блоки фигурки) |
| `tools/comic.js` | Сцены комикса части 0 и переход в комнату координат (части 1 и 2) |
| `tools/end.js` | Событие после последней реплики: пиксельное конфетти, карточки линеек переворачиваются по одной, кнопка следующего пути (части 1 и 2) |
| `tools/build_page.py` | Каркас + данные → `index.html`, `part2/index.html` |

Пересборка (из корневой папки репозитория, рядом должна быть `../fruitfly-lab-expressions`):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Источник

- Идея: девять метрик расстояния (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) собраны на одной инфографике «Distance metrics» (обозначения @mathemetica). Исходные рисунки и числа не использованы: координаты, отзывы и города Сии и Моа выбраны заново и пересчитаны.
- Картинки: набор персонажей [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Выражения Хару: E07 объяснение, E01 радость, E08 подсказка, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение; Сия и Моа — E01 радость. Обложка — пиксельная графика в 16 бит на основе исходного набора персонажей.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Haru's lab: How far apart are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — Experiment desk on the 2nd floor of the lab town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Sia and Moa with nine rulers, explained with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on first visiting the Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

The question is one: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk bent along the axes | 16 |
| | Chebyshev | The axis moved the most | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts in Haru's figure reviews (expression, paint, shipping): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (AbaBot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comics (4 panels → transition to the coordinate room in the last panel) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of the ruler: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance 1' faces, and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Con dấu mặt Tiến sĩ (thẻ nhân vật Tiến sĩ E13) → đen trắng 32 × 32 = 1.024 điểm. Hàng giả của Moa thiếu hàng tóc mái trắng | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (press pressure, smudge, ink loss) vs 400 counterfeits (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Hồi quy logistic (C = 0,5), đầu vào = 2.048 giá trị của bản đồ 'điểm thừa' và 'điểm thiếu' | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming judges counterfeit) · Moa's counterfeit 19 points (Hamming judges genuine) | Counterfeit probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Mô hình khối figure chibi 2 đầu của Haru 24 × 24 × 24 (chính thức 1.204 khối) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in 4 comic panels (Dr. stamps his face on Haru's poster → Sia and Moa each bring one claiming to be genuine → compare with a magnifier → AI model hologram), then moves to the coordinate room.

If you read to the end, the **EP.04 CLEAR!** event opens. First the completion certificate is stamped with Dr.'s seal (registered original impression, 0 difference from original), then the nine ruler cards (values from the experiment log) flip one by one, and buttons for start over · replay Part 1 · go to the 2nd-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Nội dung |
|---|---|
| `index.html` | Part 1 finished page (one file) |
| `part2/index.html` | Part 2 finished page (one file) |
| `images/` | Covers (Parts 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment log (shared by Parts 1·2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for display, for reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures are replaced by that episode's cover |
| `data/sprites.json` | Haru's 7 expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp embossing, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (shared by Parts 1·2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

To rebuild (in the top folder of the repository, when `../fruitfly-lab-expressions` is beside it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Nguồn

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia and Moa's coordinates, reviews and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expression E07 explanation, E01 joy, E08 guide, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Sia and Moa E01 joy. The cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория Хару: как далеко Сия и Моа (9 метрик расстояния)

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.04** — лабораторный стол (5, 0, 5) во 2-м этаже лабораторного городка: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару измеряет расстояние между Сией и Моа девятью линейками и объясняет это цифрами и рисунками. Материал разделён на две части.

- **Часть 1 · Расстояние в пространстве** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html
- **Часть 2 · Одно ли это** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Хэмминг · Жаккар · Соренсен–Dice + модель ИИ
- Главная лаборатории: https://www.ahnboat.xyz/

![Обложка части 1](images/cover_part1.webp)

## Язык

Этот цикл доступен на корейском оригинале и на 6 языках перевода.

- Выбрать можно в меню вверху страницы (🌐 поле выбора языка) или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на нём. Если вы открыли адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делаем в части 1

Вопрос один: **насколько далеко Сия и Моа?** Ответ меняется при каждой смене линейки.

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Где находятся | Евклидово | Сия (4, 0, 10), Моа (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Манхэттенское | Путь по осям зигзагом | 16 |
| | Чебышёвское | Самая большая ось | 8 |
| | Минковский | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Что они сказали | Косинус | Счёт слов в отзывах Хару о фигурке (выражение, покраска, доставка): Сия (2, 1, 0), Моа (6, 2, 0) | **0,990** (угол 8,1°, расстояние между концами по евклиду 4,123) |
| Где живут | Гаверсинус | Сеул (37,5665, 126,9780), Лондон (51,5072, −0,1276), радиус 6 371 км | **8 857 км** (прямая сквозь Землю 8 161 км) |

Главные числа — **9.899 · 0.990 · 8 857 км**. Для одной и той же пары всегда Чебышёв ≤ евклидово ≤ манхэттенское, а расстояние Минковского с ростом p уменьшается и приближается к чебышёвскому 8.

Шесть отзывов — примеры отзывов на вымышленный товар лаборатории Хару (миниатюрная фигурка Хару в два роста). Измеренные косинусом, они собираются в три группы: выражение лица (Сия и Моа, 0,990), окраска (Жук-дрозофила и доктор, 0,894) и доставка (АбаБот и X1, 0,894).

## Структура страницы (часть 1: комикс + 10 частей, 35 реплик)

0. Ситуация в комиксе (4 кадра → в последнем переход в комнату координат) · 1. Введение: шесть ответов · 2. Прямая линейка: Евклид (3D) · 3. Другие линейки: Манхэттен и Чебышёв (3D) · 4. Форма линейки: Минковский (3D, поверхность расстояния 1) · 5. Что сказали: косинус (3D) · 6. Группировка похожих отзывов (3D + матрица косинусов) · 7. Круглая Земля: гаверсин (3D глобус) · 8. Код: по строке на метрику · 9. Итог: шесть ответов · 10. Вывод и цена → **ЧАСТЬ 1 ПРОЙДЕНА!** (получено 6 карточек линеек, оставшиеся 3 «откроются во второй части», кнопка перехода ко второй части)

3D-сцены рисуются прямо на холсте в правосторонней системе координат: x (вправо, `#e4572e`), y (вверх, `#2a9d6f`), z (`#1f8fd6`). Кривая Минковского, «поверхность расстояния 1» и дуга на глобусе считаются на странице по тем же числам.

## Что делаем в части 2

Вопрос: **одно ли то, что принесли Сия и Моа?**

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Простой тест печатей | Хэмминг | Штамп-печать доктора (карточка персонажа доктор E13) → 32 × 32 = 1 024 чёрно-белые точки. У поддельной Моа пропала полоса белой чёлки | Сия 13 · Моа 67 |
| Сложный тест печатей | Хэмминг | 400 настоящих оттисков (сила нажима, размытие, потеря краски) против 400 подделок (резьба сдвинута на 1 px), обучение 600 · проверка 200 | Порог 26 точек → точность **0.900** |
| | Модель ИИ | Логистическая регрессия (C = 0,5), вход = карты «лишних» и «недостающих» точек, всего 2 048 значений | Точность **1.000** (200 из 200) |
| | | Настоящие печати Сии 30 точек (Хэмминг считает подделкой) · подделки Моа 19 точек (Хэмминг считает настоящей) | Вероятность подделки 0.070 · 0.974 |
| | Кривая обучения | Число примеров обучения 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Фигурка | Жаккар · Dice | Блочная модель миниатюрной фигурки Хару в два роста 24 × 24 × 24 (официально 1 204 блока) | Подлинная Моа 0.996 · 0.998 / пиратская Сия 0.705 · **0.827** |

Часть 2 тоже начинается с комикса в 4 кадрах (Доктор ставит печать на плакат Хару → Сия и Моа приносят свои плакаты → сравнение через лупу → голограмма ИИ-модели), затем переход в комнату координат.

Пройдите до конца — откроется событие **EP.04 CLEAR!** Сначала на «сертификат о прохождении» с грохотом ставится печать Доктора (эталонный оттиск, отличий от оригинала 0), затем по одной переворачиваются девять карточек линеек (значения из записи эксперимента), затем появляются кнопки «С начала», «Повторить часть 1» и «На 2-й этаж лаборатории».

Главные числа — **0.900 · 1.000 · 0.827**. Фигурка — вымышленный товар лаборатории Хару.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница части 1 (один файл) |
| `part2/index.html` | Готовая страница части 2 (один файл) |
| `images/` | Обложки (части 1 и 2), миниатюры на главной (WebP, 960 px) |
| `data/distance_run.json` | Запись экспериментов (общая для частей 1 и 2): положения и расстояния, векторы отзывов и матрица косинусов, оттиски печатей, наложение блоков фигурки, расстояния по Земле |
| `data/haru_lines_part1.json` | Реплики Хару в части 1 [для экрана, для чтения] |
| `data/haru_exp_part1.json` | Ключи выражений по репликам части 1 |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Реплики части 2 и ключи выражений (36 штук) |
| `data/comic_part1.json` · `data/comic_part2.json` | Комикс части 0 из 4 кадров: имя картинки, говорящий, реплика |
| `images/comic/` | Картинки комикса (`p1_01_room.webp` …). Если картинки нет, показывается обложка части |
| `data/sprites.json` | 7 выражений Хару (216 px) + лица Сии и Моа (96 px) |
| `tools/experiment.py` | Код воспроизведения (numpy, Pillow, scikit-learn, seed 4). Два запуска дают одни и те же файлы |
| `tools/sprites.py` | Как сделать картинки из набора персонажей |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Каркас страницы и сцены части 1 |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Каркас страницы и сцены части 2 (рельеф печати, столбики лишних точек, распределение Хэмминга, столбики весов, блоки фигурки) |
| `tools/comic.js` | Сцены комикса части 0 и переход в комнату координат (части 1 и 2) |
| `tools/end.js` | Событие после последней реплики: пиксельное конфетти, карточки линеек переворачиваются по одной, кнопка следующего пути (части 1 и 2) |
| `tools/build_page.py` | Каркас + данные → `index.html`, `part2/index.html` |

Пересборка (из корневой папки репозитория, рядом должна быть `../fruitfly-lab-expressions`):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Источник

- Идея: девять метрик расстояния (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) собраны на одной инфографике «Distance metrics» (обозначения @mathemetica). Исходные рисунки и числа не использованы: координаты, отзывы и города Сии и Моа выбраны заново и пересчитаны.
- Картинки: набор персонажей [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Выражения Хару: E07 объяснение, E01 радость, E08 подсказка, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение; Сия и Моа — E01 радость. Обложка — пиксельная графика в 16 бит на основе исходного набора персонажей.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: How Far Apart Are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — the experiment room on the second floor of Lab Town, lab bench (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Assistant Haru measures the distance between Sia and Moa with nine kinds of rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address keeps that version.
- Append `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

There is one question: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk along the axes | 16 |
| | Chebyshev | Largest axis | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts from Haru's figure reviews (expression, paint, delivery): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, endpoint-to-endpoint Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews for Haru's lab virtual product (a 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia and Moa 0.990), paint (Fruit Fly Researcher and Doctor 0.894), and delivery (AbaBot and X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. The situation in comic form (4 panels → the last panel moves into the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan and Chebyshev (3D) · 4. The shape of the ruler: Minkowski (3D, the surface where distance is 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: Haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (six ruler cards earned; the remaining three say 'opens in Part 2', with a button to Part 2)

The 3D scenes are drawn directly on a canvas in a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), and z (`#1f8fd6`). The Minkowski curve, the 'surface where distance is 1', and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Doctor's face stamp (character pack Doctor E13) → black-and-white 32 × 32 = 1,024 points. Moa's forgery is missing the white bangs line. | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (pressure, smudging, ink loss) vs 400 forgeries (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Logistic regression (C = 0.5), input = 2,048 'extra' and 'missing' ink maps | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming calls it a forgery) · Moa's forgery 19 points (Hamming calls it genuine) | Forgery probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Haru chibi figure block model 24 × 24 × 24 (official 1,204 blocks) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also opens with the four-panel comic (the Doctor stamps Haru's poster with his face → Sia and Moa each bring one, insisting it is genuine → comparison with a magnifier → AI model hologram), then moves into the coordinate room.

Read to the end and the **EP.04 CLEAR!** event opens. First the Doctor's stamp (registered original impression, 0 points of difference) slams onto the 'completion certificate', then the nine ruler cards (values taken from the experiment records) flip over one by one, and buttons appear for Start over, Replay Part 1, and Go to the second-floor lab.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Content |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Part 1 & 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 & 2): position distances, review vectors and cosine matrix, stamp impressions, figure block overlaps, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for screen reading] |
| `data/haru_exp_part1.json` | Expression keys per Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression keys (36 lines) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). If a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Seven Haru expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy · Pillow · scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and the move into the coordinate room (shared by Parts 1 & 2) |
| `tools/end.js` | Clear event after the final line: pixel confetti, ruler cards flipping one by one, next-path buttons (shared by Parts 1 & 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (from the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Sources

- Idea: an infographic 'Distance metrics' collecting nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia's and Moa's coordinates, reviews, and cities were newly chosen and recalculated.
- Pictures: from the [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheering, E10 confirmation, and Sia and Moa E01 joy. The cover is 16-bit pixel art based on the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru's Lab: How far are Xia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — Experiment desk in the 2nd floor lab of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Xia and Moa with nine rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and 6 foreign-language editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address stays as is.
- Append `?lang=en` (etc.) to the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

One question: **How far apart are Xia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Where it lives | 欧氏 | Xia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | 曼哈顿 | Walking along the axes | 16 |
| | 切比雪夫 | 最大的轴 | 8 |
| | 闵可夫斯基 | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | 余弦 | Word counts in Haru's figure reviews (expression, paint, shipping): Xia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | 哈弗辛 | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through Earth 8,161 km) |

Key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and Minkowski distance shrinks as p grows, approaching Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Xia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comic (4 panels → transitions to the coordinate room at the last panel) · 1. Intro: six answers · 2. Straight measuring: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, surface at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance-1 surface', and arcs on the globe are calculated on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Xia and Moa brought the same?**

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Easy panel stamp | 汉明 | 博士脸部印章（角色包 博士 E13）→ 黑白 32 × 32 = 1,024点。茉雅伪造品缺少白色刘海线条 | Xia 13 points · Moa 67 points |
| Hard panel stamp | 汉明 | 400 genuine prints (pressure, smudge, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI 模型 | 逻辑回归（C = 0.5），输入 = “多出的点”“缺失的点”两张地图共2,048个 | Accuracy **1.000** (200 of 200) |
| | | Xia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学习曲线 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | 小助手2头身迷你手办积木模型 24 × 24 × 24（官方1,204块） | Moa genuine 0.996 · 0.998 / Xia bootleg 0.705 · **0.827** |

Part 2 also starts with the 4-panel comic (Dr. stamps his face on Haru's poster → Xia and Moa each bring one claiming it's genuine → compare with a magnifying glass → AI model hologram), then moves to the coordinate room.

Watch to the end to unlock the **EP.04 CLEAR!** event. First the 'completion certificate' gets stamped with Dr.'s seal (registered original impression, 0 difference from original), then nine ruler cards (values from the lab records) flip one by one, and buttons for Start over · Replay Part 1 · Go to 2nd floor lab appear.

Key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 complete page (single file) |
| `part2/index.html` | Part 2 complete page (single file) |
| `images/` | Covers (Part 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (common to Part 1·2): position distances, review vectors·cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for screen, reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures show the part cover instead |
| `data/sprites.json` | Haru 7 expression images (216px) + Xia·Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (common to Part 1·2) |
| `tools/end.js` | Clear event after final line: pixel confetti, ruler cards flip one by one, next-path buttons (common to Part 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (in the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出处

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figure and numbers were not used; Xia and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Xia·Moa E01 joy. Cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# Haru's Lab: How far apart are Shia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — the experiment table in the second-floor lab room of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Experiment assistant Haru measures the distance between Shia and Moa with nine kinds of rulers and explains with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What we do in Part 1

There is one question: **How far apart are Shia and Moa?** The answer changes each time the ruler changes.

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Where it lives | ユークリッド | Shia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | マンハッタン | Walking bent along the axes | 16 |
| | チェビシェフ | いちばん大きく動いた軸 | 8 |
| | ミンコフスキー | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | コサイン | Word counts from Haru's figure reviews (expression, paint, shipping): Shia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, Euclidean between the tips 4.123) |
| Where they live | ハーサイン | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine they group into three clusters: expression (Shia·Moa 0.990), paint (fruit fly·Hakase 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. Situation in comic (4 panels → last panel moves to the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, the remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over an x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`) right-handed coordinate system. The Minkowski curves, the 'faces at distance 1', and the arcs on the globe are computed on the page from the same numbers.

## What we do in Part 2

The question is **Are the things Shia and Moa brought the same?**

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Easy version stamp | ハミング | 博士の顔スタンプ(キャラクターパック 博士 E13) → 白黒 32 × 32 = 1,024点。モアの贋作は白い前髪の線が抜けている | Shia 13 points · Moa 67 points |
| Hard version stamp | ハミング | 400 genuine prints (pressure, smearing, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AIモデル | ロジスティック回帰(C = 0.5)、入力 = 「余分に付いた点」「抜けた点」のマップ 2,048枚 | Accuracy **1.000** (200 out of 200) |
| | | Shia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学習曲線 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | ハル 2頭身ミニフィギュア ブロック模型 24 × 24 × 24(公式 1,204ブロック) | Moa genuine 0.996 · 0.998 / Shia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in a 4-panel comic (Hakase stamps his face on Haru's poster → Shia and Moa each bring one claiming it is genuine → compare with a magnifying glass → AI model hologram) and then moves to the coordinate room.

Watch to the end to open the **EP.04 CLEAR!** event. First, Hakase's seal (registered original impression, 0 differences from the original) stamps the completion certificate, then the nine ruler cards (values from the experiment records) flip over one by one, and buttons for start over · replay Part 1 · go to the second-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Parts 1 and 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 and 2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on the Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for display, for reading] |
| `data/haru_exp_part1.json` | Expression key for each Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression key (36 items) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Where a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Haru's 7 expressions (216px) + Shia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scene and transition to the coordinate room (shared by Parts 1 and 2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1 and 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (the top folder of the repository, with `../fruitfly-lab-expressions` next to it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出典

- Idea: an infographic 'Distance metrics' (notation by @mathemetica) gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet. The original pictures and numbers were not used; Shia's and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru's expressions E07 explaining, E01 joy, E08 guiding, E04 surprise, E09 thinking, E12 cheering, E10 confirming, Shia·Moa E01 joy. The cover is 16-bit pixel art made from the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: Sia va Moa qanchalik uzoqda (9 xil masofa o‘lchovi)

**AHNBOAT LAB · yordamchi Haruning 3D laboratoriyasi · EP.04** — labtown 2-qavat tajriba xonasidagi stol (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru Sia va Moa orasidagi masofani to‘qqiz xil o‘q bilan o‘lchaydi, raqamlar va rasmlar bilan tushuntiradi. Ikki qismga bo‘lingan.

- **1-qism · Fazodagi masofa** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html
- **2-qism · Bir xilmi** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Xemming · Jakkard · Sørensen–Dice + AI model
- Laboratoriya bosh sahifasi: https://www.ahnboat.xyz/

![1-qism muqovasi](images/cover_part1.webp)

## Til

Bu seriyani koreyscha asl nusxada va 6 ta chet el tilida ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qismda nima qilamiz

Savol bitta: **Sia va Moa qanchalik uzoqda?** Javob o‘lchovni almashtirganda har safar boshqacha bo‘ladi.

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Qayerda turishadi | Evklid | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manxetten | O‘qlar bo‘ylab burilib yurish | 16 |
| | Chebishev | Eng koʻp siljigan oʻq | 8 |
| | Minkovskiy | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Nima deyishdi | Kosinus | Haru figura sharhlaridagi so‘zlar soni (ifoda, bo‘yoq, yetkazib berish): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (burchak 8.1°, uchlari orasidagi Evklid 4.123) |
| Qayerda yashashadi | Garsinus | Seul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (Yer ichidagi to‘g‘ri chiziq 8,161 km) |

Asosiy raqamlar **9.899 · 0.990 · 8,857 km**. Bir xil ikki kishi orasida ham doim Chebyshev ≤ Evklid ≤ Manxetten, Minkovskiy masofasi p oshgani sayin kamayib Chebyshev 8 ga yaqinlashadi.

Oltita sharh Haru laboratoriyasining virtual mahsuloti (Haru 2 boshli mini figura) uchun namunaviy sharhlar. Kosinus bilan o‘lchansa ular uchta guruhga yig‘iladi: ifoda (Sia·Moa 0.990), bo‘yoq (qo‘ng‘iz·doktor 0.894), yetkazib berish (abacus·X1 0.894).

## Sahifa tuzilishi (1-qism: komiks + 10 ta qism, 35 ta replika)

0. Komiksda vaziyat (4 kadr → oxirgi kadrda koordinatalar xonasiga o‘tish) · 1. Kirish: javoblar oltita · 2. To‘g‘ri o‘lchash: Evklid (3D) · 3. Boshqa o‘lchov: Manxetten, Chebyshev (3D) · 4. O‘lchov shakli: Minkovskiy (3D, masofasi 1 bo‘lgan sirt) · 5. Nima deyishdi: kosinus (3D) · 6. O‘xshash sharhlarni guruhlash (3D + kosinus matritsasi) · 7. Yumaloq yer: Havesin (3D globus) · 8. Kod: har bir o‘lchov uchun bir qator · 9. Natija: oltita javob · 10. Xulosa va narx → **1-qism CLEAR!** (6 ta o‘lchov kartasi olinadi, qolgan 3 tasi “2-qismda ochiladi”, 2-qismga o‘tish tugmasi)

3D sahna x (o‘ngga, `#e4572e`), y (yuqoriga, `#2a9d6f`), z (`#1f8fd6`) o‘ng qo‘l koordinatalar tizimida to‘g‘ridan-to‘g‘ri canvasda chiziladi. Minkovskiy egri chizig‘i va ‘masofasi 1 bo‘lgan sirt’, globusdagi yoy bir xil raqamlar bilan sahifa ichida hisoblanadi.

## 2-qismda nima qilamiz

Savol: **Sia va Moa olib kelgan narsalar bir xilmi?**

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Oson sinov muhri | Xemming | Doktor yuz muhri (xarakter to‘plami Doktor E13) → qora-oq 32 × 32 = 1 024 nuqta. Moaning soxta nusxasida oq old chiziq tushib qolgan | Sia 13 nuqta · Moa 67 nuqta |
| Qiyin sinov muhri | Xemming | Original bosma 400 dona (bosim, bo‘yalish, siyoh yetishmasligi) va soxta 400 dona (o‘yma 1px siljigan), o‘rganish 600 · sinov 200 | Boshlang‘ich chiziq 26 nuqta → aniqlik **0.900** |
| | AI modeli | Logistik regressiya (C = 0.5), kirish = «ortiqcha nuqtalar» va «yetishmayotgan nuqtalar» xaritalarining 2 048 ta qiymati | Aniqlik **1.000** (200 tadan 200 ta) |
| | | Sia originali 30 nuqta (Xemming soxta deb baholagan) · Moa soxtasi 19 nuqta (Xemming original deb baholagan) | Soxta ehtimoli 0.070 · 0.974 |
| | Oʻrganish egri chizigʻi | O‘rganish soni 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figura | Jakkard · Dice | Haru 2-proporsiyali mini-figurka blok modeli 24 × 24 × 24 (rasmiy 1 204 blok) | Moa originali 0.996 · 0.998 / Sia nusxasi 0.705 · **0.827** |

2-qism ham komiks 4 kadr bilan boshlanadi (doktor Haru posteriga yuz muhri bosadi → Sia va Moa har biri o‘zini original deb olib keladi → lupa bilan solishtirish → AI model golografiyasi), keyin koordinatalar xonasiga o‘tiladi.

Oxirigacha o‘qisangiz **EP.04 CLEAR!** tadbiri ochiladi. Avval ‘tugallash sertifikati’ga doktor muhri (ro‘yxatdagi asl muhr, asl nusxadan farq 0 ball) bosiladi, keyin o‘qlar kartalari (qiymatlar tajriba yozuvlaridan) bir-bir ochiladi, so‘ng boshidan · 1-qismni qayta ko‘rish · 2-qavat laboratoriyasiga o‘tish tugmalari chiqadi.

Asosiy raqamlar **0.900 · 1.000 · 0.827**. Figura Haru laboratoriyasining virtual mahsulotidir.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | 1-qism tayyor sahifa (bitta fayl) |
| `part2/index.html` | 2-qism tayyor sahifa (bitta fayl) |
| `images/` | Muqovalar (1-qism va 2-qism), bosh sahifa kartasi rasmlari (WebP, 960px) |
| `data/distance_run.json` | Tajriba yozuvlari (1 va 2-qism umumiy): masofa, sharh vektorlari va kosinus matritsasi, muhr ko‘rinishi, figura bloklari ustma-ustligi, Yer ustidagi masofa |
| `data/haru_lines_part1.json` | 1-qism Haru replikalari [ekran uchun, o‘qish uchun] |
| `data/haru_exp_part1.json` | 1-qism har bir replika uchun ifoda kaliti |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | 2-qism replikalari va ifoda kaliti (36 ta) |
| `data/comic_part1.json` · `data/comic_part2.json` | 0-qism komiksining 4 kadri: rasm nomi, gapiruvchi, replika |
| `images/comic/` | Komiks rasmlari (`p1_01_room.webp` …). Rasm yo‘q bo‘lsa, shu qism muqovasi ko‘rsatiladi |
| `data/sprites.json` | Haru 7 ifoda rasmi (216px) + Sia va Moa yuzlari (96px) |
| `tools/experiment.py` | Qayta yaratish kodi (numpy·Pillow·scikit-learn, seed 4). Ikki marta ishga tushirilsa ham bir xil fayl chiqadi |
| `tools/sprites.py` | Xarakter to‘plamidan rasm yaratish |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | 1-qism sahifa shabloni va sahnalari |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | 2-qism sahifa shabloni va sahnalari (muhr bo‘rtma tasviri, ortiqcha nuqtalar ustuni, Xemming taqsimoti, og‘irlik ustuni, figura bloklari) |
| `tools/comic.js` | 0-qism komiks sahnalari va koordinatalar xonasiga o‘tish (1 va 2-qism umumiy) |
| `tools/end.js` | Oxirgi replikadan keyingi tugallash tadbiri: piksel qog‘oz parchalari, o‘lchov kartalari birma-bir ochiladi, keyingi yo‘l tugmasi (1 va 2-qism umumiy) |
| `tools/build_page.py` | Shablon + ma’lumot → `index.html`, `part2/index.html` |

Qayta yaratish (repozitoriyning yuqori papkasida, yonida `../fruitfly-lab-expressions` bo‘lsa):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Manba

- G‘oya: 9 ta masofa o‘lchovi (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) bitta rasmda to‘plangan ‘Distance metrics’ infografikasi (@mathemetica yozuvi). Asl rasm va raqamlar ishlatilmadi, Sia va Moaning koordinatalari, sharhlari va shaharlari yangidan belgilanib qayta hisoblandi.
- Rasmlar: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter to‘plami. Haru ifodalari E07 tushuntirish, E01 quvonch, E08 yo‘riqnoma, E04 hayrat, E09 o‘ylash, E12 ruhlantirish, E10 tasdiqlash, Sia·Moa E01 quvonch. Muqova xarakter to‘plami asosida yaratilgan 16-bit piksel san’at.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: как далеко Сия и Моа (9 метрик расстояния)

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.04** — лабораторный стол (5, 0, 5) во 2-м этаже лабораторного городка: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару измеряет расстояние между Сией и Моа девятью линейками и объясняет это цифрами и рисунками. Материал разделён на две части.

- **Часть 1 · Расстояние в пространстве** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html
- **Часть 2 · Одно ли это** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Хэмминг · Жаккар · Соренсен–Dice + модель ИИ
- Главная лаборатории: https://www.ahnboat.xyz/

![Обложка части 1](images/cover_part1.webp)

## Язык

Этот цикл доступен на корейском оригинале и на 6 языках перевода.

- Выбрать можно в меню вверху страницы (🌐 поле выбора языка) или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на нём. Если вы открыли адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делаем в части 1

Вопрос один: **насколько далеко Сия и Моа?** Ответ меняется при каждой смене линейки.

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Где находятся | Евклидово | Сия (4, 0, 10), Моа (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Манхэттенское | Путь по осям зигзагом | 16 |
| | Чебышёвское | Самая большая ось | 8 |
| | Минковский | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Что они сказали | Косинус | Счёт слов в отзывах Хару о фигурке (выражение, покраска, доставка): Сия (2, 1, 0), Моа (6, 2, 0) | **0,990** (угол 8,1°, расстояние между концами по евклиду 4,123) |
| Где живут | Гаверсинус | Сеул (37,5665, 126,9780), Лондон (51,5072, −0,1276), радиус 6 371 км | **8 857 км** (прямая сквозь Землю 8 161 км) |

Главные числа — **9.899 · 0.990 · 8 857 км**. Для одной и той же пары всегда Чебышёв ≤ евклидово ≤ манхэттенское, а расстояние Минковского с ростом p уменьшается и приближается к чебышёвскому 8.

Шесть отзывов — примеры отзывов на вымышленный товар лаборатории Хару (миниатюрная фигурка Хару в два роста). Измеренные косинусом, они собираются в три группы: выражение лица (Сия и Моа, 0,990), окраска (Жук-дрозофила и доктор, 0,894) и доставка (АбаБот и X1, 0,894).

## Структура страницы (часть 1: комикс + 10 частей, 35 реплик)

0. Ситуация в комиксе (4 кадра → в последнем переход в комнату координат) · 1. Введение: шесть ответов · 2. Прямая линейка: Евклид (3D) · 3. Другие линейки: Манхэттен и Чебышёв (3D) · 4. Форма линейки: Минковский (3D, поверхность расстояния 1) · 5. Что сказали: косинус (3D) · 6. Группировка похожих отзывов (3D + матрица косинусов) · 7. Круглая Земля: гаверсин (3D глобус) · 8. Код: по строке на метрику · 9. Итог: шесть ответов · 10. Вывод и цена → **ЧАСТЬ 1 ПРОЙДЕНА!** (получено 6 карточек линеек, оставшиеся 3 «откроются во второй части», кнопка перехода ко второй части)

3D-сцены рисуются прямо на холсте в правосторонней системе координат: x (вправо, `#e4572e`), y (вверх, `#2a9d6f`), z (`#1f8fd6`). Кривая Минковского, «поверхность расстояния 1» и дуга на глобусе считаются на странице по тем же числам.

## Что делаем в части 2

Вопрос: **одно ли то, что принесли Сия и Моа?**

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Простой тест печатей | Хэмминг | Штамп-печать доктора (карточка персонажа доктор E13) → 32 × 32 = 1 024 чёрно-белые точки. У поддельной Моа пропала полоса белой чёлки | Сия 13 · Моа 67 |
| Сложный тест печатей | Хэмминг | 400 настоящих оттисков (сила нажима, размытие, потеря краски) против 400 подделок (резьба сдвинута на 1 px), обучение 600 · проверка 200 | Порог 26 точек → точность **0.900** |
| | Модель ИИ | Логистическая регрессия (C = 0,5), вход = карты «лишних» и «недостающих» точек, всего 2 048 значений | Точность **1.000** (200 из 200) |
| | | Настоящие печати Сии 30 точек (Хэмминг считает подделкой) · подделки Моа 19 точек (Хэмминг считает настоящей) | Вероятность подделки 0.070 · 0.974 |
| | Кривая обучения | Число примеров обучения 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Фигурка | Жаккар · Dice | Блочная модель миниатюрной фигурки Хару в два роста 24 × 24 × 24 (официально 1 204 блока) | Подлинная Моа 0.996 · 0.998 / пиратская Сия 0.705 · **0.827** |

Часть 2 тоже начинается с комикса в 4 кадрах (Доктор ставит печать на плакат Хару → Сия и Моа приносят свои плакаты → сравнение через лупу → голограмма ИИ-модели), затем переход в комнату координат.

Пройдите до конца — откроется событие **EP.04 CLEAR!** Сначала на «сертификат о прохождении» с грохотом ставится печать Доктора (эталонный оттиск, отличий от оригинала 0), затем по одной переворачиваются девять карточек линеек (значения из записи эксперимента), затем появляются кнопки «С начала», «Повторить часть 1» и «На 2-й этаж лаборатории».

Главные числа — **0.900 · 1.000 · 0.827**. Фигурка — вымышленный товар лаборатории Хару.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница части 1 (один файл) |
| `part2/index.html` | Готовая страница части 2 (один файл) |
| `images/` | Обложки (части 1 и 2), миниатюры на главной (WebP, 960 px) |
| `data/distance_run.json` | Запись экспериментов (общая для частей 1 и 2): положения и расстояния, векторы отзывов и матрица косинусов, оттиски печатей, наложение блоков фигурки, расстояния по Земле |
| `data/haru_lines_part1.json` | Реплики Хару в части 1 [для экрана, для чтения] |
| `data/haru_exp_part1.json` | Ключи выражений по репликам части 1 |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Реплики части 2 и ключи выражений (36 штук) |
| `data/comic_part1.json` · `data/comic_part2.json` | Комикс части 0 из 4 кадров: имя картинки, говорящий, реплика |
| `images/comic/` | Картинки комикса (`p1_01_room.webp` …). Если картинки нет, показывается обложка части |
| `data/sprites.json` | 7 выражений Хару (216 px) + лица Сии и Моа (96 px) |
| `tools/experiment.py` | Код воспроизведения (numpy, Pillow, scikit-learn, seed 4). Два запуска дают одни и те же файлы |
| `tools/sprites.py` | Как сделать картинки из набора персонажей |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Каркас страницы и сцены части 1 |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Каркас страницы и сцены части 2 (рельеф печати, столбики лишних точек, распределение Хэмминга, столбики весов, блоки фигурки) |
| `tools/comic.js` | Сцены комикса части 0 и переход в комнату координат (части 1 и 2) |
| `tools/end.js` | Событие после последней реплики: пиксельное конфетти, карточки линеек переворачиваются по одной, кнопка следующего пути (части 1 и 2) |
| `tools/build_page.py` | Каркас + данные → `index.html`, `part2/index.html` |

Пересборка (из корневой папки репозитория, рядом должна быть `../fruitfly-lab-expressions`):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Источник

- Идея: девять метрик расстояния (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) собраны на одной инфографике «Distance metrics» (обозначения @mathemetica). Исходные рисунки и числа не использованы: координаты, отзывы и города Сии и Моа выбраны заново и пересчитаны.
- Картинки: набор персонажей [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Выражения Хару: E07 объяснение, E01 радость, E08 подсказка, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение; Сия и Моа — E01 радость. Обложка — пиксельная графика в 16 бит на основе исходного набора персонажей.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Haru's lab: How far apart are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — Experiment desk on the 2nd floor of the lab town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Sia and Moa with nine rulers, explained with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on first visiting the Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

The question is one: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk bent along the axes | 16 |
| | Chebyshev | The axis moved the most | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts in Haru's figure reviews (expression, paint, shipping): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (AbaBot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comics (4 panels → transition to the coordinate room in the last panel) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of the ruler: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance 1' faces, and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Con dấu mặt Tiến sĩ (thẻ nhân vật Tiến sĩ E13) → đen trắng 32 × 32 = 1.024 điểm. Hàng giả của Moa thiếu hàng tóc mái trắng | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (press pressure, smudge, ink loss) vs 400 counterfeits (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Hồi quy logistic (C = 0,5), đầu vào = 2.048 giá trị của bản đồ 'điểm thừa' và 'điểm thiếu' | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming judges counterfeit) · Moa's counterfeit 19 points (Hamming judges genuine) | Counterfeit probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Mô hình khối figure chibi 2 đầu của Haru 24 × 24 × 24 (chính thức 1.204 khối) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in 4 comic panels (Dr. stamps his face on Haru's poster → Sia and Moa each bring one claiming to be genuine → compare with a magnifier → AI model hologram), then moves to the coordinate room.

If you read to the end, the **EP.04 CLEAR!** event opens. First the completion certificate is stamped with Dr.'s seal (registered original impression, 0 difference from original), then the nine ruler cards (values from the experiment log) flip one by one, and buttons for start over · replay Part 1 · go to the 2nd-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Nội dung |
|---|---|
| `index.html` | Part 1 finished page (one file) |
| `part2/index.html` | Part 2 finished page (one file) |
| `images/` | Covers (Parts 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment log (shared by Parts 1·2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for display, for reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures are replaced by that episode's cover |
| `data/sprites.json` | Haru's 7 expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp embossing, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (shared by Parts 1·2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

To rebuild (in the top folder of the repository, when `../fruitfly-lab-expressions` is beside it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Nguồn

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia and Moa's coordinates, reviews and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expression E07 explanation, E01 joy, E08 guide, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Sia and Moa E01 joy. The cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Haru's lab: How far apart are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — Experiment desk on the 2nd floor of the lab town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Sia and Moa with nine rulers, explained with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on first visiting the Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

The question is one: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk bent along the axes | 16 |
| | Chebyshev | The axis moved the most | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts in Haru's figure reviews (expression, paint, shipping): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (AbaBot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comics (4 panels → transition to the coordinate room in the last panel) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of the ruler: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance 1' faces, and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Con dấu mặt Tiến sĩ (thẻ nhân vật Tiến sĩ E13) → đen trắng 32 × 32 = 1.024 điểm. Hàng giả của Moa thiếu hàng tóc mái trắng | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (press pressure, smudge, ink loss) vs 400 counterfeits (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Hồi quy logistic (C = 0,5), đầu vào = 2.048 giá trị của bản đồ 'điểm thừa' và 'điểm thiếu' | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming judges counterfeit) · Moa's counterfeit 19 points (Hamming judges genuine) | Counterfeit probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Mô hình khối figure chibi 2 đầu của Haru 24 × 24 × 24 (chính thức 1.204 khối) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in 4 comic panels (Dr. stamps his face on Haru's poster → Sia and Moa each bring one claiming to be genuine → compare with a magnifier → AI model hologram), then moves to the coordinate room.

If you read to the end, the **EP.04 CLEAR!** event opens. First the completion certificate is stamped with Dr.'s seal (registered original impression, 0 difference from original), then the nine ruler cards (values from the experiment log) flip one by one, and buttons for start over · replay Part 1 · go to the 2nd-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Nội dung |
|---|---|
| `index.html` | Part 1 finished page (one file) |
| `part2/index.html` | Part 2 finished page (one file) |
| `images/` | Covers (Parts 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment log (shared by Parts 1·2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for display, for reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures are replaced by that episode's cover |
| `data/sprites.json` | Haru's 7 expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp embossing, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (shared by Parts 1·2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

To rebuild (in the top folder of the repository, when `../fruitfly-lab-expressions` is beside it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Nguồn

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia and Moa's coordinates, reviews and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expression E07 explanation, E01 joy, E08 guide, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Sia and Moa E01 joy. The cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="en"></a>

# Haru's Lab: How Far Apart Are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — the experiment room on the second floor of Lab Town, lab bench (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Assistant Haru measures the distance between Sia and Moa with nine kinds of rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address keeps that version.
- Append `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

There is one question: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk along the axes | 16 |
| | Chebyshev | Largest axis | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts from Haru's figure reviews (expression, paint, delivery): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, endpoint-to-endpoint Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews for Haru's lab virtual product (a 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia and Moa 0.990), paint (Fruit Fly Researcher and Doctor 0.894), and delivery (AbaBot and X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. The situation in comic form (4 panels → the last panel moves into the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan and Chebyshev (3D) · 4. The shape of the ruler: Minkowski (3D, the surface where distance is 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: Haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (six ruler cards earned; the remaining three say 'opens in Part 2', with a button to Part 2)

The 3D scenes are drawn directly on a canvas in a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), and z (`#1f8fd6`). The Minkowski curve, the 'surface where distance is 1', and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Data | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Doctor's face stamp (character pack Doctor E13) → black-and-white 32 × 32 = 1,024 points. Moa's forgery is missing the white bangs line. | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (pressure, smudging, ink loss) vs 400 forgeries (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Logistic regression (C = 0.5), input = 2,048 'extra' and 'missing' ink maps | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming calls it a forgery) · Moa's forgery 19 points (Hamming calls it genuine) | Forgery probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Haru chibi figure block model 24 × 24 × 24 (official 1,204 blocks) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also opens with the four-panel comic (the Doctor stamps Haru's poster with his face → Sia and Moa each bring one, insisting it is genuine → comparison with a magnifier → AI model hologram), then moves into the coordinate room.

Read to the end and the **EP.04 CLEAR!** event opens. First the Doctor's stamp (registered original impression, 0 points of difference) slams onto the 'completion certificate', then the nine ruler cards (values taken from the experiment records) flip over one by one, and buttons appear for Start over, Replay Part 1, and Go to the second-floor lab.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Content |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Part 1 & 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 & 2): position distances, review vectors and cosine matrix, stamp impressions, figure block overlaps, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for screen reading] |
| `data/haru_exp_part1.json` | Expression keys per Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression keys (36 lines) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). If a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Seven Haru expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy · Pillow · scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and the move into the coordinate room (shared by Parts 1 & 2) |
| `tools/end.js` | Clear event after the final line: pixel confetti, ruler cards flipping one by one, next-path buttons (shared by Parts 1 & 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (from the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Sources

- Idea: an infographic 'Distance metrics' collecting nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia's and Moa's coordinates, reviews, and cities were newly chosen and recalculated.
- Pictures: from the [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheering, E10 confirmation, and Sia and Moa E01 joy. The cover is 16-bit pixel art based on the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="zh"></a>

# Haru's Lab: How far are Xia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — Experiment desk in the 2nd floor lab of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Xia and Moa with nine rulers, explaining with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and 6 foreign-language editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visit to the Korean page, if the browser language is supported, it switches to that language edition. Opening a translated address stays as is.
- Append `?lang=en` (etc.) to the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

One question: **How far apart are Xia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Where it lives | 欧氏 | Xia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | 曼哈顿 | Walking along the axes | 16 |
| | 切比雪夫 | 最大的轴 | 8 |
| | 闵可夫斯基 | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | 余弦 | Word counts in Haru's figure reviews (expression, paint, shipping): Xia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | 哈弗辛 | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through Earth 8,161 km) |

Key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and Minkowski distance shrinks as p grows, approaching Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Xia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comic (4 panels → transitions to the coordinate room at the last panel) · 1. Intro: six answers · 2. Straight measuring: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, surface at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance-1 surface', and arcs on the globe are calculated on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Xia and Moa brought the same?**

| Scene | Ruler | 数据 | Value |
|---|---|---|---:|
| Easy panel stamp | 汉明 | 博士脸部印章（角色包 博士 E13）→ 黑白 32 × 32 = 1,024点。茉雅伪造品缺少白色刘海线条 | Xia 13 points · Moa 67 points |
| Hard panel stamp | 汉明 | 400 genuine prints (pressure, smudge, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI 模型 | 逻辑回归（C = 0.5），输入 = “多出的点”“缺失的点”两张地图共2,048个 | Accuracy **1.000** (200 of 200) |
| | | Xia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学习曲线 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | 小助手2头身迷你手办积木模型 24 × 24 × 24（官方1,204块） | Moa genuine 0.996 · 0.998 / Xia bootleg 0.705 · **0.827** |

Part 2 also starts with the 4-panel comic (Dr. stamps his face on Haru's poster → Xia and Moa each bring one claiming it's genuine → compare with a magnifying glass → AI model hologram), then moves to the coordinate room.

Watch to the end to unlock the **EP.04 CLEAR!** event. First the 'completion certificate' gets stamped with Dr.'s seal (registered original impression, 0 difference from original), then nine ruler cards (values from the lab records) flip one by one, and buttons for Start over · Replay Part 1 · Go to 2nd floor lab appear.

Key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 complete page (single file) |
| `part2/index.html` | Part 2 complete page (single file) |
| `images/` | Covers (Part 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (common to Part 1·2): position distances, review vectors·cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for screen, reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures show the part cover instead |
| `data/sprites.json` | Haru 7 expression images (216px) + Xia·Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (common to Part 1·2) |
| `tools/end.js` | Clear event after final line: pixel confetti, ruler cards flip one by one, next-path buttons (common to Part 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (in the top folder of the repository, with `../fruitfly-lab-expressions` alongside):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出处

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figure and numbers were not used; Xia and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expressions E07 explanation, E01 joy, E08 guidance, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Xia·Moa E01 joy. Cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ja"></a>

# Haru's Lab: How far apart are Shia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D Lab · EP.04** — the experiment table in the second-floor lab room of Lab Town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Experiment assistant Haru measures the distance between Shia and Moa with nine kinds of rulers and explains with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` to the address to open it directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What we do in Part 1

There is one question: **How far apart are Shia and Moa?** The answer changes each time the ruler changes.

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Where it lives | ユークリッド | Shia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | マンハッタン | Walking bent along the axes | 16 |
| | チェビシェフ | いちばん大きく動いた軸 | 8 |
| | ミンコフスキー | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | コサイン | Word counts from Haru's figure reviews (expression, paint, shipping): Shia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, Euclidean between the tips 4.123) |
| Where they live | ハーサイン | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the Earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine they group into three clusters: expression (Shia·Moa 0.990), paint (fruit fly·Hakase 0.894), shipping (Abacus Bot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines of dialogue)

0. Situation in comic (4 panels → last panel moves to the coordinate room) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of rulers: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, the remaining 3 'open in Part 2', button to go to Part 2)

The 3D scenes are drawn directly on canvas over an x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`) right-handed coordinate system. The Minkowski curves, the 'faces at distance 1', and the arcs on the globe are computed on the page from the same numbers.

## What we do in Part 2

The question is **Are the things Shia and Moa brought the same?**

| Scene | Ruler | データ | Value |
|---|---|---|---:|
| Easy version stamp | ハミング | 博士の顔スタンプ(キャラクターパック 博士 E13) → 白黒 32 × 32 = 1,024点。モアの贋作は白い前髪の線が抜けている | Shia 13 points · Moa 67 points |
| Hard version stamp | ハミング | 400 genuine prints (pressure, smearing, ink loss) vs 400 forgeries (engraving off by 1px), training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AIモデル | ロジスティック回帰(C = 0.5)、入力 = 「余分に付いた点」「抜けた点」のマップ 2,048枚 | Accuracy **1.000** (200 out of 200) |
| | | Shia genuine 30 points (Hamming judges forgery) · Moa forgery 19 points (Hamming judges genuine) | Forgery probability 0.070 · 0.974 |
| | 学習曲線 | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | ハル 2頭身ミニフィギュア ブロック模型 24 × 24 × 24(公式 1,204ブロック) | Moa genuine 0.996 · 0.998 / Shia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in a 4-panel comic (Hakase stamps his face on Haru's poster → Shia and Moa each bring one claiming it is genuine → compare with a magnifying glass → AI model hologram) and then moves to the coordinate room.

Watch to the end to open the **EP.04 CLEAR!** event. First, Hakase's seal (registered original impression, 0 differences from the original) stamps the completion certificate, then the nine ruler cards (values from the experiment records) flip over one by one, and buttons for start over · replay Part 1 · go to the second-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is Haru's lab virtual product.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Part 1 finished page (single file) |
| `part2/index.html` | Part 2 finished page (single file) |
| `images/` | Covers (Parts 1 and 2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment records (shared by Parts 1 and 2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on the Earth |
| `data/haru_lines_part1.json` | Part 1 Haru dialogue [for display, for reading] |
| `data/haru_exp_part1.json` | Expression key for each Part 1 line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 dialogue and expression key (36 items) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic, 4 panels: picture name, speaker, dialogue |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Where a picture is missing, the part's cover is shown instead |
| `data/sprites.json` | Haru's 7 expressions (216px) + Shia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running it twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp relief, difference columns, Hamming distribution, weight columns, figure blocks) |
| `tools/comic.js` | Part 0 comic scene and transition to the coordinate room (shared by Parts 1 and 2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1 and 2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

Rebuild (the top folder of the repository, with `../fruitfly-lab-expressions` next to it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## 出典

- Idea: an infographic 'Distance metrics' (notation by @mathemetica) gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet. The original pictures and numbers were not used; Shia's and Moa's coordinates, reviews, and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru's expressions E07 explaining, E01 joy, E08 guiding, E04 surprise, E09 thinking, E12 cheering, E10 confirming, Shia·Moa E01 joy. The cover is 16-bit pixel art made from the original character pack.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="uz"></a>

# Haru laboratoriyasi: Sia va Moa qanchalik uzoqda (9 xil masofa o‘lchovi)

**AHNBOAT LAB · yordamchi Haruning 3D laboratoriyasi · EP.04** — labtown 2-qavat tajriba xonasidagi stol (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Tajriba yordamchisi Haru Sia va Moa orasidagi masofani to‘qqiz xil o‘q bilan o‘lchaydi, raqamlar va rasmlar bilan tushuntiradi. Ikki qismga bo‘lingan.

- **1-qism · Fazodagi masofa** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html
- **2-qism · Bir xilmi** (ochiq): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Xemming · Jakkard · Sørensen–Dice + AI model
- Laboratoriya bosh sahifasi: https://www.ahnboat.xyz/

![1-qism muqovasi](images/cover_part1.webp)

## Til

Bu seriyani koreyscha asl nusxada va 6 ta chet el tilida ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi sahifaga o‘tiladi. Tarjima manzili orqali kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qismda nima qilamiz

Savol bitta: **Sia va Moa qanchalik uzoqda?** Javob o‘lchovni almashtirganda har safar boshqacha bo‘ladi.

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Qayerda turishadi | Evklid | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manxetten | O‘qlar bo‘ylab burilib yurish | 16 |
| | Chebishev | Eng koʻp siljigan oʻq | 8 |
| | Minkovskiy | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Nima deyishdi | Kosinus | Haru figura sharhlaridagi so‘zlar soni (ifoda, bo‘yoq, yetkazib berish): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (burchak 8.1°, uchlari orasidagi Evklid 4.123) |
| Qayerda yashashadi | Garsinus | Seul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (Yer ichidagi to‘g‘ri chiziq 8,161 km) |

Asosiy raqamlar **9.899 · 0.990 · 8,857 km**. Bir xil ikki kishi orasida ham doim Chebyshev ≤ Evklid ≤ Manxetten, Minkovskiy masofasi p oshgani sayin kamayib Chebyshev 8 ga yaqinlashadi.

Oltita sharh Haru laboratoriyasining virtual mahsuloti (Haru 2 boshli mini figura) uchun namunaviy sharhlar. Kosinus bilan o‘lchansa ular uchta guruhga yig‘iladi: ifoda (Sia·Moa 0.990), bo‘yoq (qo‘ng‘iz·doktor 0.894), yetkazib berish (abacus·X1 0.894).

## Sahifa tuzilishi (1-qism: komiks + 10 ta qism, 35 ta replika)

0. Komiksda vaziyat (4 kadr → oxirgi kadrda koordinatalar xonasiga o‘tish) · 1. Kirish: javoblar oltita · 2. To‘g‘ri o‘lchash: Evklid (3D) · 3. Boshqa o‘lchov: Manxetten, Chebyshev (3D) · 4. O‘lchov shakli: Minkovskiy (3D, masofasi 1 bo‘lgan sirt) · 5. Nima deyishdi: kosinus (3D) · 6. O‘xshash sharhlarni guruhlash (3D + kosinus matritsasi) · 7. Yumaloq yer: Havesin (3D globus) · 8. Kod: har bir o‘lchov uchun bir qator · 9. Natija: oltita javob · 10. Xulosa va narx → **1-qism CLEAR!** (6 ta o‘lchov kartasi olinadi, qolgan 3 tasi “2-qismda ochiladi”, 2-qismga o‘tish tugmasi)

3D sahna x (o‘ngga, `#e4572e`), y (yuqoriga, `#2a9d6f`), z (`#1f8fd6`) o‘ng qo‘l koordinatalar tizimida to‘g‘ridan-to‘g‘ri canvasda chiziladi. Minkovskiy egri chizig‘i va ‘masofasi 1 bo‘lgan sirt’, globusdagi yoy bir xil raqamlar bilan sahifa ichida hisoblanadi.

## 2-qismda nima qilamiz

Savol: **Sia va Moa olib kelgan narsalar bir xilmi?**

| Sahna | O‘lchov | Maʼlumot | Qiymat |
|---|---|---|---:|
| Oson sinov muhri | Xemming | Doktor yuz muhri (xarakter to‘plami Doktor E13) → qora-oq 32 × 32 = 1 024 nuqta. Moaning soxta nusxasida oq old chiziq tushib qolgan | Sia 13 nuqta · Moa 67 nuqta |
| Qiyin sinov muhri | Xemming | Original bosma 400 dona (bosim, bo‘yalish, siyoh yetishmasligi) va soxta 400 dona (o‘yma 1px siljigan), o‘rganish 600 · sinov 200 | Boshlang‘ich chiziq 26 nuqta → aniqlik **0.900** |
| | AI modeli | Logistik regressiya (C = 0.5), kirish = «ortiqcha nuqtalar» va «yetishmayotgan nuqtalar» xaritalarining 2 048 ta qiymati | Aniqlik **1.000** (200 tadan 200 ta) |
| | | Sia originali 30 nuqta (Xemming soxta deb baholagan) · Moa soxtasi 19 nuqta (Xemming original deb baholagan) | Soxta ehtimoli 0.070 · 0.974 |
| | Oʻrganish egri chizigʻi | O‘rganish soni 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figura | Jakkard · Dice | Haru 2-proporsiyali mini-figurka blok modeli 24 × 24 × 24 (rasmiy 1 204 blok) | Moa originali 0.996 · 0.998 / Sia nusxasi 0.705 · **0.827** |

2-qism ham komiks 4 kadr bilan boshlanadi (doktor Haru posteriga yuz muhri bosadi → Sia va Moa har biri o‘zini original deb olib keladi → lupa bilan solishtirish → AI model golografiyasi), keyin koordinatalar xonasiga o‘tiladi.

Oxirigacha o‘qisangiz **EP.04 CLEAR!** tadbiri ochiladi. Avval ‘tugallash sertifikati’ga doktor muhri (ro‘yxatdagi asl muhr, asl nusxadan farq 0 ball) bosiladi, keyin o‘qlar kartalari (qiymatlar tajriba yozuvlaridan) bir-bir ochiladi, so‘ng boshidan · 1-qismni qayta ko‘rish · 2-qavat laboratoriyasiga o‘tish tugmalari chiqadi.

Asosiy raqamlar **0.900 · 1.000 · 0.827**. Figura Haru laboratoriyasining virtual mahsulotidir.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | 1-qism tayyor sahifa (bitta fayl) |
| `part2/index.html` | 2-qism tayyor sahifa (bitta fayl) |
| `images/` | Muqovalar (1-qism va 2-qism), bosh sahifa kartasi rasmlari (WebP, 960px) |
| `data/distance_run.json` | Tajriba yozuvlari (1 va 2-qism umumiy): masofa, sharh vektorlari va kosinus matritsasi, muhr ko‘rinishi, figura bloklari ustma-ustligi, Yer ustidagi masofa |
| `data/haru_lines_part1.json` | 1-qism Haru replikalari [ekran uchun, o‘qish uchun] |
| `data/haru_exp_part1.json` | 1-qism har bir replika uchun ifoda kaliti |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | 2-qism replikalari va ifoda kaliti (36 ta) |
| `data/comic_part1.json` · `data/comic_part2.json` | 0-qism komiksining 4 kadri: rasm nomi, gapiruvchi, replika |
| `images/comic/` | Komiks rasmlari (`p1_01_room.webp` …). Rasm yo‘q bo‘lsa, shu qism muqovasi ko‘rsatiladi |
| `data/sprites.json` | Haru 7 ifoda rasmi (216px) + Sia va Moa yuzlari (96px) |
| `tools/experiment.py` | Qayta yaratish kodi (numpy·Pillow·scikit-learn, seed 4). Ikki marta ishga tushirilsa ham bir xil fayl chiqadi |
| `tools/sprites.py` | Xarakter to‘plamidan rasm yaratish |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | 1-qism sahifa shabloni va sahnalari |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | 2-qism sahifa shabloni va sahnalari (muhr bo‘rtma tasviri, ortiqcha nuqtalar ustuni, Xemming taqsimoti, og‘irlik ustuni, figura bloklari) |
| `tools/comic.js` | 0-qism komiks sahnalari va koordinatalar xonasiga o‘tish (1 va 2-qism umumiy) |
| `tools/end.js` | Oxirgi replikadan keyingi tugallash tadbiri: piksel qog‘oz parchalari, o‘lchov kartalari birma-bir ochiladi, keyingi yo‘l tugmasi (1 va 2-qism umumiy) |
| `tools/build_page.py` | Shablon + ma’lumot → `index.html`, `part2/index.html` |

Qayta yaratish (repozitoriyning yuqori papkasida, yonida `../fruitfly-lab-expressions` bo‘lsa):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Manba

- G‘oya: 9 ta masofa o‘lchovi (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) bitta rasmda to‘plangan ‘Distance metrics’ infografikasi (@mathemetica yozuvi). Asl rasm va raqamlar ishlatilmadi, Sia va Moaning koordinatalari, sharhlari va shaharlari yangidan belgilanib qayta hisoblandi.
- Rasmlar: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) xarakter to‘plami. Haru ifodalari E07 tushuntirish, E01 quvonch, E08 yo‘riqnoma, E04 hayrat, E09 o‘ylash, E12 ruhlantirish, E10 tasdiqlash, Sia·Moa E01 quvonch. Muqova xarakter to‘plami asosida yaratilgan 16-bit piksel san’at.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="ru"></a>

# Лаборатория Хару: как далеко Сия и Моа (9 метрик расстояния)

**AHNBOAT LAB · 3D-лаборатория ассистента Хару · EP.04** — лабораторный стол (5, 0, 5) во 2-м этаже лабораторного городка: https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Ассистент Хару измеряет расстояние между Сией и Моа девятью линейками и объясняет это цифрами и рисунками. Материал разделён на две части.

- **Часть 1 · Расстояние в пространстве** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html
- **Часть 2 · Одно ли это** (открыто): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Хэмминг · Жаккар · Соренсен–Dice + модель ИИ
- Главная лаборатории: https://www.ahnboat.xyz/

![Обложка части 1](images/cover_part1.webp)

## Язык

Этот цикл доступен на корейском оригинале и на 6 языках перевода.

- Выбрать можно в меню вверху страницы (🌐 поле выбора языка) или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на нём. Если вы открыли адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## Что делаем в части 1

Вопрос один: **насколько далеко Сия и Моа?** Ответ меняется при каждой смене линейки.

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Где находятся | Евклидово | Сия (4, 0, 10), Моа (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Манхэттенское | Путь по осям зигзагом | 16 |
| | Чебышёвское | Самая большая ось | 8 |
| | Минковский | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| Что они сказали | Косинус | Счёт слов в отзывах Хару о фигурке (выражение, покраска, доставка): Сия (2, 1, 0), Моа (6, 2, 0) | **0,990** (угол 8,1°, расстояние между концами по евклиду 4,123) |
| Где живут | Гаверсинус | Сеул (37,5665, 126,9780), Лондон (51,5072, −0,1276), радиус 6 371 км | **8 857 км** (прямая сквозь Землю 8 161 км) |

Главные числа — **9.899 · 0.990 · 8 857 км**. Для одной и той же пары всегда Чебышёв ≤ евклидово ≤ манхэттенское, а расстояние Минковского с ростом p уменьшается и приближается к чебышёвскому 8.

Шесть отзывов — примеры отзывов на вымышленный товар лаборатории Хару (миниатюрная фигурка Хару в два роста). Измеренные косинусом, они собираются в три группы: выражение лица (Сия и Моа, 0,990), окраска (Жук-дрозофила и доктор, 0,894) и доставка (АбаБот и X1, 0,894).

## Структура страницы (часть 1: комикс + 10 частей, 35 реплик)

0. Ситуация в комиксе (4 кадра → в последнем переход в комнату координат) · 1. Введение: шесть ответов · 2. Прямая линейка: Евклид (3D) · 3. Другие линейки: Манхэттен и Чебышёв (3D) · 4. Форма линейки: Минковский (3D, поверхность расстояния 1) · 5. Что сказали: косинус (3D) · 6. Группировка похожих отзывов (3D + матрица косинусов) · 7. Круглая Земля: гаверсин (3D глобус) · 8. Код: по строке на метрику · 9. Итог: шесть ответов · 10. Вывод и цена → **ЧАСТЬ 1 ПРОЙДЕНА!** (получено 6 карточек линеек, оставшиеся 3 «откроются во второй части», кнопка перехода ко второй части)

3D-сцены рисуются прямо на холсте в правосторонней системе координат: x (вправо, `#e4572e`), y (вверх, `#2a9d6f`), z (`#1f8fd6`). Кривая Минковского, «поверхность расстояния 1» и дуга на глобусе считаются на странице по тем же числам.

## Что делаем в части 2

Вопрос: **одно ли то, что принесли Сия и Моа?**

| Сцена | Линейка | данные | Значение |
|---|---|---|---:|
| Простой тест печатей | Хэмминг | Штамп-печать доктора (карточка персонажа доктор E13) → 32 × 32 = 1 024 чёрно-белые точки. У поддельной Моа пропала полоса белой чёлки | Сия 13 · Моа 67 |
| Сложный тест печатей | Хэмминг | 400 настоящих оттисков (сила нажима, размытие, потеря краски) против 400 подделок (резьба сдвинута на 1 px), обучение 600 · проверка 200 | Порог 26 точек → точность **0.900** |
| | Модель ИИ | Логистическая регрессия (C = 0,5), вход = карты «лишних» и «недостающих» точек, всего 2 048 значений | Точность **1.000** (200 из 200) |
| | | Настоящие печати Сии 30 точек (Хэмминг считает подделкой) · подделки Моа 19 точек (Хэмминг считает настоящей) | Вероятность подделки 0.070 · 0.974 |
| | Кривая обучения | Число примеров обучения 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Фигурка | Жаккар · Dice | Блочная модель миниатюрной фигурки Хару в два роста 24 × 24 × 24 (официально 1 204 блока) | Подлинная Моа 0.996 · 0.998 / пиратская Сия 0.705 · **0.827** |

Часть 2 тоже начинается с комикса в 4 кадрах (Доктор ставит печать на плакат Хару → Сия и Моа приносят свои плакаты → сравнение через лупу → голограмма ИИ-модели), затем переход в комнату координат.

Пройдите до конца — откроется событие **EP.04 CLEAR!** Сначала на «сертификат о прохождении» с грохотом ставится печать Доктора (эталонный оттиск, отличий от оригинала 0), затем по одной переворачиваются девять карточек линеек (значения из записи эксперимента), затем появляются кнопки «С начала», «Повторить часть 1» и «На 2-й этаж лаборатории».

Главные числа — **0.900 · 1.000 · 0.827**. Фигурка — вымышленный товар лаборатории Хару.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница части 1 (один файл) |
| `part2/index.html` | Готовая страница части 2 (один файл) |
| `images/` | Обложки (части 1 и 2), миниатюры на главной (WebP, 960 px) |
| `data/distance_run.json` | Запись экспериментов (общая для частей 1 и 2): положения и расстояния, векторы отзывов и матрица косинусов, оттиски печатей, наложение блоков фигурки, расстояния по Земле |
| `data/haru_lines_part1.json` | Реплики Хару в части 1 [для экрана, для чтения] |
| `data/haru_exp_part1.json` | Ключи выражений по репликам части 1 |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Реплики части 2 и ключи выражений (36 штук) |
| `data/comic_part1.json` · `data/comic_part2.json` | Комикс части 0 из 4 кадров: имя картинки, говорящий, реплика |
| `images/comic/` | Картинки комикса (`p1_01_room.webp` …). Если картинки нет, показывается обложка части |
| `data/sprites.json` | 7 выражений Хару (216 px) + лица Сии и Моа (96 px) |
| `tools/experiment.py` | Код воспроизведения (numpy, Pillow, scikit-learn, seed 4). Два запуска дают одни и те же файлы |
| `tools/sprites.py` | Как сделать картинки из набора персонажей |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Каркас страницы и сцены части 1 |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Каркас страницы и сцены части 2 (рельеф печати, столбики лишних точек, распределение Хэмминга, столбики весов, блоки фигурки) |
| `tools/comic.js` | Сцены комикса части 0 и переход в комнату координат (части 1 и 2) |
| `tools/end.js` | Событие после последней реплики: пиксельное конфетти, карточки линеек переворачиваются по одной, кнопка следующего пути (части 1 и 2) |
| `tools/build_page.py` | Каркас + данные → `index.html`, `part2/index.html` |

Пересборка (из корневой папки репозитория, рядом должна быть `../fruitfly-lab-expressions`):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Источник

- Идея: девять метрик расстояния (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) собраны на одной инфографике «Distance metrics» (обозначения @mathemetica). Исходные рисунки и числа не использованы: координаты, отзывы и города Сии и Моа выбраны заново и пересчитаны.
- Картинки: набор персонажей [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/). Выражения Хару: E07 объяснение, E01 радость, E08 подсказка, E04 удивление, E09 раздумье, E12 поддержка, E10 подтверждение; Сия и Моа — E01 радость. Обложка — пиксельная графика в 16 бит на основе исходного набора персонажей.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0

---

<a id="vi"></a>

# Haru's lab: How far apart are Sia and Moa? (9 distance metrics)

**AHNBOAT LAB · Assistant Haru's 3D lab · EP.04** — Experiment desk on the 2nd floor of the lab town (5, 0, 5): https://adminmrobo.github.io/ahn_boat_lab_town/haru3d.html

Lab assistant Haru measures the distance between Sia and Moa with nine rulers, explained with numbers and pictures. Split into two parts.

- **Part 1 · Distance in space** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html
- **Part 2 · Are they the same?** (public): https://adminmrobo.github.io/Distance-metrics-tutorial/part2/ — Hamming · Jaccard · Sørensen–Dice + AI model
- Lab home: https://www.ahnboat.xyz/

![Part 1 cover](images/cover_part1.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on first visiting the Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Distance-metrics-tutorial/index.vi.html) |
<!-- /i18n:langtable -->

## What Part 1 covers

The question is one: **How far apart are Sia and Moa?** The answer changes every time you change the ruler.

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Where it lives | Euclidean | Sia (4, 0, 10), Moa (12, 5, 7), Δ = (8, 5, −3) | **9.899** (= √98) |
| | Manhattan | Walk bent along the axes | 16 |
| | Chebyshev | The axis moved the most | 8 |
| | Minkowski | p = 1.5 · 3 · 4 · 8 | 11.501 · 8.724 · 8.324 · 8.023 |
| What they said | Cosine | Word counts in Haru's figure reviews (expression, paint, shipping): Sia (2, 1, 0), Moa (6, 2, 0) | **0.990** (angle 8.1°, end-to-end Euclidean 4.123) |
| Where they live | Haversine | Seoul (37.5665, 126.9780), London (51.5072, −0.1276), radius 6,371 km | **8,857 km** (straight line through the earth 8,161 km) |

The key numbers are **9.899 · 0.990 · 8,857 km**. For the same two people, Chebyshev ≤ Euclidean ≤ Manhattan always holds, and as p grows the Minkowski distance decreases toward Chebyshev's 8.

The six reviews are sample reviews of Haru's lab virtual product (Haru 2-head-tall mini figure). Measured by cosine, they group into three clusters: expression (Sia·Moa 0.990), paint (fruit fly·Dr. 0.894), shipping (AbaBot·X1 0.894).

## Page structure (Part 1: comic + 10 parts, 35 lines)

0. Situation in comics (4 panels → transition to the coordinate room in the last panel) · 1. Intro: six answers · 2. Straight measure: Euclidean (3D) · 3. Other rulers: Manhattan·Chebyshev (3D) · 4. Shape of the ruler: Minkowski (3D, faces at distance 1) · 5. What they said: cosine (3D) · 6. Grouping similar reviews (3D + cosine matrix) · 7. Round ground: haversine (3D globe) · 8. Code: one line per ruler · 9. Results: six answers · 10. Summary and cost → **Part 1 CLEAR!** (6 ruler cards earned, remaining 3 'open in Part 2', button to Part 2)

The 3D scenes are drawn directly on canvas over a right-handed coordinate system with x (right, `#e4572e`), y (up, `#2a9d6f`), z (`#1f8fd6`). The Minkowski curve, the 'distance 1' faces, and the arc on the globe are computed on the page from the same numbers.

## What Part 2 covers

The question is **Are the things Sia and Moa brought the same?**

| Scene | Ruler | Dữ liệu | Value |
|---|---|---|---:|
| Easy-plate stamp | Hamming | Con dấu mặt Tiến sĩ (thẻ nhân vật Tiến sĩ E13) → đen trắng 32 × 32 = 1.024 điểm. Hàng giả của Moa thiếu hàng tóc mái trắng | Sia 13 points · Moa 67 points |
| Hard-plate stamp | Hamming | 400 genuine prints (press pressure, smudge, ink loss) vs 400 counterfeits (engraving off by 1px); training 600 · test 200 | Baseline 26 points → accuracy **0.900** |
| | AI model | Hồi quy logistic (C = 0,5), đầu vào = 2.048 giá trị của bản đồ 'điểm thừa' và 'điểm thiếu' | Accuracy **1.000** (200 of 200) |
| | | Sia's genuine 30 points (Hamming judges counterfeit) · Moa's counterfeit 19 points (Hamming judges genuine) | Counterfeit probability 0.070 · 0.974 |
| | Learning curve | Training samples 2 · 4 · 8 · 16 · 600 | 0.695 · 0.820 · 0.850 · 1.000 · 1.000 |
| Figure | Jaccard · Dice | Mô hình khối figure chibi 2 đầu của Haru 24 × 24 × 24 (chính thức 1.204 khối) | Moa genuine 0.996 · 0.998 / Sia bootleg 0.705 · **0.827** |

Part 2 also first shows the situation in 4 comic panels (Dr. stamps his face on Haru's poster → Sia and Moa each bring one claiming to be genuine → compare with a magnifier → AI model hologram), then moves to the coordinate room.

If you read to the end, the **EP.04 CLEAR!** event opens. First the completion certificate is stamped with Dr.'s seal (registered original impression, 0 difference from original), then the nine ruler cards (values from the experiment log) flip one by one, and buttons for start over · replay Part 1 · go to the 2nd-floor lab appear.

The key numbers are **0.900 · 1.000 · 0.827**. The figure is a virtual product of Haru's lab.

## Folder

| Path | Nội dung |
|---|---|
| `index.html` | Part 1 finished page (one file) |
| `part2/index.html` | Part 2 finished page (one file) |
| `images/` | Covers (Parts 1·2), home card thumbnails (WebP, 960px) |
| `data/distance_run.json` | Experiment log (shared by Parts 1·2): positional distances, review vectors and cosine matrix, stamp impressions, figure block overlap, distances on Earth |
| `data/haru_lines_part1.json` | Part 1 Haru lines [for display, for reading] |
| `data/haru_exp_part1.json` | Part 1 expression key per line |
| `data/haru_lines_part2.json` · `data/haru_exp_part2.json` | Part 2 lines and expression key (36) |
| `data/comic_part1.json` · `data/comic_part2.json` | Part 0 comic 4 panels: picture name, speaker, line |
| `images/comic/` | Comic pictures (`p1_01_room.webp` …). Missing pictures are replaced by that episode's cover |
| `data/sprites.json` | Haru's 7 expressions (216px) + Sia and Moa faces (96px) |
| `tools/experiment.py` | Reproduction code (numpy·Pillow·scikit-learn, seed 4). Running twice gives the same files |
| `tools/sprites.py` | Making pictures from the character pack |
| `tools/page_template_part1.html` · `tools/scenes_part1.js` | Part 1 page frame and scenes |
| `tools/page_template_part2.html` · `tools/scenes_part2.js` | Part 2 page frame and scenes (stamp embossing, difference pillars, Hamming distribution, weight pillars, figure blocks) |
| `tools/comic.js` | Part 0 comic scenes and coordinate room transition (shared by Parts 1·2) |
| `tools/end.js` | Clear event after the last line: pixel confetti, ruler cards flip one by one, next-path button (shared by Parts 1·2) |
| `tools/build_page.py` | Frame + data → `index.html`, `part2/index.html` |

To rebuild (in the top folder of the repository, when `../fruitfly-lab-expressions` is beside it):

```bash
python3 tools/experiment.py     # data/distance_run.json
python3 tools/sprites.py        # data/sprites.json
python3 tools/build_page.py     # index.html, part2/index.html
```

## Nguồn

- Idea: an infographic 'Distance metrics' gathering nine distance metrics (Euclidean, Cosine, Hamming, Manhattan, Minkowski, Chebyshev, Jaccard, Haversine, Sørensen–Dice) on one sheet (notation by @mathemetica). The original figures and numbers were not used; Sia and Moa's coordinates, reviews and cities were newly set and recalculated.
- Pictures: [fruitfly-lab-expressions](https://adminmrobo.github.io/fruitfly-lab-expressions/) character pack. Haru expression E07 explanation, E01 joy, E08 guide, E04 surprise, E09 thinking, E12 cheer, E10 confirm, Sia and Moa E01 joy. The cover is 16-bit pixel art based on the character pack original.

Reon Ahn's Page © 2022 Reon Ahn · CC BY-NC 4.0
