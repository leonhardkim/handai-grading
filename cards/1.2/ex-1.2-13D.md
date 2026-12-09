# 채점 카드: 예제 1.2-13D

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

**예제 1.2-13D ｜ [계산: 값·범위 구하기] 극형식의 문자로 실부와 허부를 나타내기 (교재 問 1.2-5, 演習問題 1.4) ★★☆**

(1) $`z=re^{i\theta}`$ ($`r>0`$)일 때 $`z+\dfrac1z`$의 실부와 허부를 $`r`$, $`\theta`$로 나타내시오.

✎ (2) $`z = re^{i\theta}`$ のとき $`1/(1-z)`$ の実部・虚部を $`r`$，$`\theta`$ で表せ． (교재 問 1.2-5. $`z\ne1`$로 한다.)

(3) $`z=re^{i\theta}`$，$`\zeta=Re^{i\varphi}`$ のとき $`1/(\zeta-z)`$ の絶対値と実部を $`R`$，$`r`$，$`\theta`$，$`\varphi`$ を用いて表せ． (교재 演習問題 1.4. $`\zeta\ne z`$로 한다.)

## 지침

역수는 $`\frac1\alpha=\frac{\overline{\alpha}}{\lvert\alpha\rvert^2}`$로 쓴다. 분모 $`\lvert\alpha\rvert^2=\alpha\overline{\alpha}`$를 전개할 때 $`e^{i\theta}+e^{-i\theta}=2\cos\theta`$를 쓴다.

## 해답 · 모범 답안

(1) $`\dfrac1z=\dfrac1re^{-i\theta}`$이므로 $`z+\dfrac1z=\left(r+\dfrac1r\right)\cos\theta+i\left(r-\dfrac1r\right)\sin\theta`$. 실부는 $`\left(r+\frac1r\right)\cos\theta`$, 허부는 $`\left(r-\frac1r\right)\sin\theta`$.

(2) $`\lvert1-z\rvert^2=(1-z)(1-\overline{z})=1-(z+\overline{z})+z\overline{z}=1-2r\cos\theta+r^2`$이고 $`\overline{1-z}=1-r\cos\theta+ir\sin\theta`$이다. 따라서 

```math
\frac{1}{1-z}=\frac{\overline{1-z}}{\lvert1-z\rvert^2}=\frac{1-r\cos\theta}{1-2r\cos\theta+r^2}+i\,\frac{r\sin\theta}{1-2r\cos\theta+r^2}.
```

(3) $`\lvert\zeta-z\rvert^2=(\zeta-z)(\overline{\zeta}-\overline{z})=R^2-(\zeta\overline{z}+\overline{\zeta}z)+r^2`$이고 $`\zeta\overline{z}=Rre^{i(\varphi-\theta)}`$이므로 $`\zeta\overline{z}+\overline{\zeta}z=2Rr\cos(\varphi-\theta)`$이다. 

```math
\left\lvert\frac{1}{\zeta-z}\right\rvert=\frac{1}{\sqrt{R^2-2Rr\cos(\varphi-\theta)+r^2}},\qquad\mathrm{Re}\,\frac{1}{\zeta-z}=\frac{R\cos\varphi-r\cos\theta}{R^2-2Rr\cos(\varphi-\theta)+r^2}.
```

 실부는 $`\frac{1}{\zeta-z}=\frac{\overline{\zeta-z}}{\lvert\zeta-z\rvert^2}`$에서 $`\mathrm{Re}\,\overline{(\zeta-z)}=R\cos\varphi-r\cos\theta`$를 쓴 것이다.

**답안에 쓰는 문장.** (2) $`\dfrac{1}{1-z}=\dfrac{\overline{1-z}}{\lvert1-z\rvert^2}`$ である．$`\overline{1-z}=1-r\cos\theta+ir\sin\theta`$，$`\lvert1-z\rvert^2=(1-z)(1-\overline{z})=1-2r\cos\theta+r^2`$ であるから，求める実部は $`\dfrac{1-r\cos\theta}{1-2r\cos\theta+r^2}`$，虚部は $`\dfrac{r\sin\theta}{1-2r\cos\theta+r^2}`$ である． 새 구절: 「求める実部は…，虚部は…である」

## 채점 기준

이 문항에는 따로 정한 채점 기준이 없다. 10점 만점으로 근거, 식, 계산, 결론을 본다.

## 쓰는 것 (정의·정리의 이름)

정의(극형식), 명제 1.2.A, 제1.1장의 사실(역수, 절댓값과 켤레)
