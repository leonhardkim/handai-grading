# 채점 카드: 예제 1.1-16

> **쓰는 법.** 이 글 전체를 복사해 Claude 나 ChatGPT 에 붙이고, 내 답안(글이나 사진)을 함께 보내세요.
> GitHub 에서는 글 위쪽의 「Copy raw file」(겹친 네모) 단추로 전체가 복사됩니다. 아래에 해답이 있으니 답안을 다 쓴 뒤에 여세요.

## 채점 지시

너는 오사카대학 수학과 「複素関数論」(복소함수론) 과목의 답안을 채점하는 조교이다. 아래 문항에 대한 내 답안을 채점해 다오.

- 내 답안은 일본어로 쓴 것이다(글 또는 손글씨 사진). 사진이면 먼저 답안을 그대로 옮겨 적고(전사), 읽기 어려운 곳은 추측하지 말고 표시한 뒤 채점한다.
- 소문항 가운데 일부만 보냈으면 보낸 것만 채점한다. ✎ 표시는 일본어 답안 문장까지 쓰는 소문항이라는 뜻이다.
- 모범 답안과 길이 달라도 수학적으로 옳고 근거가 갖추어져 있으면 만점이다. 모범 답안과 글자가 같은지를 보지 않는다.
- 아래에 「채점 기준」이 있으면 그 항목·배점·부분 점수·결함대로 채점한다. 없으면 10점 만점으로, 근거(쓴 정의·정리와 그 가정의 확인), 식, 계산, 결론을 본다.
- 설명은 한국어로 하고, 고쳐 쓴 답안과 모범 답안은 일본어(である体, 구두점 ，．)로 쓴다.
- 정의와 정리는 아래 「맥락」 절의 진술과 표기를 기준으로 본다(우선순위: 수업 자료 > 교재 > 그 밖). 다른 책의 정의나 다른 차례를 기준으로 감점하거나 고치지 않는다.
- 모범 답안, 고쳐 쓴 답안, 설명에 「아직 배우지 않은 것」을 쓰지 않는다. 내 답안이 그것을 썼으면 틀렸다고만 하지 말고 순환 논법이나 선행 위반(아직 증명하지 않은 것을 썼다)으로 지적하고, 「여기까지 배운 것」만으로 쓰는 길을 보인다.

다음 순서로 답한다.

1. **점수표**: 항목별 점수와 합계, 한 줄 총평
2. **줄별 지적**: 내 답안을 한 줄씩 읽고 수학의 오류와 논리의 빈틈을 짚는다(맞는 줄은 맞다고만 적는다)
3. **일본어 표현 점검**: 어색하거나 틀린 표현과 그 고친 꼴
4. **고쳐 쓴 답안**: 내가 택한 길을 살려 고친 일본어 답안
5. **모범 답안**
6. **다음에 연습할 것**: 한두 가지

답안이 함께 오지 않았으면 채점하지 말고 답안을 보내 달라고만 답한다. 수식은 LaTeX 로 적혀 있다.

## 맥락 (수업·교재 기준)

이 절이 채점의 기준이다. 정의와 정리의 진술·표기·번호는 아래에 적힌 것(수업 자료와 교재 神保道夫『複素関数入門』의 것)을 따른다. 같은 정리라도 책마다 표현과 차례가 다르므로 다른 책의 진술이나 차례로 판단하지 않는다.

**자리.** 복소함수론 기말 대단원 1 복소수와 복소평면 · 제1.1장 복소수 (複素数) · 1.1.2 켤레복소수와 절댓값의 계산 규칙 · 「답안 쓰기: 틀 1.1-B (조건을 식으로 바꾸어 동치로 잇는다)」

### 이 문항이 쓰는 정의·정리

해답·지침·검토가 번호나 이름으로 인용한 것이다. 진술은 문제지의 것이고 「교재의 원문」「강의 노트의 원문」이 붙어 있으면 그것이 원문이다.

**명제 (절댓값의 성질 絶対値の性質)** 복소수 $`\alpha,\beta`$에 대해 다음이 성립한다(교재 §1.1 본문의 식. (A4)와 (A3)의 둘째 식은 교재에 없는 진술이다).

(A1) $`\lvert\alpha\rvert^2=\alpha\overline{\alpha}`$

(A2) $`\lvert\alpha\beta\rvert=\lvert\alpha\rvert\lvert\beta\rvert`$

(A3) $`\alpha\ne0`$이면 $`\dfrac1\alpha=\dfrac{\overline{\alpha}}{\lvert\alpha\rvert^2}`$이다. $`\beta\ne0`$이면 $`\left\lvert\dfrac{\alpha}{\beta}\right\rvert=\dfrac{\lvert\alpha\rvert}{\lvert\beta\rvert}`$이다.

(A4) $`\lvert\overline{\alpha}\rvert=\lvert\alpha\rvert=\lvert-\alpha\rvert`$

### 이 절에서 여기까지 나온 정의·정리 (진술)

**명제 (켤레복소수의 계산 규칙 共役の計算規則)** 복소수 $`\alpha,\beta`$에 대해 다음이 성립한다(교재 §1.1 본문의 식. (C5)는 교재에 없는 진술이다).

(C1) $`\overline{\overline{\alpha}}=\alpha`$

(C2) $`\overline{\alpha+\beta}=\overline{\alpha}+\overline{\beta}`$, $`\overline{\alpha-\beta}=\overline{\alpha}-\overline{\beta}`$

(C3) $`\overline{\alpha\beta}=\overline{\alpha}\,\overline{\beta}`$

(C4) $`\mathrm{Re}\,\alpha=\dfrac{\alpha+\overline{\alpha}}{2}`$, $`\mathrm{Im}\,\alpha=\dfrac{\alpha-\overline{\alpha}}{2i}`$

(C5) $`\beta\ne0`$이면 $`\overline{\beta}\ne0`$이고 $`\overline{\left(\dfrac{\alpha}{\beta}\right)}=\dfrac{\overline{\alpha}}{\overline{\beta}}`$

**명제 (합의 절댓값의 제곱)** 복소수 $`\alpha,\beta`$에 대해 

```math
\lvert\alpha+\beta\rvert^2=\lvert\alpha\rvert^2+\lvert\beta\rvert^2+2\,\mathrm{Re}(\alpha\overline{\beta}),\qquad\lvert\alpha-\beta\rvert^2=\lvert\alpha\rvert^2+\lvert\beta\rvert^2-2\,\mathrm{Re}(\alpha\overline{\beta})
```

 이다(연의 1.3 (1). 교재에는 없는 진술이다).

**주** (1) (C3)에서 $`\beta`$가 실수 $`t`$이면 $`\overline{t\alpha}=t\overline{\alpha}`$이다. $`t`$가 실수가 아니면 이 식은 성립하지 않는다. (2) (C3)을 되풀이하면 자연수 $`n`$에 대해 $`\overline{\alpha^n}=(\overline{\alpha})^n`$이고, (A2)를 되풀이하면 $`\lvert\alpha^n\rvert=\lvert\alpha\rvert^n`$이다. (3) $`\lvert\alpha+\beta\rvert=\lvert\alpha\rvert+\lvert\beta\rvert`$는 일반적으로 성립하지 않는다. 부등식 $`\lvert\alpha+\beta\rvert\le\lvert\alpha\rvert+\lvert\beta\rvert`$는 제1.2장에서 다룬다(정리 1.2.G). 이 장에서는 쓰지 않는다. (4) $`\mathrm{Re}(\alpha\overline{\beta})=\mathrm{Re}(\overline{\alpha}\beta)`$이다. $`\overline{\alpha}\beta`$는 $`\alpha\overline{\beta}`$의 켤레복소수이고, 켤레복소수끼리는 실부가 같기 때문이다.

**예** 표준 예에서 $`\alpha_0\overline{\beta_0}=-5+10i`$이므로 $`\mathrm{Re}(\alpha_0\overline{\beta_0})=-5`$이다. $`\lvert\alpha_0+\beta_0\rvert^2=25+5-10=20`$, $`\lvert\alpha_0-\beta_0\rvert^2=25+5+10=40`$이고, 실제로 $`\alpha_0+\beta_0=4+2i`$, $`\alpha_0-\beta_0=2+6i`$의 절댓값의 제곱은 $`20`$, $`40`$이다.

### 여기까지 배운 것 (써도 된다)

이 장보다 앞 장의 결과(맥락 표가 없는 장은 이름을 적지 못했다)와, 「쓰는 것」에 (제○장)으로 적힌 앞 장의 사실.

- 1.1.1 복소수, 켤레복소수, 절댓값: 정의 (복소수 複素数); 정의 (합과 곱); 정의 (실부 実部, 허부 虚部); 정의 (허수 虚数, 순허수 純虚数); 정의 (켤레복소수 複素共役); 정의 (절댓값 絶対値); 정의 (역수 逆数, 몫)

- 이 절(1.1.2) 가운데 여기까지: 명제 (켤레복소수의 계산 규칙 共役の計算規則); 명제 (절댓값의 성질 絶対値の性質); 명제 (합의 절댓값의 제곱)

이 밖에 실수의 성질과 수열·급수의 기본 사실(카드 끝의 「쓰는 것」에 이름이 적힌 것)은 써도 된다. 다만 이 문항이 어떤 결과 자체를 증명하라는 것이면, 그 결과와 그 결과에서 나오는 것은 쓸 수 없다(순환).

### 아직 배우지 않은 것 (쓰면 안 된다)

- 1.1.3 복소수체와 대수학의 기본정리: 정의 (체 体); 명제 (복소수체 複素数体); 명제 (행렬에 의한 복소수체의 구성, 교재 囲み記事, 연의 1.1); 定理 1.1 (대수학의 기본정리 代数学の基本定理); 명제 (실수 계수 방정식의 근, 교재 問 3)

- 제1.2장 복소평면 (複素平面): 1.2.1 복소평면, 1.2.2 극형식, 1.2.3 거리와 삼각부등식, 1.2.4 원과 직선, 1.2.5 $`\mathbb{R}`$-선형 사상과 $`\mathbb{C}`$-선형 사상, 1.2.6 종합 연습
- 제1.3장 극한 (極限): 1.3.1 복소수열의 극한, 1.3.2 상한, 증가수열, 상극한, 1.3.3 코시의 판정조건, 닫힌집합과 콤팩트 집합, 1.3.4 급수의 수렴과 절대수렴, 1.3.5 절대수렴하는 급수의 재배열과 곱, 1.3.6 2중급수와 합의 순서 교환, 1.3.7 종합 연습
- 제2.1장 멱급수의 수렴 (ベキ級数の収束): 2.1.1 멱급수란 무엇인가, 2.1.2 수렴반경, 2.1.3 수렴반경 구하기 (1): 계수비 판정법, 2.1.4 수렴반경 구하기 (2): 상극한과 코시·아다마르의 공식, 2.1.5 중심이 $`c`$인 멱급수와 수렴하는 집합, 2.1.6 수렴원 위에서의 거동, 2.1.7 균등수렴과 광의균등수렴, 2.1.8 수렴반경에 관한 증명, 2.1.9 멱급수의 곱 (코시 곱), 2.1.10 교재에 실린 급수, 2.1.11 종합 연습 (제2.1장)
- 제2.2장 멱급수의 미분 (ベキ級数の微分): 2.2.1 복소미분의 정의, 2.2.2 미분의 성질, 2.2.3 항별미분, 2.2.4 계수와 미분계수, 전개의 일의성, 미분방정식의 멱급수해
- 제2.3장 멱급수가 정하는 함수 (ベキ級数の生み出す関数): 2.3.1 멱급수의 곱, 2.3.2 멱급수의 합성, 2.3.3 멱급수의 역수와 베르누이 수, 2.3.4 역함수의 멱급수, 2.3.5 종합 연습
- 제2.4장 해석함수 (解析関数): 2.4.1 멱급수의 재전개, 2.4.2 영역과 해석함수, 2.4.3 일치의 정리, 2.4.4 일치의 정리의 응용, 2.4.5 종합 연습
- 제2.5장 초등함수 (初等関数): 2.5.1 지수함수, 2.5.2 삼각함수, 2.5.3 로그함수, 2.5.4 거듭제곱함수, 2.5.5 역삼각함수, 2.5.6 종합 연습
- 제3.1장 복소변수의 함수 (複素変数の関数): 3.1.1 실부와 허부, $`z`$와 $`\overline{z}`$로 쓴 식, 3.1.2 편미분과 기호 $`\dfrac{\partial}{\partial z}`$, $`\dfrac{\partial}{\partial\overline{z}}`$, 3.1.3 종합 연습 (제3.1장)
- 제3.2장 미분가능한 함수 (微分可能な関数): 3.2.1 복소미분가능과 코시·리만의 관계식, 3.2.2 정칙함수, 3.2.3 극좌표의 관계식, 로그함수와 거듭제곱의 정칙성, 3.2.4 조화함수와 켤레조화함수, 3.2.5 종합 연습 (제3.2장)
- 제3.3장 복소함수의 적분 (複素関数の積分): 3.3.1 복소평면의 곡선, 3.3.2 곡선을 따르는 적분, 3.3.3 적분의 평가, 3.3.4 균등수렴과 적분, 3.3.5 종합 연습
- 제3.4장 코시의 적분정리 (コーシーの積分定理): 3.4.1 그린 공식, 3.4.2 코시의 적분정리와 적분로의 변형, 3.4.3 적분로 변형의 응용, 3.4.4 대수학의 기본정리, 3.4.5 종합 연습

제3장 이후(복소변수의 함수와 정칙성, 코시의 적분정리·적분공식, 유수정리, 함수항 급수와 무한곱)의 결과는 모두 아직 배우지 않은 것이다.

### 표기 약속

표기와 진술의 우선순위는 **수업 자료(강의 노트·판서·연의 프린트) > 교재 > 그 밖의 책** 이다. 수업과 교재가 다르면 아래 표에 둘 다 적혀 있고, 「이 문제지」 칸이 쓰는 쪽이다. 내 답안이 교재 쪽 표기를 일관되게 썼으면 감점하지 않고 수업의 표기만 알려 준다. 문제문의 문자는 그대로 받는다.

| 대상 | 이 문제지 | 비고 |
|:---|:---|:---|
| 허수단위, 복소수 | $`i`$, $`\alpha=a+ib`$, $`z=x+iy`$ | $`i^2=-1`$. $`a,b,x,y`$는 실수. 교재를 따라 $`a+ib`$의 순서로 적는다 |
| 실부, 허부 | $`\mathrm{Re}\,\alpha`$, $`\mathrm{Im}\,\alpha`$ | $`\alpha=a+ib`$이면 $`\mathrm{Re}\,\alpha=a`$, $`\mathrm{Im}\,\alpha=b`$. 허부는 실수이다 |
| 켤레복소수 | $`\overline{\alpha}`$ | $`\overline{a+ib}=a-ib`$. 일본어는 교재를 따라 ‘複素共役’ |
| 절댓값 | $`\lvert\alpha\rvert`$ | $`\lvert a+ib\rvert=\sqrt{a^2+b^2}`$. 두 점의 거리는 $`\lvert\alpha-\beta\rvert`$ |
| 수의 집합 | $`\mathbb{N}`$, $`\mathbb{Z}`$, $`\mathbb{Q}`$, $`\mathbb{R}`$, $`\mathbb{C}`$ | 차례로 자연수, 정수, 유리수, 실수, 복소수 전체 |
| 행렬 | $`E`$, $`J`$, $`\mathcal{C}`$, $`\det A`$ | $`E`$는 2차 단위행렬, $`J=\begin{pmatrix}0&-1\\1&0\end{pmatrix}`$, $`\mathcal{C}=\{aE+bJ\mid a,b\in\mathbb{R}\}`$, $`\det A`$는 행렬식 (1.1.3절, 1.2.5절) |
| $`\langle z,w\rangle`$ | 분극공식의 우변으로 정한 수 | 예제 1.1-16과 연습 1.3-71(연의 1.15)에서만 쓴다 |
| 논리 기호 | $`\forall`$, $`\exists`$, $`\land`$, $`\lor`$, $`\lnot`$, $`\Rightarrow`$, $`\iff`$ | 차례로 ‘임의의’, ‘어떤 …이 존재하여’, ‘이고’, ‘또는’, ‘아니다’, ‘이면’, ‘동치’. 번역 상자의 수학 언어에서 쓴다. 일본어 답안에는 기호 대신 문장으로 적는다 |
| 극형식, 편각 | $`z=re^{i\theta}`$, $`\arg z`$, $`\mathrm{Arg}\,z`$ | $`e^{i\theta}=\cos\theta+i\sin\theta`$, $`r=\lvert z\rvert`$. $`\arg z=\theta\pmod{2\pi}`$는 $`\theta`$가 편각 가운데 하나라는 뜻이다. $`\mathrm{Arg}\,z`$는 $`-\pi<\theta\le\pi`$에서 하나로 정한 값이다 (1.2.2절) |
| 삼각부등식 | 三角不等式 | $`\lvert z+w\rvert\le\lvert z\rvert+\lvert w\rvert`$. 교재는 ‘３角不等式’으로 적는다. 답안에는 어느 쪽으로 적어도 되고, 이 문제지의 답안은 ‘三角不等式’으로 통일했다 (1.2.3절) |
| 열린 원판 | $`D(a,r)`$ | $`\{z\in\mathbb{C}\mid\lvert z-a\rvert<r\}`$ (1.3.3절) |
| 수열, 극한 | $`\{\alpha_n\}`$, $`\displaystyle\lim_{n\to\infty}\alpha_n=\alpha`$, $`\alpha_n\to\alpha`$ | 수열의 번호가 시작하는 곳은 문제마다 적는다 |
| 급수 | $`\displaystyle\sum_{n=0}^\infty\alpha_n`$ | 급수의 번호는 $`0`$부터 센다. $`1`$부터 시작하는 급수는 $`\sum_{n=1}^\infty`$로 밝혀 적는다. $`\sum\lvert\alpha_n\rvert<\infty`$는 음이 아닌 항의 급수가 수렴한다는 뜻이다 |
| 상한, 하한 | $`\sup A`$, $`\inf A`$ | $`A`$가 위로 유계가 아니면 $`\sup A=\infty`$, 아래로 유계가 아니면 $`\inf A=-\infty`$로 약속한다 (1.3.2절) |
| 상극한 | $`\displaystyle\varlimsup_{n\to\infty}x_n`$ | $`\displaystyle\lim_{n\to\infty}\Bigl(\sup_{k\ge n}x_k\Bigr)`$. $`\limsup`$으로도 쓴다 (1.3.2절) |
| 최댓값, 최솟값 | $`\max\{a,b\}`$, $`\min\{a,b\}`$ | 번호 $`N=\max\{N_1,N_2\}`$를 잡을 때 쓴다 |
| 명제의 번호 | 定理 1.1, 命題 1.6 / 명제 1.2.A / 연의 1.3 | 한자로 적은 ‘定理’ ‘命題’ ‘例’의 번호는 교재의 번호이다. ‘명제 1.2.A’~‘명제 1.2.M’처럼 글자가 붙은 번호는 교재에 번호가 없는 진술에 이 문제지가 붙인 것이다. ‘연의 1.3’은 연의 프린트의 문제 번호이다. 답안에는 번호가 아니라 이름이나 내용을 적는다 |

### 틀 일람

답안의 틀은 그것을 세운 장의 번호를 붙여 부른다. 같은 글자라도 장이 다르면 다른 틀이다(틀 1.1-A와 틀 1.2-A). 대단원 2의 틀은 장 번호 없이 글자만으로 부르며(틀 A, 틀 B, 틀 H, …), 이 권의 틀과 다른 것이다.

| 틀 | 하는 일 | 세운 곳 |
|:---|:---|:---|
| 틀 1.1-A | 절댓값의 제곱을 켤레복소수로 바꾸어 등식을 보인다 | 1.1.2절 |
| 틀 1.1-B | 조건을 식으로 바꾸어 동치로 잇는다 | 1.1.2절 |
| 틀 1.1-C | 존재한다고 가정해 모순을 이끈다 | 1.1.3절 |
| 틀 1.2-A | 양변을 제곱해서 절댓값의 부등식을 보인다 | 1.2.3절 |
| 틀 1.2-B | 두 조건 $`P`$, $`Q`$가 동치임을 보인다 | 1.2.5절 |
| 틀 1.3-P | $`\varepsilon`$-$`N`$으로 수열의 수렴을 보인다 | 1.3.1절 |
| 틀 1.3-Q | 수 $`s`$가 집합 $`A`$의 상한임을 보인다 | 1.3.2절 |
| 틀 1.3-R | 코시의 판정조건으로 수열의 수렴을 보인다 | 1.3.3절 |
| 틀 1.3-S | 부분합을 위에서 눌러, 음이 아닌 항의 급수의 수렴(또는 급수의 절대수렴)을 보인다 | 1.3.4절 |

연의 프린트의 문제는 예제로 싣고 제목 끝에 출처를 적었다. 원문(일본어)을 그대로 싣고 한국어 뜻을 뒤에 둔다.

## 문항

복소함수론 기말 대단원 1 복소수와 복소평면 · 제1.1장 복소수 (複素数)

**예제 1.1-16 ｜ [백지 쓰기] 분극공식으로 정의한 $`\langle z,w\rangle`$ (연의 1.15) ★★★ 심화**

問題 1.14 (2) が成り立つことは忘れて，写像 $`\mathbb{C}\times\mathbb{C}\ni(z,w)\to\langle z,w\rangle\in\mathbb{C}`$ を (2) の右辺で定義する： 

```math
\langle z,w\rangle:=\frac{\lvert z+w\rvert^2-\lvert z-w\rvert^2+i\lvert z+iw\rvert^2-i\lvert z-iw\rvert^2}{4}.
```

 このとき，（$`\langle z,w\rangle=z\overline{w}`$ を使わずに）以下を示せ．

(1) $`\langle z_1+z_2,w\rangle=\langle z_1,w\rangle+\langle z_2,w\rangle`$．

(2) 「$`\langle w,z\rangle=\overline{\langle z,w\rangle}`$」，「$`\langle z,z\rangle\ge0`$」，「$`\langle z,z\rangle=0\iff z=0`$」．

(3) $`\langle\alpha z,w\rangle=\alpha\langle z,w\rangle`$ $`\alpha\in\mathbb{C}`$．

(예제 1.1-14E의 등식이 성립한다는 것을 잊고, $`\langle z,w\rangle`$를 그 우변으로 정의한다. $`\langle z,w\rangle=z\overline{w}`$를 쓰지 않고 (1)~(3)을 보여라. 문제문은 프린트 그대로이다.) 이 문제지에서는 다음 약속으로 푼다. 쓸 수 있는 것은 절댓값에 관한 세 사실 (N1) 중선정리 $`\lvert u+v\rvert^2+\lvert u-v\rvert^2=2(\lvert u\rvert^2+\lvert v\rvert^2)`$, (N2) $`\lvert\gamma u\rvert=\lvert\gamma\rvert\lvert u\rvert`$, (N3) $`\lvert u\rvert=0\iff u=0`$뿐이다. $`\lvert u\rvert^2=u\overline{u}`$로 전개하지 않는다. (3)은 $`\alpha`$가 유리수인 경우와 $`\alpha=i`$인 경우를 보이시오.

**방침 칸**

| 보일 것의 모양 | 쓸 틀 | 열쇠가 되는 사실이나 식 |
|---|---|---|
| 　 | 　 | 　 |

## 지침

보일 것의 모양: $`R(z,w)=\frac{\lvert z+w\rvert^2-\lvert z-w\rvert^2}{4}`$로 두면 $`\langle z,w\rangle=R(z,w)+iR(z,iw)`$이다. (1)은 $`R(z_1+z_2,w)=R(z_1,w)+R(z_2,w)`$, 곧 예제 1.1-15E (3)의 등식을 보이면 된다. 쓸 틀: 틀 1.1-A는 쓰지 않는다(전개가 금지되어 있다). 열쇠: (N1)을 $`u=z_1+w`$, $`v=z_2`$와 $`u=z_2+w`$, $`v=z_1`$에 써서 $`\lvert z_1+z_2+w\rvert^2`$을 두 가지로 나타내고 평균한다. (2)와 (3)의 $`\alpha=i`$는 (N2)에서 $`\lvert iu\rvert=\lvert u\rvert=\lvert-u\rvert`$를 쓴다.

## 해답 · 모범 답안

**(1)** (N1)에 $`u=z_1+w`$, $`v=z_2`$를 넣으면 $`\lvert z_1+z_2+w\rvert^2=2\lvert z_1+w\rvert^2+2\lvert z_2\rvert^2-\lvert z_1-z_2+w\rvert^2`$이다. $`z_1`$과 $`z_2`$를 바꾸면 $`\lvert z_1+z_2+w\rvert^2=2\lvert z_2+w\rvert^2+2\lvert z_1\rvert^2-\lvert z_2-z_1+w\rvert^2`$이다. 두 식을 더해 $`2`$로 나누면 

```math
\lvert z_1+z_2+w\rvert^2=\lvert z_1+w\rvert^2+\lvert z_2+w\rvert^2+\lvert z_1\rvert^2+\lvert z_2\rvert^2-\tfrac12\bigl(\lvert z_1-z_2+w\rvert^2+\lvert z_2-z_1+w\rvert^2\bigr)\quad\cdots(\mathrm{a})
```

 이다. (a)의 $`w`$를 $`-w`$로 바꾸면 

```math
\lvert z_1+z_2-w\rvert^2=\lvert z_1-w\rvert^2+\lvert z_2-w\rvert^2+\lvert z_1\rvert^2+\lvert z_2\rvert^2-\tfrac12\bigl(\lvert z_1-z_2-w\rvert^2+\lvert z_2-z_1-w\rvert^2\bigr)\quad\cdots(\mathrm{b})
```

 이다. (N2)에서 $`\lvert-u\rvert=\lvert u\rvert`$이므로 $`\lvert z_1-z_2-w\rvert=\lvert z_2-z_1+w\rvert`$, $`\lvert z_2-z_1-w\rvert=\lvert z_1-z_2+w\rvert`$이다. 따라서 (a)와 (b)의 끝의 괄호는 같다. (a)에서 (b)를 빼고 $`4`$로 나누면 $`R(z_1+z_2,w)=R(z_1,w)+R(z_2,w)`$이다. $`w`$를 $`iw`$로 바꾼 식도 성립하므로 $`\langle z_1+z_2,w\rangle=\langle z_1,w\rangle+\langle z_2,w\rangle`$이다.

**[모범 답안 (模範解答)]**

(i) $`R(z,w)=\dfrac{\lvert z+w\rvert^2-\lvert z-w\rvert^2}{4}`$ とおくと，$`\langle z,w\rangle=R(z,w)+iR(z,iw)`$ である．

(ii) 中線定理 $`\lvert u+v\rvert^2+\lvert u-v\rvert^2=2(\lvert u\rvert^2+\lvert v\rvert^2)`$ を $`u=z_1+w`$，$`v=z_2`$ に用いて $`\lvert z_1+z_2+w\rvert^2=2\lvert z_1+w\rvert^2+2\lvert z_2\rvert^2-\lvert z_1-z_2+w\rvert^2`$ を得る．$`z_1`$ と $`z_2`$ を入れ替えた式と辺々加えて $`2`$ で割ると，$`\lvert z_1+z_2+w\rvert^2=\lvert z_1+w\rvert^2+\lvert z_2+w\rvert^2+\lvert z_1\rvert^2+\lvert z_2\rvert^2-\dfrac12\bigl(\lvert z_1-z_2+w\rvert^2+\lvert z_2-z_1+w\rvert^2\bigr)`$ となる．

(iii) この式で $`w`$ を $`-w`$ に置き換えた式を考える．$`\lvert-u\rvert=\lvert u\rvert`$ であるから，最後の括弧の中は $`w`$ を $`-w`$ に置き換えても変わらない．

(iv) (ii) の式から (iii) の式を辺々引いて $`4`$ で割ると，$`R(z_1+z_2,w)=R(z_1,w)+R(z_2,w)`$ を得る．これは任意の $`w`$ に対して成り立つから，$`w`$ を $`iw`$ に置き換えて $`R(z_1+z_2,iw)=R(z_1,iw)+R(z_2,iw)`$ も成り立つ．

(v) よって，(i) により $`\langle z_1+z_2,w\rangle=\langle z_1,w\rangle+\langle z_2,w\rangle`$ が成り立つ．

**(2)** $`\lvert w+z\rvert=\lvert z+w\rvert`$, $`\lvert w-z\rvert=\lvert z-w\rvert`$이다. (N2)에서 $`\lvert w+iz\rvert=\lvert i(z-iw)\rvert=\lvert z-iw\rvert`$, $`\lvert w-iz\rvert=\lvert-i(z+iw)\rvert=\lvert z+iw\rvert`$이다. 따라서 

```math
\langle w,z\rangle=\frac{\lvert z+w\rvert^2-\lvert z-w\rvert^2+i\lvert z-iw\rvert^2-i\lvert z+iw\rvert^2}{4}
```

 이다. 절댓값의 제곱은 실수이므로 이것은 $`\langle z,w\rangle`$의 허부의 부호를 바꾼 수, 곧 $`\overline{\langle z,w\rangle}`$이다.

$`w=z`$를 넣으면 $`\lvert z+z\rvert^2=4\lvert z\rvert^2`$, $`\lvert z-z\rvert^2=0`$, $`\lvert z\pm iz\rvert^2=\lvert1\pm i\rvert^2\lvert z\rvert^2=2\lvert z\rvert^2`$이므로 $`\langle z,z\rangle=\frac{4\lvert z\rvert^2+2i\lvert z\rvert^2-2i\lvert z\rvert^2}{4}=\lvert z\rvert^2\ge0`$이다. (N3)에서 $`\langle z,z\rangle=0\iff\lvert z\rvert=0\iff z=0`$이다.

**(3)** 유리수인 경우. $`\langle0,w\rangle=\frac{\lvert w\rvert^2-\lvert-w\rvert^2+i\lvert iw\rvert^2-i\lvert-iw\rvert^2}{4}=0`$이다. (1)에서 $`\langle z,w\rangle+\langle-z,w\rangle=\langle0,w\rangle=0`$이므로 $`\langle-z,w\rangle=-\langle z,w\rangle`$이다. (1)을 되풀이하면 자연수 $`n`$에 대해 $`\langle nz,w\rangle=n\langle z,w\rangle`$이다. 이 식의 $`z`$를 $`\frac zn`$으로 바꾸면 $`\langle\frac zn,w\rangle=\frac1n\langle z,w\rangle`$이다. 따라서 유리수 $`\alpha=\pm\frac mn`$에 대해 $`\langle\alpha z,w\rangle=\alpha\langle z,w\rangle`$이다.

$`\alpha=i`$인 경우. (N2)에서 $`\lvert iz+w\rvert=\lvert i(z-iw)\rvert=\lvert z-iw\rvert`$, $`\lvert iz-w\rvert=\lvert z+iw\rvert`$, $`\lvert iz\pm iw\rvert=\lvert z\pm w\rvert`$이므로 

```math
\langle iz,w\rangle=\frac{\lvert z-iw\rvert^2-\lvert z+iw\rvert^2+i\lvert z+w\rvert^2-i\lvert z-w\rvert^2}{4}=i\cdot\frac{\lvert z+w\rvert^2-\lvert z-w\rvert^2+i\lvert z+iw\rvert^2-i\lvert z-iw\rvert^2}{4}=i\langle z,w\rangle
```

 이다. (1)과 합치면 유리수 $`p,q`$에 대해 $`\langle(p+iq)z,w\rangle=(p+iq)\langle z,w\rangle`$이다.

## 채점 기준

읽는 법: `[A1|2점|(i)]` 은 항목 A1, 배점 2점, 모범 답안의 (i) 줄에 해당한다는 뜻이다. `[K: A3 0점]` 은 그 결함이 있으면 항목 A3 을 0점으로 한다는 뜻이다. 「길 B」 등은 모범 답안과 다른 옳은 풀이의 배점이다.

(증명 · 범위 (1))

**허용.** (N1), (N2), (N3). $`\lvert u\rvert^2=u\overline{u}`$에 의한 전개와 $`\langle z,w\rangle=z\overline{w}`$는 쓸 수 없다.

**길 A.** 중선정리를 두 번 써서 평균한다. 합 10.

- [A1|2점|(i)] $`\langle z,w\rangle`$를 $`R`$로 나누어 쓴다.
- [A2|4점|(ii)] 중선정리에서 $`\lvert z_1+z_2+w\rvert^2`$의 식을 얻는다. 부분: 2점 = 한 번만 써서 $`z_1,z_2`$에 대칭이 아닌 식에서 멈춤.
- [A3|3점|(iii)(iv)] $`w`$를 $`-w`$로 바꾼 식과의 차에서 끝의 괄호가 지워짐을 $`\lvert-u\rvert=\lvert u\rvert`$로 말한다. 부분: 1점 = 지워지는 까닭이 없음.
- [A4|1점|(v)] $`iw`$의 경우를 더해 맺는다.

**결함.**

- [K: 상한 3] $`\lvert u\rvert^2=u\overline{u}`$로 전개하거나 $`\langle z,w\rangle=z\overline{w}`$를 씀.

## 쓰는 것 (정의·정리의 이름)

예제 1.1-14B(중선정리), 명제(절댓값의 성질) (A2), (A4), 번역 [나]
