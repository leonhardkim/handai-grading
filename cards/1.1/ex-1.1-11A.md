# 채점 카드: 예제 1.1-11A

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

복소함수론 기말 대단원 1 복소수와 복소평면 · 제1.1장 복소수 (複素数)

**예제 1.1-11A ｜ [정리·결론 활용: 값 구하기] 규칙으로 식을 줄인 뒤 계산하기 ★★☆**

다음 값을 구하시오.

(1) $`\alpha=\dfrac{3+4i}{5}`$일 때 $`\alpha+\dfrac1\alpha`$　　(2) $`\overline{\left(\dfrac{(1+i)^3}{2-i}\right)}`$　　✎ (3) $`\lvert\alpha\rvert=2`$일 때 $`\left\lvert\dfrac{\alpha^3}{\overline{\alpha}}\right\rvert`$　　(4) $`\lvert\alpha\rvert=\lvert\beta\rvert=1`$, $`\alpha\overline{\beta}=\dfrac{1+i\sqrt3}{2}`$일 때 $`\lvert\alpha+\beta\rvert`$와 $`\lvert\alpha-\beta\rvert`$

## 지침

(1)은 $`\lvert\alpha\rvert=1`$을 확인하고 $`\frac1\alpha=\overline{\alpha}`$를 쓴다. (2)는 켤레복소수를 안쪽으로 옮긴 뒤 계산한다. (4)는 명제 ‘합의 절댓값의 제곱’을 쓴다.

## 해답 · 모범 답안

(1) $`\lvert\alpha\rvert=\frac{5}{5}=1`$이므로 (A3)에서 $`\frac1\alpha=\overline{\alpha}`$이다. $`\alpha+\frac1\alpha=\alpha+\overline{\alpha}=2\,\mathrm{Re}\,\alpha=\frac65`$.

(2) (C5)와 (C3)에서 $`\frac{(1-i)^3}{2+i}`$이다. $`(1-i)^3=(1-i)^2(1-i)=-2i(1-i)=-2-2i`$이므로 $`\frac{(-2-2i)(2-i)}{5}=\frac{-4+2i-4i+2i^2}{5}=-\frac65-\frac25i`$.

(3) (A2), (A3), (A4)에서 $`\frac{\lvert\alpha\rvert^3}{\lvert\overline{\alpha}\rvert}=\frac{\lvert\alpha\rvert^3}{\lvert\alpha\rvert}=\lvert\alpha\rvert^2=4`$.

(4) $`\mathrm{Re}(\alpha\overline{\beta})=\frac12`$이다. $`\lvert\alpha+\beta\rvert^2=1+1+2\cdot\frac12=3`$, $`\lvert\alpha-\beta\rvert^2=1+1-2\cdot\frac12=1`$. 절댓값은 $`0`$ 이상이므로 $`\lvert\alpha+\beta\rvert=\sqrt3`$, $`\lvert\alpha-\beta\rvert=1`$.

**답안에 쓰는 문장.** (3) $`\lvert\alpha\rvert=2\ne0`$ であるから $`\alpha\ne0`$ であり，$`\overline{\alpha}\ne0`$ である．絶対値の性質により，$`\left\lvert\dfrac{\alpha^3}{\overline{\alpha}}\right\rvert=\dfrac{\lvert\alpha\rvert^3}{\lvert\overline{\alpha}\rvert}=\dfrac{\lvert\alpha\rvert^3}{\lvert\alpha\rvert}=\lvert\alpha\rvert^2=4`$ である．よって，求める値は $`4`$ である． 새 구절: ‘$`\lvert\alpha\rvert=2\ne0`$ であるから $`\alpha\ne0`$ であり’(나누기 전에 분모가 $`0`$이 아님을 적는다).

## 채점 기준

이 문항에는 따로 정한 채점 기준이 없다. 10점 만점으로 근거, 식, 계산, 결론을 본다.

## 쓰는 것 (정의·정리의 이름)

명제(켤레복소수의 계산 규칙), 명제(절댓값의 성질), 예제 1.1-8
