# Generative AI Foundations

> This course is being developed with assistance from ChatGPT and Codex, under the strict supervision of **Ricardo Eugenio González Valenzuela**. Despite careful review, errors or technical issues may remain. I welcome corrections, contributions, and suggestions to improve the material, especially if you find a lesson too dense, boring, or difficult to understand. Please share your feedback through an issue or pull request.

Generative AI from scratch.

A hands-on course for understanding how models generate images and text. Build small models, inspect their behavior, and use pretrained models to create applications you can evaluate.

> **Status: course in development.** [Lesson 00](lessons/00-introduction-to-generative-ai.md) is available as a visual introduction, with three optional interactive examples. The remaining lessons, datasets, and model checkpoints are planned.

## Learning path

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/learning-map-dark.svg">
  <img src="assets/learning-map-light.svg" alt="Conceptual learning map: shared foundations branch into image generation and language models. Pretrained models lead to RAG and tool-using agents. The tracks converge on an evaluated final project; a multimodal lab is marked as a proposed extension.">
</picture>

[Open the learning map directly](assets/learning-map.svg).

The illustrations explain mechanisms and show suggested learning paths. Each project will list its own prerequisites; the numbered index provides the full reading order. The multimodal lab is a proposed extension outside the current 36 lessons. All illustrations are conceptual, rather than outputs or measurements from trained course models.

In **H**, the model decides whether to use a tool, receives its result, and repeats or produces an answer. In **I**, you assemble your own system, test it on defined cases, and document the results and limitations.

## Course index

**36 planned lessons across 9 blocks.** Work at your own pace. Lessons combine visual explanations and experiments as concepts develop. Lesson 00 introduces the ideas without code; later lessons introduce programming after lab setup. Lessons marked **Optional extension** can be skipped without blocking later lessons.

The links below lead to each block's outline. Lesson titles will link to their materials as they become available.

| Block | Lessons | Planned project |
| --- | --- | --- |
| [A · Foundations for experimentation](#a-foundations-for-experimentation) | 00–05 | Learn 2D distributions, then train an MNIST digit classifier. |
| [B · Representations and image models](#b-representations-and-image-models) | 06–10 | A lab for generating geometric icons. |
| [C · From noise to characters](#c-from-noise-to-characters) | 11–15 | A character generator with controllable attributes. |
| [D · Text, one token at a time](#d-text-one-token-at-a-time) | 16–19 | A name generator for imaginary worlds. |
| [E · Building a transformer](#e-building-a-transformer) | 20–23 | A compact language model. |
| [F · Working with pretrained models](#f-working-with-pretrained-models) | 24–26 | An assistant for a specific task. |
| [G · Answers with sources](#g-answers-with-sources) | 27–30 | An assistant for exploring open documentation. |
| [H · Agents with tools](#h-agents-with-tools) | 31–33 | An assistant that reads files and performs calculations. |
| [I · Final project](#i-final-project) | 34–35 | Your own application with reproducible evaluation. |

### A. Foundations for experimentation

- **00 · [Introduction to generative AI](lessons/00-introduction-to-generative-ai.md).** A visual introduction to probability distributions, learning, and sampling. No code required. **Theory available.**
- **01 · Set up your lab.** Run notebooks, organize your environment, and save a reproducible first experiment.
- **02 · Data you can see.** Represent 2D points, MNIST digit images, and their labels with arrays and tensors.
- **03 · Learning to generate 2D patterns.** Estimate a distribution from points arranged in rings or clusters, sample new points using a grid-based histogram, and compare the observed and generated patterns.
- **04 · Your first learning network: MNIST.** Train a small digit classifier and connect predictions, loss functions, gradients, and gradient descent.
- **05 · Did the model learn?** Use separate training, validation, and test sets for MNIST, recognize overfitting, and inspect misclassified digits.

The 2D experiment introduces learning and sampling a distribution. MNIST then introduces neural-network training through digit recognition; image generation follows in the next blocks.

### B. Representations and image models

- **06 · Build your own dataset.** Create geometric icons, define attributes, and prepare data splits.
- **07 · Compress to understand.** Train an autoencoder and explore its latent space.
- **08 · A latent space you can sample — Optional extension.** Build a variational autoencoder (VAE) and inspect the balance between reconstruction and regularization.
- **09 · The generator and discriminator game.** Build a small generative adversarial network (GAN) that invents icons.
- **10 · When the generator gets stuck.** Identify mode collapse, inspect diversity, and compare changes to training.

### C. From noise to characters

- **11 · Take an image apart.** Add noise progressively and visualize how the information changes.
- **12 · Learn to remove noise.** Prepare characters at 64×64 and train a network to predict the added noise.
- **13 · Generate step by step.** Implement iterative sampling and inspect how an image develops.
- **14 · Choose the attributes.** Introduce labels, control individual attributes, and experiment with combinations.
- **15 · Did it generate what we asked for?** Evaluate recognizability, diversity, and attribute adherence, including held-out combinations.

### D. Text, one token at a time

- **16 · Turn text into tokens.** Prepare an original name corpus, build a vocabulary, and encode sequences.
- **17 · A generator that counts.** Build a bigram model as a baseline.
- **18 · Learn the next token.** Introduce embeddings and train a neural language model with a short context window.
- **19 · Control the variety.** Explore temperature and top-k sampling; evaluate repetition and performance on held-out data.

### E. Building a transformer

- **20 · What should the model attend to?** Calculate attention over a small sequence and visualize its weights.
- **21 · Keep track of order and context.** Introduce positional information, causal masks, and multiple attention heads.
- **22 · Assemble a compact transformer.** Combine attention, feed-forward layers, residual connections, and normalization.
- **23 · Train and examine a language model.** Use public-domain texts, compare with the earlier baseline, and study the model's limitations.

### F. Working with pretrained models

- **24 · From model weights to inference.** Load a small model, generate responses, and measure memory, latency, and the effects of quantization.
- **25 · Design a task and evaluate it.** Compare instructions, examples, and output formats on a fixed set of cases.
- **26 · Adapt a model with LoRA — Optional extension.** Run a small fine-tuning experiment with low-rank adaptation and check whether it improves on the starting model.

**Proposed extension — Multimodal learning:** combine image, audio, and text encoders, train a small fusion and prediction head, and compare the combined model with single-modality baselines. This extension is outside the current 36-lesson outline. Generating text from those inputs would additionally require a generative decoder. [Research reference: ImageBind](https://arxiv.org/abs/2305.05665).

### G. Answers with sources

- **27 · Prepare documents and questions.** Select open documentation, split it into chunks, and define evaluation cases.
- **28 · Retrieve relevant information.** Build an embedding-based search system and compare it with keyword search.
- **29 · Connect retrieval and generation.** Build a RAG system that cites passages and can indicate when information is missing.
- **30 · Put the references to the test.** Detect retrieval failures, incorrect citations, and questions the documents cannot answer.

### H. Agents with tools

- **31 · Give a model tools.** Define functions for reading files and performing calculations, with verifiable inputs and outputs.
- **32 · Solve tasks in steps.** Build a decision, execution, and observation loop with explicit limits.
- **33 · Learn from failures.** Evaluate incorrect tool calls, tool errors, malicious instructions in documents, and stopping conditions.

### I. Final project

- **34 · Design your experiment.** Choose a visual generator, a RAG system, or an assistant with tools; define the data, a baseline, and success criteria.
- **35 · Publish a reproducible project.** Document setup, results, measured costs, limitations, sources, and resource licenses.

## How practical lessons will work

Lesson design follows all nine instructional events of Gagné and integrates Keller's motivational framework of Attention, Relevance, Confidence, and Satisfaction (ARCS). The remaining lessons will use the same authoring standard. Learner outcomes and motivation have not yet been evaluated in a student pilot.

1. **Observe:** start with an explained demonstration.
2. **Know the goal:** see what you will be able to do and how to check it.
3. **Recall:** connect the topic to something you already know.
4. **Understand:** study a small set of concepts with visual explanations.
5. **Follow:** work through a modeled example with guidance.
6. **Try:** apply the idea in a supported experiment.
7. **Improve:** use specific feedback to correct your reasoning.
8. **Check:** solve new cases against clear success criteria.
9. **Apply and remember:** transfer the idea and retrieve it at a later session.

Each practice will include its requirements, measured runtime, random seeds, and experiment settings. Longer training exercises will offer prepared checkpoints for exploration.

Exercises will include worked solutions. Introductory readings explain the ideas before programming begins. In practical notebooks, saved figures make the lesson readable on GitHub; optional live controls let you change the experiment when running it in Jupyter or Colab. [GitHub renders notebooks as static HTML](https://docs.github.com/en/repositories/working-with-files/using-files/working-with-non-code-files).

## Planned visual lab: character generation

A later lab will cover diffusion, corresponding to lessons **11–15**. It will use images created at **64×64**, with clear silhouettes and recognizable attributes such as character type, color, and accessory.

Experiments will progress from unconditional generation to individual attributes and combinations. Training images will need accurate labels describing the attributes they contain.

We will check whether characters are recognizable, whether they match the requested attributes, and how the model handles held-out combinations. Resolution, dataset design, and training settings will be tested before the lab is finalized.

## Prerequisites

- Basic Python: variables, functions, lists, and loops.
- Willingness to experiment and compare results. NumPy, PyTorch, and mathematical concepts will be introduced as needed.
- A computer for the introductory lessons. Image and transformer training will benefit from a GPU; each notebook will specify measured memory requirements and runtime.

The course will prioritize local options and openly available model weights. Any optional exercise using a paid API will explain its costs and setup before execution.

## Technical specifications for each practice

Every published notebook will begin with its own technical specification: the exact model and dataset, input dimensions, training or inference mode, software environment, tested hardware, peak RAM/VRAM, measured runtime, and any external-service costs. Training and checkpoint-based exploration will be documented separately.

The [compute guide](docs/compute-guide.md) explains the available execution routes. Requirements will be marked as planning targets until they have been measured on the stated configuration.

## Getting started

Start with [Lesson 00: Introduction to generative AI](lessons/00-introduction-to-generative-ai.md). It introduces the core ideas through familiar examples and visual explanations. Reading it requires no Python installation.

### Interactive examples

Download an HTML file (or clone the repository) and open it in a browser. These examples work offline without installation. GitHub’s file viewer shows their source; the lesson includes matching static figures.

- [Explore the MNIST digit map](lessons/lesson00-media/explore-mnist.html#map).
- [Change the digit probabilities](lessons/lesson00-media/explore-probabilities.html#probabilities).
- [Compare discrimination and generation](lessons/lesson00-media/explore-generation.html#generation).

As the course develops, suggest improvements through an issue: describe a concept you find difficult, a project you would like to build, or a hardware constraint.

## Sources and contributions

The course will use original explanations, implementations, and exercises. Lessons will reference papers, documentation, and external resources. Reused material will retain its attribution and be included according to its license.

Contributions can improve explanations, accessibility, experiments, or evaluation. Include the learning objective and, where relevant, the source and license of any resources in your proposal.

The curriculum and projects are being designed for Generative AI Foundations.

## Attribution and citation

If you use or adapt these materials for teaching, research, or another course, please credit **Ricardo Eugenio González Valenzuela**, name **Generative AI Foundations**, and link to the specific lesson or materials you used. Keep the applicable copyright, attribution, and license notices, and identify your modifications as required by the relevant license.

The [course citation](CITATION.cff) identifies the project as a whole. Each notebook will also provide a recommended citation for that particular lesson and references supporting the methods it teaches. Third-party code, datasets, figures, and model weights retain their own licenses and attribution requirements.

Original text and figures are licensed under **CC BY-SA 4.0**; original executable code is licensed under **MIT**. See [licensing](LICENSE.md) for the scope and terms.
