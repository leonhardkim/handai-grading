# 채점 카드: 연습 1.2-29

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

**연습 1.2-29**

(증명, 틀 1.2-A) $`t>0`$일 때 복소수 $`\alpha`$, $`\beta`$에 대해 $`\lvert\alpha+\beta\rvert^2\le(1+t)\lvert\alpha\rvert^2+\left(1+\dfrac1t\right)\lvert\beta\rvert^2`$임을 보이시오. 답안은 일본어로 쓴다.

## 해답 · 모범 답안

**[모범 답안 (模範解答)]**

(i) $`\lvert\alpha+\beta\rvert^2=\lvert\alpha\rvert^2+\lvert\beta\rvert^2+2\,\mathrm{Re}(\alpha\overline{\beta})`$ であり，$`\mathrm{Re}(\alpha\overline{\beta})\le\lvert\alpha\overline{\beta}\rvert=\lvert\alpha\rvert\lvert\beta\rvert`$ である．

(ii) $`t>0`$ であるから，$`\left(\sqrt t\,\lvert\alpha\rvert-\dfrac{1}{\sqrt t}\lvert\beta\rvert\right)^2\ge0`$ により $`2\lvert\alpha\rvert\lvert\beta\rvert\le t\lvert\alpha\rvert^2+\dfrac1t\lvert\beta\rvert^2`$ が成り立つ．

(iii) よって，$`\lvert\alpha+\beta\rvert^2\le\lvert\alpha\rvert^2+\lvert\beta\rvert^2+t\lvert\alpha\rvert^2+\dfrac1t\lvert\beta\rvert^2=(1+t)\lvert\alpha\rvert^2+\left(1+\dfrac1t\right)\lvert\beta\rvert^2`$ である．

## 채점 기준

읽는 법: `[A1|2점|(i)]` 은 항목 A1, 배점 2점, 모범 답안의 (i) 줄에 해당한다는 뜻이다. `[K: A3 0점]` 은 그 결함이 있으면 항목 A3 을 0점으로 한다는 뜻이다. 「길 B」 등은 모범 답안과 다른 옳은 풀이의 배점이다.

(증명 · 범위 전체)

**길 A.** 합 10.

- [A1|3점|(i)] 제곱의 전개와 $`\mathrm{Re}(\alpha\overline{\beta})\le\lvert\alpha\rvert\lvert\beta\rvert`$.
- [A2|4점|(ii)] $`2\lvert\alpha\rvert\lvert\beta\rvert\le t\lvert\alpha\rvert^2+\frac1t\lvert\beta\rvert^2`$을 제곱이 $`0`$ 이상이라는 것에서 얻는다. 부분: 2점 = 근거 없이 부등식만 적음.
- [A3|3점|(iii)] 두 부등식을 이어 맺는다.
