# Choosing a model for RAGScape

RAGScape uses [Ollama](https://github.com/ollama/ollama) to run open-weight models on your PC. Setup handles installation and recommends a model for your hardware.

Meta’s [Llama 3.1 8B](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) is the baseline for PCs with 8 GB or more of graphics memory (VRAM). On a CPU-only PC, setup recommends **Phi-3 Mini**.

To see the choices for your PC, open **Settings → AI Models → Model Manager** in RAGScape Monitor. This guide summarizes **preview catalog 3.4**. Your installed version and hardware can affect which models appear.

## Model comparison

Use the VRAM estimates to narrow your choices. On CPU-only systems, skip the VRAM column. Disk space covers the model alone.

| Model | Estimated VRAM | Approx. disk space | When to consider it |
| --- | ---: | ---: | --- |
| **Llama 3.1 8B** | 8 GB | 5 GB | Start here on an 8 GB or larger GPU. |
| Phi-3 Mini | 2.5 GB | 2.3 GB | Choose this for CPU-only use or very limited graphics memory. |
| Llama 3.2 3B | 3 GB | 2 GB | A smaller option when Llama 3.1 8B is too large for your GPU. |
| Qwen 3 8B | 8 GB | 5.2 GB | An alternative to Llama 3.1 8B on an 8 GB GPU. |
| Qwen 3.5 9B | 8 GB | 6.6 GB | Another option for an 8 GB GPU. In one test it shared work with the CPU. |
| Qwen 3 14B | 10 GB | 9.3 GB | Allow extra memory for longer questions and more document excerpts. |
| Llama 3.3 70B | 48 GB | 43 GB | Consider this only with 48 GB or more on a single GPU. |

**Preview testing is incomplete for Qwen 3 14B and Llama 3.3 70B.** The catalog lists both as options, but RAGScape has yet to finish checking answer quality and speed. To compare models on your PC, ask the same question about the same document and check the cited passages against the answer.

## How much memory did the models use?

The context window is the space a model has for the question, document excerpts and answer. A larger window can use more memory. These figures come from tests where the entire model ran on the GPU.

| Model | VRAM at 16,384 tokens | VRAM at 32,768 tokens |
| --- | ---: | ---: |
| Llama 3.1 8B | 5.9 GB | No measurement |
| Qwen 3 8B | 6.3 GB | No measurement |
| Qwen 3 14B | 10.0 GB | 11.5 GB |

Qwen 3 14B used 1.5 GB more when the context window doubled. Leave room for other applications that use your GPU. The catalog has no comparable measurements for the other four models.

This guide contains model information only. RAGScape downloads the selected model during setup or through Model Manager.

[RAGScape.com](https://ragscape.com/) · [Windows downloads](https://ragscape.com/download/) · [Send feedback](https://ragscape.com/contact/) · [Getting started](../docs/getting-started.md) · [All guides](../README.md)
