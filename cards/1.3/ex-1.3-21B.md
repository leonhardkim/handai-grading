# 채점 카드: 예제 1.3-21B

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

**예제 1.3-21B ｜ [계산: 값·범위 구하기] 등비급수의 실부와 허부 (교재 例 1.9) ★★☆**

$`0\le r<1`$, $`\theta`$는 실수이고 $`q=r(\cos\theta+i\sin\theta)`$라 하자.

(1) $`\dfrac{1}{1-q}`$의 실부와 허부를 $`r`$, $`\theta`$로 나타내시오.

(2) (1)에서 $`\displaystyle\sum_{n=0}^\infty r^n\cos n\theta`$와 $`\displaystyle\sum_{n=0}^\infty r^n\sin n\theta`$의 값을 구하시오.

✎ (3) $`\displaystyle\sum_{n=0}^\infty\frac{1}{2^n}\cos\frac{n\pi}{3}`$과 $`\displaystyle\sum_{n=0}^\infty\frac{1}{2^n}\sin\frac{n\pi}{3}`$의 값을 구하시오.

(4) $`\displaystyle\sum_{n=0}^\infty\frac{1}{2^n}\cos\frac{n\pi}{2}`$의 값을 구하고, 처음 몇 항을 직접 더해 확인하시오.

## 지침

(1) 분모와 분자에 $`1-\overline q`$를 곱한다. $`\lvert1-q\rvert^2=(1-r\cos\theta)^2+r^2\sin^2\theta`$를 정리한다. (2) $`q^n=r^n(\cos n\theta+i\sin n\theta)`$이므로 $`\sum q^n`$의 실부의 급수와 허부의 급수가 구하는 급수이다.

## 해답 · 모범 답안

(1) $`1-q=(1-r\cos\theta)-ir\sin\theta`$이고 $`\lvert1-q\rvert^2=1-2r\cos\theta+r^2\cos^2\theta+r^2\sin^2\theta=1-2r\cos\theta+r^2`$이다. 따라서 

```math
\frac{1}{1-q}=\frac{1-\overline q}{\lvert1-q\rvert^2}=\frac{(1-r\cos\theta)+ir\sin\theta}{1-2r\cos\theta+r^2}.
```

(2) $`\lvert q\rvert=r<1`$이므로 $`\sum q^n=\frac{1}{1-q}`$이다. $`q^n=r^n\cos n\theta+ir^n\sin n\theta`$이고, 급수의 수렴은 실부의 급수와 허부의 급수의 수렴과 동치이며 합의 실부와 허부가 각각의 합이다. 따라서 

```math
\sum_{n=0}^\infty r^n\cos n\theta=\frac{1-r\cos\theta}{1-2r\cos\theta+r^2},\qquad\sum_{n=0}^\infty r^n\sin n\theta=\frac{r\sin\theta}{1-2r\cos\theta+r^2}.
```

(3) $`r=\frac12`$, $`\theta=\frac\pi3`$. 분모는 $`1-\frac12+\frac14=\frac34`$. 코사인의 합은 $`\frac{1-\frac14}{\frac34}=1`$, 사인의 합은 $`\frac{\frac{\sqrt3}{4}}{\frac34}=\frac{\sqrt3}{3}`$.

(4) $`r=\frac12`$, $`\theta=\frac\pi2`$. $`\frac{1-0}{1-0+\frac14}=\frac45`$. 직접 더하면 $`\cos\frac{n\pi}{2}`$는 $`1,0,-1,0,1,\dots`$이므로 $`1-\frac14+\frac{1}{16}-\frac{1}{64}+\cdots=\frac{1}{1+\frac14}=\frac45`$이다.

**답안에 쓰는 문장.** (3) $`q=\dfrac12\left(\cos\dfrac\pi3+i\sin\dfrac\pi3\right)=\dfrac{1+\sqrt3\,i}{4}`$ とおく．$`\lvert q\rvert=\dfrac12<1`$ であるから，$`\displaystyle\sum_{n=0}^\infty q^n=\dfrac{1}{1-q}=\dfrac{4}{3-\sqrt3\,i}=1+\dfrac{\sqrt3}{3}i`$ である．ド・モアブルの公式により $`q^n=\dfrac{1}{2^n}\left(\cos\dfrac{n\pi}{3}+i\sin\dfrac{n\pi}{3}\right)`$ であるから，両辺の実部と虚部を比べて，求める値はそれぞれ $`1`$，$`\dfrac{\sqrt3}{3}`$ である． 새 구절: ‘両辺の実部と虚部を比べて’. 루브릭: 계산 기준 ‘판정’.

## 채점 기준

이 문항에는 따로 정한 채점 기준이 없다. 10점 만점으로 근거, 식, 계산, 결론을 본다.

## 쓰는 것 (정의·정리의 이름)

例 1.9, 명제(급수의 합과 상수배), 극형식
