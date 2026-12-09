# 채점 카드: 연습 1.3-71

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

**연습 1.3-71**

(증명, 연의 1.15 (3)의 완성. 제1.1장, 제1.2장, 1.3.1절) $`z,w\in\mathbb{C}`$ に対し 

```math
\langle z,w\rangle:=\frac{\lvert z+w\rvert^2-\lvert z-w\rvert^2+i\lvert z+iw\rvert^2-i\lvert z-iw\rvert^2}{4}
```

 と定める．任意の $`\alpha\in\mathbb{C}`$ に対して $`\langle\alpha z,w\rangle=\alpha\langle z,w\rangle`$ が成り立つことを示せ．ただし，$`\langle z,w\rangle=z\overline{w}`$ は用いないこと．

(예제 1.1-16은 이 등식을 $`\alpha`$가 유리수인 경우와 $`\alpha=i`$인 경우까지만 보였다. 여기에서 모든 복소수 $`\alpha`$로 넓힌다.) 쓸 수 있는 것은 다음과 같다. 예제 1.1-16에서 보인 세 사실, 곧 (L1) $`\langle z_1+z_2,w\rangle=\langle z_1,w\rangle+\langle z_2,w\rangle`$, (L2) 유리수 $`r`$에 대해 $`\langle rz,w\rangle=r\langle z,w\rangle`$, (L3) $`\langle iz,w\rangle=i\langle z,w\rangle`$. 절댓값에 관한 사실 $`\lvert\gamma u\rvert=\lvert\gamma\rvert\lvert u\rvert`$와 삼각부등식(정리 1.2.G, 명제 1.2.H (ii)). 이 장의 ‘앞에서 가져오는 것’ (나)와 1.3.1절의 정의와 명제. $`\lvert u\rvert^2=u\overline{u}`$에 의한 전개는 쓰지 않는다.

지침: 보일 것을 두 걸음으로 나눈다. 첫째 걸음은 실수 $`t`$에 대한 $`\langle tz,w\rangle=t\langle z,w\rangle`$이고, 둘째 걸음은 $`\alpha=a+ib`$를 실수배와 $`i`$배로 나누는 것이다. 첫째 걸음의 열쇠는 $`t`$에 수렴하는 유리수열 $`\{r_n\}`$을 하나 만들고(예를 들어 $`nt`$를 넘지 않는 가장 큰 정수를 $`n`$으로 나눈 수), 수열 $`\langle r_nz,w\rangle`$의 극한을 두 가지 방법으로 구하는 것이다. 한쪽에서는 (L2)를 쓰고, 다른 쪽에서는 $`\bigl\lvert\lvert r_nz+c\rvert-\lvert tz+c\rvert\bigr\rvert\le\lvert r_n-t\rvert\lvert z\rvert`$를 쓴다. 두 극한이 같다는 것은 극한의 유일성이 말해 준다.

## 해답 · 모범 답안

모범 답안.

**[모범 답안 (模範解答)]**

(i) $`z,w\in\mathbb{C}`$ を固定する．まず，$`\alpha`$ が実数 $`t`$ である場合を示す．自然数 $`n\ge1`$ に対し，$`nt`$ を超えない最大の整数を $`m_n`$ とし，$`r_n=\dfrac{m_n}{n}`$ とおく．$`r_n`$ は有理数であり，$`m_n\le nt<m_n+1`$ より $`0\le t-r_n<\dfrac1n`$ であるから，$`\displaystyle\lim_{n\to\infty}r_n=t`$ である．

(ii) $`c\in\mathbb{C}`$ を任意にとる．三角不等式と $`\lvert\gamma u\rvert=\lvert\gamma\rvert\lvert u\rvert`$ により 

```math
\bigl\lvert\lvert r_nz+c\rvert-\lvert tz+c\rvert\bigr\rvert\le\lvert(r_nz+c)-(tz+c)\rvert=\lvert r_n-t\rvert\lvert z\rvert
```

 であり，右辺は $`n\to\infty`$ のとき $`0`$ に収束する．よって $`\displaystyle\lim_{n\to\infty}\lvert r_nz+c\rvert=\lvert tz+c\rvert`$ であり，実数列の極限の四則により $`\displaystyle\lim_{n\to\infty}\lvert r_nz+c\rvert^2=\lvert tz+c\rvert^2`$ である．

(iii) 絶対値の $`2`$ 乗は実数であるから，$`\langle r_nz,w\rangle`$ の実部は $`\dfrac{\lvert r_nz+w\rvert^2-\lvert r_nz-w\rvert^2}{4}`$，虚部は $`\dfrac{\lvert r_nz+iw\rvert^2-\lvert r_nz-iw\rvert^2}{4}`$ である．(ii) を $`c=w,\ -w,\ iw,\ -iw`$ に用いると，実部は $`\dfrac{\lvert tz+w\rvert^2-\lvert tz-w\rvert^2}{4}`$ に，虚部は $`\dfrac{\lvert tz+iw\rvert^2-\lvert tz-iw\rvert^2}{4}`$ に収束する．これらは $`\langle tz,w\rangle`$ の実部と虚部であるから，$`\displaystyle\lim_{n\to\infty}\langle r_nz,w\rangle=\langle tz,w\rangle`$ である．

(iv) 一方，$`r_n`$ は有理数であるから，有理数倍についての結果により $`\langle r_nz,w\rangle=r_n\langle z,w\rangle`$ である．$`\lvert r_n\langle z,w\rangle-t\langle z,w\rangle\rvert=\lvert r_n-t\rvert\lvert\langle z,w\rangle\rvert`$ は $`0`$ に収束するから，$`\displaystyle\lim_{n\to\infty}\langle r_nz,w\rangle=t\langle z,w\rangle`$ である．

(v) 極限の一意性により，(iii) と (iv) から $`\langle tz,w\rangle=t\langle z,w\rangle`$ が成り立つ．

(vi) 次に，$`\alpha=a+ib`$（$`a,b`$ は実数）とする．$`\alpha z=az+i(bz)`$ であるから，加法性，等式 $`\langle iu,w\rangle=i\langle u,w\rangle`$ および (v) により 

```math
\langle\alpha z,w\rangle=\langle az,w\rangle+\langle i(bz),w\rangle=\langle az,w\rangle+i\langle bz,w\rangle=a\langle z,w\rangle+ib\langle z,w\rangle=\alpha\langle z,w\rangle
```

 である．

(vii) 以上より，任意の $`\alpha\in\mathbb{C}`$ に対して $`\langle\alpha z,w\rangle=\alpha\langle z,w\rangle`$ が成り立つ．

## 채점 기준

읽는 법: `[A1|2점|(i)]` 은 항목 A1, 배점 2점, 모범 답안의 (i) 줄에 해당한다는 뜻이다. `[K: A3 0점]` 은 그 결함이 있으면 항목 A3 을 0점으로 한다는 뜻이다. 「길 B」 등은 모범 답안과 다른 옳은 풀이의 배점이다.

(증명 · 범위 전체)

**허용.** (L1), (L2), (L3), $`\lvert\gamma u\rvert=\lvert\gamma\rvert\lvert u\rvert`$, 삼각부등식, 실수열의 극한에 관한 사실, 1.3.1절의 정의와 명제. 유리수열을 만드는 대신 ‘有理数の稠密性により，$`t`$ に収束する有理数列 $`\{r_n\}`$ がとれる’라고 써도 된다.

**길 A.** 유리수열의 극한으로 실수배를 보인 뒤 복소수배로 넓힌다. 합 10.

- [A1|2점|(i)] $`t`$에 수렴하는 유리수열 $`\{r_n\}`$을 잡는다. 부분: 1점 = 수렴하는 까닭이나 유리수라는 말이 없음.
- [A2|3점|(ii)(iii)] $`\lvert r_nz+c\rvert\to\lvert tz+c\rvert`$를 삼각부등식으로 보이고, 실부와 허부의 수렴에서 $`\langle r_nz,w\rangle\to\langle tz,w\rangle`$를 얻는다. 부분: 1점 = 부등식 없이 ‘連続であるから’라고만 씀.
- [A3|2점|(iv)] (L2)로 $`\langle r_nz,w\rangle=r_n\langle z,w\rangle`$로 쓰고 이것이 $`t\langle z,w\rangle`$에 수렴함을 말한다.
- [A4|1점|(v)] 극한의 유일성으로 두 극한을 같다고 놓는다.
- [A5|2점|(vi)] $`\alpha z=az+i(bz)`$로 나누고 (L1), (L3), 실수배를 차례로 쓴다. 부분: 1점 = (L3)을 $`u=bz`$에 쓴다는 것이 드러나지 않음.

**결함.**

- [K: 상한 3] $`\langle z,w\rangle=z\overline{w}`$를 쓰거나 $`\lvert u\rvert^2=u\overline{u}`$로 전개함.
- [K: A2 −1] 허부($`c=\pm iw`$)의 수렴을 다루지 않음.
- [K: 상한 6] 실수배까지만 보이고 복소수 $`\alpha`$로 넓히지 않음.
