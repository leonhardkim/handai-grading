# 채점 카드: 예제 1.2-17D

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

복소함수론 기말 대단원 1 복소수와 복소평면 · 제1.2장 복소평면 (複素平面)

**예제 1.2-17D ｜ [생각 잇기] 실부, 허부와 절댓값의 비교 (교재 問 1.2-8, 나누어 실음) ★★☆**

次の不等式を確かめよ． 

```math
\lvert\mathrm{Re}\,\alpha\rvert,\ \lvert\mathrm{Im}\,\alpha\rvert\le\lvert\alpha\rvert\le\lvert\mathrm{Re}\,\alpha\rvert+\lvert\mathrm{Im}\,\alpha\rvert
```

(다음 부등식을 확인하여라. 교재 問 1.2-8은 이 부등식과 함께 $`\bigl\lvert\lvert\alpha\rvert-\lvert\beta\rvert\bigr\rvert\le\lvert\alpha-\beta\rvert`$, $`\lvert\alpha_1+\cdots+\alpha_n\rvert\le\lvert\alpha_1\rvert+\cdots+\lvert\alpha_n\rvert`$를 묻는다. 여기에는 첫 부등식만 싣고, 나머지는 예제 1.2-16B와 연습 1.2-30에 실었다.)

아래 생각의 줄을 일본어 답안으로 옮기시오.

> (i) $`\alpha=a+ib`$로 놓는다. 실부는 $`a`$, 허부는 $`b`$, 절댓값의 제곱은 $`a^2+b^2`$이다.
>
> (ii) $`a^2\le a^2+b^2`$이다. 양쪽의 제곱근을 견주면 $`\lvert a\rvert\le\lvert\alpha\rvert`$이다. $`b`$도 같다.
>
> (iii) $`a^2+b^2\le a^2+2\lvert a\rvert\lvert b\rvert+b^2=(\lvert a\rvert+\lvert b\rvert)^2`$이다.
>
> (iv) 양변이 $`0`$ 이상이므로 $`\lvert\alpha\rvert\le\lvert a\rvert+\lvert b\rvert`$이다.

## 지침

(i)은 ‘とおく’로 문자를 들인다. (ii)와 (iv)에서 제곱을 벗길 때 틀 1.2-A의 맺음 줄의 근거를 적는다. $`b`$에 대한 부분은 ‘同様に’로 줄인다.

## 해답 · 모범 답안

**[모범 답안 (模範解答)]**

(i) $`\alpha=a+ib`$（$`a`$，$`b`$ は実数）とおく．$`\mathrm{Re}\,\alpha=a`$，$`\mathrm{Im}\,\alpha=b`$，$`\lvert\alpha\rvert^2=a^2+b^2`$ である．

(ii) $`\lvert a\rvert^2=a^2\le a^2+b^2=\lvert\alpha\rvert^2`$ であり，$`\lvert a\rvert\ge0`$，$`\lvert\alpha\rvert\ge0`$ であるから，$`\lvert a\rvert\le\lvert\alpha\rvert`$ が成り立つ．同様に $`\lvert b\rvert\le\lvert\alpha\rvert`$ が成り立つ．

(iii) $`\lvert\alpha\rvert^2=a^2+b^2\le a^2+2\lvert a\rvert\lvert b\rvert+b^2=(\lvert a\rvert+\lvert b\rvert)^2`$ である．

(iv) $`\lvert\alpha\rvert\ge0`$，$`\lvert a\rvert+\lvert b\rvert\ge0`$ であるから，$`\lvert\alpha\rvert\le\lvert a\rvert+\lvert b\rvert`$ が成り立つ．よって，$`\lvert\mathrm{Re}\,\alpha\rvert,\lvert\mathrm{Im}\,\alpha\rvert\le\lvert\alpha\rvert\le\lvert\mathrm{Re}\,\alpha\rvert+\lvert\mathrm{Im}\,\alpha\rvert`$ である．

## 채점 기준

읽는 법: `[A1|2점|(i)]` 은 항목 A1, 배점 2점, 모범 답안의 (i) 줄에 해당한다는 뜻이다. `[K: A3 0점]` 은 그 결함이 있으면 항목 A3 을 0점으로 한다는 뜻이다. 「길 B」 등은 모범 답안과 다른 옳은 풀이의 배점이다.

(증명 · 범위 전체)

**허용.** 실부, 허부, 절댓값의 정의. $`2\lvert a\rvert\lvert b\rvert\ge0`$.

**금지.** 삼각부등식을 써서 $`\lvert a+ib\rvert\le\lvert a\rvert+\lvert ib\rvert`$로 얻는 것은 길 B로 받는다(금지가 아니다).

**길 A.** 제곱끼리 견준다. 합 10.

- [A1|2점|(i)] $`\alpha=a+ib`$로 문자를 들이고 $`\lvert\alpha\rvert^2=a^2+b^2`$을 적는다. 부분: 1점 = ‘$`a`$，$`b`$ は実数’가 없음.
- [A2|3점|(ii)] $`a^2\le a^2+b^2`$과 양변이 $`0`$ 이상임에서 $`\lvert a\rvert\le\lvert\alpha\rvert`$를 얻고, $`b`$에 대해서도 말한다. 부분: 2점 = $`b`$에 대한 언급이 없음.
- [A3|2점|(iii)] $`a^2+b^2\le(\lvert a\rvert+\lvert b\rvert)^2`$.
- [A4|3점|(iv)] 양변이 $`0`$ 이상임을 적고 $`\lvert\alpha\rvert\le\lvert a\rvert+\lvert b\rvert`$로 맺는다. 부분: 1점 = 근거 없이 결론만 적음.

**결함.**

- [K: A2 −1] $`\lvert a\rvert`$ 대신 $`a\le\lvert\alpha\rvert`$만 보임(절댓값이 빠짐).

## 쓰는 것 (정의·정리의 이름)

틀 1.2-A, 제1.1장의 정의(실부, 허부, 절댓값), 제곱의 비교
