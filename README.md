<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b0d12,50:0e3a5c,100:38bdf8&height=210&section=header&text=L%C3%AA%20Nh%C6%B0%20%C3%9D%20(lenq)&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=AI%20Application%20and%20Edge%20AI%20Deployment%20Engineer&descSize=18&descAlignY=58&animation=fadeIn" alt="header" width="100%"/>
</p>

<p align="center">
  <a href="https://tuanank2112-crypto.github.io">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3000&pause=900&color=38BDF8&center=true&vCenter=true&width=640&lines=R%26D+Intern+%40+VinRobotics;Running+VLA+models+on+a+4GB+GPU;Building+AI+agents%2C+RAG+%26+MCP+tools;Automating+real+business+workflows" alt="typing"/>
  </a>
</p>

<p align="center">
  <a href="https://tuanank2112-crypto.github.io"><img src="https://img.shields.io/badge/Portfolio-lenq.dev-38bdf8?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0b0d12" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/%C3%BD-l%C3%AA-b41844341/"><img src="https://img.shields.io/badge/LinkedIn-L%C3%AA%20Nh%C6%B0%20%C3%9D-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0b0d12" alt="LinkedIn"/></a>
  <a href="mailto:lenkuy435@gmail.com"><img src="https://img.shields.io/badge/Email-lenkuy435%40gmail.com-34d399?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0b0d12" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Open%20to-AI%20%2F%20Edge%20AI%20roles-f59e0b?style=for-the-badge&labelColor=0b0d12" alt="Open to work"/>
</p>

---

### 👋 About me

- 🎓 Final-year **Control & Automation Engineering** student at **Hanoi University of Science and Technology (HUST)**
- 🤖 **R&D Intern @ VinRobotics**: quantizing and benchmarking Vision-Language-Action models on edge GPUs
- 🧠 **AI20K Level 3** (Vingroup Applied AI Talent Program, VinUniversity): LLMs, AI agents, cloud deployment
- ⚙️ I build AI agents and automation that are **tested and work end to end**, from a 4 GB GPU to a Zalo chatbot in production
- 📍 Hanoi, Vietnam

### ⚡ Case studies: robot VLA models on a 4 GB GPU

All work on an **NVIDIA Quadro T2000** (4 GB, Turing sm_75, no tensor cores). Every number below links to logs, videos or hashes.

**01 · GR00T on 4 GB: from unusable to 0.30 s per prediction**: GR00T N1.7 (4.7 GB) did not error out, but it took 12.5 s per prediction because the part that didn't fit in VRAM was silently moved to system RAM. Three changes together fixed it: selective block-wise **Q8_0** quantization (vision kept at full precision after it drifted 3× more), the right kernels for a GPU without tensor cores, and removing wasted work. Every speedup passed a two-tier quality gate: numeric drift vs. the original, then **30 paired LIBERO robot scenarios**.

| Version | Per prediction | VRAM | Robot success |
|:--|--:|--:|--:|
| GR00T N1.5 original (F16) | 4.3 s | 3.6 GB | 27/30 |
| **GR00T N1.5 optimized** | **0.63 s** (6.8×) | **2.5 GB** | **28/30** |
| GR00T N1.7 original | 12.5 s | spills into RAM | not usable |
| **GR00T N1.7 optimized** | **0.30 s** (~41×) | **2.9 GB** | **30/30** |

**02 · Root cause: 8 of 9 models now run at default settings**: every model failed at defaults, and the error message hid the cause. The real cause was fused kernels built only for `sm_80`. A Turing patch now uses the existing fallback; all 9 checkpoints match their Hugging Face SHA-256. Merged upstream: [VinRobotics/vla.cpp PR #82](https://github.com/VinRobotics/vla.cpp/pull/82) · [T2000 report](https://github.com/VinRobotics/vla.cpp/blob/main/docs/benchmark/t2000.md).

**03 · SmolVLA robot evaluation: 173/200 episodes (86.5%)**: 10 LIBERO-Object tasks × 20 episodes, FP16, 200 H.264 videos validated with ffprobe; mean 544.1 ms/predict. [Report](https://github.com/tuanank2112-crypto/modelopt101/blob/main/robot-results/BAO_CAO_KIEM_THU_ROBOT.md) · [all 200 videos](https://github.com/tuanank2112-crypto/modelopt101/blob/main/robot-results/DANH_SACH_VIDEO_GPU.md).

**04 · [ModelOpt101](https://github.com/tuanank2112-crypto/modelopt101): five optimization techniques, implemented and measured**: INT8 quantization (3.9× smaller, accuracy unchanged at 99.71%, weight error −57.9% with per-channel) · distillation (79× fewer parameters, +0.13% from KD) · structured pruning (3.9× smaller, 1.4× faster) · NAS (1.7× smaller, 1.5× faster) · a hand-written Triton GEMM kernel (1.64× faster than `torch.matmul` on the T2000, same result).

> **Lessons I apply:** "it runs" ≠ "it's usable" · every speedup needs a quality check · no conclusion without evidence.
> [Weekly report with the full decision log →](https://github.com/tuanank2112-crypto/modelopt101/blob/main/WEEKLY_REPORT_03-07_11.md)

### 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

**[vla.cpp · CUDA benchmark](https://github.com/tuanank2112-crypto/vla.cpp)**<br/>
<sub>`C++` `CUDA` `VLA`</sub><br/>
Benchmarks and optimizes robotics VLA inference on a 4 GB Turing GPU. PR #82 merged into VinRobotics/vla.cpp.

</td>
<td width="50%" valign="top">

**[Ohamar · Zalo AI customer care](https://github.com/tuanank2112-crypto/ohamar)**<br/>
<sub>`Vue` `n8n` `Zalo API` `Gemini`</sub><br/>
Customer-care and event bot running in production at Vicamed: answers customers, handles sign-up and QR check-in, staff can take over at any time.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Revit AI Native & Plan2BIM](https://github.com/tuanank2112-crypto/revit-ai-native)**<br/>
<sub>`C#/.NET` `Revit API` `TypeScript` `MCP`</sub><br/>
Controls Revit with natural-language commands through an MCP bridge, with preview and rollback; turns DXF/DWG drawings into BIM models.

</td>
<td width="50%" valign="top">

**[MST Automation Tool](https://github.com/tuanank2112-crypto/tra-mst-automation-tool)**<br/>
<sub>`JavaScript` `Chrome Extension` `Apps Script`</sub><br/>
Bulk tax-code lookup and cross-checking from Excel, with a license server: **a full morning → ~5 minutes**.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Docorum · AI Hackathon](https://github.com/tuanank2112-crypto/docorum)**<br/>
<sub>`Python` `LLM` `RAG`</sub><br/>
Meeting-document assistant for Vietnamese legal and administrative PDFs: summaries, glossary, notes and Q&A.

</td>
<td width="50%" valign="top">

**AI Legal-Document Assistant** <sub>(freelance, private)</sub><br/>
<sub>`Python` `React` `Gemini` `SQLite FTS5` `Docker`</sub><br/>
Drafts and checks administrative documents and contracts against Decree 30/2020, flagging format errors with their legal basis.

</td>
</tr>
</table>

<p align="right"><a href="https://tuanank2112-crypto.github.io/#projects">See all projects on my portfolio →</a></p>

### 🛠️ Tech stack

**Edge AI & Robotics**<br/>
<img src="https://skillicons.dev/icons?i=cpp,pytorch,linux&theme=dark" alt="edge"/>
<img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA"/>
<img src="https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="TensorRT"/>
<img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2"/>
<img src="https://img.shields.io/badge/VLA-Quantization-38bdf8?style=flat-square" alt="VLA quantization"/>

**AI Agents & Automation**<br/>
<img src="https://skillicons.dev/icons?i=py,ts,js,fastapi,sqlite,postgres&theme=dark" alt="agents"/>
<img src="https://img.shields.io/badge/LLM%20%2F%20RAG-8b5cf6?style=flat-square" alt="LLM/RAG"/>
<img src="https://img.shields.io/badge/MCP-0b0d12?style=flat-square&logo=anthropic&logoColor=white" alt="MCP"/>
<img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n"/>
<img src="https://img.shields.io/badge/Gemini%20API-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"/>

**Full-stack, BIM & Infra**<br/>
<img src="https://skillicons.dev/icons?i=nextjs,react,vue,cs,dotnet,docker,aws,vercel,githubactions&theme=dark" alt="fullstack"/>

### 📈 GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=tuanank2112-crypto&theme=tokyonight&hide_border=true&background=0b0d12&ring=38bdf8&fire=38bdf8&currStreakLabel=38bdf8" alt="streak" height="170"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tuanank2112-crypto/tuanank2112-crypto/output/snake-dark.svg"/>
    <img src="https://raw.githubusercontent.com/tuanank2112-crypto/tuanank2112-crypto/output/snake.svg" alt="contribution snake"/>
  </picture>
</p>

### 🏆 Education & certificates

- **Hanoi University of Science and Technology**: B.Eng. Control & Automation Engineering (2023 – 2027)
- **Vingroup Applied AI Talent Program (AI20K, Level 3)**: VinUniversity & Vingroup (09/2026 – 12/2026)
- **Generative AI for Educators with Gemini**: Google (12/2025)
- GitHub achievements: Pull Shark ×2 · Pair Extraordinaire · Quickdraw

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:38bdf8,50:0e3a5c,100:0b0d12&height=110&section=footer" alt="footer" width="100%"/>
</p>
