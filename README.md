# Hi, I'm Talha 👋

**Senior Software Engineer (AI/ML) @ Microsoft** · Vision-Language Models · Physical AI · On-Device ML

- At Microsoft (Planetary Computer, Azure) I built the MCP server behind **Planetary Computer Pro MCP Tools** (VS Code Marketplace): 35+ tools that let GitHub Copilot agents search, ingest, monitor and render petabyte-scale geospatial data. I also led thermal and low-light enhancement models for AR/VR, optimized to run on the Snapdragon X Elite NPU.
- **18 published applied-ML papers** (160+ citations, 3 first-author), including fine-tuning LLMs with QLoRA to discover 6 new semiconductors validated by DFT.
- Now focused on **physical AI**: combining 4 years of real-time embedded control (satellite antennas, radar) with small VLMs that run on robot hardware such as NVIDIA Jetson.

**Currently building:** vision-language-action policies (SmolVLA, diffusion policy) with LeRobot on LIBERO · RL post-training (PPO, GRPO) · ROS 2 Nav2/SLAM in Gazebo

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mntalhakilic)
[![X](https://img.shields.io/badge/-@mtalha__kilic-000000?style=flat&logo=x&logoColor=white)](https://x.com/mtalha_kilic)
[![Google Scholar](https://img.shields.io/badge/-Google%20Scholar-4285F4?style=flat&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=57IyE-MAAAAJ)
[![Substack](https://img.shields.io/badge/-Substack-FF6719?style=flat&logo=substack&logoColor=white)](https://talhakilic.substack.com)
[![Website](https://img.shields.io/badge/-mntalha.github.io-222222?style=flat&logo=githubpages&logoColor=white)](https://mntalha.github.io)

---

### Latest projects

| Project | What it is |
|---|---|
| **[edge-vlm-robot](https://github.com/mntalha/edge-vlm-robot)** | A 2.35M-parameter VLM built from scratch (ViT, RoPE, GQA, SwiGLU, KV cache) as the skill planner of a fetch robot on NVIDIA Jetson; behavior cloning, SmolVLM LoRA, INT8/INT4, ONNX/TensorRT |
| **[Sidelight](https://github.com/mntalha/Sidelight)** | Desktop AI agent for Windows: sees your screen (screenshot + UI Automation tree), answers, points at the right control, and can carry out tasks step by step with confirmation before risky actions |
| **[vision-transformer-step-by-step](https://github.com/mntalha/vision-transformer-step-by-step)** · [live](https://mntalha.github.io/vision-transformer-step-by-step/vit_steps.html) | A tiny Vision Transformer in NumPy you can watch work: classification, detection (DETR-style) and segmentation |
| **[transformer-step-by-step](https://github.com/mntalha/transformer-step-by-step)** · [live](https://mntalha.github.io/transformer-step-by-step/transformer_steps.html) | Interactive walkthrough of a tiny GPT-style transformer: where Q, K and V are made, used and mixed |
| **How AI Models Work** 🔒 | Hands-on course on how LLMs, VLMs and agents are built: pre-training, post-training, RL, safety, tools — a CPU notebook per chapter |
| **VLM safety under tampering** 🔒 | Research: does image-path safety in vision-language models survive fine-tuning attacks better than text-path safety? |
| **selective-hearing** 🔒 | Research: do speech foundation models encode which talker is closest, from a single microphone? Layer-wise probes on Whisper, WavLM, HuBERT |
| **Atom-Segmentation** 🔒 | Benchmark of 19 atom detectors on STEM images — classical, U-Net, microscopy foundation models and VLMs — against 4,520 hand-labelled atoms |
| **softwire** 🔒 | A reconfigurable AI inference chip: architecture spec plus a performance/energy simulator calibrated against GPUs and hard-wired chips |
| **agentic-video** 🔒 | Code-drawn, narrated product videos from a script or an idea, with an agent skill and an MCP server |

🔒 = private for now, available on request.

### Selected publications

18 published papers, 160+ citations, 3 as first author.

- **Kilic** et al., **Evaluating large language models for inverse semiconductor design** — *Digital Discovery*, 2026 · [paper](https://doi.org/10.1039/D5DD00544B) · [code](https://github.com/mntalha/LLM_Atom_Gen)
- Chakrabarty et al., **Can vision-language models predict atomic structures of 2D materials?** — *IEEE ICMLA*, 2026
- Li et al., **Hybrid-LLM-GNN: integrating LLMs and graph neural networks for materials property prediction** — *Digital Discovery*, 2025
- Mao et al., **A deep learning-based crystal plasticity finite element model** — *Scripta Materialia*, 2025
- Jin et al., **Approaching image intensifier tube low-light performance with CMOS SPAD cameras in size- and power-constrained applications** — *Proc. SPIE 13454*, 2025
- **Kilic** et al., **Tackling the nonlinearity problem in inverse modeling: mixture density network-backed quantized autoencoder** — *IEEE ICMLA*, 2024

Full list on [Google Scholar](https://scholar.google.com/citations?user=57IyE-MAAAAJ).

### Research code

- **[LLM_Atom_Gen](https://github.com/mntalha/LLM_Atom_Gen)** — Fine-tuned LLMs that write crystal structures for inverse semiconductor design (paper above)
- **[SemiconCLIP](https://github.com/mntalha/SemiconCLIP)** — CLIP fine-tuned to align simulated STEM images of crystals with formula + band-gap text
- **[Atom_Generation](https://github.com/mntalha/Atom_Generation)** — CDVAE crystal generation with a plain-PyTorch crystal-graph data pipeline
- **[Efficient-Weight-Initializer](https://github.com/mntalha/Efficient-Weight-Initializer)** — Sup-Walsh: data-aware weight initialization across AlexNet, ResNet, VGG and more
- **[CXR_Detecter](https://github.com/mntalha/CXR_Detecter)** — MS thesis: divergence-based CNN for 4-class chest X-ray classification (96.2% test accuracy, 265K params)
- **[deep-learning-foundations](https://github.com/mntalha/deep-learning-foundations)** — Early PyTorch and computer-vision exercises, collected in one place
