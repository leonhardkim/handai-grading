# 채점 카드: 예제 1.2-15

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

**예제 1.2-15 ｜ [정리·결론 활용: 값 구하기] 절댓값의 범위 ★☆☆ 핵심**

(1) $`\lvert z\rvert=3`$, $`\lvert w\rvert=1`$일 때 $`\lvert z+w\rvert`$가 취할 수 있는 값의 범위를 구하시오. 양 끝의 값이 실제로 취해지는 $`z`$, $`w`$의 예를 드시오.

✎ (2) $`\lvert z\rvert\le1`$일 때 $`\lvert z^3+2z+5\rvert\le8`$임을 보이시오.

(3) $`\lvert z\rvert\le1`$일 때 $`\lvert z^3+2z+5\rvert\ge2`$임을 보이시오.

(4) $`\lvert z-2i\rvert\le1`$일 때 $`\lvert z\rvert`$의 범위를 구하시오.

## 지침

위에서의 평가는 삼각부등식, 아래에서의 평가는 역방향의 삼각부등식 $`\lvert\alpha-\beta\rvert\ge\lvert\alpha\rvert-\lvert\beta\rvert`$를 쓴다. (4)는 $`z=(z-2i)+2i`$로 쓴다.

## 해답 · 모범 답안

(1) $`\lvert z+w\rvert\le\lvert z\rvert+\lvert w\rvert=4`$이고 $`\lvert z+w\rvert=\lvert z-(-w)\rvert\ge\lvert z\rvert-\lvert w\rvert=2`$이다. 범위는 $`2\le\lvert z+w\rvert\le4`$이다. $`z=3`$, $`w=1`$에서 $`4`$, $`z=3`$, $`w=-1`$에서 $`2`$가 된다. $`w=e^{i\theta}`$의 $`\theta`$를 $`0`$에서 $`\pi`$까지 움직이면 $`\lvert3+e^{i\theta}\rvert`$가 $`4`$에서 $`2`$까지 연속으로 변하므로 사이의 값도 모두 취한다.

(2) $`\lvert z^3+2z+5\rvert\le\lvert z^3\rvert+\lvert2z\rvert+\lvert5\rvert=\lvert z\rvert^3+2\lvert z\rvert+5\le1+2+5=8`$.

(3) $`\lvert z^3+2z+5\rvert\ge\lvert5\rvert-\lvert z^3+2z\rvert`$이고 $`\lvert z^3+2z\rvert\le\lvert z\rvert^3+2\lvert z\rvert\le3`$이므로 $`\lvert z^3+2z+5\rvert\ge5-3=2`$.

(4) $`\lvert z\rvert\le\lvert z-2i\rvert+\lvert2i\rvert\le1+2=3`$이고 $`\lvert z\rvert\ge\lvert2i\rvert-\lvert z-2i\rvert\ge2-1=1`$이다. $`z=3i`$에서 $`3`$, $`z=i`$에서 $`1`$이 되므로 범위는 $`1\le\lvert z\rvert\le3`$이다.

**답안에 쓰는 문장.** (2) 三角不等式により，$`\lvert z^3+2z+5\rvert\le\lvert z^3\rvert+\lvert2z\rvert+\lvert5\rvert=\lvert z\rvert^3+2\lvert z\rvert+5`$ である．$`\lvert z\rvert\le1`$ であるから，$`\lvert z\rvert^3+2\lvert z\rvert+5\le1+2+5=8`$ である．よって，$`\lvert z^3+2z+5\rvert\le8`$ である． 새 구절: 「三角不等式により」

## 채점 기준

이 문항에는 따로 정한 채점 기준이 없다. 10점 만점으로 근거, 식, 계산, 결론을 본다.

## 쓰는 것 (정의·정리의 이름)

정리 1.2.G, 명제 1.2.H (ii)(iii), 제1.1장의 사실(절댓값의 곱)
