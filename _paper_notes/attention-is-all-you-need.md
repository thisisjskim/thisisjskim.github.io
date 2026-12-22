---
title: Attention is All You Need
permalink: /paper-notes/attention-is-all-you-need/
short_title: Attention is All You Need
paper_authors: Ashish Vaswani et al.
paper_venue: NIPS 2017 (NeurIPS)
paper_year: 2017
paper_url: https://doi.org/10.48550/arXiv.1706.03762
note_updated: '2026-12-22'
note_status: complete
excerpt: Transformer의 Attention 구조와 병렬성, 연산 복잡도 및 학습 결과를 정리했습니다.
topics:
- LLM
note_toc:
- depth: 1
  id: section-1
  title: "1. Introduction"
- depth: 1
  id: section-2
  title: "2. Problem"
- depth: 1
  id: section-3
  title: "3. Model Architectures"
- depth: 2
  id: section-4
  title: "3.1 Encoder and Decoder Block"
- depth: 2
  id: section-5
  title: "3.2 Attention"
- depth: 3
  id: section-6
  title: "3.2.1 Scaled Dot-Product Attention"
- depth: 3
  id: section-7
  title: "3.2.2 Multi-Head Attention"
- depth: 3
  id: section-8
  title: "3.2.3 Applications of Attention in our Model"
- depth: 2
  id: section-9
  title: "3.3 Position-wise Feed-Forward Networks"
- depth: 2
  id: section-10
  title: "3.4 Embeddings and Softmax"
- depth: 2
  id: section-11
  title: "3.5 Positional Encoding"
- depth: 1
  id: section-12
  title: "4. Why Self-Attention"
- depth: 3
  id: section-13
  title: "4.1 Complexity per Layer"
- depth: 3
  id: section-14
  title: "4.2 Sequential Operations"
- depth: 3
  id: section-15
  title: "4.3 Maximum Path Length"
- depth: 3
  id: section-16
  title: "4.4 Other"
- depth: 1
  id: section-17
  title: "5. Training"
- depth: 1
  id: section-18
  title: "6. Results"
- depth: 3
  id: section-19
  title: "6.1 Machine Translation"
- depth: 3
  id: section-20
  title: "6.2 Model Variation"
- depth: 1
  id: section-21
  title: "7. Conclusion & Thought"
---

<div class="notion-body" markdown="0">
<h1 id="section-1">1. Introduction</h1>
<p>기존의 Sequence Transduction Model은 주로 RNN, CNN을 기반으로 Encoder-Decoder 구조를 구성하였으며, Attention은 이러한 구조를 보완하기 위해 사용되었다.</p>
<p>본 논문에서는 Sequence 내의 Token 간 관계를 처리하는 데 RNN, CNN 대신 Attention을 사용한 Transformer Architecture를 제시하였다. 이를 통해 순차적인 연산에서 벗어나 학습 과정에서 높은 수준의 병렬성을 확보할 수 있었다.</p>
<h1 id="section-2">2. Problem</h1>
<p>RNN, LSTM과 같은 구조에서는 현재 Hidden State를 계산하기 위해 이전 Hidden State의 결과값을 기다려야 한다. 이러한 Sequential Dependency는 하나의 Training Sample 내에서 Sequence 방향의 Parallelization을 제한한다.</p>
<p>Sequence Length가 길어질수록 순차적으로 수행해야 하는 연산 단계가 증가하고, 학습 과정에서 저장해야 하는 Activation도 증가한다. 따라서 메모리 용량의 한계로 동시에 처리할 수 있는 Batch Size가 제한된다.</p>
<p>CNN을 통해 병렬성을 확보하는 방법도 제시되었으나, CNN은 하나의 Layer에서 주변 Token의 정보만 참조할 수 있다. 따라서 멀리 떨어진 Token 간의 정보를 연결하기 위해 여러 개의 Convolution Layer를 거쳐야 한다. (Receptive Field)</p>
<p>반면 Self-Attention은 Token 사이의 거리에 관계없이 Dependency를 직접 학습할 수 있다. 그러나 여러 Token의 Value를 Weighted Sum하여 새로운 Representation을 생성하는 과정에서 개별 Token의 정보가 희석될 가능성이 존재한다. 이를 완화하기 위해 Multi-Head Attention을 도입하였다.</p>
<h1 id="section-3">3. Model Architectures</h1>
<figure>
<img src="/images/papers/attention-is-all-you-need/01.png" alt="Transformer model architecture" loading="lazy" decoding="async">
</figure>
<p>Transformer 역시 Encoder-Decoder 기반으로 설계되었다.</p>
<ul>
<li>Encoder: 입력 Sequence <span class="math inline">\((x_1,\ldots,x_n)\)</span>를 연속적인 Vector Representation <span class="math inline">\((z_1,\ldots,z_n)\)</span>으로 변환한다.
</li>
<li>Decoder: Encoder의 출력 <span class="math inline">\(z\)</span>와 이전에 생성된 Token <span class="math inline">\((y_1,\ldots,y_{t-1})\)</span>을 바탕으로 새로운 Token <span class="math inline">\(y_t\)</span>를 생성한다. (Autoregressive)
</li>
</ul>
<h2 id="section-4">3.1 Encoder and Decoder Block</h2>
<p><b>Encoder</b>는 동일한 구조를 가지는 6개의 Layer로 구성되며, 각 Layer는 Multi-Head Self-Attention과 Position-wise Feed-Forward Network의 두 Sub-layer로 구성된다.</p>
<p><b>Decoder</b> 역시 6개의 Layer로 구성되지만, Encoder와 달리 세 개의 Sub-layer로 구성된다.</p>
<ul>
<li>Masked Multi-Head Self-Attention
</li>
<li>Multi-Head Attention (Cross-Attention)
</li>
<li>Position-wise Feed-Forward Network
</li>
</ul>
<p>Cross-Attention에서는 Encoder의 Output을 바탕으로 Key와 Value를 생성하고, Decoder의 앞선 Sub-layer에서 나온 Output을 바탕으로 Query를 생성한다. 이는 Encoder와 Decoder를 연결하는 연산이다.</p>
<p>Decoder의 Self-Attention에서는 미래 Token의 정보를 참조하지 못하도록 Masking을 적용한다. 학습 과정에서 Output Sequence를 한 위치씩 이동하여 입력하는 방식과 함께 사용함으로써, 현재 위치의 Token을 예측할 때 이전 Token의 정보만 참조하도록 한다.</p>
<p>Encoder와 Decoder의 모든 Sub-layer에는 Residual Connection과 Layer Normalization을 적용한다. 기본 Transformer Model에서는 다음과 같이 Residual Addition을 수행한 후 Normalization을 수행한다. (Post-Norm)</p>
<div class="math-block">\[\operatorname{LayerNorm}(x+\operatorname{Sublayer}(x))\]</div>
<p>Residual Connection을 가능하게 하기 위해 Embedding Layer와 모든 Sub-layer의 출력 Dimension을 <span class="math inline">\(d_{\text{model}}=512\)</span>로 통일하였다.</p>
<h2 id="section-5">3.2 Attention</h2>
<h3 id="section-6">3.2.1 Scaled Dot-Product Attention</h3>
<div class="notion-columns">
<div class="notion-column" style="flex:1">
<figure>
<img src="/images/papers/attention-is-all-you-need/02.png" alt="Scaled Dot-Product Attention" loading="lazy" decoding="async">
</figure>
</div>
<div class="notion-column" style="flex:1">
<ul>
<li>Query <span class="math inline">\((q)\)</span>: 어떤 정보를 찾고자 하는지 나타내는 벡터
</li>
<li>Key <span class="math inline">\((k)\)</span>: Query와의 연관성을 계산하기 위한 벡터
</li>
<li>Value <span class="math inline">\((v)\)</span>: 실제로 결과에 전달할 정보를 담고 있는 벡터
</li>
</ul>
</div>
</div>
<div class="math-block">\[\displaystyle Attention(Q,K,V) = softmax(\frac{QK^T}{\sqrt{d_k}})V\]</div>
<p>Query와 Key 사이의 연관성을 계산하고 <span class="math inline">\((QK^T)\)</span>, 이를 기반으로 Value의 weighted sum을 수행하여 결과값을 도출하는 방식을 Scaled Dot-Product Attention이라고 부른다.</p>
<p>기존 Additive Attention이 <span class="math inline">\(e_{ij}=w_a^T\tanh(W_q q_i+W_k k_j)\)</span>와 같은 비선형식을 통해 Query와 Key 사이의 관계를 구하는 반면, Dot-Product Attention은 비선형 연산 없이 Matrix Multiplication만으로 similarity를 구할 수 있어 연산 효율이 더 높다.</p>
<p>그러나 Dot Product를 수행한 후 Softmax를 거치면 특정 값에 지나치게 높은 확률이 부여될 수 있으므로, 차원의 제곱근 <span class="math inline">\(\sqrt{d_k}\)</span>로 나누어 준다.</p>
<h3 id="section-7">3.2.2 Multi-Head Attention</h3>
<figure>
<img src="/images/papers/attention-is-all-you-need/03.png" alt="Multi-Head Attention" loading="lazy" decoding="async">
</figure>
<p>기존 Self-Attention에서 하나의 Attention Head만 사용하면 다양한 Token 간의 관계를 동시에 표현하기 어려울 수 있으며, Multi-Head Attention은 이러한 한계를 완화하기 위해 도입되었다.</p>
<p>따라서 기존 512차원의 Q, K, V를 8개의 64차원 Vector로 각각 Projection하여 독립적인 8개의 Attention Head에서 연산을 수행하고, 각 Head의 Output을 다시 합쳐 결과를 구한다. 이러한 방식을 Multi-Head Attention이라고 한다.</p>
<p>여기서 짚고 넘어가야 할 부분은 단순히 512차원의 Vector를 8등분하는 것이 아니라, 서로 다른 <span class="math inline">\(512 \times 64\)</span>의 Matrix를 통해 차원을 축소한다는 것이다. 이렇게 축소된 Q, K, V에 대해 서로 다른 Attention Head에서 연산을 수행하고, 그 결과를 이어 붙인다.</p>
<div class="math-block">\[H=\operatorname{Concat} (\operatorname{head}_1,\ldots,\operatorname{head}_8)\]</div>
<p>이후 <span class="math inline">\(H\)</span>에 <span class="math inline">\(512 \times 512\)</span> Weight Matrix <span class="math inline">\(W^O\)</span>를 곱해 최종 결과를 구한다.</p>
<div class="math-block">\[Z = HW^O\]</div>
<h3 id="section-8">3.2.3 Applications of Attention in our Model</h3>
<p>Transformer Model에서는 Multi-Head Attention을 세 가지 방식으로 활용한다.</p>
<ol>
<li><b>Encoder</b>
<p>: Encoder의 Multi-Head Self-Attention에서는 동일한 Input Vector <span class="math inline">\(X\)</span>로부터 모든 <span class="math inline">\(Q, K, V\)</span>를 생성한다. 이때 Input Vector <span class="math inline">\(X\)</span>는 이전 Layer의 Output일 수도 있다.</p>
</li>
<li><b>Decoder</b>
<p><b>2-1. Decoder’s Self-Attention</b></p>
</li>
</ol>
<p>: Decoder의 첫 번째 Sub-layer인 Self-Attention에서는 동일한 Input으로부터 <span class="math inline">\(Q, K, V\)</span>를 생성한다. 그러나 Decoder의 Autoregressive 특성을 유지해야 하므로 미래 위치에 대한 Attention Score에 Masking을 적용한다.</p>
<p><b>2-2. Decoder’s Cross-Attention</b></p>
<p>: Decoder의 두 번째 Sub-layer에서는 Encoder의 Output으로부터 <span class="math inline">\(K, V\)</span>를 생성하고, Decoder에서 Self-Attention을 거친 Output으로부터 <span class="math inline">\(Q\)</span>를 생성하여 Cross-Attention을 수행한다.</p>
<h2 id="section-9">3.3 Position-wise Feed-Forward Networks</h2>
<p>Transformer Block에는 Attention Layer뿐만 아니라 Position-wise Feed-Forward Network (FFN)도 존재한다.</p>
<div class="math-block">\[FFN(x) = max(0,xW_1 + b_1)W_2 + b_2\]</div>
<p>FFN은 두 개의 Linear Transformation과 그 사이의 ReLU Activation으로 구성된다.</p>
<p>FFN은 각 Token <span class="math inline">\((x_1, x_2, \cdots , x_n)\)</span>에 독립적으로 적용되며, 이때 모든 Token에 동일한 Weight를 사용한다. 물론 서로 다른 Transformer Layer의 FFN은 서로 다른 Weight를 사용한다.</p>
<h2 id="section-10">3.4 Embeddings and Softmax</h2>
<p>Transformer Block에 들어가기 전 각 Token을 Embedding Vector로 변환하여 Input으로 전달한다. 앞서 하나의 Token을 나타내는 Vector가 512차원으로 구성됨을 언급했다. 만약 입력 Sequence에 포함된 Token의 개수가 100개라면, Embedding을 거친 Input은 <span class="math inline">\(100 \times 512\)</span>의 Matrix로 표현된다.</p>
<p>최종 출력에서도 이러한 차원 변환이 이루어진다. Transformer의 Output을 바탕으로 모델은 어떤 Token을 출력할지 확률적으로 나타내야 한다. 따라서 하나의 출력 Token에 대한 Representation <span class="math inline">\(z\)</span>에 <span class="math inline">\(512 \times V\)</span>의 Weight Matrix를 곱하여 차원을 변환해야 한다(이때 <span class="math inline">\(V\)</span>는 Vocabulary Size이다). 이렇게 변환된 값을 Logit <span class="math inline">\(l\)</span>이라고 한다. 이후 <span class="math inline">\(l\)</span>에 Softmax를 적용하면 Token에 대한 확률 분포를 얻을 수 있다.</p>
<p>Embedding에 사용되는 Weight Matrix <span class="math inline">\(W_E\)</span>는 Encoder Input Embedding, Decoder Input Embedding 그리고 마지막 Pre-softmax Linear Layer에서 공유된다. 즉, Encoder와 Decoder에 처음 Input이 들어갈 때는 Embedding에 <span class="math inline">\(W_E\)</span>를 사용하고, 마지막 Output을 Logit <span class="math inline">\(l\)</span>로 변환할 때는 <span class="math inline">\(W_E^T\)</span>를 사용한다.</p>
<h2 id="section-11">3.5 Positional Encoding</h2>
<p>RNN, CNN과 달리 Self-Attention 자체는 각 Token의 위치 정보를 직접 고려하지 않는다. 그러나 실제 문장에서는 단어의 순서에 따라 의미가 크게 달라지기 때문에 Embedding Vector에 위치 정보를 더해주는 Positional Encoding을 도입하였다.</p>
<div class="math-block">\[X = E + PE\]</div>
<p>여기서 <span class="math inline">\(PE\)</span>는 Embedding Vector와 동일한 차원(512)로 구성된다.</p>
<div class="math-block">\[\displaystyle PE_{(pos,2i)}=\sin\left(\frac{pos}{10000^{2i/d_{\text{model}}}}\right)\]</div>
<div class="math-block">\[\displaystyle PE_{(pos,2i+1)}=\cos\left(\frac{pos}{10000^{2i/d_{\text{model}}}}\right)\]</div>
<p>위 식에서 <span class="math inline">\(pos\)</span>는 Token의 위치를, <span class="math inline">\(i\)</span>는 Sine-Cosine 쌍의 Index를 나타낸다.</p>
<p>예를 들어 <span class="math inline">\(d_{\text{model}}=4\)</span>라고 가정하면, 각 위치에 대한 Positional Encoding은 다음과 같이 구성된다.</p>
<div class="math-block">\[PE(pos)=[\sin(pos),\ \cos(pos),\ \sin(pos/100),\ \cos(pos/100)]\]</div>
<table>
<thead>
<tr>
<th scope="col">Position</th>
<th scope="col">Dimension 0</th>
<th scope="col">Dimension 1</th>
<th scope="col">Dimension 2</th>
<th scope="col">Dimension 3</th>
</tr>
</thead>
<tbody>
<tr>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>1</td>
<td>0.841</td>
<td>0.540</td>
<td>0.010</td>
<td>1.000</td>
</tr>
<tr>
<td>2</td>
<td>0.909</td>
<td>-0.416</td>
<td>0.020</td>
<td>1.000</td>
</tr>
<tr>
<td>3</td>
<td>0.141</td>
<td>-0.990</td>
<td>0.030</td>
<td>1.000</td>
</tr>
</tbody>
</table>
<p>논문에서 Sine과 Cosine을 통해 Token의 위치 정보를 나타낸 이유는 모델이 상대적 위치 정보를 쉽게 학습할 수 있을 것이라고 판단했기 때문이다. 고정된 Offset <span class="math inline">\(k\)</span>에 대해 <span class="math inline">\(PE_{pos+k}\)</span>는 <span class="math inline">\(PE_{pos}\)</span>의 Linear Transformation으로 표현할 수 있다. 즉, Token 간의 상대적 위치 정보를 모델이 쉽게 학습할 수 있을 것이라고 판단한 것이다.</p>
<p>또한 학습을 통해 Token의 위치를 표현하는 Learned Positional Embedding도 존재하며, 이 방법 역시 비슷한 성능을 보여준다. 그럼에도 Sine과 Cosine을 이용한 방법은 학습 과정에서 경험하지 못한 더 긴 Sequence의 위치에 대해서도 Positional Encoding을 생성할 수 있으므로 이를 채택하였다.</p>
<h1 id="section-12">4. Why Self-Attention</h1>
<figure>
<img src="/images/papers/attention-is-all-you-need/04.png" alt="Table 1: layer type comparison" loading="lazy" decoding="async">
</figure>
<p>이 논문은 Self-Attention을 선택한 이유로 크게 세 가지 근거를 제시한다. 상단의 Table 1을 통해 각 모델의 연산 특성을 비교할 수 있다.</p>
<ol>
<li><b>Complexity per Layer</b>
</li>
<li><b>Sequential Operations</b>
</li>
<li><b>Maximum Path Length</b>
</li>
</ol>
<h3 id="section-13">4.1 Complexity per Layer</h3>
<p><b>한 Layer에서 요구되는 전체 연산량을 의미한다. </b></p>
<ul>
<li><b>Self-Attention:</b> Token의 개수가 <span class="math inline">\(n\)</span>일 때 <span class="math inline">\(QK^T\)</span>를 연산하여 <span class="math inline">\(n \times n\)</span> 크기의 Matrix를 생성하고, Softmax를 적용한 Attention Weight를 바탕으로 <span class="math inline">\(d\)</span>차원의 Value Vector에 대해 Weighted Sum을 수행하여 Output Representation을 생성한다. 따라서 시간 복잡도는 <span class="math inline">\(O(n^2d)\)</span>이다.
</li>
<li><b>RNN:</b> Hidden Layer의 Weight Matrix 크기가 <span class="math inline">\(d \times d\)</span>이므로 각 Token에 대한 시간 복잡도는 <span class="math inline">\(O(d^2)\)</span>이다. 이를 총 <span class="math inline">\(n\)</span>개의 Input Token에 대해 수행해야 하므로 전체 시간 복잡도는 <span class="math inline">\(O(nd^2)\)</span>이다.
</li>
<li><span class="math inline">\(n &gt; d\)</span> : RNN의 연산 복잡도가 더 낮다.
</li>
<li><span class="math inline">\(n &lt; d\)</span> : Self-Attention의 연산 복잡도가 더 낮다.
</li>
</ul>
<p>그러나 최근에는 Sequence Length가 증가하는 추세이므로, Sequence Length가 Representation Dimension보다 큰 경우 Complexity per Layer 측면에서 RNN이 유리할 수 있다.</p>
<h3 id="section-14">4.2 Sequential Operations</h3>
<p><b>전체 연산을 완료하기 위해 순차적으로 수행해야 하는 연산 단계의 수를 의미한다.</b></p>
<ul>
<li><b>Self-Attention</b>: Input Sequence <span class="math inline">\(X\)</span>에 대해 <span class="math inline">\(W_Q, W_K, W_V\)</span>를 이용한 Projection과 Attention 연산을 병렬적으로 수행할 수 있으므로 Token 간 순차적인 연산 의존성이 없다. ⇒ <span class="math inline">\(O(1)\)</span>
</li>
<li><b>RNN</b>: 이전 Hidden State의 연산 결과가 다음 Hidden State의 Input으로 사용되기 때문에 <span class="math inline">\(n\)</span>에 비례하는 순차적인 연산이 필요하다. ⇒ <span class="math inline">\(O(n)\)</span>
</li>
</ul>
<h3 id="section-15">4.3 Maximum Path Length</h3>
<p><b>서로 다른 두 Token 사이의 정보를 전달하기 위해 거쳐야 하는 최대 연산 경로의 길이를 의미한다.</b></p>
<ul>
<li><b>Self-Attention</b>: 모든 Token이 다른 Token의 정보를 직접 참조할 수 있다. ⇒ <span class="math inline">\(O(1)\)</span>
</li>
<li><b>RNN</b>:  Hidden State를 순차적으로 거치며 Token의 정보가 전달된다. ⇒ <span class="math inline">\(O(n)\)</span>
</li>
</ul>
<h3 id="section-16">4.4 Other</h3>
<p>위에서 언급한 세 가지 측면 외에도 Self-Attention에 대한 설명이 이어진다. 앞서 설명했듯이 Sequence Length가 길어질수록 Self-Attention의 Complexity per Layer가 증가한다. 이를 완화하기 위해 Restricted Self-Attention을 제시한다. 기존 방식과 달리 주변 <span class="math inline">\(r\)</span>개의 위치에 있는 Token만 참조하는 특징을 가진다.</p>
<ul>
<li>Computational Complexity: <span class="math inline">\(O(rnd)\)</span>
</li>
<li>Maximum Path Length: <span class="math inline">\(O(n/r)\)</span>
</li>
</ul>
<p>이 경우 Computational Complexity는 줄어들었지만, Maximum Path Length는 증가하는 Trade-Off가 발생하게 된다.</p>
<p>또한 앞서 Self-Attention과 RNN을 비교한 것처럼 CNN과 비교하여 Self-Attention의 장점을 설명한다. 결국 Self-Attention이 RNN, CNN과 비교했을 때 연산 복잡도, 병렬성 및 정보 전달 경로 측면에서 유리한 특성을 가질 수 있음을 보여준다.</p>
<h1 id="section-17">5. Training</h1>
<p>Training Section에서는 학습에 사용된 기법들을 간단하게 정리하고 넘어갈 것이다.</p>
<ul>
<li><b>Optimizer</b>: Adam Optimizer를 사용하여 모델을 학습하였다. 이 과정에서 Learning Rate는 초반에 Warmup을 통해 증가시킨 후 점차 감소하도록 조정한다. 이를 통해 학습 초기에 급격한 Weight Update를 방지하고, 이후 점차 안정적으로 학습할 수 있도록 한다.
</li>
<li><b>Regularization</b>
<ul>
<li><b>Residual Dropout</b>
<p>: 각 Sub-layer의 Output에 Dropout을 적용한 후 Residual Addition과 Layer Normalization을 수행한다. Embedding Vector와 Positional Encoding을 더한 결과에도 Dropout을 적용한다.</p>
</li>
<li><b>Label Smoothing</b>
<p>: Label Smoothing은 정답 Label의 확률을 1보다 작게 낮추고, 나머지 Class에도 작은 확률을 부여하는 방식이다. 이 기법을 적용한 결과 Perplexity는 악화되었지만, Accuracy와 BLEU는 향상되었다.</p>
<ul>
<li><b>Perplexity</b>: 모델이 실제 정답 Token을 예측할 때의 불확실성을 나타내는 지표
</li>
<li><b>Accuracy</b>: 가장 높은 확률을 부여한 Token이 정답인지 평가하는 지표로, Perplexity는 정답에 부여한 확률까지 고려하지만 Accuracy는 고려하지 않는다.
</li>
<li><b>BLEU</b>: 모델이 생성한 번역문과 사람이 작성한 참조 번역문의 유사성을 평가하는 지표
</li>
</ul>
</li>
</ul>
</li>
</ul>
<h1 id="section-18">6. Results</h1>
<h3 id="section-19">6.1 Machine Translation</h3>
<figure>
<img src="/images/papers/attention-is-all-you-need/05.png" alt="Table 2: machine translation results" loading="lazy" decoding="async">
</figure>
<p>위 표를 통해 Transformer (big)이 EN-DE에서는 가장 높은 BLEU Score를 기록하였으며, EN-FR에서도 기존 상위 모델과 유사한 성능을 보였음을 확인할 수 있다.</p>
<p>또한 Training Cost 관점에서 주목할 점은 Transformer (base model)이 다른 모델에 비해 매우 적은 Training Cost로 기존 모델보다 향상된 성능을 보였다는 것이다.</p>
<p>따라서 Performance/Cost 비율의 측면에서 Transformer가 다른 모델에 비해 우수한 성능을 보여준다.</p>
<h3 id="section-20">6.2 Model Variation</h3>
<p>아래 Table 3는 Model을 구성하는 여러 Parameter를 변경했을 때 성능이 어떻게 변화하는지를 보여준다.</p>
<figure>
<img src="/images/papers/attention-is-all-you-need/06.png" alt="Table 3: model variations" loading="lazy" decoding="async">
</figure>
<ol>
<li><b>Attention Head의 개수 변화 (A)</b>
<p>: Attention Head의 개수가 무조건 많다고 해서 성능이 향상되는 것은 아니다. 다만 본 실험에서는 Single-Head Attention보다 Multi-Head Attention이 더 높은 성능을 보인다.</p>
</li>
<li><b>Key Dimension </b><b><span class="math inline">\(d_k\)</span></b><b>의 변화 (B)</b>
<p>: <span class="math inline">\(d_k\)</span>가 줄어들수록 성능은 악화된다. 이는 Query와 Key 사이의 Compatibility를 결정하는 것이 쉽지 않으며, 더 정교한 기법이 유리할 수 있음을 시사한다.</p>
</li>
<li><b>Model의 크기 변화 (C)</b>
<p>: 전반적으로 모델의 크기가 증가할수록 성능도 향상된다. Token의 Embedding Vector의 차원(<span class="math inline">\(d_{\text{model}}\)</span>)과 FFN의 Hidden Layer의 차원(<span class="math inline">\(d_{\text{ff}}\)</span>)이 증가할수록 높은 성능을 보인다. 그러나 이로 인해 모델 내에서 사용하는 Parameter가 많아지므로 Cost 측면에서 Trade-off가 발생한다.</p>
</li>
<li><b>Dropout, Label Smoothing의 효과 (D)</b>
<p>: 위 두 기법을 적용함으로써 더 높은 BLEU Score를 기록하였다.</p>
</li>
<li><b>Positional Encoding (E)</b>
<p>: 앞서 언급했듯이 Positional Encoding 방법에는 Sinusoidal 방식 외에도 학습을 통해 Token의 위치를 표현하는 Learned Positional Embedding이 존재한다. 실험 결과, 두 기법 사이에 큰 성능 차이가 없음을 보여준다.</p>
</li>
<li><b>Big Transformer</b>
<p>: 위의 Variation 중 상대적으로 높은 성능을 기록한 일부 설정(노란색 형광펜)을 반영하여 구성한 Transformer로 볼 수 있다. Base에 비해 더 높은 성능을 기록하지만, 더 많은 Parameter로 구성된다.</p>
</li>
</ol>
<h1 id="section-21">7. Conclusion &amp; Thought</h1>
<p>결국 기존 RNN을 Multi-Head Self-Attention으로 대체한 Transformer Model이 본 논문의 번역 실험에서 더 낮은 Cost로 우수한 성능을 달성할 수 있음을 확인하였다.</p>
<p>Transformer Model을 기반으로 다양한 모델들이 발전해 나갔다. 이후 읽게 될 여러 논문에서 제시하는 모델들이 기존 Transformer의 어떤 부분을 어떻게 변경하였는지, 왜 변경하였는지, 그리고 그로 인해 어떤 이점을 얻었는지를 분석함으로써 모델에 대한 이해와 인사이트를 높이는 방향으로 학습하고자 한다.</p>
<p>또한 Transformer Model을 Hardware에서 학습시킬 때 어떤 방식으로 병렬성을 확보할 수 있을지 궁금했다. 기존 CNN에서 Filter, Partial Sum, Image Data 등을 어떻게 Reuse하는지 살펴보았다면, Transformer Model을 가속하고 학습 및 추론의 효율을 높이기 위한 Hardware Technique에는 어떤 것들이 있는지도 궁금했다. (결국 이러한 관점을 이해하기 위해서는 모델 전반에 대한 이해가 필요할 것이라 생각한다.)</p>
</div>
