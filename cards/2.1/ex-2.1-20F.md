# 채점 카드: 예제 2.1-20F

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

**예제 2.1-20F ｜ [계산: 값·범위 구하기] 매개변수가 든 계수: 이항급수와 초기하급수 (교재 例 2.9, 問 2, 問 3, 강의 노트 03 例 3.4) ★★☆**

복소수 $`\alpha`$와 정수 $`n\ge1`$에 대해 

```math
\binom{\alpha}{n}=\frac{\alpha(\alpha-1)\cdots(\alpha-n+1)}{n!},\qquad(\alpha)_n=\alpha(\alpha+1)\cdots(\alpha+n-1)
```

 로 정하고, $`\binom{\alpha}{0}=1`$, $`(\alpha)_0=1`$로 둔다(교재 式 (2.16), 式 (2.17)). 다음 멱급수의 수렴반경을 매개변수의 값에 따라 구하시오.

✎ (1) $`\displaystyle\sum_{n=0}^\infty\binom{\alpha}{n}z^n`$ $`(\alpha\in\mathbb{C})`$ (교재 式 (2.15), 강의 노트 03 式 (3.13))

(2) $`\displaystyle\sum_{n=1}^\infty n^pz^n`$ ($`p`$는 실수)

(3) $`\displaystyle\sum_{n=0}^\infty\frac{z^n}{1+a^n}`$ $`(a>0)`$

(4) $`\displaystyle\sum_{n=0}^\infty\frac{(\alpha)_n(\beta)_n}{(\gamma)_n\,n!}z^n`$ ($`\alpha,\beta,\gamma\in\mathbb{C}`$, $`\gamma\ne0,-1,-2,\dots`$) (교재 問 2, 초기하급수)

(5) $`\displaystyle\sum_{n=0}^\infty\frac{(\alpha)_n}{(\gamma)_n\,n!}z^n`$ ($`\alpha,\gamma\in\mathbb{C}`$, $`\gamma\ne0,-1,-2,\dots`$) (교재 問 3, 합류형 초기하급수)

## 지침

매개변수가 있으면 먼저 두 가지를 찾는다. 첫째, 계수가 어떤 번호부터 모두 $`0`$이 되는 값이 있는가. 그때 급수는 다항식이고 수렴반경은 $`\infty`$이다. 둘째, 비의 극한이 매개변수의 값에 따라 달라지는가. (1), (4), (5)는 $`a_{n+1}`$을 $`a_n`$으로 나타내면 비가 바로 나온다.

## 해답 · 모범 답안

(1) $`a_n=\binom{\alpha}{n}`$으로 두면 $`a_{n+1}=a_n\cdot\frac{\alpha-n}{n+1}`$이다.

- $`\alpha`$가 $`0`$ 이상의 정수가 아닐 때. 모든 $`n`$에서 $`\alpha-n\ne0`$이므로 $`a_n\ne0`$이고 

```math
\frac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=\frac{n+1}{\lvert\alpha-n\rvert}=\frac{1+\frac1n}{\left\lvert\frac{\alpha}{n}-1\right\rvert}\to1
```

 이다. 따라서 $`\rho=1`$.
- $`\alpha=m`$ ($`m`$은 $`0`$ 이상의 정수)일 때. $`n\ge m+1`$이면 분자에 인수 $`\alpha-m=0`$이 들어 있으므로 $`a_n=0`$이다. 급수는 $`m`$차 다항식이고 $`\rho=\infty`$.

(2) $`\frac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=\left(\frac{n}{n+1}\right)^p\to1^p=1`$. $`p`$의 값과 관계없이 $`\rho=1`$.

(3) $`\frac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=\frac{1+a^{n+1}}{1+a^n}`$.

- $`0<a<1`$이면 $`a^n\to0`$이므로 비는 $`\frac{1+0}{1+0}=1`$에 수렴한다. $`\rho=1`$.
- $`a=1`$이면 비는 언제나 $`1`$이다. $`\rho=1`$.
- $`a>1`$이면 분자와 분모를 $`a^n`$으로 나누어 $`\frac{a^{-n}+a}{a^{-n}+1}\to a`$. $`\rho=a`$.

정리하면 $`\rho=\max\{1,a\}`$이다.

(4) $`a_n=\frac{(\alpha)_n(\beta)_n}{(\gamma)_n\,n!}`$으로 두면 $`(\alpha)_{n+1}=(\alpha)_n(\alpha+n)`$이므로 $`a_{n+1}=a_n\cdot\frac{(\alpha+n)(\beta+n)}{(\gamma+n)(n+1)}`$이다. 가정 $`\gamma\ne0,-1,-2,\dots`$에 의해 분모 $`(\gamma)_n`$은 $`0`$이 아니다.

- $`\alpha`$와 $`\beta`$가 모두 $`0`$ 이하의 정수가 아닐 때. 모든 $`n`$에서 $`a_n\ne0`$이고 

```math
\frac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=\frac{\lvert\gamma+n\rvert(n+1)}{\lvert\alpha+n\rvert\lvert\beta+n\rvert}=\frac{\left\lvert\frac{\gamma}{n}+1\right\rvert\left(1+\frac1n\right)}{\left\lvert\frac{\alpha}{n}+1\right\rvert\left\lvert\frac{\beta}{n}+1\right\rvert}\to1
```

 이다. $`\rho=1`$.
- $`\alpha`$ 또는 $`\beta`$가 $`0`$ 이하의 정수 $`-m`$일 때. $`n\ge m+1`$이면 $`(\alpha)_n`$ 또는 $`(\beta)_n`$에 인수 $`0`$이 들어 있으므로 $`a_n=0`$이다. 급수는 다항식이고 $`\rho=\infty`$.

(5) $`a_{n+1}=a_n\cdot\frac{\alpha+n}{(\gamma+n)(n+1)}`$이다.

- $`\alpha`$가 $`0`$ 이하의 정수가 아닐 때. $`\frac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=\frac{\lvert\gamma+n\rvert(n+1)}{\lvert\alpha+n\rvert}=(n+1)\cdot\frac{\left\lvert\frac{\gamma}{n}+1\right\rvert}{\left\lvert\frac{\alpha}{n}+1\right\rvert}\to\infty`$. $`\rho=\infty`$.
- $`\alpha`$가 $`0`$ 이하의 정수일 때. 급수는 다항식이고 $`\rho=\infty`$.

어느 경우에도 $`\rho=\infty`$이다.

**답안에 쓰는 문장.** (1) $`a_n=\dbinom{\alpha}{n}`$ とおく．$`\alpha`$ が $`0`$ 以上の整数でないとき，すべての $`n`$ に対して $`a_n\ne0`$ であり，$`\dfrac{\lvert a_n\rvert}{\lvert a_{n+1}\rvert}=\dfrac{n+1}{\lvert\alpha-n\rvert}\to1`$ $`(n\to\infty)`$ であるから，係数比判定法により収束半径は $`1`$ である．$`\alpha`$ が $`0`$ 以上の整数 $`m`$ のとき，$`n\ge m+1`$ ならば $`a_n=0`$ であるから，この級数は多項式であり，収束半径は $`\infty`$ である． 새 구절: 「$`\alpha`$ が $`0`$ 以上の整数でないとき，…．$`\alpha`$ が $`0`$ 以上の整数 $`m`$ のとき，…」 (매개변수의 값으로 경우를 나누는 꼴), 「この級数は多項式であり」

## 채점 기준

이 문항에는 따로 정한 채점 기준이 없다. 10점 만점으로 근거, 식, 계산, 결론을 본다.

## 쓰는 것 (정의·정리의 이름)

定理 2.5, 예(다항식)(2.1.1절), 극한의 계산(제1.3장)
