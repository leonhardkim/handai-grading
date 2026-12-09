# 채점 카드: 예제 1.3-9E

> **쓰는 법.** 이 글 전체를 복사해 Claude 나 ChatGPT 에 붙이고, 내 답안(글이나 사진)을 함께 보내세요.
> GitHub 에서는 글 위쪽의 「Copy raw file」(겹친 네모) 단추로 전체가 복사됩니다. 아래에 해답이 있으니 답안을 다 쓴 뒤에 여세요.

## 채점 지시

너는 오사카대학 수학과 「複素関数論」(복소함수론) 과목의 답안을 채점하는 조교이다. 아래 문항에 대한 내 답안을 채점해 다오.

- 내 답안은 일본어로 쓴 것이다(글 또는 손글씨 사진). 사진이면 먼저 답안을 그대로 옮겨 적고(전사), 읽기 어려운 곳은 추측하지 말고 표시한 뒤 채점한다.
- 소문항 가운데 일부만 보냈으면 보낸 것만 채점한다. ✎ 표시는 일본어 답안 문장까지 쓰는 소문항이라는 뜻이다.
- 모범 답안과 길이 달라도 수학적으로 옳고 근거가 갖추어져 있으면 만점이다. 모범 답안과 글자가 같은지를 보지 않는다.
- 아래에 「채점 기준」이 있으면 그 항목·배점·부분 점수·결함대로 채점한다. 없으면 10점 만점으로, 근거(쓴 정의·정리와 그 가정의 확인), 식, 계산, 결론을 본다.
- 설명은 한국어로 하고, 고쳐 쓴 답안과 모범 답안은 일본어(である体, 구두점 ，．)로 쓴다.

다음 순서로 답한다.

1. **점수표**: 항목별 점수와 합계, 한 줄 총평
2. **줄별 지적**: 내 답안을 한 줄씩 읽고 수학의 오류와 논리의 빈틈을 짚는다(맞는 줄은 맞다고만 적는다)
3. **일본어 표현 점검**: 어색하거나 틀린 표현과 그 고친 꼴
4. **고쳐 쓴 답안**: 내가 택한 길을 살려 고친 일본어 답안
5. **모범 답안**
6. **다음에 연습할 것**: 한두 가지

답안이 함께 오지 않았으면 채점하지 말고 답안을 보내 달라고만 답한다. 수식은 LaTeX 로 적혀 있다.

## 문항

복소함수론 기말 대단원 1 복소수와 복소평면 · 제1.3장 극한 (極限)

**예제 1.3-9E ｜ [백지 쓰기] 곱의 극한 ★★★ 핵심**

複素数列 $`\{\alpha_n\}`$，$`\{\beta_n\}`$ がそれぞれ $`\alpha`$，$`\beta`$ に収束するならば，$`\displaystyle\lim_{n\to\infty}\alpha_n\beta_n=\alpha\beta`$ であることを示せ．ただし，収束する数列が有界であることは用いてよい．

(두 복소수열이 각각 $`\alpha`$, $`\beta`$에 수렴하면 곱의 수열은 $`\alpha\beta`$에 수렴함을 보여라. 수렴하는 수열이 유계라는 것은 써도 된다.)

**방침 칸**

## 지침

보일 것의 모양: 임의의 $`\varepsilon>0`$에 대해 어떤 $`N`$이 있어 $`n\ge N`$이면 $`\lvert\alpha_n\beta_n-\alpha\beta\rvert<\varepsilon`$. 쓸 틀: 틀 1.3-P. 열쇠: $`\alpha_n\beta_n-\alpha\beta=\alpha_n(\beta_n-\beta)+(\alpha_n-\alpha)\beta`$로 나누고, $`\lvert\alpha_n\rvert\le M`$, $`\lvert\beta\rvert\le M`$인 $`M>0`$을 $`\varepsilon`$보다 먼저 잡아 두 가정을 오차 $`\frac{\varepsilon}{2M}`$에 쓴다.

## 해답 · 모범 답안

**[생각의 줄]**

(i) $`\{\alpha_n\}`$은 유계이다. $`\lvert\alpha_n\rvert\le M`$이고 $`\lvert\beta\rvert\le M`$인 $`M>0`$을 잡는다.

(ii) $`\varepsilon`$을 잡는다. 두 가정에서 오차 $`\frac{\varepsilon}{2M}`$의 번호 $`N_1`$, $`N_2`$를 얻고 큰 쪽을 $`N`$으로 둔다.

(iii) $`n\ge N`$이면 $`\lvert\alpha_n\beta_n-\alpha\beta\rvert\le\lvert\alpha_n\rvert\lvert\beta_n-\beta\rvert+\lvert\alpha_n-\alpha\rvert\lvert\beta\rvert<M\cdot\frac{\varepsilon}{2M}+\frac{\varepsilon}{2M}\cdot M=\varepsilon`$이다.

(iv) $`\varepsilon`$은 임의였다.

**[모범 답안 (模範解答)]**

(i) 収束する数列は有界であるから，ある $`M>0`$ が存在して，すべての $`n`$ に対して $`\lvert\alpha_n\rvert\le M`$ が成り立つ．必要ならば $`M`$ を大きくとり直して，$`\lvert\beta\rvert\le M`$ も成り立つとしてよい．

(ii) $`\varepsilon>0`$ を任意にとる．仮定より，ある自然数 $`N_1`$ が存在して，$`n\ge N_1`$ ならば $`\lvert\alpha_n-\alpha\rvert<\dfrac{\varepsilon}{2M}`$ が成り立ち，ある自然数 $`N_2`$ が存在して，$`n\ge N_2`$ ならば $`\lvert\beta_n-\beta\rvert<\dfrac{\varepsilon}{2M}`$ が成り立つ．$`N=\max\{N_1,N_2\}`$ とおく．

(iii) このとき，$`n\ge N`$ ならば，$`\alpha_n\beta_n-\alpha\beta=\alpha_n(\beta_n-\beta)+(\alpha_n-\alpha)\beta`$ と三角不等式により 

```math
\lvert\alpha_n\beta_n-\alpha\beta\rvert\le\lvert\alpha_n\rvert\lvert\beta_n-\beta\rvert+\lvert\alpha_n-\alpha\rvert\lvert\beta\rvert<M\cdot\frac{\varepsilon}{2M}+\frac{\varepsilon}{2M}\cdot M=\varepsilon
```

 である．

(iv) $`\varepsilon>0`$ は任意であったから，$`\displaystyle\lim_{n\to\infty}\alpha_n\beta_n=\alpha\beta`$ である．

## 채점 기준

읽는 법: `[A1|2점|(i)]` 은 항목 A1, 배점 2점, 모범 답안의 (i) 줄에 해당한다는 뜻이다. `[K: A3 0점]` 은 그 결함이 있으면 항목 A3 을 0점으로 한다는 뜻이다. 「길 B」 등은 모범 답안과 다른 옳은 풀이의 배점이다.

(증명 · 범위 전체)

**허용.** $`\varepsilon`$-$`N`$ 꼴, 삼각부등식, $`\lvert zw\rvert=\lvert z\rvert\lvert w\rvert`$, 수렴하는 수열의 유계성.

**금지.** 命題 1.6의 곱의 규칙(보일 것 자체).

**길 A.** 차를 두 항으로 나누고 유계성으로 누른다. 합 10.

- [A1|2점|(i)] $`n`$과 무관한 $`M>0`$으로 $`\lvert\alpha_n\rvert\le M`$ (과 $`\lvert\beta\rvert\le M`$)을 얻는다. 근거는 유계성이다. 부분: 1점 = $`M`$은 있으나 근거가 없음.
- [A2|3점|(ii)] 두 가정에서 $`n`$과 무관한 오차($`\frac{\varepsilon}{2M}`$ 등)의 번호를 얻고 $`N=\max\{N_1,N_2\}`$로 묶는다. 부분: 1점 = 번호를 묶는 문장이 없음.
- [A3|3점|(iii)] $`\alpha_n\beta_n-\alpha\beta=\alpha_n(\beta_n-\beta)+(\alpha_n-\alpha)\beta`$(또는 $`(\alpha_n-\alpha)\beta_n+\alpha(\beta_n-\beta)`$)와 삼각부등식으로 $`<\varepsilon`$을 얻는다. 부분: 2점 = 나눔과 부등식은 옳으나 끝이 $`\varepsilon`$의 상수배로 남음.
- [A4|2점|(iv)] ‘$`\varepsilon>0`$ は任意であったから’로 맺는다.

**길 B.** $`\alpha_n\beta_n-\alpha\beta=(\alpha_n-\alpha)(\beta_n-\beta)+\alpha(\beta_n-\beta)+(\alpha_n-\alpha)\beta`$로 나눈다.

**결함.**

- [K: A2 0점] 오차가 $`n`$에 따라 바뀜($`\frac{\varepsilon}{2\lvert\alpha_n\rvert}`$ 등).
- [K: A2 −1] $`\beta=0`$일 때 정의되지 않는 오차($`\frac{\varepsilon}{2\lvert\beta\rvert}`$)를 씀.
- [K: 상한 6] 맺음에 ‘$`\varepsilon`$ は任意’가 없고 끝의 부등식이 $`n`$에 의존하는 식($`(\lvert\beta_n\rvert+\lvert\alpha\rvert)\varepsilon`$ 등)으로 남음.

## 쓰는 것 (정의·정리의 이름)

틀 1.3-P, 예제 1.3-8A, 예제 1.3-8B
