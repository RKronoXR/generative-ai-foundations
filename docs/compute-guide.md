# Compute guide

Each published notebook will begin with its **own technical specification**. Use that specification to choose an execution route before installing dependencies or downloading models. It will describe the exact model, data, settings, tested machine, and measured resources for that notebook.

> **Current status:** the course is in development. There are no measured notebook requirements yet. The table below describes design intentions, not minimum specifications or performance guarantees.

## Planned compute by block

| Block | Planned compute approach |
| --- | --- |
| A · Foundations | Target a CPU route for 2D experiments and the small MNIST classifier. |
| B · Image representations and GANs | Start with compact models; evaluate CPU feasibility and GPU acceleration for each training exercise. |
| C · Diffusion | Plan a GPU training route and a prepared-checkpoint route. Benchmark the chosen architecture and image settings before specifying hardware. |
| D · Token models | Target a CPU route for counting models and small neural language models. |
| E · Transformer training | Plan a compact training preset and a prepared checkpoint; measure CPU/GPU feasibility for the final configuration. |
| F · Pretrained models | Specify the chosen model and precision. Inference and LoRA training will have separate resource measurements. |
| G · RAG | Measure document indexing and answer generation separately. The generation model determines much of the local compute requirement. |
| H · Agents | Distinguish tool execution from model inference, and report model calls and costs for the whole task. |
| I · Final project | Use the specifications of the selected models and the measured resource use of the complete application. |

A GPU requirement for training does not automatically apply to inference. Available memory also depends on input size, context length, batch size, precision, and training settings. A model fitting into memory is not sufficient evidence that an exercise runs at a useful speed.

## Execution routes

A notebook may provide the following routes when they have been implemented and checked:

- **Lightweight experiment:** a smaller preset for inspecting a mechanism. Its specification will state how it differs from the reference experiment.
- **Prepared checkpoint:** load an identified checkpoint for inference or evaluation. The notebook will state which training steps are skipped.
- **Full training:** run the reference training recipe and compare against its expected results.

Only routes that have been tested will be described as supported. A checkpoint route will include its own requirements; it will not inherit the training route's memory or runtime figures.

## What to check before running

At the beginning of each notebook, look for:

1. The supported route, tested hardware, peak RAM/VRAM, storage, and software versions.
2. The exact dataset subset, model revision, input dimensions, batch size, precision, and number of steps.
3. Separate timings for downloads, preprocessing, training, and inference or evaluation.
4. The source and license of external data, weights, and code.
5. Any external service, required account, model identifier, usage limits, and estimated cost.

Measured figures describe the reported configuration. Changing a model, input size, preset, or device can change the requirement. Fields marked **Not benchmarked** are planning information, not validated requirements.

## Costs and reproducibility

Optional paid-service exercises will show their cost assumptions before making calls. Record the provider, model version, date, pricing source, number of calls or tokens, and spending limit. An estimate will be labelled as an estimate; actual usage will be reported separately. Cloud GPU costs will include the machine type and billed runtime. No free availability or fixed future price is assumed.

Published notebooks will identify their data, configuration, seeds, checkpoint, and environment. Reproducibility notes will explain remaining sources of variation. For implementation guidance, see the official documentation on [PyTorch mixed precision](https://docs.pytorch.org/tutorials/recipes/recipes/amp_recipe.html) and [Transformers quantization](https://huggingface.co/docs/transformers/quantization/overview).

The authoring structure is available in the [lesson notebook template](../templates/lesson-template.ipynb).
