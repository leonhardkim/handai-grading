# 채점 카드: 예제 1.1-14E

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

**예제 1.1-14E ｜ [백지 쓰기] 분극공식 (연의 1.14 (2)) ★★★ 핵심**

$`z,w\in\mathbb{C}`$ に対して，以下を示せ． 

```math
z\overline{w}=\frac{\lvert z+w\rvert^2-\lvert z-w\rvert^2+i\lvert z+iw\rvert^2-i\lvert z-iw\rvert^2}{4}
```

**방침 칸**

| 보일 것의 모양 | 쓸 틀 | 열쇠가 되는 사실이나 식 |
|---|---|---|
| 　 | 　 | 　 |

## 지침

보일 것의 모양: 우변의 분자가 $`4z\overline{w}`$, 곧 $`4\,\mathrm{Re}(z\overline{w})+4i\,\mathrm{Im}(z\overline{w})`$가 된다. 쓸 틀: 틀 1.1-A. 다만 네 절댓값을 따로 전개하지 않고, $`\lvert\alpha+\beta\rvert^2-\lvert\alpha-\beta\rvert^2=4\,\mathrm{Re}(\alpha\overline{\beta})`$를 먼저 얻어 $`\beta=w`$와 $`\beta=iw`$에 쓴다. 열쇠: $`\overline{iw}=-i\overline{w}`$, 그리고 $`\mathrm{Re}(-i\gamma)=\mathrm{Im}\,\gamma`$.

## 해답 · 모범 답안

**[생각의 줄]**

(i) 예제 1.1-14와 그 $`w`$를 $`-w`$로 바꾼 식을 빼서 $`\lvert\alpha+\beta\rvert^2-\lvert\alpha-\beta\rvert^2=4\,\mathrm{Re}(\alpha\overline{\beta})`$를 얻는다.

(ii) $`\alpha=z`$, $`\beta=w`$를 넣으면 앞의 두 항이 $`4\,\mathrm{Re}(z\overline{w})`$이다.

(iii) $`\alpha=z`$, $`\beta=iw`$를 넣는다. $`\overline{iw}=-i\overline{w}`$이므로 $`4\,\mathrm{Re}(-iz\overline{w})`$가 된다. $`\gamma=p+iq`$이면 $`-i\gamma=q-ip`$이므로 $`\mathrm{Re}(-i\gamma)=\mathrm{Im}\,\gamma`$이다. 뒤의 두 항은 $`i\cdot4\,\mathrm{Im}(z\overline{w})`$이다.

(iv) 분자는 $`4\,\mathrm{Re}(z\overline{w})+4i\,\mathrm{Im}(z\overline{w})=4z\overline{w}`$이다. 보일 등식으로 맺는다.

**[모범 답안 (模範解答)]**

(i) $`\alpha,\beta`$ を複素数とする．絶対値と共役の関係 $`\lvert\alpha\rvert^2=\alpha\overline{\alpha}`$ と共役の計算規則により，$`\lvert\alpha\pm\beta\rvert^2=(\alpha\pm\beta)(\overline{\alpha}\pm\overline{\beta})=\lvert\alpha\rvert^2+\lvert\beta\rvert^2\pm(\alpha\overline{\beta}+\overline{\alpha}\beta)`$（複号同順）である．$`\overline{\alpha}\beta=\overline{\alpha\overline{\beta}}`$ であるから $`\alpha\overline{\beta}+\overline{\alpha}\beta=2\,\mathrm{Re}(\alpha\overline{\beta})`$ であり，辺々引いて $`\lvert\alpha+\beta\rvert^2-\lvert\alpha-\beta\rvert^2=4\,\mathrm{Re}(\alpha\overline{\beta})`$ を得る．

(ii) $`\alpha=z`$，$`\beta=w`$ として，$`\lvert z+w\rvert^2-\lvert z-w\rvert^2=4\,\mathrm{Re}(z\overline{w})`$ である．

(iii) $`\alpha=z`$，$`\beta=iw`$ とすると，$`\overline{iw}=-i\overline{w}`$ であるから，$`\lvert z+iw\rvert^2-\lvert z-iw\rvert^2=4\,\mathrm{Re}(-iz\overline{w})`$ である．複素数 $`\gamma=p+iq`$（$`p,q`$ は実数）に対して $`-i\gamma=q-ip`$ であるから $`\mathrm{Re}(-i\gamma)=\mathrm{Im}\,\gamma`$ であり，$`\lvert z+iw\rvert^2-\lvert z-iw\rvert^2=4\,\mathrm{Im}(z\overline{w})`$ となる．

(iv) よって，右辺の分子は $`4\,\mathrm{Re}(z\overline{w})+4i\,\mathrm{Im}(z\overline{w})=4z\overline{w}`$ に等しく，$`z\overline{w}=\dfrac{\lvert z+w\rvert^2-\lvert z-w\rvert^2+i\lvert z+iw\rvert^2-i\lvert z-iw\rvert^2}{4}`$ が成り立つ．

## 채점 기준

읽는 법: `[A1|2점|(i)]` 은 항목 A1, 배점 2점, 모범 답안의 (i) 줄에 해당한다는 뜻이다. `[K: A3 0점]` 은 그 결함이 있으면 항목 A3 을 0점으로 한다는 뜻이다. 「길 B」 등은 모범 답안과 다른 옳은 풀이의 배점이다.

(증명 · 범위 전체)

**허용.** 켤레복소수의 계산 규칙, $`\lvert\alpha\rvert^2=\alpha\overline{\alpha}`$, 예제 1.1-14의 등식(‘$`\lvert z+w\rvert^2=\lvert z\rvert^2+\lvert w\rvert^2+2\,\mathrm{Re}(z\overline{w})`$’를 식으로 적고 쓰면 (i)의 전개는 생략해도 된다).

**길 A.** 차의 식을 얻어 두 번 쓴다. 합 10.

- [A1|3점|(i)] $`\lvert\alpha+\beta\rvert^2-\lvert\alpha-\beta\rvert^2=4\,\mathrm{Re}(\alpha\overline{\beta})`$. 부분: 2점 = 근거(전개 또는 예제 1.1-14의 등식)가 없음.
- [A2|1점|(ii)] $`\beta=w`$의 경우.
- [A3|4점|(iii)] $`\beta=iw`$의 경우. $`\overline{iw}=-i\overline{w}`$와 $`\mathrm{Re}(-i\gamma)=\mathrm{Im}\,\gamma`$. 부분: 2점 = $`4\,\mathrm{Re}(-iz\overline{w})`$까지만 적음. 3점 = $`\mathrm{Re}(-i\gamma)=\mathrm{Im}\,\gamma`$의 근거가 없음.
- [A4|2점|(iv)] 실부와 허부를 합쳐 $`4z\overline{w}`$로 만들고 맺는다. 부분: 1점 = ‘よって成り立つ’만 적음.

**길 B.** 네 절댓값의 제곱을 각각 전개해 더한다(틀 1.1-A를 네 번). 합 10.

- [B1|6점|-] 네 전개. 부분: 전개 하나에 1.5점.
- [B2|4점|-] 분자를 모아 $`4z\overline{w}`$를 얻는다. 부분: 2점 = $`i\cdot2(-iz\overline{w}+i\overline{z}w)=2(z\overline{w}-\overline{z}w)`$의 계산이 틀림.

**결함.**

- [K: A3 −2] $`\overline{iw}=i\overline{w}`$로 계산함(결과의 부호가 반대가 된다).
- [K: A4 −1] 맺음 문장에 보일 등식이 없음.

## 쓰는 것 (정의·정리의 이름)

틀 1.1-A, 예제 1.1-14, 1.1-14B, 예제 1.1-10 (2), (7)
