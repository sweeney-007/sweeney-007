# Hi, I'm Mitja Leb 👋

**AI engineer** who likes understanding models from the inside out: I build
transformers, tokenizers and training pipelines from scratch, run controlled
experiments to find out what actually matters, and turn LLMs into reliable
applications with verifiers, guardrails and evals.

My projects follow the questions behind recent progress in AI: how to pick
architectures and hyperparameters on small models that still hold at scale
(µP, mixture of experts, scaling laws), how to make model output checkable
(verifiers, execution feedback, fact-checking before answering), and how
models can learn from their own verified outputs.

- 🔭 Currently working on: verifier-guided code generation for C (SEGVibe) and scaling experiments (tinyformer)
- 🌱 Learning: RL from verifiable rewards, LLM evaluation, efficient training and inference
- 📫 Reach me: [LinkedIn](https://www.linkedin.com/in/mlsween/)

## Featured projects

| Project | What it is | Highlights |
|---|---|---|
| [**tinyformer**](https://github.com/sweeney-007/tinyformer) | A transformer and byte-level BPE tokenizer from scratch (Python + raw PyTorch), plus µP and mixture-of-experts scaling experiments on cloud GPUs | BPE beats character tokens by 31% in bits per character; under µP the best learning rate stays put across an 8× width range; MoE beats dense at every width per FLOP but not per GPU-second. |
| [**SEGVibe**](https://github.com/sweeney-007/SEGVibe) | A code LLM writes C; sanitizers, fuzzing, static analysis and profiling check it; findings go back for repair | The checks catch 93% of 95 seeded defects with 0 false positives; 12 defects are caught only by a layer other than the tests. Includes a LangGraph repair agent and retrieval of CWE fix guidance. |
| [**filings-analyst**](https://github.com/sweeney-007/filings-analyst) | LLM agent that answers questions about company annual reports (SEC 10-K) with citations, built with LangGraph | Hybrid RAG with corrective retrieval, tool calling, fact-check step, typed error handling. 93% hit@5 retrieval on 300 questions. |
| [**refer**](https://github.com/sweeney-007/refer) | User taste models for recommendations and ads (EASE, two-tower, SASRec; DeepFM, DCN-v2, ESMM), with an LLM agent harness for steerable rows | On fully observed KuaiRec data the usual logged test ranks models almost in reverse; miscalibrated downsampling halves auction profit; 0 rule violations from the harness, while an LLM picking titles alone names 28–56% that are not in the catalog. |
| [**slimsql**](https://github.com/sweeney-007/slimsql) | Makes an open LLM (Qwen2.5-Coder) small and fast for text-to-SQL: int8 / NF4 quantization, LoRA / QLoRA, execution-accuracy evals and a batched FastAPI service | Default int8 nearly halves accuracy because of activation outliers in 24 layers; keeping them in fp32 loses nothing at 38% smaller weights. QLoRA lifts 1.5B from 49.5% to 58.5% (p = 0.008); the gain vanished on Spider's unseen databases until human-written data was mixed in. |
| [**KernelSanders**](https://github.com/sweeney-007/KernelSanders) | Making open LLMs fast on one GPU: custom CUDA kernels, CUDA graphs, speculative decoding with exact rejection sampling, TensorRT-LLM engines | 193 vs 31 tok/s over transformers `generate` with identical output; split-K decode attention 3–7× faster than SDPA; speculative decoding 2.85× faster at 7B; an fp8 KV cache, not fp8 weights, broke long-prompt predictions. |
| [**pyCrust**](https://github.com/sweeney-007/pyCrust) | Teaching small code models to read whole repositories: a 4K → 128K context curriculum with RoPE θ moved at each stage, chunked checkpointed loss and a hard spending cap, tested on held-out Python and Rust | Qwen2.5-Coder-0.5B trained to 128K beats YaRN alone on loss at 128K (0.569 vs 0.612, 95% interval for the gap 0.030–0.056) with no loss at 4K; on a 34M model the curriculum beats a direct jump with half the compute, θ fixed gives no gain, and the benefit levels off at ~64K. Whole project $19.35 on free GPU credit. |
| [**Rotor**](https://github.com/sweeney-007/Rotor) | A small deep learning compiler from scratch: tinyformer checkpoints become an 18-op graph, then one C program with a KV cache and int8 or int4 weights that needs no Python | In float32, same tokens as PyTorch on all 11 trained checkpoints. int8 weights raise generation from about 12,100 to 21,300 tok/s on one CPU core (eager PyTorch with a KV cache: 830 in float32) and shrink the 1M-parameter model from 4.3 to 1.2 MB, with no measurable loss in bits per character; int4 costs 0.003. Compiler passes cut working memory from 12.1 to 0.9 MB and a 128-token prompt from 9.0 to 4.1 ms; PyTorch on 6 threads is still faster there (3.5 ms). |
| [**StarRats**](https://github.com/sweeney-007/StarRats) | When is LLM reasoning worth it? Getting a reasoning model's accuracy on security alerts without reasoning on every alert: Probability-Guided Reasoning (PGR) tested against my own rule, skip on agreement, inside a LangGraph triage system | Skip on agreement matches full reasoning on 240 held-out alerts (68.5% vs 67.9%) with 50% fewer tokens, and 24.6 instead of 33.9 seconds per alert. PGR used 86% fewer tokens than voting but scored 10.8 points lower, because the model is almost always sure of itself. The version built into the app held up too: 67.4% vs 67.1% with 43% fewer tokens. |

## Tech I use

`Python` · `PyTorch` · `C` · `CUDA` · `TensorRT-LLM` · `Hugging Face` · `vLLM` · `LangChain` · `LangGraph` · `FastAPI` · `MLflow` · `Docker` · `Modal` · `Clang sanitizers` · `Git` · `Linux`
