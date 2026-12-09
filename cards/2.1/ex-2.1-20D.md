# 채점 카드: 예제 2.1-20D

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

**예제 2.1-20D ｜ [계산: 값·범위 구하기] $`\frac{n!}{n^n}`$ 꼴의 계수와 $`e`$ (연의 2.1 (2)) ★★☆ 핵심**

次のべき級数の収束半径を求めよ． (다음 멱급수의 수렴반경을 구하시오.)

✎ (1) $`\displaystyle\sum_{n=1}^\infty\frac{n!}{n^n}z^n`$ (연의 2.1 (2))　　(2) $`\displaystyle\sum_{n=1}^\infty\frac{n^n}{n!}z^n`$　　✎ (3) $`\displaystyle\sum_{n=1}^\infty\frac{n!}{(2n)^n}z^n`$

(4) $`\displaystyle\sum_{n=1}^\infty\frac{(n!)^2}{n^{2n}}z^n`$　　(5) $`\displaystyle\sum_{n=1}^\infty\frac{(2n)!}{n^{2n}}z^n`$　　(6) $`\displaystyle\sum_{n=1}^\infty\frac{(2n)!}{n!\,n^n}z^n`$

## 지침

비를 만들어 계승을 약분하면 $`\frac{(n+1)^n}{n^n}=\left(1+\frac1n\right)^n`$이 남는다. 이 수열은 $`e`$에 수렴한다. 약분할 때 $`(n+1)^{n+1}=(n+1)\cdot(n+1)^n`$으로 나눈다.

## 해답 · 모범 답안

(1) $`a_n=\frac{n!}{n^n}`$. 

```math
\frac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=\frac{n!}{n^n}\cdot\frac{(n+1)^{n+1}}{(n+1)!}=\frac{(n+1)^{n+1}}{(n+1)\,n^n}=\frac{(n+1)^n}{n^n}=\left(1+\frac1n\right)^n\to e.
```

 따라서 $`\rho=e`$이다.

(2) (1)의 계수의 역수이므로 비도 역수이다. $`\frac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=\frac{1}{\left(1+\frac1n\right)^n}\to\frac1e`$. $`\rho=\frac1e`$.

(3) $`\frac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=\frac{n!}{(2n)^n}\cdot\frac{(2n+2)^{n+1}}{(n+1)!}=\frac{(2n+2)^{n+1}}{(n+1)(2n)^n}=2\cdot\frac{(2n+2)^n}{(2n)^n}=2\left(1+\frac1n\right)^n\to2e`$. $`\rho=2e`$.

(4) $`\frac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=\frac{(n!)^2}{n^{2n}}\cdot\frac{(n+1)^{2n+2}}{((n+1)!)^2}=\frac{(n+1)^{2n}}{n^{2n}}=\left(\left(1+\frac1n\right)^n\right)^2\to e^2`$. $`\rho=e^2`$.

(5) $`\frac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=\frac{(2n)!}{n^{2n}}\cdot\frac{(n+1)^{2n+2}}{(2n+2)!}=\left(1+\frac1n\right)^{2n}\cdot\frac{(n+1)^2}{(2n+2)(2n+1)}\to e^2\cdot\frac14`$. $`\rho=\frac{e^2}{4}`$.

(6) $`\frac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=\frac{(2n)!}{n!\,n^n}\cdot\frac{(n+1)!\,(n+1)^{n+1}}{(2n+2)!}=\left(1+\frac1n\right)^n\cdot\frac{(n+1)^2}{(2n+2)(2n+1)}\to\frac e4`$. $`\rho=\frac e4`$.

**답안에 쓰는 문장.** (1) $`a_n=\dfrac{n!}{n^n}`$ とおくと，$`\dfrac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=\dfrac{(n+1)^n}{n^n}=\left(1+\dfrac1n\right)^n\to e`$ $`(n\to\infty)`$ であるから，係数比判定法により，求める収束半径は $`e`$ である． (3) $`a_n=\dfrac{n!}{(2n)^n}`$ とおくと，$`\dfrac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=2\left(1+\dfrac1n\right)^n`$ であり，$`\left(1+\dfrac1n\right)^n\to e`$ $`(n\to\infty)`$ であるから，$`\dfrac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}\to2e`$ である．よって，係数比判定法により，求める収束半径は $`2e`$ である． 새 구절: 「$`\left(1+\dfrac1n\right)^n\to e`$ であるから」 (약분한 뒤에 쓰는 극한을 밝힌다)

## 채점 기준

이 문항에는 따로 정한 채점 기준이 없다. 10점 만점으로 근거, 식, 계산, 결론을 본다.

## 쓰는 것 (정의·정리의 이름)

定理 2.5, 자연로그의 밑(제1.3장)
