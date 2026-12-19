# 교육용 4컷 만화 스킬

**언제 쓰나:** 교육용 웹앱의 각 핵심 가치나 규칙을 짧은 이야기(그림 4컷 + 말풍선 대사 + 인물별 음성)로 쉽고 일관되게 만들고 앱에 넣을 때 씁니다.

---

## 1. 이야기 조건

- **약속 연결:** 해당 가치의 약속 3개 가운데 **장면으로 보여 주기 가장 좋은 1개**만 골라 만화로 풀어냅니다.
- **4컷 기승전결:**
  1. **1컷 (평소 상황):** 수업·일상에서 기기나 활동을 자연스럽게 시작하는 장면
  2. **2컷 (어길 뻔함):** 약속을 잊고 흔들리거나 잘못된 행동을 하려는 순간
  3. **3컷 (깨달음/도움):** 스스로 멈춰 깨닫거나, 친구·선생님이 짧고 따뜻하게 알려 주는 장면
  4. **4컷 (약속 실천):** 올바른 행동을 실천하며 뿌듯하게 마무리하는 장면
- **등장인물:** 한 편에 **최대 2명**까지로 제한합니다. (예: `[주인공]` + `[친구]`, 또는 `[주인공]` + `[선생님]`)
- **과장·설교 금지:** 무서운 벌이나 과장된 표정 대신 [학교급] 학생이 교실이나 가정에서 실제로 겪을 법한 잔잔한 장면을 씁니다.

---

## 2. 주인공 외모 고정 규칙

한 장의 4컷 만화뿐 아니라 여러 편이 모두 **같은 주인공**으로 보이도록, 아래 항목을 한 줄 문장으로 확정해 **1~4컷 프롬프트마다 그대로 반복**합니다.

```text
[주인공 외모 한 줄 템플릿]
- 나이/학교급: [예: Korean elementary school student, about 9-10 years old]
- 머리 모양: [예: short dark brown bob hair / neat short black hair]
- 옷차림: [예: plain mustard-yellow sweatshirt over white collar shirt, dark navy pants (중·고등학생은 school uniform)]
- 눈에 띄는 특징: [예: small round clip / light blue backpack strap / round glasses]
```

- 친구·선생님 등 보조 인물도 등장하는 모든 컷에 머리 모양과 옷 색을 똑같이 적습니다.
- 시리즈 전체에서 같은 주인공이 나오므로, 첫 만화에서 정한 영어 외모 문장을 복사해 나머지 모든 편에 그대로 붙여 넣습니다.

---

## 3. 그림체와 배경 기준

### 그림체 (고정 영어 문구)
```text
Korean webtoon style, bold clean black outlines, flat solid colors with no gradients, only one hard-edged shadow shape where needed, simple faces with narrow eyes and minimal nose and mouth lines, plain muted colors
```
- 참고 그림이 있다면 그 그림의 인물·글자는 따라 그리지 말고 **선의 굵기, 색의 채도, 빛의 방향**만 영어 문장으로 풀어 위 그림체 뒤에 덧붙입니다.

### 격자·여백·금지 요소 (필수)
- **단일 2×2 격자 이미지:** `one single square image divided into a 2x2 grid of 4 equal panels, no gaps, no borders, no frames between panels`
- **이미지 안 글자 금지:** `NO text, NO letters, NO numbers, NO speech bubbles, NO captions, NO UI text inside the image`
- **말풍선 여백 확보:** `leave clean open headroom space at the top of every panel for speech bubbles`

### 배경 템플릿 ([학교급]에 맞게 교체)
- **초등학생:** `bright Korean elementary school classroom background, light wooden desks and chairs, green chalkboard, wall clock, simple tablet computer in a thick protective silicone case`
- **중·고등학생:** `Korean middle/high school classroom background, neat desks, chalkboard or smart board, muted lockers in back, tablet or laptop on desk`
- **주제별 확장:** 사이버 예절·가정 활동이면 `simple cozy Korean home study desk`, 도서관·저작권이면 `quiet Korean school library table`처럼 한 줄만 바꿉니다.

---

## 4. 결과 형식 (항상 두 덩어리로 작성)

먼저 **글로만** 아래 두 덩어리를 완성해 확인한 뒤 그림을 생성합니다.

### ① 그림 프롬프트 (영어로, 그대로 복사해 쓸 완성본)
```text
One single square image divided into a clean 2x2 grid of 4 equal panels, edge-to-edge with no gaps, no gutters, and no borders between panels. Korean webtoon style, bold clean black outlines, flat solid colors with no gradients, only one hard-edged shadow shape where needed, simple faces with narrow eyes and minimal nose and mouth lines, plain muted colors. NO text, NO letters, NO numbers, NO speech bubbles, NO captions inside the image. Leave clean open headroom space at the top of every panel for speech bubbles.

Consistent main character in all 4 panels: [영어 주인공 외모 한 줄].
Setting in all 4 panels: [영어 학교급·배경·기기 설명].

Panel 1 (top-left): [영어 주인공 외모 한 줄]. [1컷 행동과 표정].
Panel 2 (top-right): [영어 주인공 외모 한 줄]. [2컷 어길 뻔한 행동과 표정].
Panel 3 (bottom-left): [영어 주인공 외모 한 줄] and [영어 보조 인물 외모]. [3컷 깨달음/도움 행동과 표정].
Panel 4 (bottom-right): [영어 주인공 외모 한 줄]. [4컷 실천 모습과 표정].
```

### ② 컷별 대사 (한국어)
- 1~4컷을 각 한 줄씩, **말하는 사람 역할(또는 가명)** 과 **말풍선 정렬(`left` / `center` / `right`)** 을 함께 적습니다.
- 한 줄은 **20자 안팎**으로 짧고 말하기 자연스럽게 씁니다.

```text
1컷 ([말하는 사람], center): [평소 상황 한 줄, 20자 안팎]
2컷 ([말하는 사람], center): [어길 뻔한 생각 한 줄, 20자 안팎]
3컷 ([말하는 사람], left/right): [깨달음 또는 도움 한 줄, 20자 안팎]
4컷 ([말하는 사람], left/right): [실천 다짐 한 줄, 20자 안팎]
```

---

## 5. 목소리(TTS) 제작 기준

- **인물별 다른 목소리:** 학생 주인공은 또래의 밝고 자연스러운 목소리, 친구는 성별·톤이 구분되는 또래 목소리, 선생님은 따뜻하고 차분한 어른 목소리로 고정 배정합니다.
- **일회성 파일 저장:** 대사는 제작 시점에 **한 번만** Gemini TTS로 생성해 `.wav` 파일(예: `assets/audio/[valueId]_panel_[1..4].wav`)로 저장합니다. 앱이 열릴 때 새로 생성하지 않습니다.
- **파일 형식 확인:** 생성 후 파일 크기가 0이 아니고 `RIFF` WAV 헤더(예: 16-bit PCM, mono, 24000 Hz)인지 확인합니다.
- **무료 한도(`429`) 대응:** 하루 요청 한도에 걸리면 이미 만든 `.wav`는 보존하고, 남은 컷만 경량 TTS 모델로 이어 생성해 모든 컷의 파일명을 맞춥니다.

---

## 6. 앱에 넣는 방식

1. **4장 정사각형 분할:** 2×2 원본 이미지를 틈·테두리 없이 똑같이 4등분해 `assets/comics/[valueId]_panel_{1..4}.png`로 저장합니다. (예: 506×506 px 이상 정사각형 PNG)
2. **한 컷씩 크게 보기:** 스크롤 없이 한 화면 안에 정사각형 1컷만 크게 보여 주고, 다음 컷 그림과 음성은 미리 불러와(preload) 전환 지연을 줄입니다.
3. **코드 말풍선 덧씌우기:** 대사는 그림에 그리지 않고 HTML/CSS 말풍선으로 위쪽 여백에 얹어 얼굴을 가리지 않게 합니다. (`left`/`center`/`right` 정렬)
4. **단순한 진행 표시:** 상단 진행 바만 두고 컷 번호, 컷 설명, 컷 고르기 버튼은 넣지 않습니다. 학생이 건너뛸 수 없게 합니다.
5. **소리 제어와 자동 넘김:**
   - 맨 위에 전체 `[소리 켜짐 / 소리 꺼짐]` 버튼 하나만 둡니다.
   - 소리가 켜져 있으면 컷이 열릴 때 대사 음성이 재생되고, **음성이 끝나면** 다음 컷으로 넘어갑니다.
   - 소리가 꺼져 있거나 음성이 없으면 **6초 뒤** 자동으로 넘어갑니다.
   - 4번째 컷이 끝나면 해당 가치의 **설명 화면**으로 자동 전환합니다.
   - 만화가 없는 가치는 설명 화면부터 시작합니다.
6. **AI 출처 표시:** 만화 바로 아래에 작은 회색 글씨로 `그림·목소리: 생성형 AI로 제작`을 표시합니다.
7. **만화 모아보기:** 모든 편이 완성되면 첫 화면 아래에 `만화 모아보기` 버튼을 추가합니다. 목록에서 골라 바로 재생하되, 학생의 배지·약속 진행 상태에는 아무 영향을 주지 않게 분리합니다.
