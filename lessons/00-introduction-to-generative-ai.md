# Lesson 00 · Introduction to generative AI

## 1. What you will learn in this lesson

**This is a course about generative artificial intelligence (GenAI).** We will first briefly look at different uses of **artificial intelligence (AI)**—understanding, discriminating, and generating data patterns—to put things in context. In the following lessons, we will focus on generative AI and related concepts.

By the end of this lesson, you will be able to:

- Explain what AI is, focusing on machine learning (ML), and what it means for AI to be *generative*.
- Distinguish the roles of discriminative and generative models through familiar examples.
- Get a big-picture understanding of how generative AI works.

## 2. What is artificial intelligence?

**Artificial intelligence (AI)** is a field of computer science that builds algorithms to solve problems and make decisions. These algorithms may use rules, search through possible actions, or learn patterns from samples [1]. Learning from data is especially useful when writing rules for every situation would be difficult.

Think about driving through a busy intersection: a pedestrian approaches the kerb, a cyclist signals a turn, and another car begins to move. You recognize the road users, estimate what they might do, and imagine how the scene could change if you slow down, stop, or continue. Comparing these possibilities helps you decide under uncertainty.

![A conceptual road system receives observations, uses separate components to recognize road users and imagine plausible futures, then compares possible actions.](lesson00-media/ai-context.png)

*The diagram separates different jobs: a discriminative component recognizes road users and estimates their actions; a generative component constructs possible future scenes. Planning compares responses. These are parts of a conceptual system, rather than one model doing every job.*

**GenAI** learns to produce content, such as images or text, from patterns in samples [1-2]. A generated road scene is one possibility to explore; it is not a guarantee of what will happen.

<details>
<summary>📌 Reminder: Do all AI algorithms learn from data?</summary>


No, they do not. **Machine learning (ML)** is one part of AI [1]. It focuses on algorithms that learn patterns from data. The discriminative and generative models studied in this course both belong to this branch and learn from samples. However,**AI** also includes approaches that do not rely on learning from data. In a rule-based **expert system**, people write _if–then rules_; the system combines those rules with known facts to reach a conclusion [1]. A **search-based system** can explore possible actions using specified rules and goals, without first training on samples [1].

</details>

## 3. A very brief history: rules, learning, and generation

**AI** progressed through advances and setbacks. Rule-based systems and models that learn developed alongside one another, while ambitious promises sometimes exceeded what available methods and machines could deliver [1].

![A timeline of selected AI milestones, with two AI winters, renewed neural-network learning, and later progress enabled by algorithms, computing power, and data. Generative milestones include VAEs, GANs, diffusion, and ChatGPT.](lesson00-media/ai-history.png)

*Read the timeline from top to bottom. The 1956 Dartmouth workshop helped establish an AI research agenda, while perceptrons showed how simple neural networks could learn from samples. The first AI winter brought funding cuts in the 1970s. Expert systems grew in the 1980s, and backpropagation renewed interest in neural networks; unmet promises then contributed to another AI winter. By 2012, better training, GPUs, and larger datasets supported major progress in image recognition [1]. VAEs and GANs learned image generation, Transformer advanced sequence modeling, diffusion improved image synthesis, and ChatGPT brought text generation to an accessible chat interface [2-6].*

<details>
<summary>👀 Interesting fact: Is ChatGPT the first chatbot people bonded with?</summary>

No, it is not. People responded socially to chatbots decades before ChatGPT. In a 1966 paper, computer scientist Joseph Weizenbaum described ELIZA, a rule-based chatbot whose DOCTOR script mimicked a psychotherapist [7-8]. Weizenbaum later reported that some users became emotionally involved. His own secretary, who knew it was a program, asked him to leave the room after just a few exchanges so she could converse with it privately [8].

Another early milestone was PARRY, a program designed to simulate a patient with paranoia. A 1972 study compared its text interviews with those of real patients and reported resemblance [9], though this tested conversational realism rather than emotional attachment.

More directly, a 2022 study interviewed 19 Replika users who viewed the chatbot as a friend [10]. ChatGPT (2022) rapidly brought conversational AI to the masses—OpenAI reports one million users in five days [11]—but feelings of human–AI connection had already been documented.

</details>

## 4. Understanding, discriminating, and generating data patterns


**Machine learning (ML)** is a subfield of **AI** in which algorithms learn patterns from data and use them to process new, unseen samples. The learned mathematical representation is called a model. Two widely used modeling approaches are discriminative modeling and generative modeling. A discriminative model learns to predict outputs from inputs, such as identifying a digit in an image, whereas a generative model learns the data distribution, enabling it to create new, similar samples, such as new digit images [1–2]. Thus, the same dataset can support different learning objectives, depending on the modeling approach.

![Real MNIST dataset samples lead to two modeling approaches: a discriminative model approach returns a digit label, and a generative model approach produces a digit image. The practice is planned to build an MLP classifier and a GAN generator.](lesson00-media/mnist-uses.png)

*The top row shows real MNIST samples [12]; the lower panels illustrate two different outputs. The footer names the models planned for the practice.*

Tasks such as regression can use either a **discriminative** or a **generative** approach [13]. **Generative models** can also support classification [1], though for simplicity, we will not cover that in this lesson.

<details>
<summary>👀 Interesting fact: Machine Learning or Pattern Recognition?</summary>

**Machine Learning** uses samples to improve performance at a task [14]. A useful intuition is learning patterns that help us classify, predict, or generate.

It is closely related to **Pattern Recognition**. Bishop traces pattern recognition’s origins to engineering and machine learning’s to computer science, describing them as two facets of the same field [15]. These are historical roots, rather than exclusive audiences.

**Course author’s view:** I find *machine learning* a more marketable name. I prefer *pattern recognition* because it describes the central idea more clearly: finding and using patterns.

</details>

## 5. Hands-on with digits: exploring MNIST for discriminative and generative models

**MNIST** is a collection of handwritten digit images, from **0 to 9**. Each image has just **28 × 28 grayscale pixels** [12]. Look at several fives: their shapes vary, even though their labels agree.

![Real examples of all ten MNIST digits, several ways of writing a five, and a color-coded map of 2,000 observed images. Fives are highlighted in warm ivory; the axes capture loops and concavity, and shape and slant.](lesson00-media/mnist-map.png)

*Each point represents one image, located using two constructed dimensions: “shape and slant” and “loops and concavity.” Colors identify known digit labels.*

**What does the map show?** It is one way to visualize how MNIST images are distributed when described by these two features. Selecting a point reveals its associated image. The next figure follows one real five from its pixels to its measured coordinates.

![One real MNIST five becomes two measured feature values and is placed at the corresponding point on the map.](lesson00-media/mnist-image-to-point.png)

Many ones appear higher on the map, while many zeros and eights appear toward the left. If you noticed these groups, you have begun to **recognize patterns in the data**. This gives an intuition for **pattern recognition**.

**ML** models can rely on either **measured** or **learned features**. For example, a raw MNIST image has 784 pixel values (28 × 28) that a model can use directly as **measured features** in a 784-dimensional representation. By contrast, our illustration uses just two **learned features** for simplicity. These measurements discard pixel information, so they cannot reconstruct a specific image by themselves [12,16].

In practice, the **useful features** depend on the task. For instance, to classify music by genre, a **discriminative model** may use cues such as rhythm, tempo, and instrumentation. To synthesize new music, a **generative model** needs to represent details such as melody, harmony, timbre, and song structure to produce plausible audio.

**A discriminative classifier learns how features relate to classes**; it does not need to model the full distribution of possible inputs [1]. **A generative model aims to approximate the data distribution**, capturing the structure and variation needed to produce plausible samples [2].



<details>
<summary>ℹ️ Quick note: Features, characteristics, or dimensions?</summary>

**Characteristics** is the everyday term for attributes describing a sample; **features** is common in ML; **dimensions** refers to coordinates in a mathematical representation. Here we will use the terms **characteristics**, **dimensions** and **features** interchangeably [16].

Our map has two **dimensions**; a raw MNIST image has 784 pixel **features** [12]; which we could use to build a map with 784 **dimensions**. This equivalence depends on the encoding: one categorical **feature**, for example, can require several numeric **dimensions**.

</details>

<details>
<summary>🎛️ Try it: Explore the digit map</summary>

[Interactive MNIST map](lesson00-media/explore-mnist.html#map): download the HTML file and open it in a browser. Select a point to inspect its image, or use **Show** to isolate any digit from **0 to 9**. The related handwriting examples follow your selection.

</details>

## 6. Distributions: what can appear and how likely it is

Imagine drawing a digit at random. A **probability distribution** tells us the possible outcomes (digits 0 - 9) and the probability assigned to each one [1]. If all ten digits are equally likely, each has a **10%** chance.

In **ML**, an input can be ambiguous, and valid outputs can vary. Probability distributions help **models** represent this **uncertainty and variation**. A **discriminative classifier can estimate** how likely each label is given an image, such as 80% for “5” and 20% for “3.” A **generative model learns a distribution** over images, allowing it to generate different plausible samples rather than always producing the same image.

![Chosen digit probabilities and the corresponding mix of visible MNIST points. At 10% each, all 2,000 observed samples appear; each class has at most 200 samples.](lesson00-media/digit-probabilities.png)

*The probabilities control the mix of visible samples. Point positions stay fixed; no new handwriting is generated. MNIST: Yann LeCun and Corinna Cortes, CC BY-SA 3.0 [12].*

<details>
<summary>🎛️ Try it: Change the probabilities</summary>

[Probability experiment](lesson00-media/explore-probabilities.html#probabilities): download the HTML file and open it in a browser. Set **7** to **80%**: the display keeps **200 sevens and 50 other samples**. At **100%**, only the 200 sevens remain. You can adjust any digit; the other probabilities rescale to keep the total at **100%**.

Visible counts are scaled and rounded to respect the limit of 200 per digit. These are probabilities we choose, rather than estimates from the map.

</details>

There are two levels to keep apart: **which digit appears**, and **how it is written**. Even if we always choose **5**, many different images remain possible. A generator needs to capture variation in the images, not just how often each label appears [2].

## 7. Discriminating and generating from learned patterns

**Training adjusts a model using samples**. A trained model can then be used without learning again for every result [1-2]. The next two views illustrate discrimination and generation using the same two-dimensional map.

![A two-dimensional MLP classifier uses decision regions to classify a new observed image. A separate generative model produces an image whose measured features place an additional point on the same map.](lesson00-media/mnist-generation.png)

*Left: shaded regions show learned decision boundaries. The earlier classifier used pixel values; this illustration uses two features and mistakes the observed five for a seven. Right: an image is generated first, then measured and plotted, In the illustration, the generated image is the sixth of the eight generated images. Both panels are snapshots of the interactive example.*

Remember, the **discriminative model learns how features relate to class labels**; it does not need to model the full distribution of possible images [1,13]. The **generative model learns the samples distribution** to produce images. Here, we then calculate their two features to place the generated results on our illustration. Disclaimer: these two plotted features are for visualization; they do not represent the real  generator’s learned input space and cannot reconstruct an image by themselves.

<details>
<summary>👀 Interesting fact: Is a generated sample guaranteed to be correct or new?</summary>
No, it is not. Generative models can reproduce training samples [13]. Later lessons will examine output quality and variety.
</details>

<details>
<summary>🎛️ Try it: Discriminate and generate</summary>

[Model comparison](lesson00-media/explore-generation.html#generation): download the HTML file and open it in a browser. Compare the predicted class of a real image with a generated image, and inspect where their measured points appear. Change the requested digit or compare another saved generator output.

</details>

## 8. Check your understanding

Try answering before opening each explanation.

<details>
<summary>🎯 Concept check: A model receives a digit image and returns “5.” What did it do?</summary>

**Classification.** The model uses learned patterns to relate image features to a class label. In our two-dimensional illustration, a decision boundary separates predicted classes; the new image receives the label of the region containing its measured point. A class need not form one isolated cluster.

</details>

<details>
<summary>🎯 Concept check: If the probability of choosing 5 is 100%, must all images look identical?</summary>

**No.** The label is fixed, but handwriting patterns and measured features can vary. Our two-axis map shows only part of that variation; a raw MNIST image has 784 pixel features.

</details>

<details>
<summary>🎯 Concept check: Does a generative model have to learn again to produce each different five?</summary>

**No, it does not.** Its learned settings can stay fixed while its input changes. A **conditional generator** can also use a request, such as a digit label [13]. This is conditioning; it does not mean that we can arbitrarily set the coordinates of our visualization.

</details>

<details>
<summary>🎯 Concept check: How could a witness’s description be used for a discriminative task and a generative task?</summary>

Well, imagine you are a police officer interviewing a witness. A description, such as “a tall man wearing a coat, with a long scar on his right arm,” could help you narrow down a list of suspects. This illustrates a **discriminative task**: using relevant features to distinguish between candidates. In contrast, creating a facial composite from the witness’s description illustrates a **generative task**: producing an image consistent with the available information.

The key difference is the objective, rather than the amount of information provided. A **discriminative model learns patterns** useful for predicting a target, whereas a **generative model learns patterns** that allow it to produce plausible samples. A **generative model** can work with an incomplete description, but unspecified details must be supplied from its learned patterns and may be less accurate to match the actual person.
</details>

## Evidence

The supporting source passages, exact locations, and figure methods are documented in the [lesson evidence file](00-introduction-to-generative-ai-evidence.md).

## References

[1] Russell, S. J., and Norvig, P. (2022). *Artificial Intelligence: A Modern Approach*, 4th ed., Global Edition. Pearson. Introduction, pp. 19 and 22; §§1.3.1–1.3.5 and 1.3.8, pp. 36, 39–42, and 44–45; §11.1, p. 362; §12.2, p. 409; §§19.1–19.2, pp. 669–671; §21.2.3, pp. 778–779; §24.1, p. 882. [Authors' website](https://aima.cs.berkeley.edu/).

[2] Goodfellow, I. et al. (2014). *Generative Adversarial Networks*. Abstract and §5, immediately before Figure 2. [Original paper](https://arxiv.org/abs/1406.2661), [full text](https://arxiv.org/html/1406.2661v1).

[3] Vaswani, A. et al. (2017). *Attention Is All You Need*. Abstract. [Original paper](https://arxiv.org/abs/1706.03762).

[4] OpenAI (2022). *Introducing ChatGPT*. November 30. [Original announcement](https://openai.com/index/chatgpt/).

[5] Kingma, D. P., and Welling, M. (2013). *Auto-Encoding Variational Bayes*. Original submission date; Figure 5 in v11, revised December 10, 2022 (Figure 4 in original v1). [Paper](https://arxiv.org/abs/1312.6114), [full text](https://arxiv.org/html/1312.6114v11).

[6] Ho, J., Jain, A., and Abbeel, P. (2020). *Denoising Diffusion Probabilistic Models*. Abstract and §1. [Paper](https://arxiv.org/abs/2006.11239), [full text](https://arxiv.org/html/2006.11239v2).

[7] Weizenbaum, J. (1966). *ELIZA—a computer program for the study of natural language communication between man and machine*. Communications of the ACM, 9(1), 36–45. Abstract, p. 36, and discussion, p. 42. [Original paper, university-hosted scan](https://courses.cs.umbc.edu/undergraduate/CMSC471/papers/weizenbaum.eliza.1966.pdf), [DOI](https://doi.org/10.1145/365153.365168).

[8] Weizenbaum, J. (1976). *Computer Power and Human Reason: From Judgment to Calculation*. W. H. Freeman. Introduction, p. 6. [Excerpt reprinted in The New Media Reader, p. 370 / PDF p. 4](https://cyborgdigitalculture.wordpress.com/wp-content/uploads/2013/09/24-weizenbaum-03.pdf#page=4).

[9] Colby, K. M., Hilf, F. D., Weber, S., and Kraemer, H. C. (1972). *Turing-like indistinguishability tests for the validation of a computer simulation of paranoid processes*. Artificial Intelligence, 3, 199–221. Abstract. [Original publisher](https://www.sciencedirect.com/science/article/pii/0004370272900495), [DOI](https://doi.org/10.1016/0004-3702(72)90049-5).

[10] Brandtzaeg, P. B., Skjuve, M., and Følstad, A. (2022). *My AI Friend: How Users of a Social Chatbot Understand Their Human–AI Friendship*. Human Communication Research, 48(3), 404–429. Abstract, p. 404. [Original publisher](https://academic.oup.com/hcr/article/48/3/404/6572120), [DOI](https://doi.org/10.1093/hcr/hqac008).

[11] OpenAI (2025). *OpenAI’s new economic analysis*. July 22. [Report announcement](https://openai.com/global-affairs/new-economic-analysis/).

[12] Keras. *MNIST digits classification dataset*. `load_data` description and license. [Dataset documentation](https://keras.io/api/datasets/mnist/). MNIST: Yann LeCun and Corinna Cortes, CC BY-SA 3.0.

[13] Prince, S. J. D. (2023). *Understanding Deep Learning*. MIT Press. Provided online manuscript dated February 8, 2026; §1.2.1, p. 7 / PDF p. 21; chapter 2 notes and Problem 2.3, pp. 23–24 / PDF pp. 37–38; §21.3.1, p. 429 / PDF p. 443. [Author's website](https://udlbook.com/).

[14] Mitchell, T. M. (1997). *Machine Learning*. McGraw-Hill. §1.1, p. 2. [Author’s PDF at Carnegie Mellon University](https://www.cs.cmu.edu/~tom/files/MachineLearningTomMitchell.pdf#page=14).

[15] Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*. Springer. Preface, p. vii. [Author’s PDF at Microsoft Research](https://www.microsoft.com/en-us/research/wp-content/uploads/2006/01/Bishop-Pattern-Recognition-and-Machine-Learning-2006.pdf#page=7).

[16] Goodfellow, I., Bengio, Y., and Courville, A. (2016). *Deep Learning*. MIT Press. §5.1.1, p. 97 in the author’s online chapter. [Author’s chapter](https://www.deeplearningbook.org/contents/ml.html).
