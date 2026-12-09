# 채점 카드: 예제 1.3-9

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

**예제 1.3-9 ｜ [답안 읽기] 수렴과 실부·허부의 수렴이 동치임을 보이는 답안 (연의 1.7) ★★☆ 핵심**

複素数列 $`\{z_n\}`$ と複素数 $`\alpha`$ に対し，以下の 2 条件は同値であることを示せ．

(i) $`\displaystyle\lim_{n\to\infty}z_n=\alpha`$．　　(ii) $`\displaystyle\lim_{n\to\infty}\mathrm{Re}\,z_n=\mathrm{Re}\,\alpha`$ かつ $`\displaystyle\lim_{n\to\infty}\mathrm{Im}\,z_n=\mathrm{Im}\,\alpha`$．

(복소수열 $`\{z_n\}`$과 복소수 $`\alpha`$에 대해, 두 조건 (i) $`z_n\to\alpha`$와 (ii) ‘실부가 $`\mathrm{Re}\,\alpha`$에, 허부가 $`\mathrm{Im}\,\alpha`$에 수렴한다’가 동치임을 보여라.)

아래 해답의 생각의 줄과 모범 답안을 읽고, 답안을 가린 뒤 줄 묻기에 답하시오. 모범 답안의 줄 번호는 문제문의 조건 번호 (i), (ii)와 구별하여 ①~④로 적는다.

**줄 묻기.** (가) ③에서 오차를 $`\frac\varepsilon2`$로 잡은 까닭은 무엇인가. (나) ③의 ‘$`N=\max\{N_1,N_2\}`$ とおく’가 없으면 ④의 어느 부분이 성립하지 않는가. (다) ①에서 얻은 번호 $`N`$과 ②에서 쓰는 번호는 같은가. ②에서 오차를 나누지 않아도 되는 까닭은 무엇인가.

## 지침

틀 1.3-P의 네 줄이 모범 답안에서 두 번 쓰인다. ①②가 한 번, ③④가 한 번이다. 각 방향에서 틀의 (ii)(가정에서 번호를 얻는 줄)와 (iii)(평가)이 어느 문장인지 찾는다. 예제 1.3-5C의 표와 한 줄씩 견준다.

## 해답 · 모범 답안

**[생각의 줄]**

① 조건 (i)을 가정한다. $`\varepsilon`$을 잡고, 가정에서 번호 $`N`$을 얻는다.

② 실부의 차는 $`\mathrm{Re}(z_n-\alpha)`$이고 그 절댓값은 $`\lvert z_n-\alpha\rvert`$ 이하이다. 허부도 같다. 조건 (ii)가 나온다.

③ 거꾸로 조건 (ii)를 가정한다. $`\varepsilon`$을 잡고, 오차 $`\frac\varepsilon2`$로 번호를 둘 얻어 큰 쪽을 $`N`$으로 둔다.

④ $`\lvert z_n-\alpha\rvert`$는 실부의 차와 허부의 차의 절댓값의 합 이하이므로 $`\varepsilon`$보다 작다. 조건 (i)이 나온다.

**[모범 답안 (模範解答)]**

① 条件 (i) を仮定する．$`\varepsilon>0`$ を任意にとる．仮定より，ある自然数 $`N`$ が存在して，$`n\ge N`$ ならば $`\lvert z_n-\alpha\rvert<\varepsilon`$ が成り立つ．

② このとき，$`n\ge N`$ ならば，$`\mathrm{Re}\,z_n-\mathrm{Re}\,\alpha=\mathrm{Re}(z_n-\alpha)`$ と不等式 $`\lvert\mathrm{Re}\,w\rvert\le\lvert w\rvert`$ により，$`\lvert\mathrm{Re}\,z_n-\mathrm{Re}\,\alpha\rvert\le\lvert z_n-\alpha\rvert<\varepsilon`$ である．$`\varepsilon>0`$ は任意であったから，$`\displaystyle\lim_{n\to\infty}\mathrm{Re}\,z_n=\mathrm{Re}\,\alpha`$ である．同様に，不等式 $`\lvert\mathrm{Im}\,w\rvert\le\lvert w\rvert`$ により $`\displaystyle\lim_{n\to\infty}\mathrm{Im}\,z_n=\mathrm{Im}\,\alpha`$ である．よって，条件 (ii) が成り立つ．

③ 逆に，条件 (ii) を仮定する．$`\varepsilon>0`$ を任意にとる．仮定より，ある自然数 $`N_1`$ が存在して，$`n\ge N_1`$ ならば $`\lvert\mathrm{Re}\,z_n-\mathrm{Re}\,\alpha\rvert<\dfrac{\varepsilon}{2}`$ が成り立ち，ある自然数 $`N_2`$ が存在して，$`n\ge N_2`$ ならば $`\lvert\mathrm{Im}\,z_n-\mathrm{Im}\,\alpha\rvert<\dfrac{\varepsilon}{2}`$ が成り立つ．$`N=\max\{N_1,N_2\}`$ とおく．

④ このとき，$`n\ge N`$ ならば，不等式 $`\lvert w\rvert\le\lvert\mathrm{Re}\,w\rvert+\lvert\mathrm{Im}\,w\rvert`$ により，$`\lvert z_n-\alpha\rvert\le\lvert\mathrm{Re}\,z_n-\mathrm{Re}\,\alpha\rvert+\lvert\mathrm{Im}\,z_n-\mathrm{Im}\,\alpha\rvert<\dfrac{\varepsilon}{2}+\dfrac{\varepsilon}{2}=\varepsilon`$ である．$`\varepsilon>0`$ は任意であったから，$`\displaystyle\lim_{n\to\infty}z_n=\alpha`$ である．以上より，条件 (i) と条件 (ii) は同値である．

**줄 묻기의 답.** (가) ④에서 두 절댓값을 더하므로, 각각이 $`\frac\varepsilon2`$보다 작아야 합이 $`\varepsilon`$보다 작다. (나) ‘$`n\ge N`$ ならば’ 뒤의 두 부등식 $`<\frac\varepsilon2`$가 동시에 성립한다는 부분. $`N_1`$ 이상이지만 $`N_2`$보다 작은 $`n`$에서는 허부의 부등식이 보장되지 않는다. (다) 같다. ②에서는 가정이 하나이고 평가가 $`\lvert\mathrm{Re}\,w\rvert\le\lvert w\rvert`$ 하나로 끝나므로, 더하는 일이 없어 오차를 나눌 필요가 없다.

## 채점 기준

읽는 법: `[A1|2점|(i)]` 은 항목 A1, 배점 2점, 모범 답안의 (i) 줄에 해당한다는 뜻이다. `[K: A3 0점]` 은 그 결함이 있으면 항목 A3 을 0점으로 한다는 뜻이다. 「길 B」 등은 모범 답안과 다른 옳은 풀이의 배점이다.

(증명 · 범위 전체)

**허용.** $`\varepsilon`$-$`N`$ 꼴, 삼각부등식, $`\lvert\mathrm{Re}\,w\rvert,\lvert\mathrm{Im}\,w\rvert\le\lvert w\rvert\le\lvert\mathrm{Re}\,w\rvert+\lvert\mathrm{Im}\,w\rvert`$.

**금지.** 명제 ‘실부와 허부’(보일 것 자체).

**길 A.** 두 방향을 $`\varepsilon`$-$`N`$으로 보인다. 합 10.

- [A1|3점|①②] 조건 (i)의 가정에서 얻은 번호 $`N`$으로 실부(와 허부)의 차를 $`\lvert z_n-\alpha\rvert`$ 이하로 눌러 조건 (ii)를 얻는다. 부분: 1점 = $`\lvert\mathrm{Re}\,w\rvert\le\lvert w\rvert`$가 적혀 있지 않음.
- [A2|3점|③] 오차 $`\frac\varepsilon2`$로 두 번호를 얻고 $`N=\max\{N_1,N_2\}`$로 묶는다. 부분: 1점 = 번호를 하나로 묶는 문장이 없음.
- [A3|2점|④] $`\lvert z_n-\alpha\rvert\le\lvert\mathrm{Re}(z_n-\alpha)\rvert+\lvert\mathrm{Im}(z_n-\alpha)\rvert<\varepsilon`$을 얻는다.
- [A4|2점|②④] 두 방향 모두 ‘$`\varepsilon>0`$ は任意であったから’로 맺고, 끝에 동치를 결론으로 적는다.

**길 B.** ($`\Leftarrow`$)를 $`z_n=\mathrm{Re}\,z_n+i\,\mathrm{Im}\,z_n`$과 극한의 사칙으로 보인다.

**결함.**

- [K: A1 −1] 허부를 다루지 않음(‘同様に’도 없음).
- [K: A2 0점] 오차나 번호가 $`n`$에 따라 바뀜.

## 쓰는 것 (정의·정리의 이름)

ε-N 꼴, 앞에서 가져오는 것 (가), 틀 1.3-P, 예제 1.3-5C
