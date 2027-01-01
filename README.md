---
license: mit
base_model: zai-org/GLM-4.7-Flash
base_model_relation: adapter
language:
- id
pipeline_tag: text-generation
tags:
- gguf
- lora
- coding
- indonesian
---
# Akalira 0.1 Delta

Akalira 0.1 Delta is an Indonesian-focused GGUF LoRA adapter for coding, reasoning, interface design and defensive security. This release uses the Stage 3 training run, continued from Stage 1 of the same adapter on Z.ai's GLM-4.7-Flash, rather than a model pretrained from scratch.

## Download and requirements

[Hugging Face model repository](https://huggingface.co/akalira/akalira-0.1-delta)

[Download the verified Delta GGUF adapter (GitHub Releases)](https://github.com/Maulidan45/akalira-0.1-delta/releases/download/v0.1.0/akalira-0.1-delta-stage3-adapter.gguf)

- Adapter: `akalira-0.1-delta-stage3-adapter.gguf`
- Tested base: [GLM-4.7-Flash Q4_K_M GGUF by bartowski](https://huggingface.co/bartowski/zai-org_GLM-4.7-Flash-GGUF)
- Exact base SHA-256: `42c0c1a30fe2f30097ffedd554a94c2d6abc5f95b8a35ce99cd523f78ef6711b`
- Adapter SHA-256: `5edc0fb5c58df1681522fdd780936252d8edd4d50bfa49ceb3bdcdf649db999e`
- Rank 64, alpha 128, GGUF LoRA. Base weights are not bundled; the tested 18.47 GB quantized base must be downloaded separately. Adapter size is not total inference memory.
- Verified file size: 104,739,712 bytes (99.89 MiB); 188 finite, nonzero FP32 tensors; 26,181,632 trainable parameters.
- Use a compatible llama.cpp-derived runtime that supports this architecture and both MLA query projections. Compatibility of every third-party build is not verified.

## Local inference

With the matching base and adapter in the working directory, verify their SHA-256 checksums, then use a compatible runtime:

```bash
llama-server -m zai-org_GLM-4.7-Flash-Q4_K_M.gguf --lora akalira-0.1-delta-stage3-adapter.gguf -ngl 0 -t 2 -tb 2 -c 4096 -np 1 --host 127.0.0.1 --port 8080
```

Apply just this adapter, not Stage 1 and Stage 3 together. The benchmark used a llama.cpp-derived CPU runtime; GPU and other inference configurations were not evaluated here.

## Training

The final run continued from the immutable Stage 1 LoRA adapter using 28 synthetic training examples (24 targeted examples and four rehearsal examples), four separate smoke examples, rank 64, alpha 128, learning rate 3e-6, context 256, assistant-only loss, seed 42, one epoch, and two CPU threads. It does not include the base weights or the earlier adapters.

## Evaluation

Completed January 1, 2027. A 14-question internal panel (eight new questions, six known regression questions) collected 42 responses from the base and two adapter variants under matched configuration: context 4096, maximum generation 1024, temperature 0, seed 42.

| Metric | Base | Stage 1 | Delta Stage 3 |
|---|---:|---:|---:|
| Reviewed parser assertions passed | 20/35 | 7/35 | 25/35 |
| Generation tokens/s | 4.1365 | 4.0318 | 4.0044 |
| Responses reaching generation cap | 4/14 | 5/14 | 6/14 |
| Manual rubric points (0–2 per question) | 7/28 | 6/28 | 10/28 |

The parser counts test four tasks; missing/incomplete functions count as nonpasses. Stage 3 solved all eight bracket-parser assertions, compared with 3/8 for the base and 2/8 for Stage 1. The narrow panel is not a standardized benchmark and does not establish general superiority. Generation speed was measured on the specific two-thread CPU setup.

## Known limitations

The model can produce incorrect code, overly long or repetitive responses, and incorrect calculations. It failed key security criteria involving SSRF/DNS rebinding and account recovery, and did not reliably design crash-safe imports. The production release gate was not met; users should independently review outputs and test any generated code before deployment. The model is not validated for autonomous or high-risk decisions. No verified extreme context length, general safety guarantee, or performance claim outside this benchmark is made.

## Attribution

Produced by Akalira, based on [Z.ai GLM-4.7-Flash](https://huggingface.co/zai-org/GLM-4.7-Flash) (upstream model MIT license) and the [bartowski GGUF quantization](https://huggingface.co/bartowski/zai-org_GLM-4.7-Flash-GGUF) (MIT license declaration). The foundation model and upstream runtime are not distributed with the adapter. See applicable upstream terms and notices.
