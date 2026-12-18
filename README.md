<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b0d12,50:0e3a5c,100:38bdf8&height=210&section=header&text=L%C3%AA%20Nh%C6%B0%20%C3%9D%20(lenq)&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=AI%20Application%20%26%20Edge%20AI%20Deployment%20Engineer&descSize=18&descAlignY=58&animation=fadeIn" alt="header" width="100%"/>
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

### ⚡ Edge AI benchmark: VLA models on NVIDIA Quadro T2000 (4 GB VRAM)

Measured on the `t2000-cuda-benchmark` branch, merged upstream in [VinRobotics/vla.cpp PR #82](https://github.com/VinRobotics/vla.cpp/pull/82).

| Model | Latency (ms/step) | Peak VRAM (of 4 GB) | Status |
|:--|--:|--:|:--|
| **GR00T N1.7** | 302.5 | 2.89 GB (72%) | 🟦 Optimized on T2000 |
| **GR00T N1.5** | 630.0 | 2.49 GB (62%) | 🟪 Verified on T2000 |
| **SmolVLA** | 535.0 | 2.02 GB (51%) | 🟪 Verified on T2000 |
| **ACT / Octo-Small** | 24.6 – 48.7 | < 1.00 GB (<25%) | 🟩 Real-time edge |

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
