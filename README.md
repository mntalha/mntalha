# Hi, I'm Talha 👋

**Machine learning engineer · 6+ years** · now at Microsoft (Specialized Cloud, Cloud + AI)

**Physical AI · On-device ML · VLMs & VLA for robots and edge hardware · AI agents & MCP**

Working where AI meets hardware. I started as an electrical engineer on real-time firmware and drivers: RTOS software for a national surveillance radar, antenna control that tracks low-Earth-orbit satellites, and embedded Linux products with their own PCBs. Graduate research at Northwestern moved me into ML (generative models, physics surrogates, sim-to-real, LLMs for materials discovery). At Microsoft, together with engineering, silicon, product and research colleagues:

- **Mixed Reality:** thermal and low-light image enhancement and super-resolution models for AR/VR devices, from training to quantized on-device inference on the Snapdragon X Elite NPU within memory, thermal and power limits.
- **Specialized Cloud (Cloud + AI):** key contributor to the Model Context Protocol (MCP) server behind the public [Planetary Computer Pro MCP Tools](https://marketplace.visualstudio.com/items?itemName=ms-planetarycomputer.mpc-pro-mcp-tools) for GitHub Copilot, where typed tool contracts, guardrails and failure handling (async jobs, idempotent retries, scoped short-lived credentials, audit logs) let agents run multi-step satellite and geospatial workflows with no engineer in the loop.

**Outside work: physical AI.** A small vision-language model that plans skills for a fetch robot, designed for NVIDIA Jetson ([edge-vlm-robot](https://github.com/mntalha/edge-vlm-robot)), now adding vision-language-action policies (LeRobot, SmolVLA on LIBERO), RL post-training (PPO, GRPO) and ROS 2 navigation in simulation; from-scratch transformer and Vision Transformer implementations you can step through; and a planned study of whether safety training in open-weight vision-language models survives fine-tuning. I care about AI systems that are useful, reliable and safe.

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mntalhakilic)
[![X](https://img.shields.io/badge/-@mtalha__kilic-000000?style=flat&logo=x&logoColor=white)](https://x.com/mtalha_kilic)
[![Google Scholar](https://img.shields.io/badge/-Google%20Scholar-4285F4?style=flat&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=N0E03WwAAAAJ)
[![Website](https://img.shields.io/badge/-mntalha.github.io-555555?style=flat&logo=githubpages&logoColor=white)](https://mntalha.github.io)
[![Substack](https://img.shields.io/badge/-Substack-FF6719?style=flat&logo=substack&logoColor=white)](https://talhakilic.substack.com)

---

### Selected projects

| Project | What it is |
|---|---|
| **[edge-vlm-robot](https://github.com/mntalha/edge-vlm-robot)** | A small vision-language model for a fetch robot, designed for NVIDIA Jetson: a 2.35M-parameter VLM built from scratch (ViT, pixel-shuffle projector, Llama-style decoder with RoPE, GQA, SwiGLU, KV cache) as the robot's skill planner, a LoRA path for SmolVLM-256M, INT8/INT4 quantization and ONNX export checked in CI, and TensorRT build scripts with memory/latency budgets for Jetson Orin and Thor (on-device run in progress) |
| **softwire** 🔒 | A reconfigurable AI inference chip: architecture spec plus a performance/energy simulator calibrated against GPUs and hard-wired chips |
| **[Sidelight](https://github.com/mntalha/Sidelight)** | Desktop AI agent for Windows: sees your screen (screenshot + UI Automation tree), answers, points at the right control, and carries out tasks step by step, asking before risky actions |
| **[StudyMap](https://github.com/mntalha/StudyMap)** | Desktop study board for ML models: blocks with live tensor-shape checks, nested notes with math, photos and HTML figures, and an AI assistant (GitHub Copilot SDK) that edits the board through its own tools, with undo |
| **VLM safety under tampering** 🔒 | Research (planned): does image-path safety in vision-language models survive fine-tuning attacks better than text-path safety? |
| **[vision-transformer-step-by-step](https://github.com/mntalha/vision-transformer-step-by-step)** · [live](https://mntalha.github.io/vision-transformer-step-by-step/vit_steps.html) | A Vision Transformer in NumPy you can watch work: classification, DETR-style detection and segmentation |
| **[transformer-step-by-step](https://github.com/mntalha/transformer-step-by-step)** · [live](https://mntalha.github.io/transformer-step-by-step/transformer_steps.html) | A GPT-style transformer built from scratch in NumPy, with interactive forward, backward and KV-cache walkthroughs |
| **selective-hearing** 🔒 | Research: do speech foundation models encode which talker is closest, from a single microphone? Layer-wise probes on Whisper, WavLM, HuBERT |
| **Atom-Segmentation** 🔒 | Benchmark of 19 atom detectors on STEM images (classical, U-Net, microscopy foundation models and VLMs) against 4,520 hand-labelled atoms |
| **How AI Models Work** 🔒 | Hands-on course on how LLMs, VLMs and agents are built: pre-training, post-training, RL, safety, tools, with a CPU notebook per chapter |
| **agentic-video** 🔒 | Code-drawn, narrated product videos from a script or an idea, with an agent skill and an MCP server |

🔒 = private for now, available on request.

### Publications

18 published papers · 160+ citations · 3 as first author. Selected:

- **Kilic** et al. **Evaluating large language models for inverse semiconductor design.** *Digital Discovery*, 2026 · [paper](https://doi.org/10.1039/D5DD00544B) · [code](https://github.com/mntalha/LLM_Atom_Gen)
- Chakrabarty et al. **Can vision-language models predict atomic structures of 2D materials?** *IEEE ICMLA*, 2026 · [paper](https://doi.org/10.1109/ICMLA69890.2026.00028)
- Li et al. **Hybrid-LLM-GNN: integrating LLMs and graph neural networks for materials property prediction.** *Digital Discovery*, 2025 · [paper](https://doi.org/10.1039/D4DD00199K)
- Mao et al. **A deep learning-based crystal plasticity finite element model.** *Scripta Materialia*, 2025 · [paper](https://doi.org/10.1016/j.scriptamat.2024.116315)
- Jin et al. **Approaching image intensifier tube low-light performance with CMOS SPAD cameras in size and power-constrained applications.** *Proc. SPIE*, 2025 · [paper](https://doi.org/10.1117/12.3051990)
- **Kilic** et al. **Tackling the nonlinearity problem in inverse modeling: mixture density network-backed quantized autoencoder.** *IEEE ICMLA*, 2024 · [paper](https://doi.org/10.1109/ICMLA61862.2024.00148)

Full list on [Google Scholar](https://scholar.google.com/citations?user=57IyE-MAAAAJ).

### Research code

- **[LLM_Atom_Gen](https://github.com/mntalha/LLM_Atom_Gen)**: open LLMs fine-tuned with 4-bit QLoRA to write crystal structures; ~100,000 candidates narrowed to 6 new semiconductors validated by DFT (paper above)
- **[SemiconCLIP](https://github.com/mntalha/SemiconCLIP)**: CLIP fine-tuned to align simulated STEM images of crystals with formula + band-gap text
- **[Atom_Generation](https://github.com/mntalha/Atom_Generation)**: CDVAE crystal generation with a plain-PyTorch crystal-graph data pipeline
- **[Efficient-Weight-Initializer](https://github.com/mntalha/Efficient-Weight-Initializer)**: Sup-Walsh, a data-aware weight initialization tested across AlexNet, ResNet, VGG and more
- **[CXR_Detecter](https://github.com/mntalha/CXR_Detecter)**: MS thesis, a divergence-based CNN for 4-class chest X-ray classification (96.2% test accuracy, 265K params)
- **[deep-learning-foundations](https://github.com/mntalha/deep-learning-foundations)**: early PyTorch and computer-vision exercises, collected in one place
