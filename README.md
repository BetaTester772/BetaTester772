<p align="center">
  <img src="assets/header-waveform.svg" width="100%" alt="" />
</p>

<h1 align="center">Hoseong Ahn</h1>

<p align="center">
  <b>Undergraduate Speech AI Researcher</b><br />
  SLPR Lab, Sungkyunkwan University · Seoul, KR
</p>

<p align="center">
  <a href="https://scholar.google.com/citations?user=Lxy_hcQAAAAJ">Google Scholar</a> ·
  <a href="https://www.linkedin.com/in/hoseongahn/">LinkedIn</a> ·
  <a href="CV.pdf">CV</a>
</p>

## About

I am an undergraduate research intern at the Speech, Language, Perception, and Reasoning (SLPR) Lab at Sungkyunkwan University (advisor: Prof. Kyuhong Shim) and a B.S. student in the Department of Intelligent Software. I build and evaluate speech models, and I also build applications at hackathons.

**Interests:** large-scale speech model training · speech recognition and generation · evaluation of speech and audio-visual LLMs

## Projects

### Speech AI

**HourGlass** · 8B unified TTS and ASR model · [Demo](https://hourglass-demo.pages.dev)<br />
An 8B diffusion language model that performs zero-shot TTS and ASR with one checkpoint. I ran data curation, large-scale training, GRPO post-training, and evaluation against 15 open TTS models in one pipeline. Lowest WER among the open TTS baselines on four benchmarks.<br />
`PyTorch` `Hugging Face Transformers` `CUDA` `multi-GPU training` `GRPO`

**Whisper-CD** · long-form speech recognition · [Paper](https://arxiv.org/abs/2603.06193) · [Code](https://github.com/slpr-lab/Whisper-CD)<br />
A training-free contrastive decoding method that suppresses hallucinations in long-form ASR. Reduces WER by up to 24.3 pp on CORAAL, with about 48% faster token generation than beam search. First author, INTERSPEECH 2026 (Oral).<br />
`Whisper` `ASR` `contrastive decoding`

**Famigo** · on-device AI family assistant · [UI](https://github.com/BetaTester772/famigo_ui) · [Console](https://github.com/BetaTester772/famigo_console) · [Paper](https://doi.org/10.1109/iceic69189.2026.11385934)<br />
A voice assistant with shared family memory that combines on-device speaker verification with cloud LLMs, running natively on a Snapdragon X Copilot+ PC. Built at the Qualcomm Edge AI Developer Hackathon (Korea) and published at ICEIC 2026 as first author.<br />
`on-device LLM` `speaker verification` `Snapdragon X` `Svelte`

**Spoken-query hallucination in audio-visual LLMs** · evaluation · [Paper](https://openreview.net/forum?id=F5tFiEeMXd)<br />
Ran the experiments on spoken-query versions of two hallucination benchmarks (RePOPE-Spk, CHAIR-Spk). Speech queries raised hallucination from 18.0% to 24.2% (CHAIR-S), and Whisper-CD-style decoding cut it to 16.4%. Co-author, NeurIPS 2026 Workshop.<br />
`evaluation` `multimodal LLMs` `benchmarks`

### Hackathons and Applications

**Smart Learning Strategy & Grade Toolkit** · RE:ALThon 2nd, GDG on Campus Joint Hackathon · [Code](https://github.com/BetaTester772/2025-realthon)<br />
A SetTransformer-inspired model that estimates class grade distributions from limited score samples (MSE 0.003, JS divergence 0.03, EMD 0.03), with a FastAPI backend for personalized study advice deployed on Oracle Cloud via Docker.<br />
`PyTorch` `FastAPI` `Redis` `Docker` `Caddy` `OpenAI API`

**Famiso** · 2nd Place (Gold Prize), 2025 SKKU Casual Hackathon · [Code](https://github.com/BetaTester772/2025-SKKU-casual-hackathon)<br />
A family voice-AI assistant with Instagram Stories-style sharing and an AI daily briefing that condenses each member's updates into a one-minute family digest.<br />
`voice AI` `Python`

**Pitch-command success prediction** · 4th Place (Finals), LG Aimers 9th Datathon, LG AI Research<br />
An ML model that predicts the probability of pitch-command success from pre-pitch game context, player information, and pitch history.<br />
`machine learning` `Python`

**HOME:ET** · [Code](https://github.com/BetaTester772/home-et) · [Live](https://home-et.vercel.app)<br />
A decision helper for university students in Seoul who are moving out on their own for the first time.<br />
`TypeScript`

**GDG on Campus SKKU AI Track, Week 1** · [Materials](https://github.com/BetaTester772/AI-Track-Day-1)<br />
A Hugging Face hands-on session on text embedding, classification, and text generation, prepared as a Tech Core Member of the AI Track.<br />
`Hugging Face` `Jupyter Notebook`

## Skills

| Area | Tools and experience |
| :-- | :-- |
| **Languages** | Python, C/C++, Java, HTML/CSS/JavaScript |
| **ML and speech** | PyTorch, Hugging Face Transformers, CUDA, TensorFlow |
| **Training and evaluation** | speech data curation, multi-GPU training, GRPO post-training, TTS/ASR evaluation |
| **Backend and infrastructure** | FastAPI, Redis, Docker, Caddy, Git, Linux |
| **Frontend** | Svelte, Tailwind CSS |
| **Coding agents** | Claude Code and Codex in parallel long-lived sessions with subagent-driven development |
| **Spoken languages** | Korean (native), English (oral talk, Q&A, and 1:1 meetings at INTERSPEECH 2026) |

## Publications

<sub>C = Conference · W = Workshop · S = In Submission · T = Technical Report</sub>

- **[C.1]** **Hoseong Ahn**, Jeongyun Chae, Yoonji Park, Kyuhong Shim. [Whisper-CD: Accurate Long-Form Speech Recognition using Multi-Negative Contrastive Decoding](https://arxiv.org/abs/2603.06193). *INTERSPEECH 2026* (Oral).
- **[C.2]** **Hoseong Ahn**, Junwon Moon, Hansol Park, Kihun Lee, Kyuhong Shim. [Famigo: A Privacy-Preserving Hybrid Voice Assistant for Multi-User Family Environments](https://doi.org/10.1109/iceic69189.2026.11385934). *ICEIC 2026* (Poster).
- **[C.3]** Junwon Moon, Yejin Lee, Seungbeom Kim, **Hoseong Ahn**, Sewoong Park, Heeseung Kim, Kyuhong Shim. [DELTA-TTS: Adapting Autoregressive Model into Diffusion Language Model for Text-to-Speech](https://arxiv.org/abs/2607.04140). *NeurIPS 2026* (Poster).
- **[C.4]** Junwon Moon, Seungbeom Kim, **Hoseong Ahn**, Kyuhong Shim. [Beyond Speaker Verification: Speaker Embeddings for Perceptual Similarity](https://openreview.net/forum?id=yAeuz6RyBD). Accepted to *ICLR 2027*.
- **[C.5]** Jongwon Kim, Seyong Ahn, **Hoseong Ahn**, Ryan Donghan Kwon. TRACE: Regret-Aware Instance Selection for Embodied Instruction Following. To appear in *ICEIC 2027*. All authors contributed equally.
- **[W.1]** Hansol Park, **Hoseong Ahn**, Junwon Moon, Yejin Lee, Kyuhong Shim. [Evaluating and Mitigating Hallucinations in Audio-Visual Multimodal LLMs with Spoken Queries](https://openreview.net/forum?id=F5tFiEeMXd). *NeurIPS 2026 Workshop on Grounded and Faithful Vision-Language Models for Real-World Deployment (VLM4RWD)* (Poster).
- **[W.2]** Hansol Park, Minkyung Song, Zinu Kim, Yu J Lee, **Hoseong Ahn**, Hyunjin Choi, Kyuhong Shim. [Tap2Listen: Instant Target Switching for Streaming Audio-Visual Speaker Extraction](https://openreview.net/forum?id=RmadaYLE5i). *NeurIPS 2026 Workshop on On-Device Intelligence: Foundation Models under Real-World Constraints (ODI)* (Poster).
- **[S.1]** Junwon Moon, Seungbeom Kim, Hansol Park, Hyunjin Choi, **Hoseong Ahn**, Heeseung Kim, Kyuhong Shim. [Mask2Flow-TSE: Two-Stage Target Speaker Extraction with Masking and Flow Matching](https://arxiv.org/abs/2603.12837). Preprint, arXiv:2603.12837.
- **[T.1]** **Hoseong Ahn**, Junwon Moon, Seungbeom Kim, Kyuhong Shim. [HourGlass: Unifying TTS and ASR in Diffusion Language Model](https://hourglass-demo.pages.dev). SLPR Lab Technical Report, in preparation.

## Honors and Memberships

- Selected Work, [2nd Jamsil Media Art Competition](https://www.sisul.or.kr/gha/bbs/view.do?key=2308040040&pstSn=2612090002) (Re:Imagine Jamsil), Seoul Facilities Corporation · generative-AI video "JAMSIL: INTERWOVEN" · Dec 2026
- 3rd Place (Silver Prize), UNIDTHON Datathon · Nov 2026
- 2nd Place (Top Excellence Award), Tell the Vision 2026, GDG on Campus Joint Hackathon · Nov 2026
- 4th Place (Finals), LG Aimers 9th Datathon, LG AI Research · 2026
- National Finalist (42nd place), UCPC 2025 · Jul 2025
- Member, Young Engineers Honor Society (YEHS), National Academy of Engineering of Korea · Nov 2025 – Present

<!-- <a href="https://www.solve-nyang.com"><img src="https://api.solve-nyang.com/compose/hoseong8115" width="600" height="300"/></a> -->
