# 채점 카드: 예제 1.3-9B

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

**예제 1.3-9B ｜ [틀 채우기] 틀 1.3-P의 빈칸: 절댓값의 극한 ★★☆ 핵심**

複素数列 $`\{\alpha_n\}`$ が $`\alpha`$ に収束するならば，$`\displaystyle\lim_{n\to\infty}\lvert\alpha_n\rvert=\lvert\alpha\rvert`$ であることを示せ．

(복소수열 $`\{\alpha_n\}`$이 $`\alpha`$에 수렴하면 절댓값의 열이 $`\lvert\alpha\rvert`$에 수렴함을 보여라. 명제 ‘수렴하는 수열의 성질’ (3)의 앞 절반이다.)

다음 틀의 빈칸 ［ア］~［オ］를 채워 답안을 완성하시오.

(i) $`\varepsilon>0`$ を［ア］．

(ii) 仮定より，ある自然数 $`N`$ が存在して，$`n\ge N`$ ならば ［イ］ が成り立つ．

(iii) このとき，$`n\ge N`$ ならば，［ウ］により $`\bigl\lvert\lvert\alpha_n\rvert-\lvert\alpha\rvert\bigr\rvert\le`$ ［エ］ $`<\varepsilon`$ である．

(iv) ［オ］，$`\displaystyle\lim_{n\to\infty}\lvert\alpha_n\rvert=\lvert\alpha\rvert`$ である．

## 지침

보일 것은 실수열 $`\lvert\alpha_n\rvert`$과 실수 $`\lvert\alpha\rvert`$의 거리가 $`\varepsilon`$보다 작아지는 것이다. 두 절댓값의 차를 $`\lvert\alpha_n-\alpha\rvert`$로 누르는 부등식이 ‘앞에서 가져오는 것 (가)’에 있다.

## 해답 · 모범 답안

**[모범 답안 (模範解答)]**

(i) $`\varepsilon>0`$ を任意にとる．

(ii) 仮定より，ある自然数 $`N`$ が存在して，$`n\ge N`$ ならば $`\lvert\alpha_n-\alpha\rvert<\varepsilon`$ が成り立つ．

(iii) このとき，$`n\ge N`$ ならば，三角不等式により $`\bigl\lvert\lvert\alpha_n\rvert-\lvert\alpha\rvert\bigr\rvert\le\lvert\alpha_n-\alpha\rvert<\varepsilon`$ である．

(iv) $`\varepsilon>0`$ は任意であったから，$`\displaystyle\lim_{n\to\infty}\lvert\alpha_n\rvert=\lvert\alpha\rvert`$ である．

［ア］ 任意にとる　［イ］ $`\lvert\alpha_n-\alpha\rvert<\varepsilon`$　［ウ］ 三角不等式　［エ］ $`\lvert\alpha_n-\alpha\rvert`$　［オ］ $`\varepsilon>0`$ は任意であったから

## 채점 기준

읽는 법: `[A1|2점|(i)]` 은 항목 A1, 배점 2점, 모범 답안의 (i) 줄에 해당한다는 뜻이다. `[K: A3 0점]` 은 그 결함이 있으면 항목 A3 을 0점으로 한다는 뜻이다. 「길 B」 등은 모범 답안과 다른 옳은 풀이의 배점이다.

(증명 · 범위 전체)

**허용.** $`\varepsilon`$-$`N`$ 꼴, 삼각부등식 $`\bigl\lvert\lvert z\rvert-\lvert w\rvert\bigr\rvert\le\lvert z-w\rvert`$.

**길 A.** 틀 1.3-P. 합 10.

- [A1|2점|(i)] ‘任意にとる’.
- [A2|3점|(ii)] 가정의 부등식 $`\lvert\alpha_n-\alpha\rvert<\varepsilon`$. 부분: 1점 = ‘$`\alpha_n\to\alpha`$’라고만 적고 부등식이 없음.
- [A3|3점|(iii)] 삼각부등식으로 $`\bigl\lvert\lvert\alpha_n\rvert-\lvert\alpha\rvert\bigr\rvert\le\lvert\alpha_n-\alpha\rvert`$를 얻는다. 부분: 2점 = 부등식은 옳으나 근거 ‘三角不等式’이 없음.
- [A4|2점|(iv)] ‘$`\varepsilon>0`$ は任意であったから’로 맺는다.

**결함.**

- [K: A1 0점] ‘$`\varepsilon>0`$ とおく’로 적음(とおく는 값을 정하는 말이다).

## 쓰는 것 (정의·정리의 이름)

틀 1.3-P, 삼각부등식
