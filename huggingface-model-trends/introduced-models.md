# Hugging Face 모델 중복 제외 인덱스

이 파일은 `huggingface-model-trends` 자동화의 **중복 제거 기준(source of truth)** 입니다. 새 채팅의 대화 기억보다 이 파일을 우선합니다.

## 중복 판정 규칙

- 아래에 있는 모델/계열은 다시 소개하지 않습니다.
- 같은 계열의 크기 변형, 모델명 변경, 양자화, GGUF/ONNX/MLX/FP8/NVFP4 등 포맷 변환, 경미한 미세조정, 직접 파생본도 원본과 사실상 동일하면 제외합니다.
- 아키텍처·모달리티·핵심 학습법이 크게 바뀐 명백한 차세대 모델은 1차 출처로 차이를 확인한 경우에만 별도 후보로 인정합니다.
- 일일 보고서 저장이 성공한 뒤에만 새로 소개한 모델/계열을 이 파일에 추가합니다.

## 기존 누적 제외 목록 — 2026-08-26 마이그레이션 기준

thinkingmachines/Inkling; zai-org/GLM-5.2; baidu/Unlimited-OCR; google/gemma-4-31B-it; OpenMOSS-Team/MOSS-Transcribe-Diarize; nvidia/Cosmos3-Edge; tencent/Hy3; ATH-MaaS/OvisOCR2; openbmb/MiniCPM-RobotManip·MiniCPM-RobotTrack; Cactus-Compute/needle·needle2; poolside/Laguna-S-2.1; prism-ml/Ternary-Bonsai-27B·Bonsai-27B; Motif-Technologies/Motif-3-Beta; nvidia/Nemotron-3-Embed-1B; Wan-AI/Wan-Dancer-14B; upstage/Solar-Open2-250B; Nanbeige/Nanbeige4.2-3B; microsoft/Mage-Flow; Krea 2; nvidia/Nemotron-3.5-ASR-Streaming; Antares; Kwaipilot/KAT-Coder-V2.5; PaddlePaddle/HPD-Parsing; internlm/Intern-S2; swiss-ai/Apertus-v1.5; microsoft/Fara1.5; FINAL-Bench/Aether-5Attn; Soofi-S; Lightricks/LTX-2.3·LTX-2.5; inclusionAI/LLaDA2.2; microsoft/VibeVoice-ASR; Inflect v2; moonshotai/Kimi-K2.7-Code·Kimi-K3; deepseek-ai/DeepSeek-V4; MiniMaxAI/MiniMax-M3·MiniMax-H3·MiniMax-Music3; Anima; amd/Instella-MoE-16B-A3B; InternScience/Agents-A1; DIAMOND; nvidia/Cosmos-H-Dreams; nvidia/Qwen-Image-Flash; lightonai/LightOnOCR-2; k2-fsa/OmniVoice; microsoft/Mage-VL·Mage-ViT; LiquidAI/LFM2.5-Encoder·LFM2.5-2.6B·LFM2.5-VL-3B; nyralabs/CrisperWhisper2.0; nvidia/LocateAnything-3B; ecmwf/AIFS Single v2; skt/A.X-K2(A.X-K2-ALM 포함)·KRAFTON/A.X-K2-Raon-Speech; Audio8/Audio8-TTS-Preview·Audio8-ASR-0.1B; qvac/VisionPsy-Nano; FermionResearch/Neutrino-8B; XYZAILab/XYZ-Aquila; mindlab-research/Macaron-V1; lightonai/mDenseOn·mLateOn; lvladikov/SeedVR2-1.4B; acvlab/ABot-World-0; LGAI-EXAONE/K-EXAONE-2.0; sensenova/SenseNova-U1.5-8B-MoT; empero-ai/Qwythos-27B; BAAI/AREX; Alibaba-DAMO-Academy/RynnBrain1.1; deepreinforce-ai/Ornith-1.0 및 직접 미세조정본; H-EmbodVis/TurboVLA; feyninc/FeyNobg; jinaai/jina-reranker-v3.5; vovaRL/NanoColibri-Instruct·Colibri-Nano; meituan-longcat/LongCat-Flash-Lite-Sparse; bench-labs/PixelModel-v5; harrrshall/BarunLM-35M; Trelis/tiron; Aratako/Irodori-TTS-v4-Small; openpangu/openPangu-2.0; tsinghua-sigs-robot-lab/VeriLoop Coder; ASLP-lab/MeanVC2; nlpai-lab/LAMAR; google/DiffusionGemma; OpenMOSS-Team/MOSS-TTS-Realtime; Alibaba-NLP/UEmbed; Efficient-Large-Model/SANA-Video; inclusionAI/Ling-3.0; deepgrove/Maple; mistralai/Shieldstral; nvidia/NVIDIA-NemotronLabs-VoiceChat-11B; nvidia/Alpamayo2-Super; nvidia/NVIDIA-Nemotron-Parse-2.0; sand-ai/MAGI-2; jdopensource/JoyAI-Video-Edit; SyzygyResearch/Mach-1-Additive; AxiomicLabs/GPT-X2.5; Wan-AI/Wan2.2-Animate-2; endless-frontier/BigBang-v1; Boogu/Boogu-Image-0.1; KBlueLeaf/TIPOv2; kulibinai/CADENA; nvidia/MagpieTTS Multilingual; ai9stars/G9v3; OS-Copilot/OS-Shepherd; SupraLabs/Supra2-100M; paige-ai/Prism2; openbmb/MiniCPM-o-4.5; google/TabFM; OpenMOSS-Team/MOSS-VL-Realtime; MCG-NJU/VideoChat3-4B; EximiusLabs/Fusion Embedding 2; meta-models/Muse-Glimmer-30B; IndexTeam/IndexTTS-2.5; H-EmbodVis/SimWAM; erikkaum/lattice-retrieval; bench-labs/AudioModel-v1; nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B; webAI-Official/TwIL-LM3; SupraLabs/SupraElegans-500k; Qwen/Qwen3.8-2.4T-A95B; CohereLabs/North-Micro-Vision-Instruct; dots-studio/dots3-note; bosonai/Higgs-TTS-3·Higgs Audio v3; jinaai/jina-embeddings-v5-omni; xiaomi-research/MiLMMT-46; FireRedTeam/FireRedTTS3; Longin-Yu/PaDoc; pymaster/VocalRender; kcz358/Aero-Realtime; bench-labs/ObjectModel-v1; AlayaLab/Evoke; ARTPARK-IISc/SraVaani-1.0; XiaomiRobotics/Xiaomi-Robotics-1; mispeech/MiDashengLM-Gen; Alibaba-DAMO-Academy/RynnValue; Qwen/Qwen3.8-27B; guidelabs/Steerling-8B; TeraSpace/TeraTTSv2; TencentARC/SCoPE; inspatio/QuerySplat; openbmb/VoxCPM2; tencent/EVIE; YJX-Xiaomi/ControlFoley; kandinskylab/KVAE-Audio; NeoQuasar/Kronos; tencent/UI-Mate-27B; danish-foundation-models/DFM-Mimir; sii-research/tau-0-vla; AlayaLab/Marionette; dxtech-asia/deepx-embedding-v1; superwhisper/s1-mini; nineninesix/gepard-1.0; KRAFTON/Raon-OpenTTS; netease-youdao/Confucius4-TTS; webAI-Official/webAI-ColVec1.1; ornith-ai/Ornith-1.5-35B-A3B; AntResearch/4DAnyone; theforecastingcompany/t0-alpha; nvidia/cmd(Context-Matched Distillation); ASLP-lab/CN-MultiDialect-ASR; numind/NuExtract3; StarDoc-AI/NaviDC-OCR; WPS-Qingqiu/OmniAlign; patronus-studio/wolf-defender-prompt-injection; google/TIPSv2; llm-jp/llm-jp-4-33b-thinking·LLM-jp-4 33B; openbmb/MiniCPM5-1B; BananaMind/BananaMind-2.1-Unified; bench-labs/cagliostro-v1; facebook/MoEViE 계열(B16/L16/H14).

## 날짜가 확인된 과거 보고서 계열

### 2026-08-16
- AlayaLab/Evoke 및 EVOKE 직접 변형본
- ARTPARK-IISc/SraVaani-1.0 및 직접 변형본·ONNX 배포본
- XiaomiRobotics/Xiaomi-Robotics-1 계열(5B·RoboCasa·VLABench 등 동일 기반 직접 파생본)
- mispeech/MiDashengLM-Gen 및 직접 변형본
- Alibaba-DAMO-Academy/RynnValue 계열(4B·8B 및 직접 변형본)

### 2026-08-17
- Qwen/Qwen3.8-27B 및 직접 변형본(FP8·GGUF·양자화 포함)
- guidelabs/Steerling-8B 및 직접 변형본·어댑터·단순 양자화본
- TeraSpace/TeraTTSv2 및 직접 변형본
- TencentARC/SCoPE 및 직접 변형본
- inspatio/QuerySplat 및 직접 변형본

### 2026-08-18
- openbmb/VoxCPM2 및 직접 변형본
- tencent/EVIE-Preview-4.5B 및 EVIE 계열 직접 변형본
- YJX-Xiaomi/ControlFoley 및 직접 변형본
- kandinskylab/KVAE-Audio 및 직접 변형본
- NeoQuasar/Kronos-base 및 Kronos 금융 K-line 계열(동일 체크포인트·크기 변형·토크나이저 포함)

## 이 채팅에서 마이그레이션한 소개 모델
### 2026-08-25
- FireRedTeam/FireRedAudio 및 FireRedAudio 직접 크기·양자화·포맷·경미한 파생본
- openbmb/MiniCPM5-1B — 기존 누적 목록에도 포함되어 있으며 MiniCPM5-1B 직접 변형본 전체 제외
- TomoroAI/tomoro-colqwen3-embed-4b 및 직접 양자화·포맷·경미한 파생본
- ayousanz/kodama-ja-streaming-small 및 직접 ONNX/양자화·포맷·경미한 파생본
- ai-sage/Giga-Embeddings-instruct-10B-A1.8B-0826 및 같은 Giga-Embeddings 0826 계열의 단순 크기/포맷/양자화 변형본

### 2026-08-26
- ibm-granite/granite-4.2-30b 및 Granite 4.2 계열의 단순 크기·양자화·GGUF/FP8/FP4/포맷 변형본
- apodex/Apodex-1.1-mini 및 Apodex 1.1 직접 변형본
- tencent/WeMM-Embedding-9B 및 WeMM-Embedding 계열의 단순 크기·양자화·포맷 변형본
- ibm-granite/granite-speech-5.0-470m-turboctc 및 Granite Speech 5.0 TurboCTC 직접 변형본(라이선스만 다른 NC 배포 포함)
- fastino/gliner2.5-multi-v1 및 GLiNER2.5 계열의 small/base/multi 단순 크기·포맷·양자화 변형본

### 2026-08-27
- Qwen/Qwen3.8-Flash-Next 및 직접 양자화·GGUF/FP8/NVFP4·포맷·경미한 파생본. 기존 Qwen3.8-27B와 달리 QSA·Gated Residual·N-gram Embedding 기반 Qwen4-preview architecture로 별도 계열 판정
- zai-org/GLM-5.3-Flash 및 직접 양자화·포맷·경미한 파생본. 기존 GLM-5.2와 달리 새 base model·native multimodal·hybrid sparse/linear attention·mHC를 도입해 별도 계열 판정
- BreezeBlue/Breeze-TTS-2 및 직접 checkpoint·adapter·양자화·포맷·경미한 파생본
- thomsonreuters/Thomson-1.0-Small 및 Thomson-1.0-Small의 직접 양자화·포맷·경미한 파생본(Qwen3.6-35B-A3B/Snowdon1.1-Small lineage)
- open-gigaai/GigaBrain-0.7-3.5B-Base 및 GigaBrain-0.7 동일 base checkpoint의 단순 embodiment fine-tune·양자화·포맷 파생본
### 2026-08-28
- kyutai/pocket-tts 및 직접 양자화·ONNX/MLX/WASM/C++/C# 포팅·포맷·경미한 파생본
- PerceptronAI/Isaac-0.5 계열(공식 base/action checkpoints 포함) 및 단순 양자화·포맷·직접 파생본
- briaai/FIBO 계열(FIBO base·Fibo-1.5 포함) 및 DMD/DMD-R few-step·단순 양자화·포맷·경미한 미세조정 파생본

### 2026-08-29
- tencent/Hy4-preview 및 Hy4 계열의 FP8·양자화·GGUF/포맷·경미한 파생본. 기존 Hy3와 달리 Gated DSA + IndexCache, iHC residual pathway, 1M context, 256 routed experts와 native MTP를 결합한 차세대 architecture로 별도 계열 판정

### 2026-08-30
- pipecat-ai/phonellm-alpha-1 및 PhoneLLM Alpha 1의 단순 양자화·GGUF/FP8/포맷·크기·경미한 파생본. Nemotron 3 Nano 기반 아키텍처는 유지하지만 full-parameter SFT로 전화·실시간 음성 Agent의 저지연 비추론 tool/function calling을 핵심 목적으로 특화해 별도 계열로 판정
- FermionResearch/Phonon-1 및 Phonon-1-Big 등 동일 Phonon-1 계열의 단순 크기·양자화·MLX/ONNX/포맷 파생본. Qwen3-ASR-0.6B 계보지만 작성자 설명상 2.4-bit/weight 조건을 학습 단계부터 적용한 low-bit on-device ASR로 학습 방법과 운용 목적 변화가 커 별도 계열로 판정

### 2026-08-31
- samuel-vitorino/sopro-v2-turbo 및 Sopro V2 계열의 단순 크기·ONNX/INT8/양자화·브라우저 포팅·포맷·경미한 파생본. Sopro V1 대비 tokenizer·AR backbone·acoustic generation·vocoder를 크게 재설계하고 500M teacher에서 120M student distillation + reflow 2-step acoustic solver를 도입한 차세대 계열로 판정
- Muse-Ltd/Muse-Robotics-1 및 동일 checkpoint의 단순 크기·양자화·포맷·경미한 embodiment fine-tune 파생본. 약 120M 규모의 fully-trainable VLA로 vision/language/fusion/action을 end-to-end 공동학습하며, 8 latent plan tokens의 3회 반복 deliberation과 rectified-flow action chunk generation을 결합한 별도 계열로 판정

### 2026-09-01
- deepseek-ai/DeepSeek-V4-Flash-Vision-Exp 및 동일 체크포인트의 단순 양자화·GGUF/FP8·포맷·경미한 fine-tune 파생본. 기존 DeepSeek-V4 계열이 누적 목록에 있으나 공식 모델 카드가 DeepSeek-V4 최초의 experimental multimodal model로 명시하며 visual modules(vision encoder/aligner)와 continued training을 도입해 modality와 multimodal Agent 입력 구조가 크게 바뀌었으므로 별도 멀티모달 분기로 판정
- google/timesfm-3.0-pytorch 및 TimesFM 3.0 동일 체크포인트의 단순 양자화·포맷·직접 fine-tune 파생본. Stacked Mixing Transformer + Variate Attention + CPM Iterative RevIN 구조와 native multivariate·covariate forecasting을 도입한 TimesFM 3.0 계열
- darkps/ice-012-audio 및 ICE-012 Audio 동일 체크포인트의 단순 양자화·포맷·경미한 파생본. Qwen3 기반 causal backbone에 8-codebook audio-token embedding/output heads와 Higgs Audio V2 tokenizer를 결합한 streaming multilingual TTS·voice-cloning 계열

### 2026-09-07
- XHToken/Spark-X2.5-4B 및 Spark-X2.5 계열(1.7B 포함)의 단순 크기·GGUF/MLX·양자화·포맷·경미한 fine-tune 파생본. hybrid full-attention + sliding-window attention, native 1M context, MOPD 기반 post-training을 결합한 compact coding·agent 계열
- IFM/K2-Horizon-MoVA-36B-A4B 및 K2-Horizon 계열(0.9B·7B·36B-A4B·375B-A23B 등)의 단순 크기·GGUF/양자화·포맷·경미한 파생본. MoE + Mixture-of-Values attention과 native 512K context를 핵심으로 하는 reasoning·agent 계열
- Qwen/Qwen-Drive-1.0-4B 및 Qwen-Drive-1.0 계열의 단순 양자화·포맷·경미한 driving fine-tune 파생본. Qwen3.5 VLM backbone은 유지하지만 BEV 3D perception head와 flow-matching Planning Expert를 추가해 3D 인지·VQA·motion planning으로 근본 목적과 출력 구조가 확장되어 별도 계열로 판정
- inclusionAI/LLaDA-Image 및 LLaDA-Image Base/Turbo/FP8 계열의 단순 양자화·포맷·경미한 파생본. 기존 LLaDA2.2 text diffusion LM과 달리 unified diffusion 기반 이미지 생성·편집, image-only pretraining, Twin-DMD few-step distillation을 도입해 modality·생성 방식·목적 변화가 커 별도 이미지 계열로 판정
- LightOriginsHQ/LightNav-0 및 LightNav-0 계열의 단순 양자화·GGUF·포맷·경미한 embodiment 파생본. Qwen3-VL backbone 기반이지만 dual-channel pointing + RVQ action tokenizer로 navigation·object nav·tracking을 trajectory token interface에 통합해 행동 modality와 목적 변화가 커 별도 robotics/VLA 계열로 판정

### 2026-09-09
- TokenRhythm/NeoHorse-1-4B 및 NeoHorse-1 계열의 단순 크기·양자화·GGUF/MLX·포맷·경미한 파생본. Qwen3.5-4B 기반 architecture는 유지하지만 routing-guided agentic post-training, heterogeneous routing harness, curriculum SFT와 on-policy distillation로 Agent/tool 학습 구조가 크게 바뀌어 별도 계열로 판정
- ampixa/sanoTTS 계열(약 294k~2.27M voice variants 포함)의 단순 크기·INT8/GGUF/WASM/MCU 포팅·포맷·경미한 파생본. Piper/VITS·Kokoro teacher distillation을 초소형 runtime graph로 압축해 ESP32-S3·WASM까지 내려가는 edge TTS 계열
- rumik-ai/rumik-oss-1 및 rumik-oss 1 base/직접 양자화·포맷·경미한 파생본. Tiny Aya Fire 기반이지만 Mimi discrete speech token, 8-codebook autoregressive audio generation, 22개 언어 code-switching과 description/inline vocalization control을 결합한 multilingual TTS 계열
- perplexity-ai/pplx-pii-masking 및 직접 양자화·포맷·경미한 파생본. bidirectional Qwen3 encoder에 37-way BIOES PII token head와 conversation sensitivity head를 결합한 privacy masking 계열
- Hcompany/NeoMME 계열(260M·800M base/retriever의 단순 크기·양자화·포맷·직접 task-head 파생본). text token과 raw image patch를 별도 vision tower 없이 single Transformer encoder에서 처리하고 masked discrete-diffusion pretraining을 사용하는 multimodal-native encoder 계열

### 2026-09-10
- nex-agi/Nex-N2.5-mini 및 **Nex-N2.5 계열(mini·Pro·Max)**의 단순 크기·양자화·GGUF/MLX·포맷·경미한 fine-tune 파생본. computer/browser use, 프로그램 실행·테스트, visual feedback 기반 self-correction을 장기 Agent loop에 통합한 차세대 agentic 계열
- inclusionAI/Ling-3.0-flash-VL 및 동일 VL checkpoint의 단순 양자화·포맷·경미한 파생본. 기존 inclusionAI/Ling-3.0 계열이 누적 목록에 있으나 ViT visual encoder + 2-layer projector, VideoRoPE, KDA/Gated MLA hybrid backbone으로 image/video modality와 reasoning·planning·acting·verification 경로가 크게 확장되어 별도 multimodal 분기로 판정
- OrionLLM/OxCoder-9B 및 OxCoder-9B 직접 양자화·GGUF/MLX·포맷·adapter·경미한 파생본. Qwen3.5-9B 기반에 Frontier Agent Traces를 증류해 Claude Code·OpenCode·Codex형 coding trajectory, LSP diagnostics, read-before-write와 minimal-diff 행동을 학습한 agentic coding 계열
- Extropic-AI/Z1T-0 및 Z1T-0의 단순 포팅·양자화·포맷·경미한 파생본. fixed-connectivity sparse probabilistic hardware Z1에 맞춰 4-sparse tanh-linear projection, Dynamic Tanh normalization, Gated Convolutional Attention과 heterogeneous Z1/FPGA decode를 설계한 hardware/architecture co-design 계열
- ibm-granite/granite-timeseries-patchtst-fm-r2 및 PatchTST-FM-r2 동일 checkpoint의 단순 포맷·양자화·경미한 fine-tune 파생본. r1의 표준 Transformer를 Conformer-style block으로 교체하고 50% overlapping patch, Hamming weighting, overlap-and-add inference, 99-quantile probabilistic forecast를 도입한 차세대 time-series foundation model

### 2026-09-11
- deepseek-ai/DeepSeek-V4.1-Flash 및 DeepSeek-V4.1 계열의 단순 크기·양자화·GGUF/FP8/FP4/NVFP4·포맷·경미한 파생본. 기존 DeepSeek-V4 계열과 달리 Causal Encoder-Decoder, CSA2, FP4 KV cache, Single-Pass mHC, Engram, DSpark와 native multimodal 구조를 도입한 새 architecture family로 별도 계열 판정
- m-a-p/YuE2-3B 및 YuE2 계열의 단순 양자화·MLX/포맷·경미한 파생본. symbolic score planning, AR–NAR Mixture-of-Transformers, flow-matching acoustic latent generation과 VAE stereo decoding을 결합한 music generation/agentic editing 계열
- tencent/AuK 및 AuK-Flash 등 AuK 계열의 단순 distillation·양자화·포맷 변형본. MLLM semantic conditioning + joint audio VAE + dual-stream MMDiT→single-stream DiT hybrid rectified-flow로 TTS·speech editing·enhancement·separation을 통합한 speech foundation 계열

### 2026-09-12
- Agnes-AI/Agnes-3.0-Flash 공개 Preview checkpoint 및 Agnes 3.0 Flash Preview의 단순 양자화·GGUF/MLX·포맷·경미한 fine-tune/adapter 파생본. 54개 delta-rule recurrent layer + 18개 global-attention layer의 3:1 hybrid decoder, vision tower, 262K context, adjustable reasoning과 tool calling을 결합한 multimodal reasoning·agent 계열. production API checkpoint는 공개 Preview와 별도이므로 동일 weight로 간주하지 않음
- ai-sage/GigaChat3.5-432B-A28B-Reasoning 및 동일 Reasoning checkpoint의 단순 FP8/BF16·양자화·포맷·경미한 파생본. 432B total/28B active MoE에 MLA + GatedDeltaNet, GatedNorm, 3 MTP heads를 사용하고 6개 domain별 online-RL expert를 on-policy distillation으로 병합한 full-reasoning 분기
- yandex/AliceAI-T5-35B-A0.6B 및 AliceAI-T5 동일 base checkpoint의 단순 크기·양자화·포맷·경미한 fine-tune/adapter 파생본. 34.35B unique parameter의 encoder-decoder sparse MoE, layer당 512 experts 중 top-8 routing, RoPE+YaRN 128K context를 사용하는 text-to-text base 계열
- CohereLabs/North-Small-Translate-1.0 및 North Translate 1.0 동일 architecture의 단순 정밀도·양자화·포맷·경미한 번역 fine-tune 파생본. 218B total/25B active, 128 experts 중 top-8 + shared experts, 4096 sliding-window/global non-positional attention 3:1 혼합과 번역 전용 post-training을 사용하는 multilingual translation 계열. 기존 North-Micro-Vision-Instruct와는 목적·규모·모달리티가 달라 별도 분기로 판정

### 2026-09-13
- nasa-ibm-ai4science/NASA-IBM-Lunar-Foundation-Model 및 NASA-IBM Lunar Foundation Model 동일 backbone의 단순 LoRA·task-head·양자화·포맷·경미한 파생본. ViT-B encoder-decoder에 11개 lunar remote-sensing modality의 modality-wise tokenization, acquisition-geometry context token, NAC/WAC 100× mixed-resolution pretraining과 FlexiViT를 결합한 달 원격탐사 multimodal foundation 계열

### 2026-09-14
- internlm/Atria-Dawn-Preview 및 Atria Dawn Preview FP8·양자화·포맷·경미한 직접 파생본. GLM-5.2 744B MoE foundation 기반이지만 연구·엔지니어링 환경에서 problem analysis→tool use→code/experiment execution→result analysis→failure recovery를 반복하는 end-to-end agent loop와 256K context, Codex/Claude Code/API 연동을 핵심 목적으로 한 별도 agentic post-trained 계열로 판정. base architecture 자체가 새롭다는 의미는 아님
- oruk/orukeet 및 동일 r3 checkpoint의 NeMo·ONNX INT8·native Q8/F16·transcribe.cpp GGUF 포맷/양자화 파생본. NVIDIA Parakeet TDT 0.6B v3 기반이지만 encoder temporal depthwise filter 24,576개 중 12,288개를 fitted/frozen Gabor kernel으로 구조적으로 치환하고 multilingual·multi-accent adaptation을 결합해 단순 fine-tune보다 architecture/학습 방법 변화가 큰 별도 ASR 계열로 판정
### 2026-09-16
- TaichuAI/ZDTaichu5.0-9B 및 ZDTaichu5.0 동일 backbone의 단순 크기·양자화·포맷·경미한 fine-tune 파생본. Qwen3.5-9B + C-RADIOv4-H에 Entropy-Gated Adaptive Recurrent Reasoning을 결합하고 text/image/video, 공간·3D·embodied reasoning, tool use를 통합한 multimodal agent/embodied 계열
- Accio-Lab/occamy-1.0 및 Occamy 1.0 직접 GGUF/NVFP4·양자화·포맷·경미한 파생본. Qwen3.6-35B-A3B architecture는 유지하지만 full-parameter SFT + HDPO, Marathon/Sprint expert merge, Single-Rollout Asynchronous Optimization(SAO)과 장시간 stateful co-work/tool-use 학습으로 agent 학습 방법·근본 목적이 크게 달라 별도 post-trained 계열로 판정
- knowledgator/gliformer-large-v1 및 GLiFormer v1 동일 architecture의 단순 크기·양자화·포맷·경미한 task-head 파생본. 575.6M DeBERTa 기반 layout-aware shared encoder에 inference-time label/schema 조건과 NER·classification·joint relation·nested structured extraction·embedding heads를 통합한 generalist information-extraction encoder 계열

### 2026-09-17
- XingChen-AGI/Xing4.0-29B-A4B 및 Xing4.0-29B-A4B 동일 checkpoint의 FP8·GGUF·양자화·포맷·경미한 fine-tune 파생본. 개발사 카드 기준 29B total/4B active MoE에 mHC + MLA + MTP, 64 routed experts 중 token당 4개 활성 + shared expert, 256K native context(512K 확장 가능)를 결합한 coding·reasoning·agent 계열
- zeroweight-ai/ZeroTTS 및 동일 ZeroTTS weights의 ONNX·정밀도·포맷·경미한 파생본. 202M Vietnamese streaming TTS로 MOSS-Audio-Tokenizer-Nano decoder, speaker-latent conditioning, ONNX Runtime 기반 CPU real-time generation을 핵심으로 하며 공개 repository에는 새 speaker latent를 만드는 voice encoder가 포함되지 않음

### 2026-09-19
- Edge0/Edge0-35B-A3B-preview 및 Edge0 35B A3B preview 동일 base+Recover-LoRA+prerouter checkpoint의 단순 복제·정밀도·포맷·경미한 adapter 파생본. Qwen3.6-35B-A3B 기반이지만 trained prerouter로 다음 expert routing을 예측하고 SSD expert offload와 Recover-LoRA distillation을 결합해 active memory를 전체 parameter 크기와 분리하는 edge-serving 계열로 별도 판정
- Cactus-Compute/needle3 및 Needle 3 동일 checkpoint의 단순 layer-slice·CQ2/CQ4·포맷·LoRA 병합 파생본. 기존 needle·needle2와 달리 Monarch Hadamard MLP, causal-conv GQA, engram n-gram memory, multi-lane hyper-connections, 2~20 layer deployable ladder training을 도입해 명백한 차세대 architecture로 별도 판정
- stable-ai/LimiX-2 및 LimiX-2 400M 동일 checkpoint의 단순 포맷·경미한 fine-tune 파생본. CMN(Contextual Mechanism Network)+CCMM으로 target-centric 예측에서 context-dependent joint mechanism modeling으로 전환하고 SCM synthetic pretraining을 사용하는 structured-data foundation 계열
- jinaai/jina-ocr-v1 및 동일 checkpoint의 단순 양자화·포맷·경미한 OCR fine-tune 파생본. DeepSeek-OCR backbone에 재귀 공유 K=3 FastMTP speculative decoding head와 dense verifiable-reward post-training을 결합한 OCR/document-intelligence 계열
- netease-youdao/Confucius4-R2T2 및 R2T2 동일 checkpoint의 단순 양자화·포맷·경미한 fine-tune 파생본. 기존 Confucius4-TTS와 달리 Qwen3-ASR 기반 ASR이며 stable-prefix·forced alignment·token-level segmentation과 Longest Stable Prefix 학습으로 append-only true streaming transcription을 구현한 별도 ASR 계열

### 2026-09-20
- convaiinnovations/laya 및 Laya English·multilingual·typed-decisions checkpoint 계열의 단순 양자화·포맷·경미한 task fine-tune 파생본. ModernBERT/mmBERT 기반 비생성 typed-decision 구조와 option-marker decision head, RLCD proper-scoring calibration 학습을 결합한 routing·guardrail·scoring 계열
- m-a-p/SheetSage2 및 동일 MERT-v2-FullSong 기반 checkpoint의 단순 adapter·양자화·포맷·경미한 파생본. audio를 melody·chords·beats·key·structure의 editable ABC/MIDI/annotation으로 변환하는 music transcription 계열로, 기존 YuE2 generation 계열과 근본 목적·출력이 달라 별도 판정
- XGENlabs/XGEN-JING의 현재 공개 JING-Flash-v1 bidirectional checkpoint 및 동일 weights의 단순 양자화·포맷·가속 파생본. MiniMax-H3 기반이지만 action·reference image·observation history를 조건으로 first-person video+audio를 생성하는 interactive experience/world-model 목적과 행동 입력 modality가 추가되어 별도 post-trained 계열로 판정. 향후 causal model은 실제 구조 공개 후 재판정
- Linkup-Platform/linkup-sparseup-embed-v1 및 동일 SPARSEUP checkpoint의 단순 양자화·포맷·경미한 fine-tune 파생본. LateOn lineage를 쓰지만 MLM expansion→logit shift→position top-k→max-pool→vocab folding의 learned vocabulary-sparse representation으로 retrieval 출력 구조와 index 방식이 달라 기존 mDenseOn·mLateOn과 별도 sparse-retrieval 계열로 판정
- facebook/VGGT-Omega 계열(VGGT-Omega-1B-512·1B-416-Reproduction·1B-256-Text-Alignment 포함)의 단순 정밀도·포맷·경미한 fine-tune 파생본. single dense prediction head, register aggregation/register attention, dynamic-scene·self-supervised scaling을 도입한 feed-forward 3D reconstruction 계열

### 2026-09-21
- Qwen/Qwen-Image-2.1 및 Qwen-Image-2.1 동일 weights의 단순 quantization·GGUF/FP8/NVFP4·포맷·LoRA·가속 파생본. 기존 Qwen-Image-Flash와 달리 7B 32-layer single-stream DiT, mixed-granularity attention, prefix KV cache reuse, Qwen3-VL 8B condition encoder, native RGBA VAE, unified generation/editing을 도입한 차세대 이미지 계열
- yandex/AliceAI-Foundation-80B-A3B-Base 및 동일 Foundation 80B backbone의 단순 양자화·포맷·경미한 fine-tune/adapter 파생본. 기존 AliceAI-T5와 달리 80B total/3B active decoder-only foundation model을 from scratch로 학습하고 KDA/Gated Attention hybrid + 512-expert MoE + MTP를 사용하는 별도 foundation 계열
- Mapika/decider-2b 및 decider v10 2B 동일 checkpoint의 단순 양자화·포맷·경미한 task fine-tune 파생본. Qwen3.5-2B backbone은 유지하지만 token generation을 제거한 typed one-pass probability decision interface와 proper-scoring supervised training, browser/game outcome 기반 calibration-aware RL로 생성 방식·Agent decision 목적이 크게 달라 별도 post-trained decision 계열로 판정
- cua-ai/cua-s1-forms 및 동일 checkpoint의 단순 양자화·포맷·경미한 파생본. 706,048-parameter byte-level dual 2-layer Transformer + Jev-like option-attention 구조로 GUI form fill/check/click/skip를 한 번에 scoring하는 초소형 computer-use decision 계열
- C-Tianyu/NanoJev 및 unified-games-v1 동일 checkpoint의 단순 양자화·포맷·경미한 파생본. Qwen3-0.6B backbone에 EOS representation + attention Choice head를 추가해 output-token decoding 없이 action candidate probability distribution을 반환하고 Maze/Snake/ViZDoom/Predict Position의 mixed-task decision 학습을 수행하는 별도 Agent decision 계열

### 2026-09-22
- XiaomiMiMo/MiMo-V2.6-Flash-RL을 대표로 하는 MiMo-V2.6 계열(Flash-RL·Pro-RL·공개 Distill variant 포함)의 단순 크기·양자화·GGUF/FP8·포맷·distillation 파생본. native text/image/video/audio, 1M context, mixed-domain asynchronous GRPO, Groupwise Reward Synthesis/Advantage Redistribution, MOPD2와 agent/tool serving을 결합한 omnimodal agent 계열
- inclusionAI/Realtime-Venus 계열(Realtime-Venus-Omni·Realtime-Venus-Audio 및 직접 양자화·포맷·경미한 파생본). MiniCPM-o 4.5 / Omni-Flow 기반이지만 proactive full-duplex AV interaction, interruption handling, 동일 causal timeline의 비동기 `<delegate>` tool delegation, training-free long-video memory를 통합해 interaction·agent/tool 구조가 크게 달라 별도 계열로 판정
- SupraLabs/Supra2-IMG 및 동일 checkpoint의 단순 양자화·포맷·경미한 image fine-tune 파생본. 기존 SupraLabs/Supra2-100M text 계열과 달리 from-scratch 104.1M DiT + frozen Flan-T5-Base + SD-VAE 기반 256×256 text-to-image 모델로 modality·architecture·생성 방식·근본 목적이 모두 달라 별도 계열로 판정

### 2026-09-23
- inclusionAI/Ming-Image-0.1-Design 및 동일 Design checkpoint의 단순 양자화·포맷·경미한 image fine-tune 파생본. 6B text-to-image 디자인 모델로 UI·인포그래픽·포스터·text-rich visual composition과 native RGBA 투명 배경 생성을 핵심으로 하는 Ming-Image 0.1 Design 계열
- radar-generalist/RADAR 및 RADAR/RADAR+ 동일 연구 계열의 단순 checkpoint 복제·포맷·경미한 fine-tune 파생본. 40만+ contrast-enhanced abdominal CT와 1,500만 anatomy-aware image-text pairs를 임상 보고서에서 학습한 abdominal CT generalist vision-language 계열이며 CC BY-NC-SA 4.0 연구 전용 모델

### 2026-09-24
- nvidia/Nemotron-3-Diarization 및 동일 checkpoint의 단순 양자화·포맷·경미한 fine-tune 파생본. 약 99.2M의 31-layer Transformer encoder에 AOSC + FIFO streaming cache를 결합해 최대 8화자의 streaming/offline speaker diarization을 수행하는 계열. 기존 Nemotron-3.5-ASR-Streaming·Nemotron-3-Embed와 목적·출력 구조가 달라 별도 계열로 판정
- paradigma-inc/limite-1b-violetto를 대표로 하는 Limite 1B 계열(base·base-soup·Violetto 포함)의 단순 양자화·포맷·경미한 fine-tune 파생본. 1B dense autoregressive Transformer를 300B 미만 curated tokens로 from scratch pretrain하고 SFT+RL로 competition-level mathematics에 특화한 131K-context reasoning 계열
- vamboai/morena-1.5b-base를 대표로 하는 MORENA 계열(1.5B base/instruct·0.5B mini/mini-instruct·0.2B nano 및 직접 pruning/distillation·양자화·포맷·경미한 파생본). 12개 Latin-script African languages 중심으로 from scratch 학습한 1.485B multilingual foundation 계열

### 2026-09-25
- black-forest-labs/flux-3-action-base 및 FLUX 3 Action 동일 world-action backbone의 SO-101·DROID 공식 policy, 단순 action-head 교체·양자화·포맷·경미한 embodiment fine-tune 파생본. 7B base가 camera frame·robot state·text instruction을 받아 다음 action chunk와 다음 video frame을 공동 denoise하는 world-action 계열
- Contrastive-LM/CLM-v0.1-8B 및 동일 Qwen3-8B frozen encoder + state/action projection-head 구조의 단순 task-head fine-tune·양자화·포맷 파생본. bidirectional InfoNCE로 state/action을 분리 임베딩하고 후보를 생성 없이 ranking하는 Agent decision/verifier 계열
- apple/LensVLM-9B 및 동일 LensVLM checkpoint의 단순 양자화·GGUF/MLX·포맷·경미한 document fine-tune 파생본. 압축 문서 이미지를 먼저 스캔하고 질문 관련 페이지만 learned tool로 원해상도 선택 확장하는 selective-context-expansion Document VLM 계열
- Edge0/Audio8-ASR-Infinite 및 동일 checkpoint의 단순 양자화·포맷·경미한 streaming fine-tune 파생본. 기존 Audio8-ASR-0.1B와 달리 Voxtral Realtime 4B causal audio tower + Qwen2.5-3B decoder, DSM-style streaming, selectable audio clock, rolling KV cache, exact RoPE rebasing, semantic VAD를 결합해 장시간 native streaming을 목적으로 하므로 별도 Audio8 ASR 계열로 판정
- netease-youdao/Confucius4-T3PO 및 동일 T3PO checkpoint의 단순 양자화·포맷·경미한 translation fine-tune 파생본. 기존 Confucius4-TTS·R2T2와 달리 Qwen2.5-14B 기반 text-to-text simultaneous translation에서 READ/WRITE 정책, interleaved history/KV reuse, Pareto-aware RL을 사용하므로 별도 streaming translation 계열로 판정

### 2026-09-26
- AlexWortega/openjev 및 openjev 동일 계열의 단순 크기·양자화·포맷·경미한 파생본. Qwen3.5 기반 cross-encoder sequence classification으로 contradiction·entailment·neutral 확률을 반환하는 decision/NLI 계열
- akhilaaa3/Jev-Omni 및 동일 12B checkpoint의 단순 양자화·포맷·경미한 파생본. Gemma 4 12B IT 기반 text·image·audio·video 입력의 closed-set multimodal decision 계열
- Viggle/Meridian 및 Meridian teacher/turbo LoRA와 동일 geometry-guided novel-view synthesis 계열의 단순 포맷·경미한 파생본
- FrontiersMind/Lumma-fev-0.6b 및 Lumma-Fev 계열(4B·9B 등 단순 크기 변형 포함)의 양자화·포맷·경미한 파생본. prefill-only pointer head로 option probability를 반환하는 typed-decision 계열
- wfzyx/von 및 Von 1.x 계열(von-1.0 rename 포함)의 단순 checkpoint·양자화·포맷·경미한 파생본. ModernBERT 기반 Option-Marker head와 option-order-invariant attention/position 처리를 사용하는 decision 계열

### 2026-10-03
- PSRben/VisionHOPE 및 VisionHOPE-T/S/B의 분류·COCO·ADE20K 공식 checkpoint와 단순 크기·task-head·양자화·포맷·경미한 파생본. self-referential nested learning의 5개 결합 기억, soft injection cap·spectral clamp 안정화, 행·열 정렬 4방향 scan을 핵심으로 하는 self-modifying visual backbone 계열
- Cloudflare/clef 및 Clef-flash와 동일 Clef 계열의 단순 크기·양자화·포맷·경미한 task fine-tune 파생본. Qwen 기반이지만 prefill-only joint schema head, option-specific evidence routing·cross-field attention, Brier calibration·RLCD 학습으로 생성 방식·출력 구조·학습 목적이 크게 달라 별도 typed-decision 계열로 판정
- nvidia/Kumo-Tabular 및 Kumo Tabular Small/Medium/Large의 classification·regression checkpoint와 단순 양자화·포맷·경미한 파생본. 합성 SCM 표 사전학습, Fourier cell embedding, interleaved row/column attention, dataset-wise ICL·Test-GQA·999-quantile regression을 결합한 별도 tabular foundation 계열
- NaiveAI/Naive-N0.5-Flash 및 동일 계열의 FP8·GGUF·단순 양자화·포맷·경미한 파생본. MiMo-V2.5 base에서 global attention을 GQA4 기반 lightweight DSA로 교체한 39 SWA+9 DSA stack과 3.25T-token 추가 학습, native 1M context를 도입해 architecture·핵심 적응 학습 변화가 큰 별도 coding·AI R&D 계열로 판정
- IQuestLab/IQuest-Q1 및 동일 IQuest-Q1 checkpoint의 단순 양자화·포맷·경미한 coding fine-tune 파생본. 320B total/약 15B active, 88-layer 3 SWA+1 FA hybrid attention, 256/8 MoE, 512K context와 recursive MTP를 사용하는 text-only agentic coding 계열. 최초 공개일·상세 사전학습 계보는 조사 시 미확인

### 2026-10-04
- Aleph-Alpha/Kolibri-1 및 Kolibri-1-BF16·FP8·GGUF 등 동일 Kolibri 1 계열의 단순 정밀도·크기·양자화·포맷·경미한 fine-tune 파생본. 78B total/3.46B active, 50-layer SWA:GQA 4:1 MoE, Exact Quantile Balancing 및 독일어·영어 중심 20T-token 사전학습을 갖춘 별도 foundation 계열. native 학습 문맥 262,144 tokens, 1,048,576까지 개발사 검증
- well9472/Nanosaur2-670M 및 동일 Nanosaur2 checkpoint의 단순 크기·LoRA·양자화·포맷·경미한 illustration fine-tune 파생본. 670M DiT + frozen Gemma-3-270M + 129M DINOv2 semantic VAE, SPRINT sparse middle blocks·x-prediction/v-loss·path-drop guidance와 별도 illustration base training을 결합한 이미지 생성 연구 계열

### 2026-10-05
- Cactus-Compute/whistle 및 동일 Whistle checkpoint의 단순 decoder-depth·양자화·포맷·플랫폼 포팅·경미한 음성 fine-tune 파생본. 기존 Needle3와 런타임·block을 공유하지만 log-mel/convolutional stem, 8-layer 비인과 audio encoder와 각 decoder layer의 gated cross-attention을 도입해 modality·입력 경로가 달라진 별도 on-device ASR 계열. encoder는 항상 8층이며 decoder는 2~8층 선택
- shhivv/taiga-s1 및 동일 Taiga-S1 checkpoint의 단순 양자화·포맷·경미한 CAD task fine-tune 파생본. from-scratch 1,228,163-parameter typed-state/goal Transformer와 candidate-action scoring, modular done-head·coupled ordinals·randomized positions, supervised learning + DAgger를 결합한 FreeCAD PartDesign 행동 선택 계열
- perplexity-ai/pplx-embed-v2-context-9b-preview 및 동일 v2 contextual-retrieval checkpoint의 단순 크기·embedding 차원·양자화·포맷·경미한 fine-tune 파생본. 내부 ColBERT retrieval model에서 출발해 context-compression teacher의 token relevance를 chunk soft target으로 집계하고 document InfoNCE + forward-KL chunk distillation, contextual pooling·projection, Matryoshka·QAT를 결합한 별도 contextual-embedding 계열. 기존 pplx-pii-masking과 목적·출력·학습법이 다르며 Preview와 후속 embedding의 호환성을 가정하지 않음

### 2026-10-06
- nvidia/PixelUMM 및 S8-F22-R05·S8-F18-R01 등 동일 PixelUMM 계열의 단순 checkpoint·양자화·포맷·경미한 fine-tune 파생본. Qwen3-8B 백본에서 출발하지만 raw-pixel image patch/video tubelet, shared-attention Mixture-of-Transformers와 task별 expert, autoregressive text + pixel-space flow matching·clean-pixel prediction을 결합하고 별도 사전학습 vision encoder·VAE 없이 이미지·비디오 이해와 생성을 통합해 구조·모달리티·학습 목적 변화가 큰 별도 멀티모달 계열로 판정. 전체 15,199,672,064 parameters이며 가중치는 NVIDIA 비상업 연구·평가용
- Linzhan/UniMate 및 v1_preview·v2·v3·cross-attention variant·Mixamo/Truebones 전용 checkpoint와 동일 계열의 단순 크기·양자화·포맷·경미한 파생본. graph-aware attention bias, spectral RoPE, rest-pose topology conditioning과 별도 flow-matching motion denoiser를 결합해 텍스트·다양한 skeleton에서 관절 움직임을 생성하는 skeletal-animation 계열. 대표 v3 denoiser 74.1M, frozen FLAN-T5-base 별도. 가중치 CC BY-NC 4.0; 제작자가 Truebones 학습 자산의 provenance 불확실성을 고지

### 2026-10-07
- google/embeddinggemma-2 및 동일 EmbeddingGemma 2 계열의 단순 encoder 생략·차원 축소·크기·양자화·GGUF/MLX·포맷·경미한 파생본. Gemma 4 계보를 공유하지만 전층 양방향 encoder, mean pooling·embedding projection, cross-modal alignment와 MRL을 결합해 text/code/image/video/audio를 공통 검색 벡터 공간으로 표현하는 별도 멀티모달 임베딩 계열. 공식 740M, HF tensor 집계 744,371,512; Apache-2.0
- FrancisRing/Prism 및 Prism-preview-alpha·preview-beta와 동일 계열의 단순 checkpoint·해상도·양자화·포맷·경미한 파생본. MOVA DiT에서 video self-attention을 영상 변화·audio-to-video coupling 기반 dynamic block-shape와 hybrid top-k/top-p sparse attention으로 교체하고 native 2K joint video-audio 학습을 수행해 구조·학습 변화가 큰 별도 영상·음성 생성 연구 계열로 판정. 전체 parameter 수 미확인; 공개 Prism MIT, MOVA 등 구성요소 원래 조건 유지
- canberkkkkkk/ema-lightning 및 canberkkkkkk/ema-tts를 포함하는 EMA 음향 모델 계열의 단순 크기·DMD2 가속·양자화·포맷·경미한 파생본. 글자 단위 text encoder·duration predictor·windowed aligner·flow-matching DiT와 vocoder를 결합한 터키어 단일 화자 TTS 계열. Lightning은 자체 5.6M teacher의 4-step student + 3M vocoder; 이전 65M EMA-TTS의 frozen VoxCPM2 codec 재사용과 acoustic model 학습을 구분하며 65M에서 직접 증류했다고 단정하지 않음. 코드·가중치 Apache-2.0

### 2026-10-08
- kandinskylab/Kandinsky-6.0-Pro-5s-Diffusers를 대표로 하는 Kandinsky 6.0 Video 계열(Pro·Lite·pretrain·post-trained·distill·원래 배포·Diffusers 및 단순 크기·양자화·포맷·경미한 파생본). Kandinsky 5.0 pretrained video stream에 새 audio stream과 block별 bidirectional cross-attention을 연결하고 audio pretraining 후 paired audio-video joint training을 수행한 별도 동기화 영상·음성 생성 계열. 기존 KVAE-Audio tokenizer와 구분하며 core Pro 29B/Lite 3B; 코드·checkpoint MIT, HF 대표 배포 gated:auto
- LiquidAI/d1-omni-600M 및 동일 omni checkpoint의 단순 양자화·GGUF·포맷·경미한 task fine-tune 파생본. 기존 LFM2.5-Encoder-350M의 양방향 trunk에 SigLIP2 vision encoder·FastConformer audio encoder·adapter·decision head를 통합하고 단계별 modality 학습 및 full-model fine-tuning을 수행해 입력 구조·모달리티가 크게 바뀐 별도 multimodal decision 분기로 판정. 587,161,089 parameters; 이미지 또는 음성 중 하나를 text와 함께 사용하며 16,384 combined positions, image text 896 tokens, English-trained audio 30초 제한. LFM Open License v1.0의 매출 기준 상업 이용 제한 적용. d1-3B는 오늘 별도 신규 소개·등록하지 않음

### 2026-10-09
- perplexity-ai/pplx-embed-v2-late-0.6b 및 pplx-embed-v2-late-9b를 묶은 멀티모달 late-interaction 분기와 동일 계열의 단순 크기·양자화·포맷·경미한 fine-tune 파생본. 기존 pplx-embed-v2-context-9b-preview의 chunk당 단일 2,048D 벡터·cosine 검색에서 token별 128D·MaxSim 검색으로 출력·scoring이 바뀌고, 직접 이미지/시각 문서 검색과 내부 18B teacher의 token-level LEAF 표현 증류를 도입한 주요 확장 분기로 판정. 0.6B·9B는 임베딩 공간을 공유하며 같은 한 계열로 계산; 기존 context preview 인덱스와 호환성을 가정하지 않음. HF API 대표 tensor 집계 594,321,600·8,392,695,024(별도 projection 제외; 0.6B는 projection 포함 594,452,672); 카드 MIT, 별도 LICENSE 파일 미확인. pplx-decider-v1/v1.1은 직접 fine-tune으로 보류해 추가하지 않음

### 2026-10-10
- speridlabs/iris-3b 및 동일 Iris-3B backbone의 생성·depth·restoration/upscaler checkpoint와 단순 크기·양자화·포맷·경미한 파생본. 8 dual-stream + 16 single-stream Transformer와 4-block PiT pixel head, frozen Qwen3-VL-4B 조건 encoder, 256→512→1024 rectified-flow 사전학습을 결합한 독립 픽셀 생성 계열. 생성부 HF 2,987,511,888 parameters, frozen encoder 별도; 코드·가중치 Apache-2.0. 논문의 별도 FLUX.2 Klein pixel-conversion 실험과 구분하며 depth·restoration의 latent 대비 우위를 주장하지 않음
- JetBrains/Mellum2.1-12B-A2.5B-Thinking을 대표로 하는 Mellum2/Mellum2.1 계열(Base-Pretrain·Base·Instruct·Thinking·SFT·2.1·직접 GGUF/MLX·양자화·포맷·경미한 파생본 포함). 기존 아카이브에 없던 Mellum2 전체의 첫 소개이며 2.1을 구조가 바뀐 별도 세대로 세지 않음. 약 10.6T-token 별도 사전학습, 12B total/2.5B active, 28-layer 64/8 MoE, GQA·3:1 SWA/full attention·128K context; 2.1은 동일 구조의 coding/agent RL 강화판. Apache-2.0
- tencent/Youtu-Parsing-Omni 및 동일 Omni checkpoint의 단순 크기·양자화·포맷·경미한 parsing fine-tune 파생본. modality stem 뒤의 공유 양방향 Youtu-Omni-Encoder와 encoder 내 audio-video fusion, Youtu-LLM decoder·OmniSchema 출력, SFT·schema-routed RLVR·OSAD를 결합한 별도 omni parsing 계열. HF 5,334,472,192 parameters; Youtu-Parsing 약관의 EU 관련 추가 지역 제한 적용. config의 1M positions를 실제 1M serving 검증으로 해석하지 않음
- neuphonic/neudecide 및 동일 NeuDecide checkpoint의 q4·ONNX graph 분할·단순 크기·양자화·포맷·경미한 파생본. FastConformer와 Needle 초기 구성요소를 쓰되 audio latent와 tool-schema tokens를 tool encoder에 직접 결합하고 전체 공동학습해 중간 전사 없는 speech-to-tool 출력을 구현한 별도 음성 행동 분기. 기존 Whistle→Needle3 transcript cascade와 구분. 28.7M+11.8M+15M=55.5M, Apache-2.0; English-only, 30초/1,536 tool tokens/128 output tokens 제한, calibrated confidence 없음

### 2026-10-12
- vllm-sr/Vela-2.0-0.3B·0.8B·4B·9B를 묶은 Vela 2.0 routing/span 계열과 동일 가중치의 단순 크기·양자화·ONNX/GGUF·포맷·경미한 task fine-tune 파생본. 기존 Vela·Decision 초기 가중치와 mmBERT/Qwen 계보를 사용하되 typed decision에 word-label span readout을 결합하고, hybrid decoder에 router/broad span heads·대상 텍스트 재독해·단계별 동결 학습을 추가한 별도 출력·학습 분기로 판정. 0.3B는 307M 양방향 encoder·8,192 tokens·router head, 큰 모델은 756M/4.2B/7.9B hybrid decoder·16,384 tokens·router/broad heads로 구분. 모델 Apache-2.0; 0.3B tokenizer Gemma 약관과 원천 고지 별도. 0.3B release 선택의 test 결과 고려 고지 유지. 신규 from-scratch foundation 백본을 뜻하지 않으며 별도 d3/Decision 3.0은 오늘 보류해 등록하지 않음


### 2026-10-13
- openbmb/MiniCPM-V-4.7-35B-A3B 및 동일 V4.7 계열의 단순 크기·FP8/INT4/AWQ/GPTQ/GGUF·양자화·포맷·경미한 fine-tune 파생본과 DSpark 보조 배포. 기존 MiniCPM-o 4.5의 Qwen3-8B 기반 omni 구성과 달리 Qwen3.6 MoE·SigLIP2 및 intra-ViT early compression을 결합한 시각 이해 분기로 판정. 공식 35B total/3B active, Apache-2.0. 4x/16x 옵션 자체는 V4.6에도 있어 그것만으로 신규 판정하지 않으며 LES 실행 최적화·양자화본을 별도 계열로 세지 않음. V4.7의 음성 생성·full-duplex 지원을 가정하지 않음
- lightonai/LightOnOCR-3-4B·0.8B·1B를 묶은 LightOnOCR-3 계열 및 동일 가중치의 단순 크기·양자화·포맷·경미한 OCR fine-tune 파생본. 4B/0.8B는 Qwen3.5 VLM 구조를 채택하고 all-region labeled grounding·그림 설명·chart-to-table 출력, grounding/OCR multitask SFT·영역 위치/분류와 문서 검증 RLVR을 결합해 기존 LightOnOCR-2 대비 주요 출력·학습 확장으로 판정. 1B는 이전 구조를 유지하며 별도 신규 수로 세지 않음. 이전 세대의 image bbox·RLVR 존재를 인정. Apache-2.0; 명칭 4B/0.8B와 HF 반올림 5B/0.9B를 구분하고 정확한 총수는 미확인

### 2026-10-14
- fishaudio/drama-3 및 동일 Drama 3 계열의 단순 크기·양자화·포맷·경미한 음성 fine-tune 파생본. Qwen3.5 MoE 초기화에 시퀀스 전역 causal codebook-MTP decoder·부분 codebook fusion과 사람 선호 reward 학습을 결합한 별도 음성 생성·수정 분기. 공식 35B/약 3B active; Fish Audio Community License v1.0의 매출·Hosted Service 제한 적용. HF Research license tag와 실제 LICENSE 불일치를 보고서에 기록
- AxiomicLabs/GPT-X3-150M 및 동일 GPT-X3 계열의 단순 크기·양자화·ONNX/GGUF·포맷·경미한 fine-tune 파생본. 기존 GPT-X2.5의 30층 XGQA/XSA에서 18 GDN2+6 gated GQA hybrid와 TST→next-token 학습으로 바뀐 별도 세대. 공식 149,400,930 parameters, 카드 Apache-2.0. 학습 설명 2,048 tokens와 config 8,192 positions를 구분하며 8K 품질 검증을 가정하지 않음


### 2026-10-15
- datalab-to/indra-ocr 및 Indra OCR의 v1/v2/v3·수식 옵션·단순 크기·INT8·ONNX/포맷·경미한 fine-tune 파생본. 전용 줄 탐지·CTC 줄 인식·읽기 순서/레이아웃과 선택적 script routing·방향 교정·수식 attention decoder를 결합한 CPU 문서 인식 계열의 첫 소개. 주 rec.onnx 약 1M이며 전체 파이프라인 parameter 합계·학습 초기화 계보는 미확인; 모든 구성요소의 from-scratch 학습을 주장하지 않음. 코드 Apache-2.0, 가중치 modified OpenRAIL-M의 자금/매출·경쟁 이용 제한; 약관 원문 미열람 한계 기록. 한국어 Hangul 스캔 OCR은 미지원이며 디지털 PDF 텍스트 레이어 읽기와 구분. 근거: [2026-10-15 보고서](2026/10/2026-10-15.md)


### 2026-10-16
- meta-models/Muse-Spark-Open-816B-A42B 및 동일 Spark Open checkpoint의 단순 크기·NVFP4/FP8/GGUF·양자화·포맷·경미한 fine-tune 파생본과 DSpark 보조 배포. 기존 Muse-Glimmer-30B가 Spark에서 증류한 학생이라는 계보를 인정하되, 52층 dense·text/image 학생과 달리 62층 256-expert/top-8 MoE, audio/video 입력과 1M context를 갖춘 대형 teacher의 첫 open-weight 공개로 구조·모달리티 차이에 따라 별도 소개. 공식 816B total/42B active; HF tensor 집계 822,036,529,664. 독립 from-scratch 계보나 새로운 Spark API 세대를 뜻하지 않음. Muse Model License의 표시·Usage Policy·MaaS 조건 적용, HF manual gate. 근거: [2026-10-16 보고서](2026/10/2026-10-16.md)
- stepfun-ai/Step-5-Preview 및 Step-5-Preview-BF16 등 동일 Step 5 Preview 계열의 단순 크기·FP8/BF16/GGUF·양자화·포맷·경미한 fine-tune 파생본. Step 계열 첫 소개이며 92층 352-expert/top-8 MoE, Gated SWA + KV-group별 Sparse GQA·8-token block 압축, 멀티모달 1M context 및 compaction-aware agentic RL을 확인. 3:1 attention 비율 자체는 Step 3.5에도 있으므로 신규성 단독 근거로 삼지 않음. 공식 600B total/27B active; HF tensor 집계 604,339,504,832. StepFun Model License 1.0이며 Apache-2.0 아님; self-hosted 공유 1M 문맥과 API 64K output 한도를 구분. 근거: [2026-10-16 보고서](2026/10/2026-10-16.md)
- nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16를 대표로 하는 Super VL 분기 및 동일 계열의 BF16/NVFP4·양자화·포맷·경미한 fine-tune 파생본, 직접 Star Elastic 압축·QAD 파생인 Bolt-74B-A9B BF16/24GB/GGUF와 LiLiCorr 보조 배포. 기존 text-only Nemotron 3.5 Lightning과 달리 Nemotron 3 Super Base에 C-RADIO vision encoder·connector, 시각/언어 공동 SFT, vision/video teacher의 multi-teacher on-policy distillation을 결합해 구조·모달리티가 바뀐 주요 멀티모달 분기로 판정. 공식 120B total/12B active, HF 반올림 124B; 정확한 전체 tensor 수 미확인. OpenMDW-1.1. Bolt 74B는 별도 신규 수로 세지 않으며 향후 Bolt E4B의 계보까지 이번에 판정하지 않음. 근거: [2026-10-16 보고서](2026/10/2026-10-16.md)
- dmis-lab/UltraBERT-150M을 대표로 하는 UltraBERT 계열(380M·UltraBERT-Embed-150M 및 동일 backbone의 단순 크기·task-head·양자화·포맷·경미한 파생본 포함). 본 연구의 1.3B encoder teacher를 사용하며 5%/50% masking의 4:1 혼합·별도 MLM head·low-mask에만 KL distillation을 결합한 별도 영어 encoder 계열의 첫 소개. ModernBERT 유사 설계·SmolLM2 tokenizer 재사용과 해당 가중치 직접 fine-tune을 구분. 대표 24층·32,768 tokens; 제품명 150M, 논문 152M은 LM head 제외이며 전체 checkpoint 정수 총수 미확인. 카드·공식 발표 Apache-2.0; 검색용 Embed와 task fine-tuning용 base를 구분. 근거: [2026-10-16 보고서](2026/10/2026-10-16.md)


### 2026-10-17
- reflection/Beam-1.0-501B-A23B 및 동일 Beam 1.0 계열의 BF16·FP8·NVFP4·GGUF·단순 크기·양자화·포맷·경미한 fine-tune 파생본과 DFlash2 보조 배포. 23.8T-token 별도 사전학습, 52층(3 dense+49 MoE)·256 experts·gated GQA/SWA, 1M context와 비동기 RL·MOPD를 결합한 신규 text-only MoE 계열의 첫 소개. 공식 501.3B total/23.4B active, Apache-2.0. 초기 발표 10/5와 가중치 공개 10/16을 구분하며 한국어·멀티모달 입력을 보증하지 않음. 근거: [2026-10-17 보고서](2026/10/2026-10-17.md)
- OpenMOSS-Team/MOSS-Image-Base와 MOSS-Image-SFT를 묶은 MOSS-Image 계열 및 같은 생성 백본의 단순 SFT·LoRA·크기·양자화·포맷·경미한 파생본. 42층·hidden 3072·24-head의 약 5B 생성 DiT와 flow-matching, 장문·JSON layout 조건을 갖춘 별도 이미지 생성 분기. Qwen3.5-9B text encoder·FLUX.2-klein-4B 계열 VAE 재사용을 명시하며 전체 파이프라인을 5B 또는 전 구성요소 from-scratch로 부르지 않음. DiT 초기 가중치·전체 학습량 미확인; 카드 가중치 및 standalone 코드 Apache-2.0, 외부 자산 조건 유지. 공개 기록 10/16, layout 실험 기능. 근거: [2026-10-17 보고서](2026/10/2026-10-17.md)
- mistralai/Timestral-209M 및 Timestral-5M·28M·123M을 포함한 Timestral 계열의 단순 크기·양자화·포맷·경미한 task fine-tune 파생본. 분리 forecast token의 DHF, target·과거/미래 공변량 역할별 attention, 합성 사전학습→실제/합성 후속학습과 21-quantile pinball loss를 결합한 신규 시계열 기반 계열. 대표 209M, 24층·embedding 768·32시점 patch, 과거 32,768시점/단일 forward 1,024시점. 가중치 Modified MIT의 직전 월 글로벌 연결 매출 USD 20M 초과 제한, 코드 Apache-2.0. 공개 10/15; 긴 horizon의 중앙값 재입력과 오차 누적을 구분. 근거: [2026-10-17 보고서](2026/10/2026-10-17.md)


### 2026-10-18
- nvidia/NVIDIA-Nemotron-Labs-Dory1.0-4B-BF16를 대표로 하는 Dory1.0 계열과 동일 가중치의 MXFP8·NVFP4·GGUF·단순 크기·양자화·포맷·경미한 fine-tune 파생본. nGPT의 입력 8·공유 recurrent 20·출력 8 attention+MLP 블록, 반복 입력 재주입·SWA/full attention·선택적 last-loop KV cache를 사용한 별도 latent-recurrent 계열. config는 attention/MLP를 분리해 16/40/16, 총 72로 셈. 공식 6T-token 사전학습(처음 약 4.5T native NVFP4, 이후 BF16)·300B context extension·SFT·GRPO; HF tensor 집계 3,975,229,440, OpenMDW-1.1. 256K·영어 text-only이며 일반 안정판 지원을 가정하지 않음: 조사 시 vLLM 지원 PR open, llama.cpp 지원 PR draft. 카드 release 10/16, 관찰 10/18. 근거: [2026-10-18 보고서](2026/10/2026-10-18.md)
- amazon/ALoDLM-8B·ALoDLM-1.7B를 묶은 ALoDLM 계열 및 동일 recurrent/gate checkpoint의 단순 크기·양자화·GGUF·포맷·경미한 fine-tune 파생본. Qwen3 가중치 초기화·5B-token SFT이며 독립 사전학습 계열이 아님을 명시. 8B의 10층 prelude+16층 recurrent core+10층 coda(1.7B는 전체 28층 반복), 최대 깊이 4, persistent latent refinement·learned halting gate·conditional NELBO의 공동 연산 배분 학습과 masked-diffusion 생성을 도입해 주요 구조·생성 방식 변화 예외로 판정. 가중치·Amazon 자체 코드 CC BY-NC 4.0, Qwen 원천 고지와 WeDLM 유래 코드의 EU 관련 지역 조건 유지. 표준 Qwen generate만으로 recurrence가 동작하지 않으며 전용 decoder·exit gate 필요. 가중치 추가 이력 10/2·논문 제출 10/3, 관찰 10/18. 근거: [2026-10-18 보고서](2026/10/2026-10-18.md)


### 2026-10-19
- nineninesix/tyger 및 동일 TYGER controller의 단순 크기·양자화·포맷·경미한 fine-tune 파생본. 동결 Nemotron 3.5 ASR의 사용자/재생 음성 feature와 음량·앱 상태를 결합하는 3-layer·width-768 causal GRU 및 state/hazard/yield/backchannel/endpoint head를 Open Yap 1K에서 별도 from-scratch 학습한 duplex 턴 제어 계열. 전체 651,988,520 중 기존 ASR 637,997,088·새 controller 13,991,432로 구분하며 ASR 전체의 신규 사전학습이나 Gepard TTS의 차세대를 뜻하지 않음. 가중치·설정·문서 OpenMDW-1.1, runtime Apache-2.0. 영어 offline 평가·조기 끼어들기와 누락 한계 기록; HF 생성/업로드 10/12, 관찰 10/19. 근거: [2026-10-19 보고서](2026/10/2026-10-19.md)
- AuroraAI-Research/AuroraIMG-6M 및 동일 AuroraIMG 계열의 단순 크기·양자화·포맷·경미한 fine-tune 파생본. 4-layer text encoder·AdaLN-Zero self/cross-attention U-Net·VAE를 모두 처음부터 학습한 64×64 text-to-image latent flow-matching 계열. CC12M 9,882,283개 학습 pair, VAE 25,000 steps와 text/denoiser 300,000 steps·Muon/AdamW를 확인. 제작자 final_report의 총 6,822,747 parameters(text 1,317,632·denoiser 4,421,064·VAE 1,084,051)이며 config의 6.82M는 반올림. 카드 Apache-2.0, 별도 LICENSE 파일 미확인. 영어·저해상도 교육/연구 후보로 구성·개수·문자 품질 제한; HF 생성 10/11, 최초 대외 발표일 미확인, 관찰 10/19. 근거: [2026-10-19 보고서](2026/10/2026-10-19.md)


### 2026-10-20
- inclusionAI/Ming-3.0-audio-flash 및 Ming-3.0-audio-tiny를 묶은 Ming-3.0-audio 계열과 동일 checkpoint의 단순 크기·양자화·포맷·경미한 fine-tune 파생본. Ling V3 계열 언어 백본에 Whisper 유래 32층 audio encoder·3단 stride-2 convolutional projector와 선택적 audio-tokenizer/reference-voice 조건·aggregator·DiT patch head·waveform decoder의 Talker를 결합한 별도 음성 이해·생성 분기. 기존 Ling text/VL·Realtime-Venus와 구분하며 from-scratch 언어 계열이나 KDA 최초 도입을 뜻하지 않음. Flash 공식 126B total/6.5B active, HF tensor 128,181,010,400; Tiny 9.3B/2.7B는 별도 신규 수로 세지 않음. 현재 MIT, 초기 카드 Apache 표기와 구분. 전체 학습량·단계·최초 대외 공개 시각 미확인; 초기 업로드 9/3·상세 카드 추가 10/19·관찰 10/20. 근거: [2026-10-20 보고서](2026/10/2026-10-20.md)
- xibushu/UniForge3D 및 동일 joint reconstruction/generation 계열의 512/1024 shape·texture·단순 크기·양자화·포맷·경미한 fine-tune 파생본. VGGT-1B·TRELLIS.2 초기화와 LoRA 계보를 명시하되 새 양방향 VGGT↔DiT interaction, anchor-guided 공유 좌표계의 구조/point-map 공동학습, 구조 조건 복원과 voxel별 selected-view routed cross-attention을 결합해 기존 VGGT-Omega 기하 복원과 구분되는 주요 공동 3D 생성 분기로 판정. 전체 파라미터 합계 미공개이며 원천 TRELLIS.2-4B 명칭을 전체 수로 쓰지 않음. 원본 코드 MIT·가중치 카드 CC BY-NC 4.0·VGGT 파생 조건 유지, BRIA RMBG-2.0 등 외부 자산 약관 별도. HF 업로드·코드 Initial release 이력 10/10·논문 10/11·관찰 10/20; public 전환 시각·최소 VRAM 미확인. 근거: [2026-10-20 보고서](2026/10/2026-10-20.md)


### 2026-10-21
- MemTensor/MemT-1.0-Flash 및 MemT-1.0-Nano를 묶은 MemT-1.0 계열과 동일 메모리 구조의 단순 크기·양자화·포맷·경미한 fine-tune 파생본. DeepSeek-V4-Flash·Qwen3.6-35B-A3B 동결 백본을 재사용하며 독립 from-scratch 언어 계열이 아님을 명시. attention 병렬 Local/Hyper Memory Block·GDN-2 토큰 단위 상태 갱신과 메모리 분기의 20B-token CPT+14B-token 후학습을 확인해 주요 구조 변경 예외로 판정. Flash 약 288B total/17B active·메모리 학습 3.61B, Nano 약 36B/3B·451M; 둘을 별도 신규 수로 세지 않음. Flash 가중치 MIT 표기와 원천 조건 유지, 실행 코드 PolyForm Noncommercial 1.0.0, Nano 가중치 조건 독립 확인 미완료. 논문 제출 10/20 KST·관찰 10/21, 최초 가중치 공개일 미확인. 근거: [2026-10-21 보고서](2026/10/2026-10-21.md)
- briaai/Fibo-2.0-dev 및 Fibo-2.0-edit-turbo를 묶은 Fibo 2.0 계열과 동일 생성 backbone의 단순 증류·크기·양자화·포맷·경미한 fine-tune 파생본. 기존 FIBO·Fibo1.5의 SmolLM3/DimFusion/Wan2.2 VAE·DMD 증류와 구분해 Qwen3-VL-4B+Perceiver gist·44블록 single-stream 생성 transformer·5블록 gated cross-attention·FLUX.2 VAE와 context latent 조건을 확인한 주요 세대 변경 예외. 이미지·mask 편집 자체의 최초 도입이라고 주장하지 않음. 카드 약 8B·구현 생성 transformer 8.1B, 전체 pipeline 합계 미확인. HF bria-fibo 태그·본문 CC BY-NC 4.0 비상업 안내·상업 별도 계약, 별도 LICENSE 전체 확인 미완료. diffusers 지원 merge 10/21 00:37 KST·관찰 10/21이며 가중치 최초 공개일과 구분. 근거: [2026-10-21 보고서](2026/10/2026-10-21.md)


### 2026-10-22
- RecursiveSI/flint 및 동일 Flint 계열의 BF16·NVFP4·GGUF·단순 크기·양자화·포맷·경미한 fine-tune 파생본. from-scratch pretraining→mid-training→SFT→RL, 49층(2 dense+47 MoE), 256 routed experts 중 top-6+shared expert, 35 SWA/14 full-attention·QK RMSNorm·learned attention sink를 결합한 text-only coding-agent MoE 계열의 첫 소개. 39.8B total/약 2.5B active(output head 포함), 262,144-token 설정, 카드 Apache-2.0. BF16 SGLang kit의 ≥141GB GPU·전용 parser/kernel 조건과 별도 저정밀 runtime을 구분. HF 생성 10/21 KST·관찰 10/22, 최초 public 전환 시각 미확인. 근거: [2026-10-22 보고서](2026/10/2026-10-22.md)
- KRAFTON/Raon-1-mini-preview 및 동일 Raon-1 mini 계열의 MXFP8·NVFP4·GGUF·MLX·단순 크기·양자화·포맷·경미한 fine-tune 파생본과 DFlash2 보조 배포. 기존 A.X-K2-Raon-Speech·Raon-OpenTTS 음성 계열과 달리 KRAFTON이 처음부터 학습한 text-only 언어 백본이며, 18 RDA+7 Gated MLA·erase/write gate 분리·Raon-mHC 4-stream residual·NoPE를 확인해 별도 계열로 판정. 28.8B total/4.3B active, 128 routed experts 중 top-6+shared, 262,144 tokens. 카드 모델·가중치 Apache-2.0, gated 접근·hosted service 조건 별도. preview·비공개 한국어 내부 평가 한계와 32GB NVFP4 예시의 32K 문맥을 구분. HF 생성 10/21 KST·관찰 10/22, 최초 대외 출시 시각 미확인. 근거: [2026-10-22 보고서](2026/10/2026-10-22.md)


### 2026-10-23
- nvidia/Nemotron-3.5-Parse 및 동일 Parse 3.5 계열의 단순 크기·양자화·GGUF·포맷·경미한 fine-tune 파생본. 기존 Parse 2.0의 ViT-H C-RADIO·별도 보관 auxiliary head와 비교해 C-RADIOv4-SO400M·동적 직사각형 NaViT·10-layer causal visual-prefix mBART·16 query/8 KV GQA 및 가중치 내 one-step MTP와 vLLM plugin 실행 경로를 확인한 주요 세대 변경 예외. 차트·다국어 기능 자체의 최초 도입이나 독립 from-scratch 계열이라는 뜻은 아님. 630,800,496 unique trainable parameters(MTP 포함·공유 embedding 한 번), 모델 OpenMDW-1.1·tokenizer MIT/attribution·외부 의존성 별도. 전체 학습량·초기화 계보·최소 VRAM 미확인. 카드 출시 10/17·관찰 10/23. 근거: [2026-10-23 보고서](2026/10/2026-10-23.md)


### 2026-10-24
- SoMarkAI/OXR-1.0 및 동일 OXR 계열의 단순 크기·양자화·GGUF·포맷·경미한 fine-tune 파생본. 공식 저장소가 핵심 문서 인식 모델의 from-scratch 사전학습과 RSI 후학습을 명시한 신규 계열의 첫 소개. 교체 가능한 layout model과 인식·읽기 순서를 함께 처리하는 OXR를 구분하며 D-FINE·XY-Cut++ 외부 코드 재사용을 인정. 제작자 핵심 1.3B, HF 반올림 2B와 차이 원인·전체 pipeline 규모·학습량 미확인. 코드 OXR custom license의 자금/매출 USD 2M 초과 시 별도 상업 허가·경쟁 hosted API 제한·표시 의무, 가중치 조건은 별도이며 독립 확인 미완료. 최초 공개일 미확인·관찰 10/24; benchmark snapshot 10/5를 출시일로 쓰지 않음. 근거: [2026-10-24 보고서](2026/10/2026-10-24.md)


### 2026-10-25
- tencent/Hy-Nomas 및 동일 생성 backbone의 base·distilled·INT8/FP8·Diffusers·단순 크기·양자화·포맷·cinematic/robotics LoRA·경미한 fine-tune 파생본. 54 dual-stream MMDiT의 segment-causal latent flow generation·카메라 extrinsics cross-attention·지속 KV history를 결합한 별도 상호작용 영상 세계 생성 분기로 판정. 기존 PixelUMM은 수정 decoder, Qwen2.5-VL-7B는 text encoder로 재사용하며 기존 raw-pixel PixelUMM 생성 백본의 단순 미세조정과 구분. 전체 파라미터·DiT 초기화·전체 사전학습 계보 미확인으로 from-scratch를 주장하지 않음. Tencent 공개 부분 Apache-2.0·외부 자산 조건 유지; 기존 PixelUMM 비상업 조건과 수정 decoder 별도 권리 미확인 한계 기록. 24 FPS는 출력 재생률이며 실시간 속도 아님. 최초 출시일 미확인·관찰 10/25. 근거: [2026-10-25 보고서](2026/10/2026-10-25.md)


### 2026-10-26
- hi3d-official/Hi3Dv1.0을 대표로 하는 Sparc3D/Hi3D geometry-refinement 계보 및 같은 구조의 512/1024/1536 설정·단순 크기·양자화·포맷·경미한 fine-tune 파생본. 아카이브에 없던 Sparc3D 구조 분기의 첫 소개이며 Hi3D가 Sparc3D 대비 별도 차세대라는 뜻은 아님. 원래 Sparc3D 논문이 TRELLIS pretrained flow 모델의 새 VAE latent fine-tuning을 명시하므로 가중치 계보를 인정한다. SDF/deformation을 직접 압축하는 Sparconv-VAE·self-pruning decoder·희소 flow sampling·mesh revoxelization 반복 정제 경로로 구분하며, 기존 UniForge3D/VGGT의 단순 직접 파생으로 판정하지 않는다. transformer 각각 약 1.8B, VAE/외부 encoder 포함 정확한 전체 규모와 현재 Hi3D 초기화 계보 미확인. Hi3D 지정 코드·8개 가중치/설정 파일은 Hi3D Open License 1.0의 상업 표시·규모 조건 적용, 외부 자산 원천 조건 유지. geometry-only·절대 scale 비보존·1536³는 96GB H20에서만 검증. 카드 출시 10/23·관찰 10/26. 근거: [2026-10-26 보고서](2026/10/2026-10-26.md)


### 2026-10-27
- tencent/WeVisOne-VL-4B 및 WeVisOne-VL-2B를 묶은 WeVisOne-VL 계열과 동일 pixel-decoder 구조의 단순 크기·양자화·포맷·경미한 fine-tune 파생본. Qwen3-VL 초기화 계보를 명시하며 독립 from-scratch 백본이나 Qwen의 다음 공식 세대라는 뜻이 아님. OBJ hidden state·box prior·pre-merging ViT feature를 새 9,609,764-parameter decoder에 연결해 mask/연속 alpha를 출력하고, 무작위 decoder 초기화→segmentation warm-up→NTP/pixel 1:1 공동학습→동결 VLM matting 학습을 확인한 주요 구조·출력 확장 분기로 판정. 기존 Qwen3-VL 구성요소를 쓰는 LightNav·Iris·Fibo2 등의 직접 파생으로 확인된 것이 아니며 명칭 부재만으로 선정하지 않음. 4B 제품명·HF 약 5B 표시, 전체 정확한 합계 미확인. HF Apache-2.0 tag·Tencent 코드 Apache-2.0, 외부 조건 유지·가중치 별도 LICENSE 전문 독립 확인 미완료. pixel decoder 영상 grid 미지원; 최소 VRAM·한국어 품질 미확인. 논문 10/22·관찰 10/27, 최초 가중치 public 전환일 미확인. 근거: [2026-10-27 보고서](2026/10/2026-10-27.md)


### 2026-10-28
- LiquidAI/LFM3-1.7B·LFM3-1.7B-Base를 대표로 하는 LFM3 공유 백본 세대와 같은 출시 묶음의 VL·Audio·Omni·d1-2B·d1-Omni-2B 및 직접 크기·양자화·GGUF/MLX/ONNX/FP8/NVFP4·포맷·경미한 fine-tune 파생본. 기존 LFM2.5와 달리 13 gated convolution+5 SWA+6 global attention, kernel 3→7, head-wise gate·partial RoPE·sandwich norm 및 22T-token 사전학습(마지막 3.5T mid-training 포함)을 확인한 주요 차세대 예외. modality별 제품은 오늘 한 계열로 보수적으로 묶으며 동일 입출력·품질이라는 뜻은 아님. 대표 text 공식 1.73B·256K 문맥, 정확한 tensor 합계 미확인. LFM Open License v1.0의 USD 10M 연매출 기준 상업 제한·고지 조건 적용, 일반 Apache 아님. 발표 10/27·관찰 10/28; public 전환 시각 미확인. 약 1GB 4-bit 안내를 긴 문맥 포함 총 메모리 보증으로 쓰지 않음. 근거: [2026-10-28 보고서](2026/10/2026-10-28.md)


### 2026-10-29
- nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B 및 동일 SALM 구조의 BF16·FP8·NVFP4·GGUF·단순 크기·포맷·경미한 fine-tune 파생본과 DFlash2 보조 drafter. 기존 Lightning 30B-A3B·Nemotron 3 Diarization 재사용과 LLM 자체 구조 불변을 명시하며 독립 from-scratch 언어 계열로 주장하지 않음. 동결 diarizer 정보를 ASR 표현에 주입하는 Parallel Expert Encoder·serialized output training·answer-token-mass 혼합 SFT/전사 RL·공동 MTP를 확인한 주요 음성 입력/구조 확장 예외. 기존 cache-aware FastConformer ASR Streaming의 단순 대형화와 구분. 전체 약 34B/활성 4.3B(audio 포함), 정확한 tensor 합계 미확인; 40언어·최대 1시간·65,536 문맥의 offline 모델. 카드 OpenMDW-1.1·외부 고지 별도, LICENSE 전문 독립 확인 미완료. 공식 출시 10/28·관찰 10/29; 최초 public 전환 시각·한국어 품질·최소 VRAM 미확인. 근거: [2026-10-29 보고서](2026/10/2026-10-29.md)


### 2026-10-30
- mistralai/Mistral-Large-4-1T-A52B를 대표로 하는 Mistral Large 4 계열 및 동일 구조의 FP8·NVFP4·단순 크기·양자화·포맷·경미한 fine-tune 파생본과 DSpark3 보조 drafter. 기존 색인에 없던 Mistral Large 계열의 첫 소개이며 10/06 preview와 10/29 오픈웨이트 공개를 별도 계열로 세지 않음. 공식 from-scratch 학습 발표와 72층 MLA/sparse attention·128 routed top-4+shared MoE·Pixtral vision encoder 구조를 확인했으며 Shieldstral·Timestral의 단순 파생으로 판단하지 않음. 총 약 1T·활성 약 49B(embedding/output 포함 약 52B), 정확한 tensor 합계 미확인; 텍스트·이미지 입력/텍스트 출력·최대 1M 문맥. Mistral Ecosystem Open-Weight License의 MaaS 사업자 상업 이용 별도 계약 조건·내부 이용 예외·고지 유지 적용, 일반 MIT/Apache 아님. day-0 공개 10/29·관찰 10/30, 최초 public 전환 시각·최소 VRAM·한국어 품질 미확인. 근거: [2026-10-30 보고서](2026/10/2026-10-30.md)


### 2026-10-31
- sensenova/SenseNova-Loop-9B-Preview 및 동일 loop/mHC 계열의 단순 크기·양자화·GGUF·포맷·경미한 fine-tune 파생본과 보조 draft 배포. 32개 고유 decoder 중 [4,28) 24층을 공유 가중치로 두 번 실행하는 56층 연산 경로와 two-stream mHC·Sinkhorn routing을 확인한 주요 구조 변경 예외. Qwen35Encoder·Qwen3.5 호환 구조 재사용을 인정하며 hybrid attention·256K 자체를 신규성으로 세지 않음. 정확한 출시 초기화·전체 학습 계보 미확인으로 from-scratch라고 주장하지 않는다. 기존 SenseNova-U1.5 이미지 생성·편집 MoT나 Dory·ALoDLM의 직접 파생으로 확인된 것이 아님. 공식 약 9B 저장/14.6B 실행 환산, tensor 정수 합계·최소 VRAM·한국어 품질 미확인. 텍스트·이미지 입력/텍스트 출력, Preview. 모델 카드·프로젝트 Apache-2.0, TorchTitan 구현 BSD-3-Clause·외부 조건 별도; HF 별도 LICENSE 전문 미확인. 공식 발표 10/30·관찰 10/31, 최초 public 전환 시각 미확인. 근거: [2026-10-31 보고서](2026/10/2026-10-31.md)


### 2026-11-02
- baidu/Unlimited-OCR-2 및 동일 SR-SWA 세대의 단순 크기·양자화·포맷·경미한 fine-tune 파생본. 기존 Unlimited-OCR checkpoint 초기화·DeepEncoder/aligner 동결을 인정하며 from-scratch 계열로 주장하지 않음. 이전 R-SWA의 전체 시각 prefix 참조에서 Page Gate·Token Sieve의 학습되는 고정 예산 sparse routing, page2d 위치·겹침 경계 page KV/텍스트 tail 재사용으로 바뀌고 12M 문서·64K 1-epoch 후학습을 확인한 공식 주요 차세대 예외. 기존 여러 날의 보류를 새 공식 PDF와 이전 논문 대조로 해제. 본문 약 3B total/500M active, HF BF16 tensor 3,343,978,240개·I64 257개 별도이며 정확한 활성량 미확인. 카드 MIT·코드 MIT 전문 확인, HF 별도 LICENSE 404로 가중치 약관 전문 독립 확인 미완료. 10/27 출시·11/02 관찰; 최초 public 전환 시각·최소 VRAM·한국어 품질 미확인. 고정 step 비용을 총 처리시간 불변이나 무한 정확도로 해석하지 않음. 근거: [2026-11-02 보고서](2026/11/2026-11-02.md)


### 2026-11-03
- nvidia/NVIDIA-NemotronLabs-RE-USE 및 RE-USE-laughter와 같은 USEMamba 복원 계열의 단순 크기·양자화·포맷·경미한 fine-tune 파생본. 기존 색인에 없던 USEMamba/RE-USE 계보의 첫 소개이며 기존 USEMamba 대비 독립 차세대 또는 모든 구성요소 from-scratch라는 뜻이 아님. dense encoder·30개 time/frequency Mamba 블록·분리 magnitude/phase decoder·sampling-frequency-independent STFT를 확인했고 기존 Nemotron ASR/LLM·AuK 가중치의 직접 파생으로 확인된 것이 아님. HF F32 9,607,747개, OpenMDW-1.1 전문·외부 고지 확인. 양방향 offline 배포이며 관련 실시간·GAN 논문의 모든 기능을 현 checkpoint에 귀속하지 않음. 현재 코드 CUDA 필수·FLAC 출력; 최소 VRAM·한국어/음악 품질 미검증. 카드 출시 10/22·관찰 11/03, 저장소 생성 07/22와 구분. 근거: [2026-11-03 보고서](2026/11/2026-11-03.md)


### 2026-11-05
- ricursiveAI/Ripple-65B-Preview·Ripple-65B-Base-Preview를 묶은 Ripple-65B 계열 및 동일 백본의 NVFP4·GGUF·단순 크기·양자화·포맷·경미한 fine-tune 파생본과 DFlash2 보조 배포. 공식 12T-token from-scratch 사전학습과 80층 dense·64 SWA/16 full attention·gated attention·global NoPE·value residual·FFN clipping을 확인한 새 계열의 첫 소개. Olmo 3 학습 ladder·Gemma 3N 유사 설계 참고와 기존 checkpoint 직접 fine-tune을 구분하며 RecursiveSI/Flint와 동일 계열로 간주하지 않음. 공식 65B·HF safetensors 기준 BF16 파라미터 64,782,689,360개, text-only, Apache-2.0 전문 확인. 공식 서버 1Mi target 문맥·16Ki draft window와 config 2Mi positions를 구분; Base는 pretrain-only. HF 생성/업로드 11/04·관찰 11/05 KST, 최초 public 전환 시각 미확인. 한국어·최소 VRAM·benchmark 미검증. 근거: [2026-11-05 보고서](2026/11/2026-11-05.md)
- moonshotai/Kimi-K3.1-Pro 및 동일 K3.1 Pro checkpoint의 Highspeed 서비스 표기·단순 크기·양자화·포맷·경미한 fine-tune 파생본. 기존 Kimi-K3의 24 Gated MLA를 24 Gated DSA로 교체하고 69 KDA를 유지하며 대규모 수백 분야 공동 RL을 수행한 공식 구조 변경을 확인한 차세대 예외. K3 후학습 계보를 인정하고 from-scratch·2.8T 규모·1M 문맥·멀티모달 최초 도입이라고 주장하지 않음. 공식 2.8T total/104B active, 정확한 전체 파라미터 정수 합계 미확인; text/image, MXFP4 weights/MXFP8 activations QAT. Kimi K3.1-Pro License의 MaaS 연속 12개월 USD 20M 합산 매출 조건·제품 규모별 표시 의무·내부/공식 파트너 예외 확인. 발표 페이지 updated 10/24·HF initial commit 11/02·관찰 11/05, 가중치 최초 public 전환일 미확인. 근거: [2026-11-05 보고서](2026/11/2026-11-05.md)


### 2026-11-06
- baidu/ERNIE-5.5-Flash-Base·ERNIE-5.5-Flash-Base-BF16를 묶은 ERNIE 5.5 Flash 기반 계열 및 동일 백본의 단순 크기·정밀도·양자화·포맷·경미한 fine-tune 파생본. 공식 33.5T-token from-scratch 사전학습, 43층 37 HCA/6 MLA-DSA·Multi-Router Latent MoE·4-stream mHC·VHA·ECHO·MultiMax를 확인한 첫 소개. 사전학습 종료 checkpoint이며 mid/post-training 전 상태, 기존 Unlimited-OCR 직접 파생이나 ERNIE 브랜드의 최초 등장이라는 뜻이 아님. 공식 280B total/14B active(ECHO 0.36B 제외), HF safetensors 원소 총계 286,245,697,882와 범위 차이 미확인. text-only, 최대 학습 128K·추가 학습/추론 지원 1M. ERNIE 5.5 Flash Base Model License v1.0은 대한민국·EU·영국의 자료/파생/출력 이용 등을 제외하며 상업 관련 매출 USD 50M 기준·통지·표시·타 모델 개선 제한 적용. 한국 배포 추천 아님. 약관 출시 11/05·관찰 11/06, 최초 public 전환 시각·한국어 품질·최소 VRAM 미확인. 근거: [2026-11-06 보고서](2026/11/2026-11-06.md)
- third-intelligence/Haas-ja-v1.0 및 동일 Haas ASR 백본의 단순 크기·양자화·포맷·경미한 언어/도메인 fine-tune 파생본. 24-layer FastConformer encoder를 CTC로 처음부터 600k steps 학습한 뒤 2-layer KDA prediction network를 갖춘 TDT decoder와 전체 100k steps 학습한 별도 일본어 ASR 계열의 첫 소개. Parakeet-TDT/NeMo 설계 재사용과 기존 Parakeet·orukeet·Nemotron 가중치 직접 미세조정을 구분하고 Kimi 언어 checkpoint 파생이라고 주장하지 않음. 공식 615.8M, 정확한 전체 tensor 합계 미확인; 16kHz mono·offline·최대 30초 학습, long-form은 chunking·화자 라벨은 별도 diarizer. 가중치·코드 Apache-2.0 카드 표기와 코드 전문 확인, HF 별도 LICENSE 404 한계. 현재 Linux/NVIDIA CUDA 필요·CPU/macOS 미지원. 공식 발표 10/30·관찰 11/06, 한국어 품질·최소 VRAM 미검증. 근거: [2026-11-06 보고서](2026/11/2026-11-06.md)


### 2026-11-07
- kopper/RelayVSR 및 동일 대형·소형 협업 복원 계열의 Comfy-Org 재포장·lightx2v/RelayVSR_X2 같은 배율 변형·INT8·단순 크기·양자화·포맷·경미한 fine-tune 파생본. Wan2.2-TI2V-5B rank-512 LoRA·one-step GAN 증류 계보와 FlashVSR 코드 재사용을 인정하며 전체 from-scratch 또는 공식 차세대 Wan으로 주장하지 않음. 처음부터 60K steps 학습한 Dual-Memory Video Transformer의 고정 참조/최근 영상 KV cache·RGB residual/PixelShuffle 출력, 희소 keyframe 협업 및 작은 망을 고정한 영상/참조 이중 보상의 VARO를 확인한 주요 구조·학습 확장 분기로 판정. 논문 소형 망 31.9M이며 전체 파라미터 정수 합계 미확인. 원본 기본 CLI는 4배·bounded-lookahead·오디오 미복사; A100 측정은 입력 대기/입출력 제외로 소비자 GPU 실시간 보증 아님. 코드 Apache-2.0 전문·원천 고지 유지, 원본 HF 별도 카드/LICENSE 부재로 가중치 약관 독립 확인 미완료. 논문 제출 09/30 KST·원본 HF 업로드 10/03·Comfy 재포장 11/05~06·관찰 11/07, 최초 public 전환 시각 미확인. 근거: [2026-11-07 보고서](2026/11/2026-11-07.md)


### 2026-11-09
- Linum-AI/pjit-21k를 대표로 하는 Pyramid-JiT(P-JiT) 계열과 Linum-AI/pyramid-jit 연구판 및 같은 생성 backbone의 단순 크기·양자화·ComfyUI/MLX 포팅·포맷·경미한 fine-tune 파생본. 미등록 P-JiT 계열의 첫 소개이며 21K를 10월 연구판과 별도 세대로 세지 않음. VAE 없는 RGB 32×32 patch, 이미지/텍스트 각 2개 refiner와 22개 single-stream DiT, 학습용 중간 저해상도 readout·PixelREPA 및 약 610M/50M samples의 512px/1024px 학습을 확인한 별도 생성 계열. 동결 Qwen3.5-4B 조건 encoder와 JiT/Z-Image 설계 재사용을 인정하며 Qwen 언어 checkpoint 직접 fine-tune 또는 전 구성요소 from-scratch로 부르지 않음. 생성부 약 2.18B·encoder 별도, 정확한 전체 정수 합계 미검증. 공식 공개 Apache-2.0·코드 전문 확인, 외부 자산 조건 유지·HF 별도 LICENSE 직접 열람 미완료. 기본 CLI 외부 prompt upsampling은 --no_upsample로 끌 수 있음. 글자·포스터 미지원, CUDA·정확한 최소 VRAM/한국어 품질 미검증. 구조 공개 10/06·21K 공개 글 11/04·관찰 11/09, 최초 public 전환 시각 미확인. 근거: [2026-11-09 보고서](2026/11/2026-11-09.md)
- Cactus-Compute/mirage 및 같은 Mirage 시각 구조의 CQ2/CQ4·safetensors/cact·단순 크기·양자화·포맷·플랫폼 포팅·경미한 fine-tune 파생본. Needle3/Whistle의 Simple Attention·Hadamard MLP·engram·4-lane mHC decoder 설계 공유를 인정하되 HConvGLU 이미지 encoder·검출/mask head·CTC crop reader·region reference의 별도 시각 입력/출력 구조를 확인한 주요 모달리티 분기. 독립 새 언어 backbone 또는 전 구성요소 from-scratch라고 주장하지 않으며 초기화·교사·데이터셋·전체 학습 recipe 미확인. 공식 51.3M, 약 21.6MB 혼합 정밀도 배포이며 정확한 파라미터 정수 합계 미검증. 카드 Apache-2.0·코드 전문 확인, 가중치 별도 전문 미확인. OCR 문자열은 semantic decoder에 재입력되지 않고 form 경로는 reader를 실행하지 않음. 한국어 지원/품질·사용자 장비 속도 미검증. 공식 발표 11/06·관찰 11/09, 최초 public 전환 시각 미확인. 근거: [2026-11-09 보고서](2026/11/2026-11-09.md)


### 2026-11-10
- taobao-mnn/MNN-Pocket-0.3B와 Base·SFT·Dec·MNN QAT·GGUF를 묶은 MNN-Pocket 계열 및 동일 백본의 단순 크기·양자화·포맷·경미한 fine-tune 파생본. dense Qwen3 설계·tokenizer 재사용을 인정하되 별도 28층/hidden 896 구조 탐색과 3T+800B+200B+100B 사전학습, 3.16M SFT·분야별 teacher MOPD·W4A16 QAT를 확인한 첫 소개. 최초 가중치 초기화는 미확인으로 전 구성요소 from-scratch나 Qwen 공식 차세대라고 주장하지 않음. 공식 약 300M, HF BF16 저장 원소 361,551,232; tied embedding을 한 번 센 구조 계산 302,830,976과 차이가 embedding 한 장에 일치하지만 실제 공유 독립 검증은 미완료. text-only·배포 32K, config 40,960 positions와 구분. Apache-2.0 LICENSE.txt 전문 확인. 공식 출시 11/04·관찰 11/10, 최초 public 전환 시각·한국어/최소 RAM 미검증. 근거: [2026-11-10 보고서](2026/11/2026-11-10.md)
- meituan-longcat/LongCat-2.5 및 동일 시각 이산 토큰 계열의 BF16·INT4/W4A4·단순 크기·양자화·포맷·경미한 fine-tune 파생본. 기존 텍스트 Flash-Lite-Sparse와 달리 SAE/RVQ 시각 토큰·8단계 codebook·본체 공동학습과 장기 agent RL·다중 전문 teacher 학습을 확인한 주요 멀티모달 분기로 판정. LongCat-2.0·Next 계보를 인정하고 2.5의 독립 from-scratch나 모든 구조 최초 도입을 주장하지 않음. 공식 1.6T total/48B active, HF 저장 원소 1,779,752,648,320과 차이 원인·정확한 초기화·전체 학습량 미확인. text/image→text, 가중치 MIT 전문 확인. NPU SGLang-FluentLLM 공식 경로·config 524,288 positions와 일부 1M benchmark 조건을 구분. 공식 발표 11/02·HF 생성 11/04·관찰 11/10, 최초 public 전환 시각·한국어/최소 장비 미검증. 근거: [2026-11-10 보고서](2026/11/2026-11-10.md)


### 2026-11-11
- Zyphra/ZONOS3-Mini 및 동일 latent-MoE 음성 백본의 단순 크기·GGUF/WebGPU/MLX/C++ 포팅·양자화·포맷·decoder 가지치기·경미한 fine-tune 파생본. 미등록 Zonos 계열의 첫 소개이며 기존 ZONOS2의 8B·86Hz DAC와 달리 자체 ZAC-1 codec 학습, 11층 9 GDN/2 global attention·64-expert top-2 latent MoE, MECT-B2 화자 조건, DPO→GRPO를 확인한 주요 세대 변경. Wav2Vec2-BERT 등 외부 기술 재사용을 인정하며 정확한 초기화·전체 학습 데이터 구성 미확인으로 전 구성요소 from-scratch를 주장하지 않음. 공식 언어 백본 800M total/약 100M active, HF 11,332,480 mect_spk 집계는 화자 encoder 범위이며 전체 pipeline 합계 미확인. 43언어·한국어 포함, 15Hz semantic 1+acoustic 9 codebook·44.1kHz causal iSTFT. 가중치 Apache-2.0 공식 표기·HF 별도 LICENSE 전문 미확인, 런타임 MIT 전문·외부 고지 확인. speech-edit LoRA·phoneme tokens·pronunciation lexicon·lm/mect_60k는 공개 범위 문서상 private 유지. 공식 발표 11/09·관찰 11/11, 최초 public 전환 시각·한국어 품질·장치별 속도 미검증. 근거: [2026-11-11 보고서](2026/11/2026-11-11.md)


### 2026-11-12
- IFM/PAN2 및 같은 PAN 2 생성 백본의 native/Diffusers·단순 크기·양자화·포맷·경미한 fine-tune 파생본. 미등록 PAN 계열의 첫 소개이며 PAN 1 대비 모든 변경을 검증한 차세대 비교라는 뜻은 아님. 44개 dual-stream joint-attention MMDiT·97채널 입력/48채널 출력·구조화된 시간별 세계 상태 조건, 수억 영상의 from-scratch 생성 백본 학습과 480p→720p→SFT를 확인. 동결 Qwen3.5-9B encoder·Wan2.2 VAE와 별도 개념 추론 LLM을 재사용하며 전 구성요소 from-scratch를 주장하지 않음. 공식 생성부 29.2B·HF safetensors 29,201,996,992, 전체 pipeline 합계 미확인. 자체 코드·가중치 Apache-2.0 전문·NOTICE 확인, 외부 조건 유지. 704×1248·24fps·최대 20초는 출력 조건이며 실시간 생성 보증 아님. 긴 계획 실패·물리 shortcut·미검증 실패 계획 한계, 최소 VRAM·한국어 품질 미검증. HF 생성 10/08 KST·관찰 11/12, 최초 출시/public 전환일 미확인. 근거: [2026-11-12 보고서](2026/11/2026-11-12.md)


### 2026-11-13
- MinimaLabs/KLM-1.6을 대표로 하는 KLM 1.5/1.6 공유 사전학습 계열 및 같은 백본의 단순 학습 연장·크기·양자화·포맷·경미한 fine-tune 파생본. 공식 1.5 카드의 새 구조 from-scratch 사전학습을 확인한 첫 소개이며 1.6은 decay 20B→100B 연장판으로 별도 세대가 아님. 24층 GDN2/attention 3:1·Block Attention Residuals·exact n-gram memory·2,048-token 영어 base. 공식 약 99M/98,975,308은 HF 저장 원소 합계와 같으나 F32 98,812,308 외 정수 lookup buffer 163,000개 포함으로 고유 학습 파라미터 수와 구분. 카드 어휘 약 4,100·config 4,160 구분. Apache-2.0 전문 확인, remote custom code 검토 필요. HF 생성 11/09 KST·관찰 11/13, 최초 대외 공개일·한국어 품질·실제 메모리/속도 미확인. 근거: [2026-11-13 보고서](2026/11/2026-11-13.md)
- thinkingmachines/Inkling-2-Small 및 동일 Inkling 2 Small 백본의 NVFP4·MXFP8·단순 크기·양자화·포맷·경미한 fine-tune 파생본과 DSpark 보조 배포. 기존 Inkling 대비 6층 단위 block attention residuals·sigmoid attention gate/sink·4층 hMLP→23층 ViT·DSpark RNN-head, native NVFP4 전 단계 학습·joint RL을 확인한 주요 세대 변경 예외. 공식 594B total/17B active·48층384-expert top8 MoE, text/image→text·1M 문맥. packed storage 원소를 고유 파라미터 수로 해석하지 않음. 카드 Apache-2.0·별도 LICENSE 파일 미확인. NVFP4 합계500GB/MXFP8 800GB VRAM 안내, 한국어 품질·사용자 장비 성능 미검증. 최초 발표11/05·공개 가중치 발표11/12·관찰11/13, 최초 public 전환 시각 미확인. 근거: [2026-11-13 보고서](2026/11/2026-11-13.md)


### 2026-11-14
- higurashi-ai/Haru-4B 및 동일 Haru 전이중 음성 구조의 단순 크기·양자화·MLX/PyTorch/vLLM-Omni 포팅·포맷·경미한 fine-tune 파생본. Qwen3.5-4B·VibeVoice codec 재사용을 인정하며 독립 from-scratch 언어 백본이 아님. 사용자/모델 음성의 별도 projector와 텍스트를 같은 위치에서 합산하는 3-stream·7.5Hz/64D 연속 latent·4층 MeanFlow head 및 실제 음성 40M+시간/분리 duplex 13M+시간의 단계별 학습을 확인한 주요 음성 구조·학습 확장 예외. 두 학습 시간을 고유 데이터 합계로 더하지 않음. HF BF16 저장 원소 5,270,000,897개, 고유 학습 파라미터 정수 합계 미검증. 한국어 포함 9개 주력 언어·연구용 base, 신뢰할 사실/지시 수행 보증 없음. 코드·가중치 Apache-2.0 공식 표기와 코드 전문·외부 고지 확인, HF 별도 LICENSE 404. 약12GB NVIDIA 안내·M1 Max int8 약65ms는 framing 최대133ms 제외의 제작자 측정, 사용자 장비·한국어 품질 미검증. 발표11/13·관찰11/14, 최초 public 전환 시각 미확인. 근거: [2026-11-14 보고서](2026/11/2026-11-14.md)


### 2026-11-17
- adventists-ai/Sophon-Realtime-v1: Tag·Flash·E2E 및 동일 계열의 32B·4B·4비트·MLX·기타 단순 변형/포팅·경미한 미세조정을 하나로 분류. DuplexJev 기반 발화권 판단·선행 텍스트 응답과 교체 가능한 음성 출력부를 통합한 미소개 전이중 계열. E2E의 약 350M talker는 텍스트 답을 읽어 연속 음성 벡터를 생성하며 공유 판단부와 별도. 전체 파라미터 수 독립 미확인. Apache-2.0 공식 표기·외부 구성요소 조건 유지. 제작자 발표상 첫 공개 11/08, 4B 공개 11/16, 관찰 11/17. 공식 저장소에서 한국어는 향후 지원이며 장치별 속도는 미검증. 근거: [2026-11-17 보고서](2026/11/2026-11-17.md)


### 2026-11-18
- n4ze3m/tiny-voca 및 같은 영어 TTS 백본의 ONNX/WebAssembly·양자화·포맷·플랫폼 포팅·음색/경미한 언어 fine-tune 파생본. 사전학습 가중치 없이 훈련한 음소·길이·프로소디 Transformer와 source-filter 파형 합성기의 미등록 계열. Qwen3-TTS 합성 학습 데이터 의존을 인정하며 Qwen3-TTS 가중치 변환은 아님. 제작자 기준 총 4,537,291개·24kHz 모노·영어 두 음색·CPU 런타임. 코드 및 가중치 Apache-2.0 공식 표기, 데이터셋 CC BY 4.0 별도 표기와 원천 조건 확인 필요. 제작자 발표 표기 11/14·관찰 11/18 KST, HF 최초 공개 시각·기기별 성능 미검증. 근거: [2026-11-18 보고서](2026/11/2026-11-18.md)


### 2026-11-19
- KORMo-VL/KORMo-VL 및 KORMo-VL/KORMo-Web-11B를 같은 KORMo 시각 계열로 첫 소개. 별도 사전학습한 한·영 KORMo-10B와 SigLIP의 시각 확장을 기반으로 하며, 웹판의 UI 학습·행동 튜닝이나 다른 크기·양자화·포맷·경미한 미세조정을 별도 계열로 세지 않는다. 웹판 약 11B BF16, 카드 Apache-2.0 표기, 한국어 웹 과제 평가는 제작자 자체 평가. 관찰 11/19 KST, 웹판 최초 공개 전환 시각과 장치별 성능 미검증. 근거: [2026-11-19 보고서](2026/11/2026-11-19.md)


### 2026-11-20
- OVHaiLLM/Olala-v1.0-mini-7A1B 및 동일 Olala 1.0 mini 백본의 Base·SFT·요약·번역·MLX·GGUF·양자화·경미한 미세조정 파생본. OVHai LLM의 Mamba-3 29층·어텐션 7층+MoE, 공식 12.8T 사전학습·6.8B 전체/약 1B 활성, 텍스트 입력·출력, 32K. Qwen 토크나이저 고지 유지. Apache-2.0 전문 확인. 사전 발표 11/17·정식 공개 11/19·관찰 11/20 KST. HF 최초 공개 전환 시각과 한국어·사용자 장치 성능 미검증. 근거: [2026-11-20 보고서](2026/11/2026-11-20.md)
- inworld/voice-isolator 및 동일 Voice Isolator v1의 64.0M 오프라인·58.2M 실시간, 양자화·포맷·경미한 미세조정 파생본. 48kHz 모노 잡음 억제용 주파수 대역 분할 이중 경로, 실시간 20ms 미래 참조와 카드상 알고리즘 지연 63ms는 다른 수치. 코드·가중치 카드 Apache-2.0 표기, 코드 라이선스 전문 확인. 공식 발표 11/18·관찰 11/20 KST. 사용자 장치 성능과 한국어 품질 미검증. 근거: [2026-11-20 보고서](2026/11/2026-11-20.md)
- inworld/sava 및 동일 SAVA 음성 활동·발화 종료 이중 헤드 구조의 단순 포팅·양자화·포맷·경미한 미세조정 파생본. 25.5M, 16kHz 모노 입력·40ms마다 두 확률 출력, Mamba-2·어텐션 공통부. Voice Isolator와 별도 계열. 코드·가중치 카드 Apache-2.0 표기, 코드 라이선스 전문 확인. 공식 발표 11/18·관찰 11/20 KST, 한국어 품질·장치별 지연 미검증. 근거: [2026-11-20 보고서](2026/11/2026-11-20.md)


### 2026-11-21
- apple/DepthPro2 및 S/B/L/H+·공통 초점거리 추정기와 동일 백본의 단순 크기·양자화·포맷·포팅·경미한 미세조정 파생본. Depth Pro의 사진 단일 처리에서 프레임 내부 및 프레임 사이 어텐션을 교차하는 영상 공동 추론으로 확장한 주요 세대 변경. S 24M·B 97M·L 334M·H+ 872M, 공통 초점 거리 추정기 23.5M 별도. RGB 사진·영상 → 픽셀별 거리(m). 가중치 Apple Machine Learning Research Model License(비상업 연구·학술 개발). 논문 제출 11/19 UTC·HF 논문 등록 표기 11/20·관찰 11/21 KST. 최초 가중치 공개 전환 시각과 사용자 장치 성능 미확인. 근거: [2026-11-21 보고서](2026/11/2026-11-21.md)


### 2026-11-22
- tencent/WeMM-Video-2B·4B·9B·35BA3B 및 동일 WeMM-Video의 FP8·AWQ·GGUF·NVFP4·기타 크기·포맷·경미한 파생본. Qwen3.5/3.6 시각·언어 백본과 Qwen2.5-Omni에서 초기화한 음성 인코더, Q-Former·시간순 시청각 토큰·약 1.2T 단계별 학습을 결합한 주요 모달리티 확장. 기존 WeMM-Embedding의 검색 벡터 출력과 달리 텍스트 생성. 2B 카드 Apache-2.0, 별도 구성 조건 적용. 2B 제품명과 카드 저장 원소 약 3B는 구분. 논문 제출 11/19 UTC·관찰 11/22 KST, 최초 공개 시각·사용자 환경 미확인. 근거: [2026-11-22 보고서](2026/11/2026-11-22.md)


### 2026-11-23
- maxwell-model/Maxwell-V1-Flash 및 동일 Maxwell-V1.0-Flash의 FP8·GGUF·양자화·포맷·경미한 파생본. 45층 MoE·4개 잔차 스트림·학습된 선택기를 사용하는 블록 희소 어텐션, 약 26T 단계별 사전학습·256K 문맥. 제작자 임베딩 제외 35B/3B 활성, HF 저장 집계 약 37B. 텍스트 → 텍스트, Apache-2.0. 관찰 11/23 KST, 최초 가중치 공개 전환 시각·정확한 초기화·한국어와 장치 성능 미확인. 근거: [2026-11-23 보고서](2026/11/2026-11-23.md)


### 2026-11-24
- Aleph-Alpha/Kolibri-1.1 및 같은 체크포인트의 BF16·FP8·양자화·포맷·경미한 파생본. Kolibri 1 중간 학습 체크포인트에서 분기하되 전역층을 공유 KV 희소 어텐션으로 교체하고 805B 중간·201B 장문 토큰을 추가 학습한 주요 구조 변경 예외. 약 75B/3.44B 활성, 영어·독일어 중심 텍스트, 기본 문맥 262,144·확장 최대 1,048,576. 공식 Apache-2.0. 공개 11/23·관찰 11/24 KST, 최초 가중치 공개 시각과 개인 장비 성능 미검증. 근거: [2026-11-24 보고서](2026/11/2026-11-24.md)


### 2026-11-25
- llamaindex/OCRia-nano-1 및 같은 CPU OCR·레이아웃 파이프라인의 포팅·포맷·경미한 파생본. OCRia-1을 전사·표·레이아웃 학습 라벨 생성 교사로 쓰고 별도 소형 검출·인식·LayoutNet을 결합한 첫 소개. 총 8.1M(7개 모델), PDF → 텍스트·읽기 순서·표, CJK 지원 표기와 실제 한국어 품질은 구분. 수정 Open RAIL-M 가중치(전문 미확인), LiteParse 코드는 별도 Apache-2.0. 공개 발표 11/23·관찰 11/25 KST, 최초 가중치 공개 시각 미확인. 근거: [2026-11-25 보고서](2026/11/2026-11-25.md)


### 2026-11-26
- nvidia/Nemotron-Labs-Image-30B-A3B 및 같은 이미지 생성 체크포인트의 포맷·양자화·경미한 파생본. Nemotron 3 Nano에서 초기화했으나 새 시각 어휘·토크나이저와 점진적 중간 학습·GRPO를 적용한 주요 출력 모달리티 확장. 공식 생성부 30B/3B 활성·별도 시각 토크나이저 약 642M. 비상업 연구·평가 NVIDIA License, VisionCode와 전체 하네스는 초기 공개 범위에서 제외. 관찰 11/26 KST, 최초 공개 전환 시각·장치 성능 미확인. 근거: [2026-11-26 보고서](2026/11/2026-11-26.md)


### 2026-11-27
- ai-sage/GigaChat4-708B-A41B, 37B-A4B 및 같은 세대의 Base·Instruct·BF16/FP8·GGUF·단순 크기·양자화·포맷·경미한 파생본. GigaChat 3.5 대비 40→64층, MLA 장문 경로에 DSA 도입, 최대 1,048,576토큰과 별도 장문 학습을 확인한 주요 세대 변경. 대표 708B/약 41B 활성, 영어·러시아어 중심 텍스트, 공식 카드 MIT. 공개 발표 11/26·관찰 11/27 KST, 최초 가중치 공개 시각과 한국어·개인 장치 성능 미검증. 근거: [2026-11-27 보고서](2026/11/2026-11-27.md)


### 2026-11-28
- apple/FastFrames-S·FastFrames-L 및 동일 시스템의 중간 체크포인트·추가 정밀도·양자화·포맷·경미한 파생본. S 1.3B는 Causal Forcing++ 생성기를 동결, L 14B는 Wan2.1-14B를 2단계 인과 모델로 증류. 학습된 픽셀 디코더와 KV 갱신 네트워크의 구조 변경을 확인해 단순 증류본과 구분. 텍스트 → 영상, 카메라·물리 조건 데모, 가중치 Apple Machine Learning Research Model License(비상업 연구·학술 개발). 논문 제출 11/17 UTC·관찰 11/28 KST, B200 정상 상태 저자 측정이며 최초 가중치 공개 전환 시각과 개인 장치 성능 미확인. 근거: [2026-11-28 보고서](2026/11/2026-11-28.md)


### 2026-11-29
- tencent/Hy-MT3-30B-A3B 및 1.8B·7B, 동일 번역 세대의 FP8·GGUF·양자화·포맷·경미한 파생본. Tencent Hunyuan Hy-MT2 대비 지원 언어 38→102로 확장한 번역 계열의 첫 소개. 한국어는 이전부터 지원하며 추가 64개 언어 평가는 주로 중국어·영어를 연결. 30B 전체/약 3B 활성, 텍스트와 번역 지시 → 텍스트; OCR 연결 결과를 직접 시각 입력과 구분. 공식 카드 Apache-2.0. 논문 제출 11/20 UTC, 공식 카드 공개 날짜 11/24·관찰 11/29 KST; 초기화·사전학습 세부·사용자 장치 성능 미확인. 근거: [2026-11-29 보고서](2026/11/2026-11-29.md)

### 2026-11-30
- tencent/OmniEVIE-4B 및 OmniEVIE-2B, 동일 세대의 포맷·양자화·경미한 파생본. EVIE-8B 문서 교사와 Qwen3.5-VL 백본을 활용하지만 원본 영상 프레임·시간 학습, 공간·시간 압축, 쿼리 게이트를 추가한 주요 모달리티 확장. 공식 본체 4.54B 및 별도 게이트, 텍스트·이미지·문서·영상 → 검색 벡터 및 근거 위치. Apache-2.0, 타사 조건 별도. 논문 제출 11/24 UTC·관찰 11/30 KST, 최초 공개 시각과 한국어·장비 성능 미검증. 근거: [2026-11-30 보고서](2026/11/2026-11-30.md)
- ai-sage/GigaAM-v4 및 해당 RNN-T·CTC·SSL·ONNX와 단순 포맷·양자화·경미한 파생본. v3 Conformer에서 중간층 시간 해상도를 줄이는 Zapformer로 전환, 두 전사 출력을 공유 인코더에서 생성하며 스트리밍 지원. RNN-T 238M·CTC 234M, 러시아어·영어 음성 → 전사, 공식 카드 MIT. 제작사 글 11/27·관찰 11/30 KST. 최초 공개 전환 시각 및 실제 스트리밍 지연 미검증. 근거: [2026-11-30 보고서](2026/11/2026-11-30.md)

### 2026-12-01

- ibm-granite/granite-docling-v2-500m·granite-docling-v2-2b 및 같은 세대의 MLX·양자화·포맷·경미한 파생본. 258M 대비 Granite 4.0 언어 백본과 새 DocLang 어휘, 500M의 밀도 라우터, 2B의 언어 디코더 변경을 확인한 주요 세대 변경. 본체 0.54B·2.48B, 보조 헤드 포함 0.58B·2.68B. 페이지 이미지 → 좌표와 구조가 있는 DocLang, Apache-2.0. 11/30 IBM 발표·12/01 KST 관찰, 첫 공개 시각과 한국어 팩스 정확도 미확인. 근거: [2026-12-01 보고서](2026/12/2026-12-01.md)
- allenai/olmicro-275m-base·450m·810m·1.4b·2.7b와 같은 세대의 학습 중간 체크포인트·양자화·포맷·경미한 파생본. Olmo Hybrid를 참고하되 Gated DeltaNet·전체 어텐션 약 4:1, 위치 인코딩 없이 처음부터 학습한 소형 베이스 계열. 최종판 64K, 중간 체크포인트 1,707개. 영어 중심 텍스트, 모델·코드 Apache-2.0, 데이터 별도 ODC-BY 1.0. 11/30 Ai2 발표·12/01 KST 관찰, 첫 공개 시각과 한국어 성능 미확인. 근거: [2026-12-01 보고서](2026/12/2026-12-01.md)
- ibm-granite/granite-embedding-748m-vision-r2 및 동일 체크포인트의 양자화·포맷·경미한 파생본. 텍스트 R2 인코더에서 출발하지만 시각 인코더·연결 모듈과 단일·다중 검색 벡터 헤드를 결합한 시각 검색 계열. 748.3M, 텍스트·페이지 이미지 → 검색 벡터, Apache-2.0. 11/30 IBM 발표·12/01 KST 관찰, 첫 공개 시각 및 한국어 스캔 검색 품질 미확인. 근거: [2026-12-01 보고서](2026/12/2026-12-01.md)

### 2026-12-02

- baidu/Unlimited-SVG 및 같은 계열의 포맷·양자화·경미한 파생본. DeepSeek-OCR 기반이지만 문서 전사·파싱과 달리 2,048×2,048 이미지에서 시각 토큰 1,024개를 만들고 편집 가능한 SVG 마크업을 생성하는 주요 출력 기능 변경. HF 약 3B·공식 활성 약 0.5B, 모델 카드 MIT. 12/01 발표·12/02 KST 관찰, 정확한 초기화·학습 세부와 한국어 품질 미확인. 근거: [2026-12-02 보고서](2026/12/2026-12-02.md)
- mistralai/Mistral-Multimodal-Embed-1B 및 같은 계열의 포맷·양자화·경미한 파생본. Clipstral 첫 소개. 1.24B 이중 인코더와 영상용 4층 시공간 인코더, 다국어 텍스트·이미지·영상에서 1,024차원 공유 벡터 생성. Apache-2.0. 11/30 발표·12/02 KST 관찰, 한국어 검색 품질·개인 장치 성능 미확인. 근거: [2026-12-02 보고서](2026/12/2026-12-02.md)
- Amazon-FMR/Ergo 및 같은 계열의 포맷·양자화·경미한 파생본. Ergo 1.0의 MXFP4·MXFP8·BF16은 같은 계열. 독자 사전학습 MoE, 공식 1.1T 전체·55B 활성, 텍스트 입출력, 1M 문맥. Amazon Ergo Open-Weights License. 12/01 발표·12/02 KST 관찰, 사용자 실행 성능 미확인. 근거: [2026-12-02 보고서](2026/12/2026-12-02.md)
- kandinskylab/Kandinsky-ImageSR-2.0 및 같은 계열의 포맷·양자화·경미한 파생본. Kandinsky 5.0 T2I Lite 기반에서 텍스트 조건 경로를 사전 계산으로 바꾸고 ×2·×4 단일 패스 복원을 공동 학습한 별도 이미지 복원 계열. HF 약 4B, 이미지→보정·확대 이미지, 모델·파이프라인 MIT와 포함 VAE Apache-2.0. 11월 말 공개 관찰·12/02 KST 첫 소개, 최초 HF 가중치 시각 미확인. 근거: [2026-12-02 보고서](2026/12/2026-12-02.md)

### 2026-12-03

- facebook/MobileLLM-R2-2.5B 및 동일 계열의 Base·GGUF·양자화·포맷·경미한 파생본. MobileLLM·Muse-Glimmer 설계를 참고했으나 무작위 초기화에서 1.2T 토큰을 사전학습하고 에이전트 지도 학습·온폴리시 증류를 추가했다. 공식 2.5B, 최종판 32K, 텍스트 입력 → 텍스트·도구 호출. FAIR Noncommercial Research License. 카드 공개 표기 11/30·관찰 12/03 KST, 최초 공개 전환 시각·한국어와 개인 장치 성능 미확인. 근거: [2026-12-03 보고서](2026/12/2026-12-03.md)
- LumineResearch/Lumine2·Lumine2-EN 및 동일 계열의 포맷·양자화·경미한 파생본. Qwen3.5-9B 기반이지만 행동 토큰과 약 399.2B 토큰의 계속 사전학습, 최근 화면·이전 판단을 나누는 SASH 추론을 확인한 게임 행동 계열. HF 집계 약 10B, 화면·지시 → 키보드·마우스 동작, 모델 카드 Apache-2.0. 논문 제출 12/01 UTC·관찰 12/03 KST, 최초 가중치 공개 시각·개인 장치 성능 미확인. 근거: [2026-12-03 보고서](2026/12/2026-12-03.md)

### 2026-12-04

- qvac/VisionPsy2-850M·VisionPsy2-490M 및 같은 세대의 GGUF·양자화·포맷·경미한 파생본. 기존 VisionPsy-Nano의 SigLIP2·SmolLM2 조합에서 Qwen3.5-0.8B 기반으로 바꾸고 다중 이미지·다회차 대화 및 증류 기반 학습을 추가한 주요 세대 변경. 850M은 전체 구조 유지, 490M은 깊이·폭·어휘 가지치기 후 복구 학습. 제작자 ~850M·~490M, 이미지·텍스트 → 텍스트, 제작사 표기 Apache-2.0. 12/03 발표·12/04 KST 관찰, 최초 가중치 공개 시각 및 한국어·개인 장치 성능 미확인. 근거: [2026-12-04 보고서](2026/12/2026-12-04.md)

### 2026-12-05

- openbmb/MiniCPM5-15B-A2.5B 및 동일 MoE 계열의 Base·Midtrain·SFT·DSpark 보조 배포, GGUF·MLX·GPTQ 등 양자화·포맷·경미한 파생본. MiniCPM5-1B의 밀집 Llama 구조와 달리 희소 전문가, 미리 불러오기를 위한 라우팅 학습, 별도 사전·중간 학습 및 RL·다중 교사 증류를 확인. 공식 15B 전체·2.5B 활성, 문맥 524,288, 텍스트 → 텍스트·도구 호출, 모델 카드 Apache-2.0. 공식 출시 12/03·관찰 12/05 KST, 한국어·개인 장치 성능 및 최초 HF 공개 시각 미확인. 근거: [2026-12-05 보고서](2026/12/2026-12-05.md)
- google/medgemma-2-E4B-it·medgemma-2-26B-A4B-it 및 같은 세대의 양자화·포맷·경미한 파생본. Gemma 4 기본 구조를 유지한 후학습 모델로, MedGemma 1.5 대비 백본과 시각 인코더를 바꾸고 네이티브 도구 호출과 E4B 음성 입력을 더했다. 공시 표 E4B 약 8B 전체·4.5B 유효, A4B 25.2B 전체·3.8B 활성. HAI-DEF 이용약관, 임상 직접 사용용 아님. 모델 카드 12/03 출시·관찰 12/05 KST, 한국어·개인 장치 성능 및 최초 HF 공개 시각 미확인. 근거: [2026-12-05 보고서](2026/12/2026-12-05.md)

### 2026-12-06

- allenai/Molmo3-4B·Molmo3-8B 및 동일 Molmo 3 계열의 단순 크기·양자화·포맷·경미한 파생본. Qwen3·SigLIP 2 초기화와 MolmoPoint 점 지정 구조를 활용하되, 마스크·경계 보정·공간 출력과 두 단계 학습을 추가한 새 세대. 공식 4B·8B, 모델 카드 Apache-2.0, 발표 12/03·관찰 12/06 KST. 한국어 및 장치 성능 미확인. 근거: [2026-12-06 보고서](2026/12/2026-12-06.md)
- black-forest-labs/flung-8b 및 동일 언어 flow 계열의 양자화·포맷·경미한 파생본. 약 1T 토큰으로 처음부터 학습, 128토큰 블록의 동시 복원과 블록 단위 확정, Qwen3 토크나이저 별도. 공식 본체 7.9B·임베딩 포함 9.0B, 텍스트 입출력, 가중치 CC BY-NC 4.0. 발표 12/03·관찰 12/06 KST. 근거: [2026-12-06 보고서](2026/12/2026-12-06.md)
- InfiX-ai/InfiX-V1-base 및 같은 계열의 포맷·양자화·경미한 파생본. 13.36T 토큰 PACE 사전학습 중 폭·깊이 네 차례 확장과 데이터 조정. 공식 209B 전체·14B 활성, 256K 기본/최대 1M 확장 표기, 텍스트 베이스 모델, MIT. 카드 출시 12/01·관찰 12/06 KST. 근거: [2026-12-06 보고서](2026/12/2026-12-06.md)
- PramaLLC/BEN3 공개 다중 후보 생성기 및 같은 계열의 포맷·양자화·경미한 파생본. DINOv3 ViT-B/16·DPT 계열 디코더와 3개 후보 마스크를 평가하는 헤드, 이미지·영상 프레임 → 전경·알파. 상용 융합 모델은 공개판에 미포함. 카드 MIT 표기·타사 조건 별도, 정확한 전체 파라미터 미확인. 관련 논문 11/28 제출·관찰 12/06 KST. 근거: [2026-12-06 보고서](2026/12/2026-12-06.md)

### 2026-12-07

- microsoft/Aion-1.0-Instruct-2.3B 과 같은 세대의 ONNX·INT4·단순 크기·포맷·경미한 파생본. Phi Silica 후속의 약 2.29B, 21층 슬라이딩 윈도+7층 전체 어텐션, 32K 문맥 및 확장 학습 데이터. 초기 가중치 계보 미확인. 텍스트·도구 호출, 모델 카드 MIT, Windows 안내 11/13·Insider 시작 예정 12/04·관찰 12/07 KST. 근거: [2026-12-07 보고서](2026/12/2026-12-07.md)
- soketlabs/EKA-1 및 같은 계열의 포맷·양자화·경미한 파생본. RASLNet 52층(23 Mamba-2, 23 MoE, 6 MLA), 6.52T 토큰 사전학습, 26.3B 전체·3.6B 활성, 64K, Apache-2.0. 가중치 12/01 발표·관찰 12/07 KST. 근거: [2026-12-07 보고서](2026/12/2026-12-07.md)
- microsoft/Sico-GUI-0.8B·2B·4B·9B 와 동일 계열의 양자화·포맷·경미한 파생본. Qwen3.5 초기화와 상태 전이 그래프 기반 학습 데이터 재생성·교정의 반복 절차(4B 7회)를 결합한 별도 Android GUI 분기. 스크린샷·텍스트 → 동작, 4B 카드 MIT, 카드 출시 12/04·관찰 12/07 KST. 근거: [2026-12-07 보고서](2026/12/2026-12-07.md)
- salesforce-sovereign-intelligence/SOV-Omni-1-Mini 및 같은 계열의 포맷·양자화·경미한 파생본. Gemma 4 31B 위에 Whisper large-v3-turbo 특징 투영과 다회차 도구용 학습을 추가한 31.4B 영어 음성·텍스트 → 텍스트·함수 호출 분기. 음성 출력은 외부 TTS. Apache-2.0, 발표 12/03·관찰 12/07 KST. 근거: [2026-12-07 보고서](2026/12/2026-12-07.md)

### 2026-12-08

- CohereLabs/cohere-transcribe-2.0·2.0-nano 및 동일 계열의 vLLM 배치·크기·양자화·포맷·경미한 파생본. 새 FastConformer 변형과 GQA 디코더의 처음부터 학습, 시간 정렬 학습 및 자동 언어 감지를 확인한 주요 세대 변경. 2B·450M, 한국어 등 14개 언어 음성 → 전사와 타임스탬프, 네이티브 스트리밍 미지원, Apache-2.0. 공개 12/07·관찰 12/08 KST. 근거: [2026-12-08 보고서](2026/12/2026-12-08.md)
- GensPI/Vidu-S3의 Avatar·Editing Pro/Mini 및 같은 계열의 W4A8·INT8·포맷·경미한 파생본. 실시간 아바타·영상 편집의 본체+작업별 정제기 구조. Avatar 133B/24B 활성 또는 19B에 13B 정제기, Editing 125B/16B 활성 또는 12.8B에 6B 정제기. 공개 카드에 Game 없음. Community Model License에서 한국 제외, 별도 서면 허가 예외. 논문 제출 12/03·가중치 공개 안내 12/07·관찰 12/08 KST. 근거: [2026-12-08 보고서](2026/12/2026-12-08.md)

### 2026-12-09

- kyutai/DSWM·SCWM·VWM 및 같은 Beyond Pixels 연구 계열의 크기·양자화·포맷·경미한 파생본. MIRA 계열 영상 경로에 상태 토큰 경로와 상호 교차 어텐션, 독립 노이즈 학습을 추가한 DSWM이 대표. 논문 기준 1.19B, 행동·초기 관측 → 미래 영상·상태. 공식 저장소 기준 가중치 CC BY-NC-SA 4.0, 코드 MIT, DINOv3 별도. 12/04 UTC 논문 제출·12/09 KST 관찰. HF 공식 컬렉션 목록 확인, 개별 카드와 최초 다운로드 가능 시각 미확인. 근거: [2026-12-09 보고서](2026/12/2026-12-09.md)

### 2026-12-10

- google/magenta-realtime-3 및 동일 세대의 양자화·포맷·경미한 파생본. MRT2에 실시간 오디오용 인과적 인코더와 교차 어텐션을 더하고 320ms 앞 예측으로 학습. 공식 2.3B, 실시간 오디오와 스타일 → 48kHz 스테레오 반주. 카드 CC BY 4.0 및 추가 이용 조건, 코드 Apache-2.0. 발표 12/08·관찰 12/10 KST, Windows 실측 및 최초 HF 공개 전환 시각 미확인. 근거: [2026-12-10 보고서](2026/12/2026-12-10.md)
- weightspacelabs/theta-3B·1B·200M 및 동일 가중치 공간 계열의 크기·포맷·경미한 파생본. Weight Space Labs·University of St.Gallen, 약 5만 모델의 가중치 학습, 신경망 가중치 ↔ 잠재 표현. 3B 카드 MIT, 입력 모델의 라이선스 별도. 발표 12/08·관찰 12/10 KST, 임의의 대형 모델 복원 및 장치 성능 미검증. 근거: [2026-12-10 보고서](2026/12/2026-12-10.md)
- ideogram-ai/Ideogram-4.6-dev 및 동일 세대의 ComfyUI·양자화·포맷·경미한 파생본. 4.0과 같은 34층 단일 스트림 기반이나 참조 이미지 토큰을 받아 이미지 직접 편집을 수행. 본체 약 9.3B, 텍스트→이미지 및 텍스트+이미지→이미지. 모델 전용 가중치 약관, HF 동의형, 코드 Apache-2.0. 공개 12/09·관찰 12/10 KST, 공개 Dev와 호스팅 Precise Edit 구분, 초기 가중치·실측 미확인. 근거: [2026-12-10 보고서](2026/12/2026-12-10.md)

### 2026-12-11

- PaddlePaddle/PaddleOCR-VL-1.8과 PP-DocLayoutV4 문서 파싱 파이프라인 및 동일 세대의 포맷·양자화·경미한 파생본. 0.9B 인식 본체(HF 약 0.96B 집계)의 구조는 1.5/1.6과 동일하나, 별도 레이아웃 모델이 사각형 영역, 변형 및 지역·전역 읽기 순서를 모델링하는 변화로 선정. 이미지·문서 → 구조화된 텍스트, Apache-2.0. 12/03 공개·12/11 KST 관찰. 제작사 한국어 문자 지표와 실제 팩스 성능 구분. 근거: [2026-12-11 보고서](2026/12/2026-12-11.md)
- facebook/grog3d 및 같은 계열의 포맷·양자화·경미한 파생본. VGGT-Ω 점을 점→복셀 인코더로 받아 TRELLIS.2 디코더 기반 장면 메쉬를 생성하고, 재구성 예측에 맞춘 합성 데이터로 학습. 공식 Flow 모델당 1.35B(구조·형상·선택적 텍스처). FAIR Noncommercial Research License, 타사·재배포 구성 요소는 별도. 12/10 HF 갱신·12/11 KST 관찰, 최초 공개 전환 시각 미확인. 근거: [2026-12-11 보고서](2026/12/2026-12-11.md)
- facebook/loopmap 및 같은 계열의 포맷·양자화·경미한 파생본. VGGT-Ω을 공유 가중치로 반복하고 매 회 원래 이미지 특징을 다시 입력하며 무작위 반복 깊이로 학습. 약 1.15B(HF 가중치 집계), 이미지 → 점 지도·카메라 자세, FAIR Noncommercial Research License, HF 승인형. 논문 12/07 UTC 제출·12/11 KST 관찰, 가중치 실행·최초 공개 시각 미확인. 근거: [2026-12-11 보고서](2026/12/2026-12-11.md)

### 2026-12-12

- ACE-Music/ACE-Music-V1-Flash 및 같은 계열의 INT4·FP8·MLX·포맷·경미한 파생본. Qwen3.5-2B의 중간 반복 블록이 곡 계획·ABC 악보·음악 토큰을 만들고 DiT·오디오 디코더가 48kHz 스테레오로 출력. YuE2·ACE-Step 선행 작업과 구분. 언어 단계 2B, 합산 규모 미확인. Flash Community License, 코드 Apache-2.0. 코드 릴리스 12/11 UTC·관찰 12/12 KST. 근거: [2026-12-12 보고서](2026/12/2026-12-12.md)
- Aratako/Irodori-TTS-v5-Small 및 같은 세대의 크기·포맷·경미한 파생본. v4 대비 음색·스타일 조건 분리, 전용 설명 인코더와 앞 음성 인코더, 구간 태그 및 이어 말하기. 약 1.19B, 일본어 텍스트 → 음성, 카드 MIT·코덱 별도. HF 갱신 12/10 UTC·관찰 12/12 KST, 한국어 품질 미확인. 근거: [2026-12-12 보고서](2026/12/2026-12-12.md)
- Zyphra/ZAYA1.5-8B-Diffusion 및 같은 세대의 포맷·양자화·경미한 파생본. ZAYA1-8B 사전학습 가중치에서 시작해 가려진 블록 복원과 다음 토큰 예측을 병행 학습. 한 번의 실행에서 초안·순차 검증, 본체 8.8B/1.3B 활성·초안 헤드 0.67B 별도, Apache-2.0. 12/10 제작사 발표·관찰 12/12 KST. 전용 vLLM 실행 환경 필요, 사용자 환경 실측 없음. 근거: [2026-12-12 보고서](2026/12/2026-12-12.md)
- BILGEM-AI/Bilge-9B-base 및 동일 세대의 MLX·포맷·양자화·경미한 파생본. 터키어·영어·수학·코드 데이터로 처음부터 학습한 텍스트 완성 베이스, HF 텐서 약 9.03B. Bilge Community 1.0, HF 동의형. HF 갱신 12/11 UTC·관찰 12/12 KST, 최초 공개 전환 시각 미확인. 근거: [2026-12-12 보고서](2026/12/2026-12-12.md)

### 2026-12-13

- Cloudflare/clef-2 및 같은 세대의 포맷·양자화·경미한 파생본. Clef의 밀집 Qwen3.8-27B에서 시각 인코더 포함 Qwen4-35B-A3B 희소 백본으로 바꾸고 공동 스키마 헤드와 선택지 확률 출력을 유지한 주요 세대 변경. HF safetensors 약 56.82B 집계, Apache-2.0. Workers AI 출시 12/11·관찰 12/13 KST, 자체 평가와 사용자 환경 미실측 구분. 근거: [2026-12-13 보고서](2026/12/2026-12-13.md)
- adventists-ai/Sophon-Realtime-v2-29B 및 동일 세대의 4비트·MLX·GGUF·포맷·경미한 파생본. 동일 27B 가중치를 발화권 판단·추론·발화문 작성에 쓰고 별도 2B 합성부를 결합. 절 단위 협력과 짧은 추론을 새로 학습한 주요 세대 변경. Apache-2.0, 12/08 릴리스·12/13 KST 관찰. 한국어 카드 표기, 개인 장치 성능·한국어 평가 미확인. 근거: [2026-12-13 보고서](2026/12/2026-12-13.md)
- facebook/universal-brain-base·small·tiny·xtiny 및 같은 세대의 포맷·크기·경미한 파생본. 5종 뇌 기록을 장비별 토큰으로 바꾸고 공통 인코더로 가려진 신호와 자극 표현을 함께 학습. Base 인코더 85M·입력 투영 포함 약 130M, 현 공개판은 연구 자료 일부로 학습. CC BY-NC 4.0, 코드 MIT, 연구용. HF 대표 카드 12/09 UTC 갱신·12/13 KST 관찰. 근거: [2026-12-13 보고서](2026/12/2026-12-13.md)

### 2026-12-14

- wushuang98/Direct3D-V3·Direct3D-V3-1.1 및 같은 계열의 ComfyUI·정밀도·해상도·포맷·경미한 파생본. Direct3D-S2의 VAE 잠재 공간을 제거하고 SDF 복셀을 직접 학습·생성하는 방식과 카메라 보조 예측을 확인한 주요 세대 변경으로 첫 소개. 이미지·거친 메쉬 → 정제 메쉬, 파라미터 합계 미확인. 코드·원 가중치 카드 MIT, Qwen Turbo·DINOv3 조건 별도. 논문 제출 11/19 UTC, 1.1 생성 12/11 UTC, ComfyUI판 갱신 12/12 UTC·관찰 12/14 KST. 근거: [2026-12-14 보고서](2026/12/2026-12-14.md)
- manina-ai/Manina-4B-HD-1.0·1.1 및 같은 세대의 GGUF·양자화·포맷·경미한 파생본. Qwen3.5-4B 기반에서 별도 공간 위치 헤드로 우회해 한 번의 순전파로 대상 유무·경계·클릭 지점을 직접 추정하는 GUI 특화 분기. 논문 4B급·HF 가중치 집계 약 4.66B, 시각 토큰 최대 1,280개(1.0), Manina Research License 1.0 비상업 연구용. 논문 제출 12/01 UTC·카드 갱신 12/11 UTC·관찰 12/14 KST. 한국어 품질·로컬 성능 미검증. 근거: [2026-12-14 보고서](2026/12/2026-12-14.md)

### 2026-12-15

- fishaudio/realtime1-mini-thinker·realtime1-mini-atd 및 동일 계열 정밀도·포맷·경미한 파생본. Qwen3.5-35B-A3B 본체에 인과적으로 바꾼 오디오 인코더를 연결하고 음성·텍스트 중간 학습 및 모의 통화 RL을 결합했다. 별도 ATD가 차례 판단을 맡으며 Thinker 단독은 음성 입력→텍스트·도구 호출, 발화에는 별도 TTS 필요. 언어 백본 35B/3B 활성, HF 집계 Thinker 약 36.17B·ATD 약 4.86B. Fish Audio Community License 1.1, 호스팅 및 상용 조건 별도. 발표 12/14·관찰 12/15 KST, 한국어 및 로컬 실측 미확인. 근거: [2026-12-15 보고서](2026/12/2026-12-15.md)

### 2026-12-16

- llamaindex/OCRia-nano의 1.5 및 해당 세대 ONNX·포맷·경미한 파생본. 1.0 대비 HGNetV2-b0 LayoutNet, 축 방향 어텐션 표 구조 헤드, 검출부 변경과 다국어 인식 재학습을 확인한 주요 세대 변경. 전체 32M·OCR 부분 25.3M, CPU 문서 파싱, 수정 Open RAIL-M·LiteParse 별도 Apache-2.0. 발표 12/10·관찰 12/16 KST, 한국어 팩스·사용자 PC 미실측. 근거: [2026-12-16 보고서](2026/12/2026-12-16.md)
- thinkingmachines/Inkling-2-Mini·Mini-Base 및 해당 반복 구조의 정밀도·포맷·경미한 파생본. 24층 중 12층을 공유해 세 번 실행하고 전문가 가지치기 후 다시 학습한 주요 구조 분기. 26.4B 전체·3.4B 한 번 통과 기준·토큰당 5.4B 가중치 활성화, 이미지·텍스트→텍스트, 카드 Apache-2.0. Mini 발표 11/20·카드 갱신 12/11 UTC·관찰 12/16 KST, 한국어와 로컬 구동 미검증. 근거: [2026-12-16 보고서](2026/12/2026-12-16.md)

### 2026-12-17

- naklecha/caramel-2 및 같은 세대의 MLX·양자화·포맷·경미한 파생본. 텍스트 없이 학습한 Caramel-1 음성→음성에서 영어 텍스트→음성으로 입력·작업을 바꾼 주요 세대 변경. 본체 약 1.1B, 48kHz, 카드 Apache-2.0·NOTICE 확인. 발표 12/15(사이트 표기)·HF 생성 12/16 UTC·관찰 12/17 KST. 한국어·비Mac 구동 미검증. 근거: [2026-12-17 보고서](2026/12/2026-12-17.md)
- mrfakename/overtone Base·Small 및 같은 모델의 포맷·양자화·경미한 파생본. Mid/Side 복소 스펙트럼, Conv U-Net·축 방향 DiT와 2단계 flow matching으로 압축·대역 제한 스테레오를 48kHz 출력으로 보정. 30.8M·18.7M, 카드 Apache-2.0, 실험판. HF 생성 12/12·갱신 12/16 UTC·관찰 12/17 KST. 근거: [2026-12-17 보고서](2026/12/2026-12-17.md)

### 2026-12-18

- mistralai/NemoChonk-Nano-95B-A7B-Preview·NemoChonk-Flash-422B-A24B-Preview 및 동일 계열 크기·정밀도·포맷·경미한 파생본. NVIDIA 공동 사전학습 MoE, Nano 95.2B/6.7B 활성·Flash 422.1B/24.1B 활성, 텍스트·이미지→텍스트, 카드 1M 문맥. Mistral 5 Ecosystem Open-Weight License, 12/17 발표·12/18 KST 관찰. 근거: [2026-12-18 보고서](2026/12/2026-12-18.md)
- apple/FLiTo 1단계·4단계 및 같은 계열 포맷·경미한 파생본. 다단계 LiTo 교사로부터 이미지 감독 손실을 사용해 새 생성기를 학습, LiTo 잠재 토큰→3D Gaussian·메시. 전체 파라미터 미확인, 1단계 체크포인트 4.1GB, Apple AMLR 및 의존 모델 별도 조건. HF 갱신 12/17 UTC·관찰 12/18 KST. 근거: [2026-12-18 보고서](2026/12/2026-12-18.md)
- Maincode/Matilda-Quokka-1-40B 및 동일 구조의 정밀도·포맷·경미한 파생본. 기존 Qwen 27B 둘의 앞뒤 층을 새 Relay로 연결해 추가 사전학습·후학습한 주요 구조 분기. 공식 39.1B·96층, 텍스트→텍스트, 카드 Apache-2.0, HF 갱신 12/17 UTC·관찰 12/18 KST. 근거: [2026-12-18 보고서](2026/12/2026-12-18.md)

### 2026-12-19

- sabicap/sabi-noema-1.5 — Sabi-Noema 및 Qwen3.8-27B 기반. LoopRes 두 번째 경로, 별도 캐시·상태, 학습 라우터로 단순 미세조정과 구별. HF 약 27.36B, Apache-2.0. 기본 런타임에서 반복 경로가 생략될 수 있음. 12월 개발사 발표, 12/19 KST 관찰. 같은 계열의 BF16/GGUF·양자화는 별도 집계 제외. 근거: [2026-12-19 보고서](2026/12/2026-12-19.md)
- SteelmanLabs/Dexter-1-0.8B — Holo-3.1/Qwen3.5 기반, 별도 상태 분류 및 좌표·제스처 헤드를 사용한 VLA. 0.8B, Apache-2.0. 카드 12/10 공개, 12/19 KST 관찰. 같은 계열의 양자화·포맷 변환 제외. 근거: [2026-12-19 보고서](2026/12/2026-12-19.md)

### 2026-12-20

- facebook/DeFormer — 스테레오 혼합 음원에서 잠재공간의 시간·주파수 어텐션과 공용 디코더로 12종 스템 분리. 논문 155.8M, S 46.0M, M 152.5M은 한 계열. CC BY-NC 4.0, 12/16 UTC 논문·12/20 KST 관찰. 근거: [2026-12-20 보고서](2026/12/2026-12-20.md)
- GeneralReasoning/Relic-Y2K-20B-Chat — 2000년 이전 자료로 처음부터 사전학습하고 시대에 맞게 필터링한 중간학습을 추가. 로컬·전역 어텐션 배치가 일반 Qwen3와 다름. 약 20B, Apache-2.0, 12/17 UTC HF 생성·12/20 KST 관찰. Base·Chat 및 변환판은 한 계열. 근거: [2026-12-20 보고서](2026/12/2026-12-20.md)

### 2026-12-21

- nvidia/Nemotron-Labs-Cascade-3-30B-A3B — Cascade-2와 같은 Nemotron-3-Nano 기반, 약 100만 환경·과제로 Cascade RL 및 온폴리시 다영역 증류 확대. 표기 30B·활성 약 3B, 체크포인트 31.58B, OpenMDW 1.1. 12/18 발표, 12/21 KST 관찰. 같은 계열 파생·양자화 제외. 근거: [2026-12-21 보고서](2026/12/2026-12-21.md)
- google/gmr-v4 — TIPSv2 ViT-L에 교차 어텐션 회귀 헤드를 두어 얼굴 이미지에서 별도 GNM v4 헤드용 3D 파라미터 추정. FP32 TFLite 파일 약 1.87GB, Apache-2.0. HF 생성 12/16 UTC, 12/21 KST 관찰. 같은 계열의 변환판은 제외. 근거: [2026-12-21 보고서](2026/12/2026-12-21.md)

### 2026-12-22

- facebook/ActionMeshV2 — 고정 형태와 128개 변형 노드를 분리하고 영상 조건부 확산으로 움직임만 생성. 단일 움직임 모델이 메시·3D 가우시안을 지원하는 주요 구조 변경. 전체 파라미터 미확인, FAIR Noncommercial Research License. HF 생성 12/10 UTC, 논문 제출 12/17 UTC, 12/22 KST 관찰. 같은 세대의 포맷·양자화·경미한 파생본 제외. 근거: [2026-12-22 보고서](2026/12/2026-12-22.md)
- third-intelligence/edama-petit-0.1-31b-a3b — 일본어·영어 중심으로 처음부터 사전학습한 Mamba-2·어텐션 혼합 MoE. 약 31.2B 전체·3.2B 활성, Apache-2.0, 연구 프리뷰. HF 생성 12/14 UTC, 12/22 KST 관찰. 같은 계열의 포맷·양자화·경미한 파생본 제외. 근거: [2026-12-22 보고서](2026/12/2026-12-22.md)

### 2026-12-23

- TelegramMessenger/TinyASR — Zipformer·Zapformer 언어팩 및 원본 FP32·역양자화 체크포인트와 INT4 런타임을 한 배포 계열로 집계. YODAS v3 중심 학습, 한국어 Zapformer 원본 FP32 약 274.59MB·INT4 압축 36.0MiB, 전체 파라미터 미확인. GPL-3.0 이상(카드 설명), 12/17 UTC HF 생성·12/23 KST 관찰. 근거: [2026-12-23 보고서](2026/12/2026-12-23.md)
- Sandflow/dust-research-v1-9b·4b·2b — Qwen3.5 기반 후속 학습, 11만 개 이상 Sand3D 자산 자료와 실행 가능성·연결성·절대 스케일·외형·기하 보상 강화학습으로 주요 출력 기능 변경. 9B HF 약 9.41B, 카드 CC BY-NC 4.0. HF 9B 생성 12/04 UTC, 논문 제출 12/13 UTC·12/23 KST 관찰. 같은 계열 ComfyUI·크기·포맷·양자화·경미한 튜닝 제외. 근거: [2026-12-23 보고서](2026/12/2026-12-23.md)

### 2026-12-24

- nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16 — Dory1.0 대비 GDP·전체 어텐션 혼합 층, 적응형 반복 상태 갱신, 반복 조건, depth distillation을 도입한 주요 세대 변경. HF 약 4.116B, 영어 텍스트, 256K 문맥, OpenMDW 1.1. 공식 발표 12/22·12/24 KST 관찰. 동일 BF16·NVFP4·GGUF 및 경미한 파생본 제외. 근거: [2026-12-24 보고서](2026/12/2026-12-24.md)
- PrimeIntellect/INTELLECT-4 — DeepSeek-V4-Flash-Base 기반, 지속 Python 커널·컨텍스트 압축·하위 작업 위임을 학습한 RLM과 대규모 SFT·비동기 RL. 284B 전체·13B 활성, MIT. 12/18 발표·12/24 KST 관찰. 동일 MXFP8·BF16·포맷·경미한 파생본 제외. 근거: [2026-12-24 보고서](2026/12/2026-12-24.md)
- perplexity-ai/hydra-1-flash — GLM-5.3-Flash 기반, 약 212B 학습 토큰의 비동기 공동 조사 RL 및 지연·도구 비용 보상으로 주요 학습 목적 변경. HF 약 321.32B, MIT. HF 생성 12/15 UTC·논문 제출 12/21 UTC·12/24 KST 관찰. 동일 FP8·포맷·경미한 파생본 제외. 근거: [2026-12-24 보고서](2026/12/2026-12-24.md)

### 2026-12-25

- tencent/Hy4.1-flash — Hy4 대비 IndexPool·SWA hybrid attention, LatentMoE, N-gram Engram과 DFly2.1로 구조 변경. 220B 전체·약 12B 활성, Tencent Hy License 1.0, 텍스트·이미지→텍스트. HF 생성 12/22 UTC·12/25 KST 관찰. 동일 INT4·GGUF·포맷·경미한 파생본 제외. 근거: [2026-12-25 보고서](2026/12/2026-12-25.md)
- sensenova/SenseNova-Decision-4B — Qwen3.5-4B 백본에 선택·점수·경계 상자·영상 시간 구간 및 품질 예측 헤드를 추가해 비생성 구조화 출력으로 주요 구조 변경. HF 약 4.547B, Apache-2.0. HF 생성 12/21 UTC·공식 자료 발표 12/22~23·12/25 KST 관찰. 같은 계열 GGUF Q4/Q8·포맷·경미한 파생본 제외. 근거: [2026-12-25 보고서](2026/12/2026-12-25.md)
- inclusionAI/Agent-Venus-35BA3B·125BA6B — Qwen4-35B-A3B·Qwen3.8-Flash-Next 후학습, 환경·검증·자료 반복 개선, 권한 비교 사례와 단계별 안전 학습 결합. 개발사 35B/3B·125B/6B 활성, HF 저장 텐서 약 56.82B·180B(차이 원인 미확인). 35B Apache-2.0·125B Qwen Community 1.0. HF 생성 12/22 UTC·논문 제출 12/23 UTC·12/25 KST 관찰. 같은 계열 크기·포맷·양자화·경미한 파생본 제외. 근거: [2026-12-25 보고서](2026/12/2026-12-25.md)

### 2026-12-26

- bgub/pokka — Pokka 1.0·Mini를 한 계열로 집계. Pocket TTS 코드·Mimi 잠재 표현 활용, 다국어 처음부터 학습·Prefix-LM·flow head·Vocos·단일 패스 CFG 증류. 421M·Mini 91M(보코더 포함 120M), 한국어 포함 25·15개 언어. Apache-2.0, Mimi CC BY 4.0·음성 등 별도. HF 생성 12/11 UTC·12/26 KST 관찰. 동일 Q8·FP32·WebGPU·포맷·경미한 파생본 제외. 근거: [2026-12-26 보고서](2026/12/2026-12-26.md)
- inworld/voice-isolator-v1.5 — v1 64M 음성 본체에 약 66.8M의 별도 보컬 분기, 게이트·스테레오 채널 어댑터 및 보컬·반주 디코더를 추가한 주요 세대 변경. 오프라인 130.9M, Apache-2.0, 기존 실시간 58.2M은 동일. HF 생성 12/22 UTC·12/26 KST 관찰. 동일 포맷·양자화·경미한 파생본 제외. 근거: [2026-12-26 보고서](2026/12/2026-12-26.md)
- facebook/cowtracker2 — VGGT-Omega 특징 기반 지정점 단위 토큰과 공유 보조점, 별도 움직임 상태 헤드로 조밀 추적 구조 변경. FP32 가중치 3.9GB, 전체 파라미터 미확인. FAIR Noncommercial Research License. 논문 12/22 UTC·HF 생성 12/23 UTC·12/26 KST 관찰. 동일 포맷·양자화·경미한 파생본 제외. 근거: [2026-12-26 보고서](2026/12/2026-12-26.md)
- divergentlabs/alderson — 이벤트 인코더 및 개체별 상태 갱신 모델 결합, 로컬 HTTP/WAF·Cloud/IAM·Host/OS 분류. 임베딩 제외 활성 4.54M, 전체 규모와 초기 계보 미확인, Apache-2.0. HF 생성 12/23 UTC·12/26 KST 관찰. 동일 INT8·ONNX·포맷·경미한 파생본 제외. 근거: [2026-12-26 보고서](2026/12/2026-12-26.md)
- KingNish/Chotu-TTS-v0.3 — Kokoro 합성 데이터와 정렬을 활용한 자체 가중치 공유 Transformer·ConvNeXt 보코더, 3단계 학습. 792,489개, 영어, Apache-2.0 카드 표기·원천 자료 별도. HF 생성 11/26 UTC·갱신 12/25 UTC·12/26 KST 관찰. 동일 INT8·FP32·ONNX·포맷·경미한 파생본 제외. 근거: [2026-12-26 보고서](2026/12/2026-12-26.md)

### 2026-12-27

- klpeng/uce-gemma — UCE Gemma·Gemini·Llama Nemotron UCE 공동 개념 계열. Gemini 임베딩의 희소 오토인코더에서 개념을 추출하고 동결된 EmbeddingGemma 2·Nemotron 임베딩에 선형 예측 헤드를 학습한 별도 구조화 출력 분기. Gemma 319M 프로젝트 표기·62,311개 개념, Apache-2.0, 기타 UCE별 조건 별도. HF 생성 11/28 UTC·갱신 12/21 UTC·12/27 KST 관찰. 같은 계열의 단순 포맷·양자화·경미한 파생본 제외. 근거: [2026-12-27 보고서](2026/12/2026-12-27.md)
- zai-org/GLM-5.4 — 26 prelude·28층 중간 2회·24 coda의 Loop Transformer, DSA·MoE·시각 인코더·MTP. HF 약 753.99B, vLLM 약 32B 활성 표기, GLM-5.4 License. HF 생성 12/01 UTC·갱신 12/23 UTC·12/27 KST 관찰. 동일 BF16·MXFP8·양자화·포맷·경미한 파생본 제외. 근거: [2026-12-27 보고서](2026/12/2026-12-27.md)
- inclusionAI/Ling-3.3-flash — 3.2의 63 KDA+9 Gated MLA에서 63 KDA+9 CSA, 인덱서 32헤드·4배 압축·top-2048, 위치 한도 1,048,576으로 변경한 별도 세대. 560B 전체·25B 활성, HF 약 564.47B, 카드 MIT. HF 생성 12/24 UTC·12/27 KST 관찰. 동일 DSpark·FP8·양자화·포맷·경미한 파생본 제외. 근거: [2026-12-27 보고서](2026/12/2026-12-27.md)

### 2026-12-28
- vllm-sr/mobius-1 — 동일 FP8·INT4 및 양자화·포맷·경미한 파생본 포함. Muse-Glimmer 계보에서 LM 헤드를 판정 readout으로 변경하고 양방향 입력·독립 질문 블록 및 동결 핵심부의 확장 어댑터와 포인터/위치 헤드를 결합한 비생성형 멀티모달 판정 모델. 개발사 본체 약 28.4B, HF 언어 텐서 집계 약 26.51B, 전체 safetensors 약 60.32GB. Apache-2.0. HF 생성 12/22·갱신 12/25 UTC·12/28 KST 관찰. 근거: [2026-12-28 보고서](2026/12/2026-12-28.md)

### 2026-12-29
- facebook/stem-fission — Large·Small 및 dereverb를 동일 계열로 묶고 단순 양자화·포맷·경미한 파생본 제외. PupuM2D 사전학습 주파수별 특징으로 분리기를 조건화하는 스펙트럼 압축·변환기 및 단계별 MIMO 학습. Large 1,034M·Small 444M·dereverb 909M, 코드·가중치 MIT, 논문 12/17·HF 생성 12/24·관찰 12/29 KST. 근거: [2026-12-29 보고서](2026/12/2026-12-29.md)
- facebook/memor — 동일 공유 공간 기억 및 디코더의 단순 크기·양자화·포맷·경미한 파생본 포함. 기하·자세로 약 2.4T 토큰 사전학습, 양방향 또는 causal SceneMemory와 동결 백본의 작업별 디코더. 연구 6B, 카드 파일 합산 41.5GB, FAIR Noncommercial Research License, HF 동의형. HF 생성 12/07·논문 12/23·관찰 12/29 KST, 파일 직접 확인 미완료. 근거: [2026-12-29 보고서](2026/12/2026-12-29.md)

### 2026-12-30
- openbmb/MiniCPM-o-5_5 — 기존 MiniCPM-o 4.5 총 9B 밀집 기반에서 35B-A3B MoE 및 멀티모달 인식·발화·가변 추론·도구 호출을 같은 시간축에 배치하는 OmniAgent-Flow로 구조 변경. HF 35.94B BF16·71.89GB, 카드 Apache-2.0(독립 LICENSE URL 미확인), 중국어·영어. HF 생성 12/28·갱신 12/29 UTC·12/30 KST 관찰. GGUF·GPTQ·AWQ·보조 DSpark 및 경미한 파생 제외. 근거: [2026-12-30 보고서](2026/12/2026-12-30.md)
- inclusionAI/LLaDA3.0-Live — Ling3.0-tiny 기반 Thinker에 음성 인코더·Talker와 AR/블록 확산 공동 학습·동일 백본 자기 추측 디코딩을 추가한 음성 양방향 위임 분기. Thinker 7.9B/1.3B 활성, 전체 가중치 약 22.06GB, 전체 파라미터 미확인, 카드/코드 Apache-2.0, 중국어·영어. 논문 제출·HF 생성 12/28 UTC·12/30 KST 관찰. 동일 포맷·양자화·경미한 파생 제외. 근거: [2026-12-30 보고서](2026/12/2026-12-30.md)

### 2026-12-31
- ai-forever/Kandinsky3D-geo — DINOv3 특징 기반 BCC 격자 거친 생성·표면 정렬 상세 확산 및 희소 메시 디코딩, 2개 DiT·2개 VAE 디코더 7.33B/14.67GB, HF 카드 Apache-2.0·외부 가중치 별도. HF 생성 12/25·갱신 12/30 UTC·12/31 KST 관찰. 같은 기하 계열의 크기·양자화·포맷·경미한 파생 제외. 근거: [2026-12-31 보고서](2026/12/2026-12-31.md)
- ecogpt/preemptive-prompter — 문자·최근 편집 이벤트 RNN과 입력 행동/시간 특징을 결합해 초안 중 가역 계산 시작 점수화, 1,106,720개·JSON 2.95MB, Noncommercial License 1.0. HF 생성·갱신 12/29 UTC·12/31 KST 관찰. 동일 모델 JavaScript·Swift·Kotlin·포맷·경미한 파생 제외. 근거: [2026-12-31 보고서](2026/12/2026-12-31.md)
- plasmova/Superintelligence-1 — 20B 토큰 자체 사전학습 20층 72.9M 디코더, GQA·value residual·gated attention·SAPO 후학습, 공개 v1.1에 Block AttnRes 미적용. HF FP32 72,903,680개·291.65MB, Apache-2.0. HF 생성 12/25·갱신 12/27 UTC·12/31 KST 관찰. 동일 GGUF·포맷·양자화·경미한 파생 제외. 근거: [2026-12-31 보고서](2026/12/2026-12-31.md)

### 2027-01-01
- ByteDance/DreamLite2 — 기존 DreamLite 후속, 이미지 생성·단일/복수 이미지 지시 편집 통합, 20층 hybrid DiT(4 full·16 linear) 및 4단계 Mobile 증류. DiT 0.39B, Mobile 세 가중치 약 2.53GB, HF CC BY-NC 4.0·코드 Apache-2.0. HF 생성 12/30·갱신 12/31 UTC·1/1 KST 관찰. Base/Mobile 동일 계열 및 포맷·양자화·경미한 파생 제외. 근거: [2027-01-01 보고서](2027/01/2027-01-01.md)
- Agnes-AI/Agnes-3.1-Flash — 3.0 72층에서 48층(36 delta·12 sparse), 1M 설정, 4-stream residual·n-gram 및 반복 블록으로 주요 구조 변경. 언어 본체 42B/4.4B 활성, 저장 63.62B·127.25GB, Apache-2.0. HF 생성·갱신 12/31 UTC·1/1 KST 관찰. 같은 3.1 계열 크기·포맷·양자화·경미한 파생 제외. 근거: [2027-01-01 보고서](2027/01/2027-01-01.md)
- riverai-org/River-1-Base — 62층 SWA/projected MLA, DS-mHC·latent MoE·Engram; 카드 2.66T/52.8B 활성, HF 5.323TB, River Open Model License(명명·사용 정책 포함). HF 생성·갱신 12/31 UTC·1/1 KST 관찰. Base 및 같은 계열 크기·포맷·양자화·경미한 파생 제외. 근거: [2027-01-01 보고서](2027/01/2027-01-01.md)
- XingChen-AGI/Xing4.1-Flash — 4.0에서 45층 MLA+DSA+IndexShare(4층마다 top-k 공유) 및 1M 위치·TeleGym 후학습으로 주요 변경. 카드 285B/17B 활성, HF 286.11B·572.31GB, 카드 Apache-2.0(HF LICENSE URL 404). 생성 12/30·갱신 12/31 UTC·1/1 KST 관찰. 동일 크기·포맷·양자화·경미한 파생 제외. 근거: [2027-01-01 보고서](2027/01/2027-01-01.md)

### 2027-01-02
- arcee-ai/Neo-Flash-Base·Neo-Lite-Base — Flash 426B(단일 통과 7.04B 활성·반복 포함 13.19B 가중치 활성), 48층 중 24층 3회 반복·학습 gate·18T 토큰; Lite 206B/4.07B 활성·65T 토큰, 512 routed experts. HF BF16 각각 852.15·412.65GB, OpenMDW 1.1. HF 생성·갱신 1/1 UTC·1/2 KST 관찰. 같은 Neo 계열 크기·후학습·포맷·양자화·경미한 파생 제외. 근거: [2027-01-02 보고서](2027/01/2027-01-02.md)
- inclusionAI/GroovaMusic — 공개 Producer의 연속음악 잠재 표현 자기회귀 예측 및 MSVAE 48kHz stereo 디코딩, 감독·교란·강화학습. 가중치 합계 12.38GB, 전체 파라미터 미확인, GroovaMusic Academic Research License(비상업 학술 연구만, 서비스 운영 금지). HF 생성 12/17·갱신 12/31, 논문 12/30 UTC·1/2 KST 관찰. 같은 Producer 계열 포맷·양자화·경미한 파생 제외; Composer 미포함. 근거: [2027-01-02 보고서](2027/01/2027-01-02.md)
- google/gnm-v4 — GMR v4의 이미지 회귀와 다른 독립 파라메트릭 통계 기하 생성 모델, 3D 스캔 및 해부학 자료 기반 Head/Body/OpenXR Head. NPZ 각각 53.84·78.73·33.61MB, Apache-2.0. HF 생성 12/15·갱신 12/21 UTC·1/2 KST 관찰. 구성·표현·포맷 변형은 한 계열. 근거: [2027-01-02 보고서](2027/01/2027-01-02.md)
