# 담소체 · Damso

담소체는 옛 한글 세로쓰기의 인상을 오늘의 본문으로 옮긴 손진식의 명조 서체입니다. 2013년에 그린 한글에서 출발해, 붓이 종이에 닿을 때의 비스듬한 획머리와 둥글게 맺히는 획 끝을 살렸습니다. 가로로 이어 읽는 문장과 위에서 아래로 읽는 문장을 한 글꼴로 조판할 수 있습니다.

**[담소체 1.000 다운로드](https://github.com/jsiksn/damso-font/releases/download/v1.000/Damso-1.000.zip)** · [릴리스 안내](https://github.com/jsiksn/damso-font/releases/tag/v1.000)

![담소체 1.000으로 쓴 ‘담소를 나누다’. 같은 본문을 왼쪽에는 가로로, 오른쪽에는 세로로 조판한 견본](assets/damso-1.000-specimen.png)

## 한글의 획과 마감

붓을 대는 첫머리, 두 획이 만나는 자리, 둥글게 빠지는 끝에서 담소체의 표정이 드러납니다. 아래 도판은 한글의 열여섯 부위를 확대했습니다. ‘ㅇ’의 옆면과 위아래를 따라가면 둥근 획 안에서도 굵기가 어떻게 달라지는지 볼 수 있습니다.

![한글의 획머리와 획 끝, 꺾임, 접합부, 이응의 굵기 대비를 확대한 컨셉 도판](assets/concept_current_01_hangul.png)

## 한글 곁의 영문과 숫자

한 문장 안에서 한글과 영문, 숫자가 자연스럽게 이어지도록 글자 크기와 기준선, 획의 무게를 맞췄습니다. 아래는 그 관계를 정리한 제작 당시의 컨셉 도판입니다. 맨 위 본문 견본에서는 정식판의 영문과 숫자를 볼 수 있습니다.

![한글과 나란히 놓은 영문 대소문자와 숫자, 글자 높이와 기준선을 보여 주는 컨셉 도판](assets/concept_current_02_latin.png)

## 설치와 웹 사용

1.000은 Regular 한 굵기로, 한글 완성형 2,350자를 포함해 총 2,538자를 지원합니다. 내려받은 ZIP에서 **Damso-Regular.otf**를 열어 설치하면 글꼴 목록에서 **담소체** 또는 **Damso**를 선택할 수 있습니다.

웹에서는 **Damso-Regular.woff2**를 사이트에 올린 뒤 아래처럼 연결하세요. 세로쓰기 영역에서 `vrtr`를 켜면 느낌표와 물음표는 세워지고 영문과 숫자는 옆으로 눕습니다.

```css
@font-face {
  font-family: "Damso";
  src: url("./Damso-Regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
}

.damso {
  font-family: "Damso", serif;
}

.damso.vertical {
  writing-mode: vertical-rl;
  text-orientation: mixed;
  font-feature-settings: "vrtr" 1;
}
```

## 라이선스

Copyright 2013-2026 손진식. 담소체는 SIL Open Font License 1.1로 배포합니다. 예약 글꼴 이름은 **담소체**와 **Damso**입니다. [라이선스 전문](OFL.txt)
