---
title: "Language Models are Unsupervised Multitask Learners"
permalink: /paper-notes/gpt-2/
short_title: GPT-2
paper_authors: Alec Radford et al.
paper_venue: OpenAI Technical Report
paper_year: 2019
paper_url: https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf
note_updated: '2026-12-25'
note_status: complete
excerpt: "본 논문의 궁극적인 목표는 다양한 Task를 수행할 수 있는 General Model을 만들고, 이러한 모델의 학습 과정을 라벨링 없이 진행하는 것이다."
topics:
- LLM
note_toc:
- depth: 1
  id: section-1
  title: "1. Introduction"
- depth: 2
  id: section-2
  title: "1.1 Problem"
- depth: 2
  id: section-3
  title: "1.2 Core Idea"
- depth: 1
  id: section-4
  title: "2. Approach"
- depth: 2
  id: section-5
  title: "2.1 Training Dataset"
- depth: 2
  id: section-6
  title: "2.2 Input Representation"
- depth: 3
  id: section-7
  title: "BPE"
- depth: 4
  id: section-8
  title: "Byte-level BPE"
- depth: 3
  id: section-9
  title: "2.3  Model"
- depth: 1
  id: section-10
  title: "3. Experiments"
- depth: 2
  id: section-11
  title: "3.1 Language Modeling"
- depth: 2
  id: section-12
  title: "3.2 Children’s Book Test (CBT)"
- depth: 2
  id: section-13
  title: "3.3 LAMBADA"
- depth: 2
  id: section-14
  title: "3.4 Winograd Schema Challenge"
- depth: 2
  id: section-15
  title: "3.5 Reading Comprehension"
- depth: 2
  id: section-16
  title: "3.6 Summarization"
- depth: 2
  id: section-17
  title: "3.7 Translation"
- depth: 2
  id: section-18
  title: "3.8 Question Answering"
- depth: 1
  id: section-19
  title: "4. Generalization vs Memorization"
- depth: 2
  id: section-20
  title: "4.1 Bloom Filter"
- depth: 1
  id: section-21
  title: "5. Related Work"
- depth: 1
  id: section-22
  title: "6. Discussion"
---
<div class="notion-body" markdown="0">
<h1 id="section-1">1. Introduction</h1>
<h2 id="section-2">1.1 Problem</h2>
<p>기존 ML 시스템은 학습된 Task에 대해서는 뛰어난 성능을 보이고 있었다. 그러나 이러한 시스템은 두 가지 변화에 민감하다.</p>
<ul>
<li><b>Data Distribution</b>: 입력 데이터가 따르는 분포
<ul>
<li>실제 동물의 사진으로 학습된 분류기는 일반적인 사진에서는 높은 성능을 보이지만, 만화로 그려진 동물을 분류하는 데에는 어려움을 겪을 수 있다.</li>
</ul>
</li>
<li><b>Task Specification</b>: 모델에 요구되는 Task의 정의
<ul>
<li>Classification을 목적으로 만들어진 모델에 ‘문장’을 생성하도록 요구하면 이를 이행하기 어렵다.</li>
</ul>
</li>
</ul>
<p>따라서 저자들은 기존 ML 시스템을 범용 모델(Generalist)이 아닌 Narrow Expert로 평가한다. 본 논문의 궁극적인 목표는 다양한 Task를 수행할 수 있는 General Model을 만들고, 이러한 모델의 학습 과정을 라벨링 없이 진행하는 것이다.</p>
<p>일반적인 ML 시스템은 정해진 Task에 맞는 Training Data를 수집하고, 모델이 주어진 조건에 맞게 행동하도록 학습시킨 뒤, 학습에 사용하지 않은 데이터로 성능을 평가하는 과정을 통해 만들어진다. 이렇게 정해진 Domain 내에서 특정 Task를 수행하도록 만들어진 모델은 앞서 언급한 Narrow Expert가 된다.</p>
<p>실제 환경에서는 학습에 사용된 Data Distribution과 다른 분포의 입력이 등장할 수 있다. 저자들은 입력의 다양성이 증가할 때 모델이 불안정한 모습을 보였다는 점을 근거로 기존 방식의 한계를 지적한다. 결국 이렇게 학습된 모델은 다양한 환경에서 높은 Generalization 성능을 보장하지 못한다.</p>
<p>또한 Generalization 성능이 부족한 이유 중 하나로 Single-task Training on Single-domain Datasets를 지목한다. 시스템을 학습시킬 때 더욱 다양한 Domain과 Task를 제공해야 한다.</p>
<h2 id="section-3">1.2 Core Idea</h2>
<p>당시 NLP에서 가장 좋은 성능을 보이던 시스템들은 Pre-training과 Supervised Fine-tuning을 결합하고 있었다. 논문에서는 Task-specific Architecture가 더 이상 필요하지 않으며, 대량의 Text Dataset으로 학습된 여러 개의 Self-attention Block을 다른 Task에 전달하여 Fine-tuning하는 것으로 충분하다고 설명한다.</p>
<p>GPT-2는 여기서 더 나아가 <b>별도의 Supervised Training 없이도 특정 Task를 수행할 수 있도록 연구</b>되었다. 그 결과 Language Model이 Parameter나 Architecture의 변경 없이 다양한 Downstream Task를 Zero-shot Setting에서 수행할 수 있음을 보여준다.<br>
<br>
⇒ Zero-shot Setting: 학습한 지식을 별도의 Fine-tuning 없이 새로운 Downstream Task에 적용하는 환경을 의미</p>
<h1 id="section-4">2. Approach</h1>
<p>아래 식은 특정 문장이 나타날 확률을 계산하기 위한 식이다.</p>
<p><span class="math inline">\(s_i\)</span>를 문장에 등장하는 <span class="math inline">\(i\)</span>번째 토큰이라고 하면, <span class="math inline">\(n\)</span>개의 토큰으로 이루어진 문장이 나타날 확률은 아래와 같다.</p>
<div class="math-block">\[p(x)=\prod_{i=1}^{n}p(s_i\mid s_1,\ldots,s_{i-1})\]</div>
<p>예시: <code>I love LLM</code>이라는 문장이 나타날 확률은 아래와 같이 표현할 수 있다.</p>
<div class="math-block">\[p(\text{I}) \times\;p(\text{love}\mid\text{I}) \times\;p(\text{LLM}\mid\text{I, love})\]</div>
<p>Self-Attention의 등장으로 모델이 이러한 확률을 표현하는 능력이 크게 향상되었다.</p>
<p>그러나 실제 NLP Task를 처리할 때는 Input과 Output만으로 다양한 Task를 구분하기 어렵다. 동일한 Input이 주어져도 어떤 Task를 수행하느냐에 따라 Output이 달라지기 때문이다. 따라서 확률은 아래와 같이 표현된다.</p>
<div class="math-block">\[p(\text{output}\mid\text{input, task})\]</div>
<p>이를 Task Conditioning이라고 한다. 기존에는 Architecture 및 Algorithm 수준의 Task Conditioning 기법이 제시되었으나, 본 논문에서 제시한 방법은 <b>Task, Input, Output을 모두 하나의 Symbol Sequence로 표현하는 것이다.</b></p>
<p>저자들은 Language Modeling을 이용해 앞서 언급한 여러 Task를 학습할 경우, Sequence에서 정답을 별도로 지정할 필요가 없다고 설명한다. 이상적인 상황에서는 Unsupervised Objective를 최소화하는 해가 Supervised Objective 또한 최소화하므로, <b>Unsupervised Objective를 최적화하는 것이 문제로 제기된다</b>.</p>
<p>앞서 GPT-2는 Task, Input, Output을 모두 하나의 Symbol Sequence로 표현하여 학습한다고 설명했다. 즉, Task 역시 자연어로부터 직접 학습해야 하며, 이를 Dialogue(대화)를 통해 학습하는 선행 연구가 있었다. 해당 연구는 QA Task에서 별도의 Reward Signal 없이도 Question → Answer로 이어지는 응답을 예측함으로써, 모델이 Task가 포함된 Input을 학습할 수 있음을 보여준다.</p>
<p>그러나 저자들은 Dialogue 기반의 학습이 제한적이라고 주장한다. 인터넷에는 QA Task뿐만 아니라 다양한 Task의 수행 결과도 존재하기 때문이다. 저자들은 뉴스 기사, 번역문, QA Board 등에 게시된 다양한 글을 통해 모델을 학습할 수 있다고 주장한다. 이는 방대한 양의 글을 활용한 모델 학습의 가능성을 시사하며, 이로 인해 모델의 크기가 중요한 요소가 되었다.</p>
<p>아래 세 그림은 앞서 설명한 Language Model 학습 접근 방식의 발전 과정을 AI를 활용하여 시각화한 것이다.</p>
<p></p>
<div class="notion-columns">
<div class="notion-column" style="flex:29.17">
<figure>
<img src="/images/papers/gpt-2/01.png" alt="" loading="lazy" decoding="async">
</figure>
<p></p>
</div>
<div class="notion-column" style="flex:33.33">
<figure>
<img src="/images/papers/gpt-2/02.png" alt="" loading="lazy" decoding="async">
</figure>
</div>
<div class="notion-column" style="flex:37.5">
<figure>
<img src="/images/papers/gpt-2/03.png" alt="" loading="lazy" decoding="async">
</figure>
</div>
</div>
<h2 id="section-5">2.1 Training Dataset</h2>
<p>이전의 학습 방식에서는 위키피디아, 신문 기사 등을 활용했으나, GPT-2는 다양한 Dataset을 학습에 활용하기 위해 Crawling을 통해 데이터를 수집하였다. 그러나 이러한 방식에는 Data Quality라는 문제가 존재한다. </p>
<p>기존 연구에서는 Data Quality 문제로 인해 Crawling을 통해 얻은 모든 데이터를 사용하지 않고, 구현하고자 하는 모델에 필요한 문서들을 선별하여 사용함으로써 좋은 성능을 기록하였다. </p>
<p>그러나 GPT-2는 모델을 학습할 때 특정 Task를 위한 Dataset을 선별하는 작업을 피하고자 한다. 따라서 Data Quality를 중요하게 고려하는 새로운 방식을 적용한다. 바로 ‘Reddit’이라는 플랫폼을 활용하는 것이다.</p>
<p>Reddit에서 3 Karma 이상을 얻은 게시글의 Outbound Link를 선별하여 모델 학습에 활용하였다. 이를 통해 사람들이 유용하다고 판단한 글을 기반으로 모델을 학습시켜 Data Quality를 높이고자 했음을 확인할 수 있다.</p>
<p>그러나 위 방법으로 얻은 Dataset의 Quality를 더욱 높이기 위해 다음과 같은 추가적인 정제 과정을 거쳤다.</p>
<ul>
<li>최근에 생성된 링크 제외</li>
<li>중복 제거</li>
<li>경험에 기반한 자체적인 Cleaning</li>
<li>Wikipedia 문서 제거 (Training Dataset과 Evaluation Dataset 사이의 데이터 중복을 피하기 위해)</li>
</ul>
<p>위 과정을 통해 얻은 Dataset을 ‘<b>WebText</b>’라고 부른다. </p>
<p>아래 표는 WebText에 실제로 존재하는 영어↔프랑스어 번역 예시를 보여준다. 해당 Dataset은 별도로 제작된 것이 아니다. Language Model은 이러한 데이터를 활용한 학습 과정에서 두 언어 사이의 관계를 학습한다. </p>
<figure>
<img src="/images/papers/gpt-2/04.png" alt="" loading="lazy" decoding="async">
</figure>
<h2 id="section-6">2.2 Input Representation</h2>
<p>Language Model은 모든 문자열(String)에 대해 확률을 계산하고, 이를 생성할 수 있어야 한다. 그러나 기존의 Preprocessing 방식은 모델이 표현할 수 있는 문자열의 범위를 제한한다. 기존에는 텍스트의 대문자를 소문자로 변환하는 과정에서 대문자에 대한 정보가 손실될 수 있었으며, Vocabulary에 없는 단어를 특정 Token으로 대체함으로써 원래 단어의 정보가 손실되거나 다른 정보로 인식될 수 있었다.</p>
<p>이를 해결하기 위해 UTF-8 Byte Sequence를 활용하는 방식이 제시된다. 즉, 문자열을 Byte 단위로 분할하여 학습함으로써 <span class="math inline">\(2^8 = 256\)</span>개의 기본 Symbol만으로 모든 유효한 문자열을 표현할 수 있게 된다. 그러나 이러한 Byte-level Language Model은 Word-level Language Model에 비해 낮은 성능을 보였다.</p>
<ul>
<li>Word-level: I / love / LLM</li>
<li>Byte-level: I / _ / l / o / v / e / _ / L / L / M</li>
</ul>
<h3 id="section-7">BPE</h3>
<p>위의 문제를 해결하기 위해 Word-level과 Byte-level의 특징을 결합한 BPE(Byte Pair Encoding)가 제시된다.</p>
<p>BPE는 자주 등장하는 Byte Sequence를 하나의 Token으로 통합하고, 그렇지 않은 Byte Sequence는 더 작은 Token 단위로 분리하는 방식이다. 예를 들어 ‘apple’과 ‘apples’라는 단어가 있다면, ‘apple’은 하나의 Token으로 묶고 ‘s’는 별도로 분리하는 방식이다.</p>
<p>기존 BPE 구현에서는 Byte가 아닌 Unicode Code Point를 기본 단위로 사용하는 경우가 많다. 모든 Unicode 문자를 표현하기 위해서는 매우 큰 Base Vocabulary(Final Vocabulary를 구성하기 위한 초기 Symbol 집합)가 필요하므로, GPT-2는 Byte-level BPE를 사용한다.</p>
<ul>
<li>Word-level: apple</li>
<li>Unicode 기반 BPE(초기 분할): a / p / p / l / e</li>
<li>Byte-level BPE(초기 분할): 61 / 70 / 70 / 6C / 65</li>
</ul>
<h4 id="section-8">Byte-level BPE</h4>
<p> Byte-level BPE에서도 dog. / dog! / dog?와 같이 문장부호가 포함된 단어를 각각 하나의 Token으로 인식하는 문제가 발생했다. 따라서 의도적으로 문장부호와의 병합을 방지하여 Final Vocabulary(Transformer에서 Embedding에 사용되는 Token 집합)의 부담을 줄인다.</p>
<p>이 방식을 통해 Word-level의 장점인 자주 등장하는 단어의 효율적인 처리와 Byte-level의 장점인 작은 Base Vocabulary를 활용한 모든 Unicode 문자열의 표현을 동시에 확보할 수 있다.</p>
<p>이 단계에서는 Transformer Block에 입력되기 이전에 문자열을 어떤 Token 단위로 분할할지 결정한다. Transformer 내부 연산이 아니라는 점에 주의해야 한다.</p>
<h3 id="section-9">2.3  Model</h3>
<p>GPT-1과 GPT-2는 <i>Attention Is All You Need</i>에서 제시된 Encoder-Decoder 구조의 Transformer가 아닌 Decoder-only Architecture를 사용한다.</p>
<p>그러나 GPT-1과 GPT-2 사이에는 몇 가지 차이가 존재한다. 먼저 Layer Normalization의 위치가 각 Sub-layer의 Output에서 Input으로 이동하였다. 이로 인해 모델이 깊어져도 Gradient가 전달될 수 있는 직접적인 경로가 확보되어 더욱 안정적인 학습이 가능해진다.</p>
<div class="notion-columns">
<div class="notion-column" style="flex:50">
<figure>
<img src="/images/papers/gpt-2/05.png" alt="GPT-1 decoder block" loading="lazy" decoding="async">
<figcaption>GPT-1 decoder block</figcaption>
</figure>
</div>
<div class="notion-column" style="flex:50">
<figure>
<img src="/images/papers/gpt-2/06.png" alt="GPT-2 decoder block" loading="lazy" decoding="async">
<figcaption>GPT-2 decoder block</figcaption>
</figure>
</div>
</div>
<p>그 외에도 Residual Layer의 Weight Initialization 과정에서 <span class="math inline">\(\frac{1}{\sqrt{N}}\)</span>의 Scaling Factor를 사용한다.</p>
<ul>
<li>Residual Layer의 개수: <span class="math inline">\(N\)</span></li>
</ul>
<p>Hyperparameter의 크기도 증가하였다.</p>
<ul>
<li>
<p>Vocabulary Size: 50,257</p>
<ul>
<li>모델이 Embedding Vector로 표현할 수 있는 서로 다른 Token의 총개수</li>
</ul>
</li>
<li>
<p>Context Size: 1,024 Tokens </p>
<ul>
<li>모델이 한 번에 고려할 수 있는 Token Sequence의 최대 길이를 의미한다.</li>
</ul>
</li>
<li>
<p>Batch Size: 512</p>
</li>
</ul>
<h1 id="section-10">3. Experiments</h1>
<figure>
<img src="/images/papers/gpt-2/07.png" alt="" loading="lazy" decoding="async">
</figure>
<p>실험에는 네 가지 규모의 모델이 사용된다. <span class="math inline">\(d_{model}\)</span>은 각 Token을 표현하는 Hidden Vector의 차원을 의미한다. 117M 모델은 기존 GPT-1과, 345M 모델은 당시 가장 큰 BERT 모델인 BERT-Large와 유사한 Parameter 규모를 가진다. 마지막 1542M 모델은 본 논문에서 GPT-2라고 지칭하는 모델이다.</p>
<h2 id="section-11">3.1 Language Modeling</h2>
<figure>
<img src="/images/papers/gpt-2/08.png" alt="" loading="lazy" decoding="async">
</figure>
<p>GPT-2는 8개의 Evaluation Dataset 중 7개에서 기존 SOTA를 넘어섰다. 모든 실험은 Zero-shot Setting에서 진행되었으며, 별도의 Fine-tuning 없이 얻은 성능이다.</p>
<p>PTB, WikiText-2와 같이 규모가 작은 Dataset뿐만 아니라, LAMBADA, CBT와 같이 Long-range Dependency를 모델링하는 능력을 평가하는 Dataset에서도 좋은 성능을 보여준다. 대체로 Model Size가 증가할수록 성능이 향상되는 경향을 확인할 수 있다.</p>
<p>그러나 1BW에서는 기존 SOTA에 비해 낮은 성능을 보인다. 1BW는 평가 대상 중 가장 큰 Dataset이며, 문장 단위의 순서를 무작위로 섞은 Dataset이다. 이로 인해 문장 내부의 문맥은 유지되지만 문장 사이의 장기적인 문맥 관계가 손실되므로, GPT-2의 Long-range Dependency 모델링 능력을 충분히 활용하기 어려울 가능성이 있다고 저자들은 설명한다.</p>
<h2 id="section-12">3.2 Children’s Book Test (CBT)</h2>
<figure>
<img src="/images/papers/gpt-2/09.png" alt="" loading="lazy" decoding="async">
</figure>
<p>Children’s Book Test는 문맥을 바탕으로 다양한 종류의 단어를 예측하는 능력을 평가하는 Dataset이다. Language Model의 크기가 증가할수록 전반적으로 Accuracy가 향상되며, 기존 SOTA보다 높은 성능을 보여준다. 이를 통해 GPT-2가 주어진 문맥을 파악하여 적절한 단어를 선택하는 능력을 갖추고 있음을 확인할 수 있다.</p>
<h2 id="section-13">3.3 LAMBADA</h2>
<p>LAMBADA Dataset은 Long-range Dependency를 모델링하는 능력을 평가하기 위해 만들어진 Dataset이다. 앞선 문맥을 파악해야 정답을 예측할 수 있는 문제로 구성되어 있다. 즉, 마지막에 주어진 단일 문장만으로는 정답을 구하기 어렵다. </p>
<p>GPT-2는 기존 모델에 비해 Perplexity를 99.8 → 8.63으로 감소시키고, LM Accuracy를 19% → 52.66%로 향상시키며 큰 성능 개선을 보여주었다.</p>
<p>여기에 Stop-word Filter를 적용하면 LM Accuracy가 52.66% → 63.24%로 향상된다.</p>
<p>Stop-word Filter는 LAMBADA Dataset에 맞춘 필터로서, 문장의 마지막 단어로 등장하기에 적합하지 않을 가능성이 높은 Token을 제외하고 남은 후보 중 확률이 가장 높은 Token을 선택하도록 한다.</p>
<p>LAMBADA Dataset은 문장의 마지막에 등장할 단어를 정확하게 예측했는지를 평가한다. 그러나 GPT-2는 이전 Token들을 바탕으로 다음 Token을 예측하도록 학습되었으며, 다음 Token이 반드시 문장을 끝내야 한다는 목표로 학습된 것은 아니다. 따라서 앞서 언급한 Stop-word Filter를 적용하면 Accuracy를 더욱 높일 수 있다.</p>
<h2 id="section-14">3.4 Winograd Schema Challenge</h2>
<p>Winograd Schema Challenge는 모델의 Commonsense Reasoning(상식 추론) 능력을 평가하는 Dataset이다.</p>
<p>The trophy doesn't fit in the suitcase because <b>it</b> is too <b>large</b>.<br>
<br>
여기서 it이 가리키는 것은 trophy이다.</p>
<p>The trophy doesn't fit in the suitcase because <b>it</b> is too <b>small</b>.<br>
<br>
여기서 it이 가리키는 것은 suitcase이다.</p>
<p>이와 같이 모델이 trophy와 suitcase 사이의 관계를 파악하여 ‘it’이 무엇을 가리키는지 예측하도록 한다. 아래 그래프에서 볼 수 있듯이, GPT-2는 기존 SOTA 대비 Accuracy를 약 7%p 향상시켰다.</p>
<figure>
<img src="/images/papers/gpt-2/10.png" alt="" loading="lazy" decoding="async">
</figure>
<h2 id="section-15">3.5 Reading Comprehension</h2>
<p>Reading Comprehension 능력을 평가하기 위해 CoQA(Conversational Question Answering) Dataset을 활용한다. 답변을 생성하기 위해서는 앞서 제시된 문답과 현재 질문을 함께 파악해야 한다. 기존 SOTA인 BERT 계열 모델보다는 낮은 성능을 보였지만, Zero-shot Setting에서 우수한 성능을 달성했다는 점에 의의가 있다.</p>
<h2 id="section-16">3.6 Summarization</h2>
<p></p>
<figure>
<img src="/images/papers/gpt-2/11.png" alt="" loading="lazy" decoding="async">
</figure>
<p>다음으로 Summarization 능력을 평가한다. Table 4에서는 GPT-2를 두 가지 경우로 나누어 평가한다. 앞선 실험에서 Stop-word Filter를 적용했다면, Summarization에서는 Top-k Sampling을 적용하여 Token을 생성한다.</p>
<ol>
<li>
<p> GPT-2 <code>TL;DR:</code> </p>
<p>: 여기서 <code>TL;DR:</code>은 Too Long; Didn’t Read의 약자이다. GPT-2는 요약을 위한 별도의 학습을 수행하지 않았으므로, 이 문구를 통해 모델에 수행할 Task를 지정한다.</p>
</li>
<li>
<p>GPT-2 no hint</p>
<p>: No hint는 말 그대로 Task를 지정하지 않고 GPT-2에 입력 문서를 제공하는 경우이다.</p>
</li>
</ol>
<p>GPT-2에 Task를 지정했을 때 더 높은 요약 성능을 보이는 것을 확인할 수 있다. 이는 동일한 모델과 Parameter를 사용하더라도 자연어로 Task를 직접 지정함으로써 성능을 향상시킬 수 있음을 보여준다.</p>
<h2 id="section-17">3.7 Translation</h2>
<p>GPT-2에 French → English와 English → French 번역을 수행하도록 했을 때, 기존 SOTA에 비해 아쉬운 성능을 보였다. French → English의 번역 성능이 English → French보다 상대적으로 높았다. 이는 GPT-2가 영어 문장을 더 잘 생성할 수 있기 때문이다.</p>
<p>비록 기존 SOTA에 비해 낮은 성능을 보였지만, 논문에서는 GPT-2가 학습한 WebText에 프랑스어 데이터가 매우 적게(10 MB) 포함되어 있었음을 강조한다. 또한 학습 Dataset을 구축할 때 영어가 아닌 웹 페이지를 의도적으로 제거하였기에, 매우 적은 양의 프랑스어 데이터만으로도 어느 정도 번역을 수행할 수 있었다는 점에 주목한다.</p>
<p>이는 일반적인 영어 문서에 자연스럽게 포함된 번역 예시를 학습함으로써 GPT-2가 번역 능력을 일부 획득했을 가능성을 시사한다.</p>
<h2 id="section-18">3.8 Question Answering</h2>
<p>이번 Question Answering 실험에서는 주어진 문서에서 답을 찾는 것이 아니라, GPT-2가 Parameter에 학습한 정보만을 활용하여 질문에 답변할 수 있는지를 평가한다.</p>
<p>단순 Baseline의 Accuracy가 1%인 것에 비해, GPT-2는 4.1%의 Accuracy를 보여준다. </p>
<figure>
<img src="/images/papers/gpt-2/12.png" alt="" loading="lazy" decoding="async">
</figure>
<p>위 표는 GPT-2가 생성한 답변과 해당 답변의 Probability를 보여준다. 높은 Probability가 부여되었다고 해서 해당 답변이 항상 정확한 것은 아님을 확인할 수 있다.</p>
<p>그럼에도 이 실험은 GPT-2가 자체적으로 학습한 Parameter 내의 정보를 활용하여 답변을 생성할 수 있음을 보여준다.</p>
<h1 id="section-19">4. Generalization vs Memorization</h1>
<p>이 Section의 핵심 주제는 GPT-2의 Evaluation Dataset과 Training Data(WebText)가 일부 중복되어 GPT-2의 성능이 실제보다 높게 평가되었는지를 확인하는 것이다. 즉, 기존에 학습한 데이터를 기억하여 얻은 답변인지, 모델의 일반화 능력을 통해 얻은 답변인지를 확인하는 것이다. 이를 분석하기 위해 Bloom Filter를 적용한다.</p>
<h2 id="section-20">4.1 Bloom Filter</h2>
<p>먼저 WebText의 Training Data를 대상으로 8-gram을 생성하고 이를 Bloom Filter에 등록하였다. N-gram은 연속된 N개의 Token을 하나의 Sequence로 구성한 것을 의미한다.</p>
<p>이후 Bloom Filter를 이용하여 Evaluation Dataset의 Sequence가 WebText에 포함되어 있는지 확인하고 중복도를 측정한다. 그 결과는 아래와 같다.</p>
<figure>
<img src="/images/papers/gpt-2/13.png" alt="" loading="lazy" decoding="async">
</figure>
<figure>
<img src="/images/papers/gpt-2/14.png" alt="" loading="lazy" decoding="async">
</figure>
<p>WebText Training Dataset과 일부 Evaluation Dataset 사이에서 중복이 확인되었다. 그러나 주목할 점은 기존 Evaluation Dataset에서도 자체 Training Set과 Test Set 사이에  많은 중복이 존재한다는 사실이다. 따라서 이러한 데이터 중복은 GPT-2의 학습 데이터에서만 나타나는 문제가 아님을 보여준다.</p>
<figure>
<img src="/images/papers/gpt-2/15.png" alt="" loading="lazy" decoding="async">
</figure>
<p>Memorization을 확인하기 위한 또 다른 방법으로, 학습에 사용한 WebText Training Set과 학습에 사용하지 않은 WebText Test Set에서 각각 성능을 평가하고 비교하였다.</p>
<p>만약 Training Set에서만 Perplexity가 크게 감소한다면, GPT-2가 Training Data를 기억(Memorization)하여 답변을 생성하는 경향이 있다고 추측할 수 있다.</p>
<p>그러나 Figure 4의 그래프에서 볼 수 있듯이, 모델의 크기가 증가함에 따라 Training Set과 Test Set 모두에서 Perplexity가 비슷하게 감소함을 확인할 수 있다.</p>
<p>따라서 GPT-2의 성능이 단순한 Memorization에만 의존하는 것이 아니라, Generalization 능력에 의해서도 나타난다는 점을 시사한다.</p>
<p>오히려 GPT-2가 아직 WebText를 충분히 학습하지 못한 Underfitting 상태임을 시사한다고 저자들은 설명한다.</p>
<h1 id="section-21">5. Related Work</h1>
<p>GPT-2 논문은 Large Dataset을 이용하여 대규모 모델을 학습시키고, 이를 통해 하나의 모델이 여러 Task를 수행할 수 있도록 하는 것을 주요 연구 주제로 삼는다.</p>
<p>이러한 접근 방식은 과거에도 시도되었다. 실제로 Large Dataset을 이용하여 모델을 학습시킨 선행 연구가 존재한다. 또한 저자들은 기존 Generative Model 연구에서 모델이 명시적으로 학습하지 않은 기능을 획득한 사례가 존재했음을 언급한다. 특히 Wikipedia Article을 생성하도록 학습된 모델이 서로 다른 언어 사이에서 이름을 번역하는 능력도 함께 획득했다는 점에서 GPT-2 연구에 영감을 주었다고 설명한다.</p>
<h1 id="section-22">6. Discussion</h1>
<p>GPT-2는 웹사이트에서 방대한 양의 데이터를 수집하였으며, 해당 데이터를 라벨링하는 데에는 많은 비용이 발생하므로 별도의 라벨링 없이 Language Modeling을 통해 Unsupervised Multitask Learning을 수행하였다. 이렇게 학습된 모델은 Experiments Section에서 확인했듯이 여러 Task에서 좋은 성능을 보여주었다. 이러한 결과는 Unsupervised Multitask Learning의 중요성을 강조하며, 이와 관련된 연구가 모델 학습에 중요한 역할을 할 수 있음을 시사한다.</p>
<p>GPT-2는 Summarization 등의 Task에서 좋은 성과를 내지 못했다. GPT-2는 범용 모델의 가능성을 보여주었지만, 실제로 활용하기에는 아직 부족한 부분이 많다. </p>
<p>본 논문에서 GPT-2는 별도의 Fine-tuning을 거치지 않았다. 그러나 이전 GPT-1에 Fine-tuning을 적용하여 좋은 성과를 얻었던 경험을 바탕으로, 후속 연구에서 GPT-2에도 Fine-tuning을 적용하는 방향으로 발전시킬 수 있음을 시사한다.</p>
<p>마지막으로 GPT-2는 현재 Token을 기준으로 이전 Token들의 문맥 정보만을 활용한다(Uni-directional). 반면 BERT는 양방향 Token 사이의 문맥 정보를 얻을 수 있다(Bi-directional). GPT-2의 Large Training Dataset과 Model Capacity를 통해 Uni-directional Representation의 한계를 극복할 수 있을지는 추가적인 연구가 필요하다고 말한다.</p>
<p></p>
</div>
