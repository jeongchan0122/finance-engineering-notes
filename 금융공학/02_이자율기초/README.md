# [금융공학] 2. 이자율 기초 이론

블로그 글: https://blog.naver.com/jungchan0122/224379782172

단리·복리·연속복리, 현재가치와 내부수익률(IRR)을 다룬 글의 자료입니다.

## 파일 구성

| 파일 | 내용 |
|---|---|
| `02_이자율기초.ipynb` | 내부수익률 주요 정리 시각화 |
| `그림/` | 노트북이 그린 그림 |

## 노트북

[02_이자율기초.ipynb](02_%EC%9D%B4%EC%9E%90%EC%9C%A8%EA%B8%B0%EC%B4%88.ipynb) · [Colab에서 열기](https://colab.research.google.com/github/jeongchan0122/finance-engineering-notes/blob/main/%EA%B8%88%EC%9C%B5%EA%B3%B5%ED%95%99/02_%EC%9D%B4%EC%9E%90%EC%9C%A8%EA%B8%B0%EC%B4%88/02_%EC%9D%B4%EC%9E%90%EC%9C%A8%EA%B8%B0%EC%B4%88.ipynb)

| 셀 | 하는 일 |
|---|---|
| 1 | 한글 폰트(나눔고딕) 설치 |
| 2 | f(c) = x₀ + x₁c + … + xₙcⁿ 그래프를 그려 양의 근이 하나뿐임을 확인 → 그림 1 |

## 그림

### 그림 1. 내부수익률 주요 정리 : 양의 근은 하나뿐

<img src="그림/fig01.png" width="620">

첫 현금흐름이 음수(x₀ < 0)이고 나머지가 0 이상이면 f(c)는 c > 0에서 계속 증가합니다. c = 0에서 음수로 시작해 한 번만 0을 지나므로, 양의 근 c(할인계수)가 딱 하나 있고 IRR도 하나로 정해집니다.
