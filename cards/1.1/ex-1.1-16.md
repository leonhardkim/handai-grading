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
