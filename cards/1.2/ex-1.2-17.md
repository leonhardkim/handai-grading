# 채점 카드: 예제 1.2-17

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

**예제 1.2-17 ｜ [답안 읽기] 삼각부등식의 답안 (연의 1.3 (2)) ★★☆ 핵심**

$`z,w\in\mathbb{C}`$ に対し，次を示せ． (2) $`\lvert z+w\rvert\le\lvert z\rvert+\lvert w\rvert`$.

($`z,w\in\mathbb{C}`$에 대해 다음을 보여라. 연의 1.3의 (2)이고, (1)의 등식 $`\lvert z+w\rvert^2=\lvert z\rvert^2+\lvert w\rvert^2+2\,\mathrm{Re}(z\overline{w})`$는 써도 된다.)

아래 해답의 생각의 줄과 모범 답안을 읽고, 답안을 가린 뒤 줄 묻기에 답하시오.

**줄 묻기.** (가) (ii)의 $`\gamma`$ 자리에 (iii)에서 무엇을 넣었는가. (나) (iii)의 등식 $`\lvert z\overline{w}\rvert=\lvert z\rvert\lvert w\rvert`$의 근거는 무엇인가. (다) (iv)에서 ‘$`\lvert z+w\rvert\ge0`$，$`\lvert z\rvert+\lvert w\rvert\ge0`$ であるから’를 빼면 어떤 잘못이 생기는가.

## 지침

틀 1.2-A의 세 줄과 모범 답안의 네 줄을 견준다. 틀의 (ii)가 답안에서는 (ii)와 (iii)의 두 줄로 나뉘어 있다.

## 해답 · 모범 답안

**[생각의 줄]**

(i) 왼쪽 변의 제곱을 전개한다. (1)의 등식이다.

(ii) 실부는 절댓값 이하이다. 절댓값의 정의에서 바로 나온다.

(iii) (ii)를 $`z\overline{w}`$에 쓰면 $`\mathrm{Re}(z\overline{w})\le\lvert z\rvert\lvert w\rvert`$이고, 오른쪽이 완전제곱이 된다.

(iv) 양변이 $`0`$ 이상이므로 제곱을 벗긴다.

**[모범 답안 (模範解答)]**

(i) $`\lvert z+w\rvert^2=\lvert z\rvert^2+\lvert w\rvert^2+2\,\mathrm{Re}(z\overline{w})`$ である．

(ii) 複素数 $`\gamma=p+iq`$（$`p`$，$`q`$ は実数）に対して，$`p\le\lvert p\rvert=\sqrt{p^2}\le\sqrt{p^2+q^2}`$ であるから，$`\mathrm{Re}\,\gamma\le\lvert\gamma\rvert`$ が成り立つ．

(iii) $`\mathrm{Re}(z\overline{w})\le\lvert z\overline{w}\rvert=\lvert z\rvert\lvert w\rvert`$ であるから，$`\lvert z+w\rvert^2\le\lvert z\rvert^2+\lvert w\rvert^2+2\lvert z\rvert\lvert w\rvert=(\lvert z\rvert+\lvert w\rvert)^2`$ が成り立つ．

(iv) $`\lvert z+w\rvert\ge0`$，$`\lvert z\rvert+\lvert w\rvert\ge0`$ であるから，$`\lvert z+w\rvert\le\lvert z\rvert+\lvert w\rvert`$ が成り立つ．

**줄 묻기의 답.** (가) $`\gamma=z\overline{w}`$. (나) $`\lvert z\overline{w}\rvert=\lvert z\rvert\lvert\overline{w}\rvert`$ (절댓값의 곱)와 $`\lvert\overline{w}\rvert=\lvert w\rvert`$. (다) $`P^2\le Q^2`$에서 $`P\le Q`$를 얻는 근거가 없어진다. $`P=1`$, $`Q=-2`$처럼 음수가 있으면 이 추론은 틀리다(예제 1.2-16C (가)).

## 채점 기준

읽는 법: `[A1|2점|(i)]` 은 항목 A1, 배점 2점, 모범 답안의 (i) 줄에 해당한다는 뜻이다. `[K: A3 0점]` 은 그 결함이 있으면 항목 A3 을 0점으로 한다는 뜻이다. 「길 B」 등은 모범 답안과 다른 옳은 풀이의 배점이다.

(증명 · 범위 전체)

**허용.** $`\lvert z+w\rvert^2=\lvert z\rvert^2+\lvert w\rvert^2+2\,\mathrm{Re}(z\overline{w})`$, 절댓값의 곱, $`\lvert\overline{w}\rvert=\lvert w\rvert`$.

**금지.** 삼각부등식과 역방향의 삼각부등식(보일 것 자체).

**길 A.** 제곱을 전개하고 $`\mathrm{Re}\,\gamma\le\lvert\gamma\rvert`$로 견준다. 합 10.

- [A1|2점|(i)] 왼쪽 변의 제곱을 전개한 등식을 쓴다.
- [A2|2점|(ii)] $`\mathrm{Re}\,\gamma\le\lvert\gamma\rvert`$를 절댓값의 정의에서 얻는다. 부분: 1점 = 근거 없이 부등식만 적음.
- [A3|3점|(iii)] $`\mathrm{Re}(z\overline{w})\le\lvert z\rvert\lvert w\rvert`$에서 $`\lvert z+w\rvert^2\le(\lvert z\rvert+\lvert w\rvert)^2`$을 얻는다. 부분: 2점 = $`\lvert z\overline{w}\rvert=\lvert z\rvert\lvert w\rvert`$를 적지 않고 건너뜀.
- [A4|3점|(iv)] 양변이 $`0`$ 이상임을 적고 원래의 부등식으로 맺는다. 부분: 1점 = 양변이 $`0`$ 이상임을 적지 않고 결론만 적음.

**결함.**

- [K: 상한 5] 보일 부등식에서 출발해 아래로 내려쓰고, 동치임을 밝히지 않음(보일 것을 가정으로 씀).

## 쓰는 것 (정의·정리의 이름)

틀 1.2-A, 예제 1.2-16, 제1.1장의 사실(합의 절댓값의 제곱: 연의 1.3 (1))
