# Lesson 00 · Evidence and figure methods

Companion to [the lesson](00-introduction-to-generative-ai.md). Citation numbers are identical in both documents. This file records source support and the methods behind the original visual examples; it is not additional required reading.

Quoted passages retain the source wording. Line wrapping, mathematical typography, and PDF ligatures are normalized for readability. Page differences between versions are stated rather than inferred from a fixed offset.

## Source evidence

| Lesson statement or figure claim | Citation | Verbatim supporting passage | Exact location and scope |
| --- | --- | --- | --- |
| AI builds systems capable of acting in varied situations and encompasses learning, reasoning, and perception. | [1] | “building intelligent entities—machines that can compute how to act effectively and safely”; “learning, reasoning, perception, and so on” | Introduction, p. 19; the printed and local PDF page numbers match. |
| Machine learning is part of AI; not all AI systems use it. | [1] | “Some AI systems use machine learning methods to achieve competence, but some do not.” | P. 19, footnote 1; the printed and local PDF page numbers match. |
| In a rule-based expert system, people write rules that the system applies to known facts. | [1] | “its expertise derived from large numbers of special-purpose rules” | §1.3.4, p. 41, discussing DENDRAL; the printed and local PDF page numbers match. |
| The 1956 Dartmouth workshop helps establish an AI research agenda. | [1] | “They organized a two-month workshop at Dartmouth in the summer of 1956.” | §1.3.1, p. 36; the preceding paragraph begins “In 1955…”. Printed and PDF page numbers match. |
| In the 1950s–1960s, researchers investigate models that learn by adjusting their connections. | [1] | “the learning algorithm can adjust the connection strengths of a perceptron” | §1.3.2, p. 39, discussing Rosenblatt (1962); the printed and local PDF page numbers match. |
| In 2012, deep networks give image recognition a significant boost. | [1] | “demonstrated a dramatic improvement over previous systems” | §1.3.8, p. 44; the paragraph identifies the 2012 ImageNet competition. Printed and PDF page numbers match. |
| AI can evaluate actions under uncertainty. | [1] | “when there is uncertainty, the best expected outcome” | P. 22, rational-agent definition. Printed and local PDF page numbers match. The road scenario is our illustration. |
| Planning can search for action sequences that achieve a specified goal. | [1] | “Classical planning is defined as the task of finding a sequence of actions to accomplish a goal” | §11.1, p. 362. Printed and local PDF page numbers match. A manually specified planning problem is our example; this does not exclude planners that also learn. |
| Disappointing results contributed to funding cuts in the 1970s. | [1] | “decision by the British government to end support for AI research in all but two universities.” | P. 40, discussion following the 1973 Lighthill report. Printed and local PDF page numbers match. |
| The later AI winter followed unmet promises. | [1] | “Soon after that came a period called the ‘AI winter,’”; “failed to deliver on extravagant promises.” | P. 42, after the account of the AI industry's 1980–1988 boom. Printed and local PDF page numbers match. The timeline uses a broad period label. |
| Backpropagation contributed to the renewed interest in neural networks. | [1] | “In the mid-1980s at least four different groups reinvented the back-propagation learning algorithm” | §1.3.5, p. 42, headed “The return of neural networks (1986–present)”. Printed and local PDF page numbers match. |
| Hardware, data, and training methods contributed to deep learning's progress. | [1] | “Deep learning relies heavily on powerful hardware.”; “depends on the availability of large amounts of training data, and on a few algorithmic tricks” | §1.3.8, p. 45. Printed and local PDF page numbers match. |
| Statistical models could generate text before ChatGPT. | [1] | “we can generate a random sentence by sampling from that probability distribution” | §24.1, p. 882, discussing generative models. Printed and local PDF page numbers match. |
| Discriminative classifiers learn class boundaries; generative models can support classification and sample generation. | [1] | “A discriminative model directly learns the decision boundary between classes.”; “A generative model models the probability distribution of each class.” | §21.2.3, pp. 778–779, explicitly discussing classifiers. Printed and local PDF page numbers match. The generative example is a naive Bayes text classifier. |
| Describing data can use counts and plots rather than a trained prediction model. | [1] | “statistical tests and visualizations—histograms, scatter plots, box plots” | §19.2, p. 671, exploratory data analysis. Printed and local PDF page numbers match. Counting alone does not establish that an AI model is being used; that distinction is our explanation. |
| Classification predicts categories; regression predicts numbers. | [1] | “When the output is one of a finite set of values (such as sunny/cloudy/rainy or true/false), the learning problem is called classification.”; “When it is a number (such as tomorrow’s temperature, measured either as an integer or a real number), the learning problem has the (admittedly obscure) name regression.” | §19.1, p. 670. Ligatures and layout normalized; superscript footnote marker omitted. Printed and local PDF page numbers match. |
| A discrete probability distribution assigns a probability to each possible outcome. | [1] | “assignment of a probability for each possible value of the random variable.” | §12.2, p. 409. Printed and local PDF page numbers match. The ten-digit percentages are our chosen illustration. |
| Learning builds a model that can then be used. | [1] | “a computer observes some data, builds a model based on the data, and uses the model” | Chapter 19 opening, p. 669, before §19.1. Printed and local PDF page numbers match. The fixed-checkpoint demonstration is our own computation. |
| A generative model can learn from the data distribution and produce samples. | [2] | “a generative model G that captures the data distribution”; “we show samples drawn from the generator net” | Abstract and §5, immediately before Figure 2. |
| GANs are introduced in 2014. | [2] | “Submitted on 10 Jun 2014” | Initial submission date recorded on arXiv. |
| Transformer, an attention-based architecture, is introduced in 2017. | [3] | “Submitted on 12 Jun 2017”; “the Transformer, based solely on attention mechanisms” | Initial submission date and abstract. |
| ChatGPT is introduced in 2022 with conversational interaction. | [4] | “November 30, 2022”; “We’ve trained a model called ChatGPT which interacts in a conversational way.” | Date and opening paragraph of the original announcement. |
| ChatGPT offered an accessible conversational interface. | [4] | “providing an accessible interface to ChatGPT” | “Iterative deployment” section of the original announcement. Interpreting accessibility as a reason it was easier to try is our explanation. |
| VAEs were introduced in 2013 and can generate digit images. | [5] | “Submitted on 20 Dec 2013”; “Random samples from learned generative models of MNIST” | Original arXiv submission date; Figure 5 caption in linked v11 (revised December 10, 2022); Figure 4 in original v1. |
| The 2020 diffusion milestone represents improved image synthesis, not diffusion's invention. | [6] | “high quality image synthesis results using diffusion probabilistic models”; “reverse a diffusion process” | Abstract and §1; §1 credits earlier diffusion work by Sohl-Dickstein et al. (2015). |
| ELIZA processes language using keyword-triggered rules, rather than a modern trained language model. | [7] | “Input sentences are analyzed on the basis of decomposition rules which are triggered by key words appearing in the input text.” | Abstract, p. 36 / PDF p. 1. The psychotherapist script is discussed on p. 42 / PDF p. 7; Weizenbaum’s later account [8] identifies it as DOCTOR. |
| People became emotionally involved with DOCTOR; Weizenbaum’s secretary asked to speak with it privately. | [8] | “people conversing with DOCTOR became emotionally involved with the computer”; “After only a few interchanges with it, she asked me to leave the room.” | Introduction, original book p. 6; verified in The New Media Reader reprint, p. 370 / linked PDF p. 4. The preceding sentence identifies his secretary and her knowledge that it was a program. This is the creator’s account, rather than a controlled attachment study. |
| The PARRY study compared simulated and real psychiatric interviews and reported resemblance. | [9] | “The statistical results indicate a satisfactory degree of resemblance between the two groups of interviews.” | Original publisher’s abstract. This supports resemblance in the evaluated dialogue, not emotional attachment or a universal inability to tell humans and computers apart. |
| A 2022 study interviewed 19 Replika users who considered the chatbot a friend. | [10] | “We conducted 19 in-depth interviews with people who have a human–AI friendship with the social chatbot Replika” | Abstract, p. 404. Participants were selected for this experience; the study does not establish how common such friendships are, or that the chatbot caused attachment. The lesson makes no claim about romantic attachment. |
| OpenAI reports one million ChatGPT users in five days. | [11] | “reaching 1 million users in five days” | OpenAI's July 22, 2025 report announcement, paragraph following the research-collaboration announcement. This is OpenAI's reported figure. |
| MNIST contains ten digit classes represented by 28 × 28 grayscale images. | [12] | “60,000 28x28 grayscale images of the 10 digits” | MNIST documentation, `load_data` description. The 784-value count is our calculation: 28 × 28. |
| MNIST attribution and license. | [12] | “Yann LeCun and Corinna Cortes”; “Attribution-Share Alike 3.0” | License paragraph and linked license title. The figures adapt selected digit images; the dataset retains its own attribution and license. |
| Generative models can reproduce training material; generation does not establish originality. | [13] | “When language models are prompted with excerpts of copyrighted material, their outputs may include copyrighted text verbatim, and similar issues apply in the context of image generation in diffusion models” | §21.3.1, printed p. 429 / local PDF p. 443. The correctness and originality caution is our teaching inference; this passage concerns actual reproduction risks in generative models. |
| Tasks such as regression can use either a discriminative or a generative approach. | [13] | “Consider reformulating linear regression as a generative model” | Problem 2.3, printed p. 24 / authoring PDF p. 38; chapter 2 notes, p. 23 / PDF p. 37, explain the two formulations. |
| A conditional generator can use a request, such as a digit label. | [13] | “They can also synthesize data under the constraint that some outputs are predetermined (termed conditional generation).” | §1.2.1, printed p. 7 / authoring PDF p. 21. This does not imply control over arbitrary handcrafted visualization coordinates. |
| Machine Learning uses examples or experience to improve performance at a task. | [14] | “improves its performance at some task through experience” | §1.1, printed p. 2; PDF p. 14 in the CMU author-hosted copy. |
| Pattern recognition and machine learning have different historical roots and substantially overlapping scope. | [15] | “Pattern recognition has its origins in engineering, whereas machine learning grew out of computer science.”; “two facets of the same field” | Preface, printed p. vii / PDF p. 7 in the Microsoft Research author-hosted copy. The lesson does not attribute the course author’s terminology preference to Bishop. |
| Numeric features can be coordinates, or dimensions, of an example’s representation. | [16] | “We typically represent an example as a vector x ∈ Rⁿ where each entry xᵢ of the vector is another feature.” | §5.1.1, p. 97 in the author’s online chapter; the supplied web-print PDF places the same sentence on PDF p. 114, numbered p. 99. These copies use different pagination. The lesson’s equivalence is explicitly limited to one-number-per-feature encoding. |

## Original illustrations and calculations

These are teaching examples and measured results, not quotations or claims of benchmark performance.

| Asset | Method and interpretation |
| --- | --- |
| `ai-context.png` | A conceptual arrangement of specialized recognition, generation, and planning components at a road crossing. It is not a measured autonomous-driving system or a claim of AGI. Teal denotes discrimination; purple denotes generation; neutral elements denote observations and planning. |
| `ai-history.png` | Selected milestones with consistent capability descriptions and neutral icon colors. The winter bands use broad periods supported by [1]. The 2020 diffusion entry marks improved image synthesis, rather than invention. |
| `mnist-uses.png` | The real query is MNIST training image 10008, the first five at index 10000 or later. A nearest-centroid classifier fitted to the first 10,000 normalized pixel vectors predicts five. The displayed generated five is retained output 6 (zero-based index 5) requested as five from the original conditional VAE, seed 2804. It was chosen for visual clarity. The footer explicitly identifies MLP/GAN as **planned practice**, not the architectures that produced this introductory comparison. |
| `mnist-map.png` and `explore-mnist.html` | A fixed selection of 200 training images per digit, without replacement, seed 20261130. Known labels determine balanced selection, colors, and annotations; coordinates come from image measurements. The selected initial example is training image 59234, a five. Fives use warm ivory `#f3e4c4` and stronger marks for attention, not extra statistical weight. All ten digit filters keep the original coordinates and display 200 examples of their selected class. |
| `mnist-image-to-point.png` | Actual image 59234 is measured using the same transformation as the map. Its coordinates are approximately (0.62109, −0.85166), displayed as (0.62, −0.85). The arrow runs from image to measurements to point. It does not imply an inverse image reconstruction. |
| `digit-probabilities.png` and `explore-probabilities.html` | The ten probabilities are user-chosen inputs and always sum to 100%. Changing one rescales the others. If `p_max` is the largest probability expressed as a fraction, the displayed total is `floor(200 / p_max)`. Counts use largest-remainder rounding and deterministic within-class prefixes, with at most 200 examples per class. Uniform probabilities show 2,000 points; 80% for seven shows 200 sevens and 50 other examples; 100% shows only the chosen class’s 200 examples. Positions are fixed; no new images are generated. |
| `mnist-generation.png` and `explore-generation.html` | One composite snapshot contains two actual interactive views: the decision regions of a 2D MLP, and the measured location of a conditional-VAE image. The classifier and generator are separate trained models. A generated image is produced first, then measured using the same two features; arbitrary plotted coordinates are not fed back into a decoder. |

### Map measurements

All images are binarized at brightness 128. Five measurements are standardized using the first 10,000 original MNIST training examples: subtract each measurement’s mean and divide by its population standard deviation.

- **Horizontal coordinate:** the mean of standardized Euler number (foreground components minus enclosed holes, with 8-connected foreground) and standardized exterior concavity (`1 − hole-filled area / convex-hull area`).
- **Vertical coordinate:** the mean of standardized log bounding-box height/width, log elongation, and slant. Elongation is the square root of the ratio of the two eigenvalues of the binary foreground’s moment covariance. Slant is `2μxy / (μxx + μyy)`, with image x rightward and y downward.

The calibration means are `[0.5087, 0.3823584963, 0.3226101570, 0.7130942061, -0.1677989542]`; the standard deviations are `[0.7486817147, 0.1759127622, 0.3746395574, 0.4881248740, 0.3381800774]`. The displayed limits are x from −4 to 3.5 and y from −1.5 to 3.5.

The two features discard most pixel information, so multiple images can share coordinates. These are engineered visualization coordinates, not a generator’s learned latent space. This limitation concerns these particular measurements; a learned generator can also have a small latent space, as our conditional VAE does.

For the observations described in the lesson, the measured class medians are: ones y ≈ 1.234; zeros x ≈ −1.284; eights x ≈ −1.417; nines x ≈ −0.618. This supports the cautious wording that many ones lie higher and many zeros and eights lie toward the left.

### Model comparison

The 2D classifier is an MLP with architecture **2–24–24–10**, tanh hidden activations, L-BFGS optimization, and seed **20261204**. It is fitted to the 2,000 displayed examples using only the two engineered coordinates, standardized on that fit pool. The ten queries are the first example of each known digit at original training index 10000 or later outside the fit pool: `[10005, 10006, 10009, 10000, 10013, 10008, 10017, 10002, 10001, 10003]`. Their genuine predictions are `[8, 1, 4, 7, 4, 7, 2, 3, 9, 8]`. The default observed five is therefore predicted as seven. No generalization accuracy is claimed from these ten illustrations. The known label is not an input feature to the classifier.

The image generator is one original conditional VAE, trained on 30,000 MNIST training examples (3,000 per class), for 60 epochs, with two latent coordinates. All 80 retained outputs (eight per requested digit, prior seed **2804**) remain accessible. The checkpoint SHA-256 is `1addc1e0b28166993c91841db86c5c951cd049deed1ef7d8476b8f535e436902`. Images display decoder pixel means. The default is requested five, output six. Its measured point is approximately (0.75, 0.42); the observed query’s measured point is approximately (0.74, −0.23). These output measurements are neither chosen latent coordinates nor evidence of novelty or absence of memorization.

### Provenance and visual consistency

MNIST image attribution and CC BY-SA 3.0 terms are recorded in [12]. Original course figures follow the repository’s CC BY-SA 4.0 terms; original executable code follows its MIT terms. Each interactive HTML is self-contained and works offline. The three paired static PNGs are exported from the exact initial SVG states of their respective pages, with transparent exterior backgrounds. Internal build tools, weights, book copies, and QA previews are not part of this lesson’s publication bundle.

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
