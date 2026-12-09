# 채점 카드: 연습 1.3-9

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

**연습 1.3-9**

(증명, 틀 1.3-P) 複素数列 $`\{\beta_n\}`$ が $`\beta\ne0`$ に収束するとする．(1) ある自然数 $`N_0`$ が存在して，$`n\ge N_0`$ ならば $`\lvert\beta_n\rvert>\dfrac{\lvert\beta\rvert}{2}`$ が成り立つことを示せ．(2) $`\displaystyle\lim_{n\to\infty}\frac{1}{\beta_n}=\frac1\beta`$ であることを示せ．

($`\beta_n\to\beta\ne0`$일 때 (1) 어떤 번호부터 $`\lvert\beta_n\rvert>\frac{\lvert\beta\rvert}{2}`$임을, (2) $`\frac{1}{\beta_n}\to\frac1\beta`$임을 보여라.)

## 해답 · 모범 답안

모범 답안.

**[모범 답안 (模範解答)]**

(1) $`\beta\ne0`$ であるから $`\dfrac{\lvert\beta\rvert}{2}>0`$ である．仮定より，ある自然数 $`N_0`$ が存在して，$`n\ge N_0`$ ならば $`\lvert\beta_n-\beta\rvert<\dfrac{\lvert\beta\rvert}{2}`$ が成り立つ．このとき，$`n\ge N_0`$ ならば，三角不等式により $`\lvert\beta_n\rvert\ge\lvert\beta\rvert-\lvert\beta_n-\beta\rvert>\lvert\beta\rvert-\dfrac{\lvert\beta\rvert}{2}=\dfrac{\lvert\beta\rvert}{2}`$ である．

(2) (i) $`\varepsilon>0`$ を任意にとる．

(ii) 仮定より，ある自然数 $`N_1`$ が存在して，$`n\ge N_1`$ ならば $`\lvert\beta_n-\beta\rvert<\dfrac{\lvert\beta\rvert^2}{2}\varepsilon`$ が成り立つ．$`N=\max\{N_0,N_1\}`$ とおく．

(iii) このとき，$`n\ge N`$ ならば，$`\lvert\beta_n\rvert>\dfrac{\lvert\beta\rvert}{2}`$ であるから $`\left\lvert\dfrac{1}{\beta_n}-\dfrac1\beta\right\rvert=\dfrac{\lvert\beta-\beta_n\rvert}{\lvert\beta_n\rvert\lvert\beta\rvert}<\dfrac{2}{\lvert\beta\rvert^2}\lvert\beta_n-\beta\rvert<\varepsilon`$ である．

(iv) $`\varepsilon>0`$ は任意であったから，$`\displaystyle\lim_{n\to\infty}\frac{1}{\beta_n}=\frac1\beta`$ である．

## 채점 기준

읽는 법: `[A1|2점|(i)]` 은 항목 A1, 배점 2점, 모범 답안의 (i) 줄에 해당한다는 뜻이다. `[K: A3 0점]` 은 그 결함이 있으면 항목 A3 을 0점으로 한다는 뜻이다. 「길 B」 등은 모범 답안과 다른 옳은 풀이의 배점이다.

(증명 · 범위 전체)

**길 A.** 분모를 아래에서 누른 뒤 틀 1.3-P. 합 10.

- [A1|3점|(1)] 가정을 오차 $`\frac{\lvert\beta\rvert}{2}`$에 쓰고 삼각부등식으로 $`\lvert\beta_n\rvert>\frac{\lvert\beta\rvert}{2}`$를 얻는다. 부분: 1점 = 오차는 옳으나 삼각부등식의 방향이 틀림.
- [A2|3점|(2)(ii)] $`n`$과 무관한 오차의 번호 $`N_1`$을 얻고 $`N_0`$과 $`\max`$로 묶는다. 부분: 1점 = $`N_0`$과 묶지 않음.
- [A3|3점|(2)(iii)] $`\left\lvert\frac{1}{\beta_n}-\frac1\beta\right\rvert=\frac{\lvert\beta_n-\beta\rvert}{\lvert\beta_n\rvert\lvert\beta\rvert}`$와 (1)로 $`<\varepsilon`$을 얻는다. 부분: 2점 = 끝이 $`\varepsilon`$의 상수배로 남음.
- [A4|1점|(2)(iv)] ‘$`\varepsilon>0`$ は任意であったから’로 맺는다.

**결함.**

- [K: A3 0점] $`\frac{1}{\lvert\beta_n\rvert}`$을 누르지 않고 $`n`$에 의존하는 오차를 씀.
