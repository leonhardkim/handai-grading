# 채점 카드: 예제 1.2-20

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

**예제 1.2-20 ｜ [계산: 집합 구하기] 아폴로니우스의 원 (교재 演習問題 1.1, 연의 1.6) ★★☆ 핵심**

✎ (1) $`2\lvert z\rvert=\lvert z-3\rvert`$를 만족하는 점 $`z`$ 전체는 어떤 도형인가.

(2) 定数 $`\alpha\ne\beta\in\mathbb{C}`$ と $`k>0`$ に対して，集合 $`\{z\in\mathbb{C}\mid k\lvert z-\alpha\rvert=\lvert z-\beta\rvert\}`$ は複素平面内でどのような図形を描くか述べよ． (연의 1.6. 상수 $`\alpha\ne\beta`$와 $`k>0`$에 대해 이 집합이 복소평면에서 어떤 도형인지 말하여라.)

교재 演習問題 1.1도 같은 물음이다: 相異なる複素数 $`\alpha`$，$`\beta`$ からの距離の比が一定値 $`k`$，すなわち $`k\lvert z-\alpha\rvert=\lvert z-\beta\rvert`$ となる点 $`z`$ の全体はどのような図形を表すか． (교재에는 $`k>0`$이 적혀 있지 않다. $`k>0`$으로 읽는다.)

## 지침

양변이 $`0`$ 이상이므로 제곱한 식과 동치이다. 제곱을 $`\gamma\overline{\gamma}`$로 전개해 정리 1.2.I의 꼴로 정리한다. $`z\overline{z}`$의 계수 $`k^2-1`$이 $`0`$인지 아닌지로 경우를 나눈다.

## 해답 · 모범 답안

(1) 양변을 제곱하면 $`4z\overline{z}=(z-3)(\overline{z}-3)=z\overline{z}-3z-3\overline{z}+9`$, 곧 $`z\overline{z}+z+\overline{z}-3=0`$이다. $`(z+1)(\overline{z}+1)=4`$이므로 $`\lvert z+1\rvert=2`$. 중심 $`-1`$, 반지름 $`2`$인 원주이다.

(2) $`k\lvert z-\alpha\rvert=\lvert z-\beta\rvert`$는 $`k^2(z-\alpha)(\overline{z}-\overline{\alpha})=(z-\beta)(\overline{z}-\overline{\beta})`$와 동치이다. 전개해서 정리하면 

```math
(k^2-1)z\overline{z}-(k^2\overline{\alpha}-\overline{\beta})z-(k^2\alpha-\beta)\overline{z}+k^2\lvert\alpha\rvert^2-\lvert\beta\rvert^2=0.
```

 이것은 정리 1.2.I의 꼴이고, $`z\overline{z}`$의 계수는 $`k^2-1`$, $`\overline{z}`$의 계수는 $`-(k^2\alpha-\beta)`$이다.

$`k=1`$인 경우: $`z\overline{z}`$의 계수가 $`0`$이고 $`\overline{z}`$의 계수 $`-(\alpha-\beta)\ne0`$이므로 직선이다. 조건은 $`\lvert z-\alpha\rvert=\lvert z-\beta\rvert`$이므로 $`\alpha`$와 $`\beta`$를 잇는 선분의 수직이등분선이다.

$`k\ne1`$인 경우: 중심은 $`\gamma=\dfrac{k^2\alpha-\beta}{k^2-1}`$이다. 반지름의 제곱은 

```math
\lvert\gamma\rvert^2-\frac{k^2\lvert\alpha\rvert^2-\lvert\beta\rvert^2}{k^2-1}=\frac{\lvert k^2\alpha-\beta\rvert^2-(k^2-1)(k^2\lvert\alpha\rvert^2-\lvert\beta\rvert^2)}{(k^2-1)^2}=\frac{k^2\lvert\alpha-\beta\rvert^2}{(k^2-1)^2}
```

 이고 양수이다. 따라서 중심 $`\dfrac{k^2\alpha-\beta}{k^2-1}`$, 반지름 $`\dfrac{k\lvert\alpha-\beta\rvert}{\lvert k^2-1\rvert}`$인 원주이다.

분자의 계산: $`\lvert k^2\alpha-\beta\rvert^2=k^4\lvert\alpha\rvert^2-2k^2\,\mathrm{Re}(\alpha\overline{\beta})+\lvert\beta\rvert^2`$에서 $`k^4\lvert\alpha\rvert^2-k^2\lvert\beta\rvert^2-k^2\lvert\alpha\rvert^2+\lvert\beta\rvert^2`$을 빼면 $`k^2\bigl(\lvert\alpha\rvert^2+\lvert\beta\rvert^2-2\,\mathrm{Re}(\alpha\overline{\beta})\bigr)=k^2\lvert\alpha-\beta\rvert^2`$.

**답안에 쓰는 문장.** (1) 両辺はともに $`0`$ 以上であるから，$`2\lvert z\rvert=\lvert z-3\rvert`$ は $`4z\overline{z}=(z-3)(\overline{z}-3)`$ と同値である．整理すると $`z\overline{z}+z+\overline{z}-3=0`$，すなわち $`\lvert z+1\rvert^2=4`$ となるから，$`\lvert z+1\rvert=2`$ である．よって，求める図形は中心 $`-1`$，半径 $`2`$ の円周である． 새 구절: 「両辺はともに $`0`$ 以上であるから，…は…と同値である」, 「整理すると…となるから」

## 채점 기준

이 문항에는 따로 정한 채점 기준이 없다. 10점 만점으로 근거, 식, 계산, 결론을 본다.

## 쓰는 것 (정의·정리의 이름)

정리 1.2.I, 예제 1.2-19A, 예제 1.2-14A
