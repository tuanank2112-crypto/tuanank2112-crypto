<a href="https://tuanank2112-crypto.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.jpg"/>
    <img src="assets/banner-light.jpg" alt="Lê Như Ý (lenq), AI Application & Edge AI Deployment Engineer: GR00T N1.7 at 0.30 s on a 4 GB GPU, 173/200 robot episodes, 8/9 models fixed" width="100%"/>
  </picture>
</a>

<p align="center">
  <a href="https://tuanank2112-crypto.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-lenq.dev-0e9db1?style=flat-square&labelColor=15191d" alt="Portfolio"/></a>
  <a href="https://tuanank2112-crypto.github.io/#case"><img src="https://img.shields.io/badge/CASE_STUDY-Edge_AI_on_4_GB-0e9db1?style=flat-square&labelColor=15191d" alt="Case study"/></a>
  <a href="https://www.linkedin.com/in/%C3%BD-l%C3%AA-b41844341/"><img src="https://img.shields.io/badge/LINKEDIN-L%C3%AA_Nh%C6%B0_%C3%9D-0e9db1?style=flat-square&logo=linkedin&logoColor=white&labelColor=15191d" alt="LinkedIn"/></a>
  <a href="mailto:lenkuy435@gmail.com"><img src="https://img.shields.io/badge/EMAIL-lenkuy435%40gmail.com-0e9db1?style=flat-square&logo=gmail&logoColor=white&labelColor=15191d" alt="Email"/></a>
  <img src="https://img.shields.io/badge/STATUS-open_to_AI_%2F_Edge_AI_roles-f2c200?style=flat-square&labelColor=15191d" alt="Open to work"/>
</p>

### `01` About

Final-year **Control & Automation Engineering** student at **HUST**, now an **R&D Intern at VinRobotics**, quantizing and benchmarking robot Vision-Language-Action models on edge GPUs. I also build AI agents and automation that ship: a Zalo chatbot in production, MCP tools for Revit, legal-document drafting. **AI20K Level 3** (VinUniversity). Hanoi, Vietnam.

### `02` Case study: robot VLA models on a 4 GB GPU

NVIDIA Quadro T2000 (4 GB, Turing sm_75, no tensor cores). Every result is backed by logs, videos or hashes.

| # | Problem | What I did | Result |
|:--|:--|:--|:--|
| 01 | GR00T N1.7 (4.7 GB) silently spilled into RAM: **12.5 s** per prediction | Block-selective Q8_0 (vision kept at full precision), Turing-specific kernels, removed wasted work; paired robot check on 30 LIBERO scenarios | **0.30 s** (~41×), 2.9 GB, **30/30** robot successes |
| 02 | Every model failed at default settings | Traced it to fused kernels built only for `sm_80`; Turing fallback patch, 9/9 checkpoints verified by SHA-256 | **8/9 models run**, [PR #82 merged](https://github.com/VinRobotics/vla.cpp/pull/82) |
| 03 | Does SmolVLA actually work on this GPU? | 10 LIBERO-Object tasks × 20 episodes, FP16, every video validated | **173/200 (86.5%)**, [200 videos](https://github.com/tuanank2112-crypto/modelopt101/blob/main/robot-results/DANH_SACH_VIDEO_GPU.md) |
| 04 | [ModelOpt101](https://github.com/tuanank2112-crypto/modelopt101): 5 optimization techniques | Quantization, distillation, pruning, NAS, a hand-written Triton GEMM | INT8 3.9× smaller at 99.71% · Triton **1.64×** vs `torch.matmul` |

<p align="right"><a href="https://tuanank2112-crypto.github.io/#case">Full case study with charts →</a></p>

### `03` Selected projects

| Project | Stack | What it does |
|:--|:--|:--|
| [**vla.cpp · CUDA benchmark**](https://github.com/tuanank2112-crypto/vla.cpp) | C++ · CUDA | Robot VLA inference on a 4 GB Turing GPU; upstream PR #82 merged |
| [**Ohamar · Zalo AI customer care**](https://github.com/tuanank2112-crypto/ohamar) | Vue · n8n · Gemini | In production at Vicamed: answers customers, event sign-up, QR check-in, staff takeover |
| [**Revit AI Native & Plan2BIM**](https://github.com/tuanank2112-crypto/revit-ai-native) | C# · TypeScript · MCP | Natural-language control of Revit with preview and undo; DXF/DWG → BIM. 73/73 tests |
| [**MST Automation Tool**](https://github.com/tuanank2112-crypto/tra-mst-automation-tool) | Chrome Ext · Apps Script | Bulk tax-ID lookup from Excel: a full morning → ~5 minutes |
| [**Docorum**](https://github.com/tuanank2112-crypto/docorum) | Python · RAG | Q&A over Vietnamese legal and administrative PDFs with page citations |
| **AI Legal-Document Assistant** <sub>(freelance, private)</sub> | Python · React · FTS5 | Drafts and checks documents against Decree 30/2020. 6,000+ tests |

<p align="right"><a href="https://tuanank2112-crypto.github.io/#projects">All projects →</a></p>

### `04` Stack

<p>
  <img src="https://skillicons.dev/icons?i=cpp,pytorch,py,ts,fastapi,nextjs,react,vue,cs,dotnet,docker,aws,linux&perline=13" alt="C++, PyTorch, Python, TypeScript, FastAPI, Next.js, React, Vue, C#, .NET, Docker, AWS, Linux"/>
</p>

<img src="https://img.shields.io/badge/CUDA-15191d?style=flat-square&logo=nvidia&logoColor=76B900" alt="CUDA"/> <img src="https://img.shields.io/badge/Triton-15191d?style=flat-square" alt="Triton"/> <img src="https://img.shields.io/badge/TensorRT-15191d?style=flat-square&logo=nvidia&logoColor=76B900" alt="TensorRT"/> <img src="https://img.shields.io/badge/ROS_2-15191d?style=flat-square&logo=ros&logoColor=white" alt="ROS 2"/> <img src="https://img.shields.io/badge/LLM_%2F_RAG-15191d?style=flat-square" alt="LLM / RAG"/> <img src="https://img.shields.io/badge/MCP-15191d?style=flat-square&logo=anthropic&logoColor=white" alt="MCP"/> <img src="https://img.shields.io/badge/n8n-15191d?style=flat-square&logo=n8n&logoColor=EA4B71" alt="n8n"/> <img src="https://img.shields.io/badge/Gemini_API-15191d?style=flat-square&logo=googlegemini&logoColor=8E75B2" alt="Gemini API"/>

### `05` Education

- **Hanoi University of Science and Technology**: B.Eng. Control & Automation Engineering, 2023 – 2027
- **Vingroup Applied AI Talent Program (AI20K, Level 3)**: VinUniversity & Vingroup, 09 – 12/2026
- **Generative AI for Educators with Gemini**: Google, 12/2025

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tuanank2112-crypto/tuanank2112-crypto/output/snake-dark.svg"/>
  <img src="https://raw.githubusercontent.com/tuanank2112-crypto/tuanank2112-crypto/output/snake.svg" alt="Contribution snake" width="100%"/>
</picture>
