# ppt-html-examples

[ppt-html 스킬](https://github.com/Krocean/PPHTML-BD)로 만든 발표 자료 예시 모음입니다. 덱 18개가 zip 하나에 들어 있습니다.

> 이 덱들을 만든 도구는 **[PPHTML-BD](https://github.com/Krocean/PPHTML-BD)** 입니다. HTML 을 PowerPoint 슬라이드 쇼 안에서 그대로 움직이게 합니다. 쓸모 있었다면 그 저장소에 ⭐ 를 눌러 주세요.

**[▶ 브라우저로 바로 보기](https://krocean.github.io/ppt-html-examples/)**: 가상 회사로 만든 예시 덱 5개를 설치 없이 열어 볼 수 있습니다.

## 내려받기

[ppt-html-examples-v1.zip](https://github.com/Krocean/ppt-html-examples/releases/download/v1/ppt-html-examples-v1.zip) (298MB)

다른 판은 [Releases](https://github.com/Krocean/ppt-html-examples/releases)에 있습니다.

## 들어 있는 것

폴더 하나가 덱 하나이고, 폴더마다 다음 파일이 있습니다.

- `이름.pptm`: 발표용 PowerPoint 파일. 슬라이드 쇼를 시작하면 슬라이드가 그 자리에서 움직이는 웹 화면으로 바뀝니다. Windows(PowerPoint 데스크톱 앱, 매크로 허용)와 Mac(Microsoft 365용 PowerPoint for Mac) 모두에서 움직입니다.
- `이름.html`: 같은 내용을 웹 브라우저로 보는 파일. 더블클릭하면 바로 열리고 Mac·휴대폰에서도 됩니다. ←/→ 키로 넘깁니다.
- `design.md`: 그 덱의 디자인 규칙(색, 글꼴, 간격, 움직임). 있는 덱만 들어 있습니다.

덱 목록: SpaceX, Claude, OpenAI Astra, Google Neon, McKinsey, Apple, Tesla, Nike, Netflix, Stripe, NASA, Airbnb, 삼성전자, 현대자동차, 토스, 카카오, 배달의민족, HYBE

## Mac에서 여는 방법

1. `.pptm`을 엽니다. 매크로를 끌지 묻는 창이 나오면 어느 쪽을 골라도 됩니다(Mac에서는 매크로를 쓰지 않습니다).
2. 슬라이드 쇼를 시작합니다.
3. 웹 화면 안을 누른 뒤 다음 장으로 갈 때는 Esc를 누르고 →를 누릅니다(쇼 왼쪽 아래 화살표도 됩니다). 페이지 안의 '다음 장' 단추와 목차는 Mac에서는 장을 넘기지 못하고 이 안내를 띄웁니다.

페이지 안에서 바꾼 값은 쇼 동안만 남습니다. PowerPoint for Mac 16.115에서 확인했습니다.

## Windows에서 여는 방법

인터넷으로 받은 파일은 Windows가 매크로를 막아 둡니다. 이때는 슬라이드가 정지 그림으로만 보입니다.

1. zip을 풀기 전에 zip 파일을 마우스 오른쪽 버튼으로 눌러 [속성]을 엽니다.
2. 아래쪽 '보안' 항목의 [차단 해제]에 체크하고 [확인]을 누른 뒤 압축을 풉니다. 이미 풀었다면 `.pptm` 파일마다 같은 방법으로 [차단 해제]를 합니다.
3. `.pptm`을 열고 노란색 줄이 보이면 [콘텐츠 사용]을 누릅니다.
4. 슬라이드 쇼를 시작합니다(F5).

회사 보안 정책으로 매크로가 전면 차단된 PC에서는 `.html` 파일을 쓰세요. 웹·모바일용 PowerPoint에서는 정지 그림으로만 보이므로 `.html`을 쓰면 됩니다.

### "추가 기능을 설치할 수 없습니다" 같은 메시지가 보일 때

파일이 깨진 것이 아닙니다. 이 `.pptm`에는 Mac과 Microsoft 365용으로 같은 화면이 한 벌 더 들어 있는데(대화형 콘텐츠), 이 기능이 없는 PowerPoint나 추가 기능을 막아 둔 PC에서는 그것을 불러오지 못해 HTML 자리에 추가 기능 메시지가 나옵니다. Windows에서는 이것 없이도 매크로로 움직입니다.

1. 메시지나 설치 창은 닫습니다(취소).
2. 위 순서대로 [차단 해제]를 하고, 파일을 열어 노란색 줄의 [콘텐츠 사용]을 누릅니다.
3. 슬라이드 쇼를 시작합니다(F5). 쇼에서는 매크로가 그 자리에 화면을 띄웁니다. 편집 화면에는 메시지가 남아 있을 수 있습니다.

그래도 움직이지 않으면 같은 폴더의 `.html` 파일을 브라우저로 여세요. 메시지가 나오지 않는 Windows 전용 파일은 [PPHTML-BD](https://github.com/Krocean/PPHTML-BD)의 `python3 scripts/upgrade_pptm.py --no-mac 이름.pptm -o 이름_Windows.pptm`으로 만들 수 있습니다.

## 알림

- 이 덱들은 각 회사·브랜드와 아무 관계가 없는 비공식 디자인 오마주이며, 스킬 사용 예시로 만든 것입니다. 각 회사의 공식 자료가 아닙니다.
- 로고·사진·사이트 코드·전용 글꼴은 쓰지 않았고 화면은 모두 새로 그렸습니다. 회사 이름과 상표는 각 소유자의 것입니다.
- 숫자와 사실은 만든 시점(2026년 11월)의 공개 자료 기준이며 지금과 다를 수 있습니다.
- 권리자의 요청이 있으면 해당 덱을 바로 내립니다. 요청은 이 저장소의 [Issues](https://github.com/Krocean/ppt-html-examples/issues)에 남겨 주세요.
