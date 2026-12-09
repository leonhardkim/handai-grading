# 채점 카드: 예제 2.1-26B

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

복소함수론 기말 2.1장 멱급수의 수렴 · 제2.1장 멱급수의 수렴 (ベキ級数の収束)

**예제 2.1-26B ｜ [계산: 값·범위 구하기] 지수에 $`n^2`$이 든 계수와 $`e`$ ★★☆**

次のベキ級数の収束半径を求めよ． (다음 멱급수의 수렴반경을 구하시오.)

✎ (1) $`\displaystyle\sum_{n=1}^\infty\left(1+\frac1n\right)^{n^2}z^n`$　　(2) $`\displaystyle\sum_{n=1}^\infty\left(1-\frac1n\right)^{n^2}z^n`$　　(3) $`\displaystyle\sum_{n=1}^\infty\left(1+\frac2n\right)^{n^2}z^n`$　　(4) $`\displaystyle\sum_{n=1}^\infty\left(\frac{n}{n+1}\right)^{n^2}z^n`$

✎ (5) $`\displaystyle\sum_{n=1}^\infty\left(1-\frac{1}{n^2}\right)^{n^3}z^n`$　　(6) $`\displaystyle\sum_{n=1}^\infty\left(1+\frac1n\right)^{n^2+n}z^n`$　　(7) $`\displaystyle\sum_{n=1}^\infty\left(1-\frac{1}{2n}\right)^{n^2}z^n`$

## 지침

$`n`$제곱근을 취하면 지수 $`n^2`$이 $`n`$으로 바뀐다. 그 뒤 $`\left(1+\frac xn\right)^n\to e^x`$를 쓴다. (5)는 $`n`$제곱근이 $`\left(1-\frac{1}{n^2}\right)^{n^2}`$이 되므로 $`m=n^2`$으로 두어 $`\left(1-\frac1m\right)^m\to e^{-1}`$을 쓴다.

## 해답 · 모범 답안

| | $`\sqrt[n]{\lvert a_n\rvert}`$ | 극한 $`r`$ | $`\rho`$ |
|---|---|---|---|
| (1) | $`\left(1+\frac1n\right)^n`$ | $`e`$ | $`\frac1e`$ |
| (2) | $`\left(1-\frac1n\right)^n`$ | $`e^{-1}`$ | $`e`$ |
| (3) | $`\left(1+\frac2n\right)^n`$ | $`e^2`$ | $`e^{-2}`$ |
| (4) | $`\left(\frac{n}{n+1}\right)^n=\frac{1}{\left(1+\frac1n\right)^n}`$ | $`e^{-1}`$ | $`e`$ |
| (5) | $`\left(1-\frac{1}{n^2}\right)^{n^2}`$ | $`e^{-1}`$ | $`e`$ |
| (6) | $`\left(1+\frac1n\right)^{n+1}=\left(1+\frac1n\right)^n\left(1+\frac1n\right)`$ | $`e\cdot1=e`$ | $`\frac1e`$ |
| (7) | $`\left(1-\frac{1}{2n}\right)^n`$ | $`e^{-1/2}`$ | $`\sqrt e`$ |

(5) $`m=n^2`$으로 두면 $`\sqrt[n]{\lvert a_n\rvert}=\left(1-\frac1m\right)^m`$이다. $`n\to\infty`$일 때 $`m\to\infty`$이고 $`\left(1-\frac1m\right)^m\to e^{-1}`$이므로 $`\sqrt[n]{\lvert a_n\rvert}\to e^{-1}`$이다. (7) $`\left(1+\frac xn\right)^n\to e^x`$에서 $`x=-\frac12`$로 둔다.

**답안에 쓰는 문장.** (1) $`a_n=\left(1+\dfrac1n\right)^{n^2}`$ とおくと，$`\sqrt[n]{\lvert a_n\rvert}=\left(1+\dfrac1n\right)^n\to e`$ $`(n\to\infty)`$ であるから，コーシー・アダマールの公式により，求める収束半径は $`\dfrac1e`$ である． (5) $`a_n=\left(1-\dfrac{1}{n^2}\right)^{n^3}`$ とおくと，$`\sqrt[n]{\lvert a_n\rvert}=\left(1-\dfrac{1}{n^2}\right)^{n^2}`$ である．$`\left(1-\dfrac1m\right)^m\to e^{-1}`$ $`(m\to\infty)`$ であり，$`n\to\infty`$ のとき $`n^2\to\infty`$ であるから，$`\sqrt[n]{\lvert a_n\rvert}\to e^{-1}`$ である．よって，コーシー・アダマールの公式により，求める収束半径は $`e`$ である． 새 구절: 「$`n\to\infty`$ のとき $`n^2\to\infty`$ であるから」 (지수를 $`n^2`$으로 묶어 $`e`$의 극한을 쓴다)

## 채점 기준

이 문항에는 따로 정한 채점 기준이 없다. 10점 만점으로 근거, 식, 계산, 결론을 본다.

## 쓰는 것 (정의·정리의 이름)

定理 2.6, 따름 2.1.4 (1), 자연로그의 밑(제1.3장)
