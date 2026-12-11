### 안녕하세요, 실용적인 LLM 경량화와 고성능 추론 시스템을 구축하는 AI 엔지니어 **orthia194**입니다. 🚀

8GB VRAM과 같은 제한된 로컬 환경에서도 빠르고 정확하게 동작하는 한국어 언어모델을 만들기 위해, **모델 프루닝(Pruning)·지식 증류(KD)·양자화(AWQ)·강화학습(GRPO) 및 추론 가속화(Speculative Decoding)** 전 과정을 직접 실험하고 구현합니다.

---

### 🎯 핵심 연구 및 엔지니어링 분야
* **LLM 경량화 및 최적화:** Width-Only Structural Pruning, 2-Stage Knowledge Distillation, Model Soup, 4-bit AWQ Quantization
* **추론 가속화 및 정렬(Alignment):** Speculative Decoding(0.3B Draft 모델 결합), GRPO 기반 추론·판사(Judge) 모델 정렬
* **데이터 파이프라인 및 RAG:** Zero-Leakage 합성 데이터 구축(Qwen2.5-32B 활용), 엔터프라이즈 RAG 및 LLMOps 아키텍처

---

### 🏆 주요 포트폴리오 및 산출물

| 구분 | 저장소 / 허깅페이스 | 핵심 내용 및 성과 |
| :--- | :--- | :--- |
| **🧪 심화 사이드 프로젝트** | `orthia194/sideproject` | • **7B → 5.15B 경량화:** 원본 대비 84.5% 성능 유지, Ko-Judge 82.5% 달성<br>• **GRPO & Speculative Decoding:** 추론 속도 향상 및 판단·계산 특화 모델 구현 |
| **📚 학습·실험 아카이브** | `orthia194/aiffel-study` | • 265+ 커밋 규모의 PyTorch, 데이터 파이프라인, vLLM, LLMOps 실무 정리 노트 |
| **🤗 Hugging Face Hub** | `huggingface.co/orthia` | • 직접 튜닝·양자화한 경량 모델 **20종** 및 한국어 합성 데이터셋 **6종** 공개 배포 |

> 💡 각 저장소는 아래 **Pinned(고정된 저장소)** 카드를 클릭하시면 바로 이동하실 수 있습니다.

---

### 🛠️ Tech Stack

| 분야 | 사용 기술 및 프레임워크 |
| :--- | :--- |
| **Language & Core** | `Python` `PyTorch` `Hugging Face Transformers` `PEFT` `TRL` |
| **Optimization & Serving** | `AWQ` `vLLM` `Speculative Decoding` `Knowledge Distillation` `Structural Pruning` |
| **RAG & LLMOps** | `LangChain` `Docker` `FastAPI` `Streamlit` `Google Colab (A100)` `RunPod` |

