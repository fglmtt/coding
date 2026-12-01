# Large language models

## Table of contents

- [1. What an LLM looks like](#1-what-an-llm-looks-like)
- [2. Getting the parameters](#2-getting-the-parameters)
    - [2.1. Pre-training](#21-pre-training)
    - [2.2. Objective function](#22-objective-function)
    - [2.3. Fine-tuning](#23-fine-tuning)
    - [2.4. Reinforcement learning](#24-reinforcement-learning)
    - [2.5. Recap](#25-recap)
- [3. Costs](#3-costs)
- [4. Scaling hypothesis](#4-scaling-hypothesis)
- [5. What could possibly go wrong](#5-what-could-possibly-go-wrong)
    - [5.1. Non-determinism](#51-non-determinism)
    - [5.2. Hallucinations](#52-hallucinations)
- [Glossary](#glossary)
- [Bibliography](#bibliography)
- [Licenses](#licenses)

## 1. What an LLM looks like

An LLM is an AI model that has been trained on large amounts of data and is able to generate text in a human-like fashion.

> [!example]
> `llama-2-70b` (released in 2023) has 70 billion parameters. Each parameter is a 16-bit (2-byte) floating-point value, thus `parameters` is around 70 billion × 2 bytes ≈ 140GB.

![What an LLM looks like on the filesystem](images/llm-files.drawio.svg)

## 2. Getting the parameters

### 2.1. Pre-training

The hard part is not running the model, but rather getting the parameters. Think of it as compressing a chunk of the Internet.

> [!example]
> `llama-2-70b` was trained on about 10TB of text, using 6,000 GPUs for 12 days, at an estimated cost of about USD 1–3M. 10TB of text is zipped into 140GB of `parameters`, roughly a 70x compression.

> [!warning] Compression is lossy
> When you unzip a `.zip` file, you get back exactly what you zipped. An LLM does not hold a copy of what it was trained on: it generates content anew.

### 2.2. Objective function

Fundamentally, the objective of an LLM is to predict the next token in a sequence.

The next-token prediction is a simple but powerful objective that forces the model to learn a lot about the world. This knowledge is compressed into `parameters`.

![Next-token prediction](images/next-token.drawio.svg)

### 2.3. Fine-tuning

The result of pre-training (see [§2.1](#21-pre-training)) is something like a document generator. Pre-training is just the first stage of training.

The second stage of training is fine-tuning, which turns the document generator into an assistant.

Fine-tuning maintains the same objective function as pre-training (see [§2.2](#22-objective-function)), but with a different data set.

---

The data set used for fine-tuning is a set of manually-collected conversations written by people specifically hired for this purpose. A conversation is a document that follows a question-and-answer style.

> [!example]
> The chat version of `llama-2-70b` was fine-tuned on about 27,000 conversations.

After fine-tuning, the LLM switches to a question-and-answer mode. Remarkably, not only can it answer questions about information learned during fine-tuning, but it can also access the knowledge it accumulated during pre-training.

### 2.4. Reinforcement learning

The third stage of training is reinforcement learning. Here, the model learns by trial and error: outputs that get a reward become more likely.

The reward may come from people, who compare two outputs and pick the better one. Since people are slow and expensive, their choices are used to train a second model that scores outputs automatically. Either way, the reward measures what looks good to people, which is not necessarily what is correct.

Reinforcement learning is particularly effective when a program can tell whether the output is correct. Code is the textbook case: the output can be checked by running tests.

### 2.5. Recap

| Stage                  | Quantity                   | Quality | Outcome            |
| ---------------------- | -------------------------- | ------- | ------------------ |
| Pre-training           | Chunk of the Internet      | Low     | Document generator |
| Fine-tuning            | Thousands of conversations | High    | Assistant          |
| Reinforcement learning | Millions of attempts       | n/a     | Better assistant   |

As a rule of thumb, pre-training gathers knowledge, fine-tuning shapes that knowledge into the desired style, and reinforcement learning rewards what works.

## 3. Costs

![Cost of training AI models over time](images/training-cost.drawio.svg)

Adapted from [How much does it cost to train frontier AI models?](https://epoch.ai/blog/how-much-does-it-cost-to-train-frontier-ai-models) (Epoch AI, CC-BY).

---

GPUs are not the only cost.

![Breakdown of the cost of training AI models](images/cost-breakdown.drawio.svg)

Adapted from [How much does it cost to train frontier AI models?](https://epoch.ai/blog/how-much-does-it-cost-to-train-frontier-ai-models) (Epoch AI, CC-BY).

## 4. Scaling hypothesis

> [!quote] The bitter lesson (Sutton, 2019)
> General methods that leverage computation are ultimately the most effective, and by a large margin.

> [!quote] Scaling laws (Kaplan et al., 2020)
> Model performance depends most strongly on scale, which consists of three factors: the number of model parameters, the size of the dataset, and the amount of compute.

---

> [!info] Scaling hypothesis
> The more parameters, data, and compute, the better the model
> - Weak interpretation: the error rate decreases predictably as compute grows
> - Strong interpretation: as the error rate decreases, new abilities unexpectedly emerge

> [!warning] The strong interpretation is debated
> Abilities may seem to emerge unexpectedly just because of how we measure them. A different measurement may show a gradual improvement instead.

---

![Constraints to scaling training runs by 2030](images/scaling-constraints.drawio.svg)

Adapted from [Can AI scaling continue through 2030?](https://epoch.ai/blog/can-ai-scaling-continue-through-2030) (Epoch AI, CC-BY).

## 5. What could possibly go wrong

### 5.1. Non-determinism

> [!quote] Determinism (Lee, 2021)
> A model is deterministic if it is not possible for it to react in two or more ways to the same inputs.

In day-to-day programming, we are used to determinism. For example

```python
def add(a: int, b: int) -> int:
    return a + b
```

---

There are many reasons why determinism is valuable. For example

| Reason                | Meaning                                                                                                                      |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Repeatability         | The behavior is repeatable given the same inputs                                                                             |
| Fault detection       | Any behavior that deviates from the correct behavior is faulty behavior, meaning that some assumption has not been satisfied |
| Composability         | A clear understanding of the possible behaviors makes it easier to build larger systems                                      |

---

Society heavily relies on deterministic models. Most programming languages (except for concurrency) and the TCP/IP stack (in the sense that a stream of bits in yields the same stream of bits out, even though packets may be dropped or arrive out of order) are examples of deterministic models.

However, we don't always want engineered systems to be boring. For example, any AI attempting to exhibit human-like behavior needs to be surprising.

LLMs are probabilistic. In other words, they may react in two or more ways to the same inputs. Therefore, LLMs are not deterministic.

### 5.2. Hallucinations

Since LLMs are very good at figuring out which token statistically follows another, the answers they give often **sound** authoritative. However, LLMs hallucinate quite often.

> [!info] Factuality hallucination
> The generated content contradicts verifiable real-world facts.

> [!info] Faithfulness hallucination
> The generated content diverges from the user's input or is not self-consistent.

## Glossary

| Term                                       | Meaning                                                                                                                                                                                           |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Artificial intelligence (AI)               | The capability of computational systems to perform tasks typically associated with human intelligence, such as learning, reasoning, problem-solving, perception, and decision-making              |
| Bias                                       | A numerical value that shifts the weighted sum of inputs before this sum is fed into the activation function                                                                                      |
| Determinism                                | A model is deterministic if it is not possible for it to react in two or more ways to the same inputs                                                                                             |
| Factuality hallucination                   | A type of hallucination affecting LLMs. This hallucination occurs when there is a discrepancy between the generated content and verifiable real-world facts                                       |
| Faithfulness hallucination                 | A type of hallucination affecting LLMs. This hallucination occurs either when the generated content diverges from user input or when there is a lack of self-consistency in the generated content |
| Fine-tuning                                | A process by which a model, trained on a large dataset or a related task, is further trained on a smaller or more specific dataset to improve its performance on the target task or domain        |
| Large language model (LLM)                 | An AI model that has been trained on large amounts of data and is able to generate text in a human-like fashion                                                                                   |
| Non-determinism (for LLMs)                 | An LLM may generate different content for the same prompt                                                                                                                                         |
| Parameter                                  | A numerical value inside an LLM that is adjusted during training. Parameters primarily include weights and biases. The number of parameters is often used as a measure of the size of an LLM      |
| Pre-training                               | The first stage of training, in which a model learns to predict the next token on a large amount of text                                                                                          |
| Reinforcement learning                     | A training technique in which the model learns by trial and error: outputs that get a reward become more likely                                                                                   |
| Scaling hypothesis                         | The more parameters, data, and compute, the better the model                                                                                                                                      |
| Scaling hypothesis (strong interpretation) | As the error rate decreases, new abilities unexpectedly emerge                                                                                                                                    |
| Scaling hypothesis (weak interpretation)   | The error rate decreases predictably as compute grows                                                                                                                                             |
| Token                                      | The unit with which an LLM represents its input and output. A token can be a word, a subword, or a character                                                                                      |
| Weight                                     | A numerical value that dictates the strength of connections between neurons and serves as coefficient to the input values or activation thresholds for preceding neurons                          |

## Bibliography

| Author               | Title                                                                                         | Year |
| -------------------- | --------------------------------------------------------------------------------------------- | ---- |
| Community            | [Wikipedia](https://en.wikipedia.org/)                                                        | 2025 |
| Kaplan, J. et al.    | [Scaling laws for neural language models](https://arxiv.org/abs/2001.08361)                   | 2020 |
| Karpathy, A.         | [The busy person's intro to LLMs](https://www.youtube.com/watch?v=zjkBMFhNj_g)                | 2023 |
| Lee, E.              | [Determinism](https://dl.acm.org/doi/10.1145/3453652)                                         | 2021 |
| Schaeffer, R. et al. | [Are emergent abilities of large language models a mirage?](https://arxiv.org/abs/2304.15004) | 2023 |
| Sutton, R.           | [The bitter lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)                | 2019 |
| Touvron, H. et al.   | [Llama 2: Open foundation and fine-tuned chat models](https://arxiv.org/abs/2307.09288)       | 2023 |

## Licenses

| Content | License                                                                                                                       |
| ------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Code    | [MIT License](https://mit-license.org/)                                                                                       |
| Text    | [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/) |
