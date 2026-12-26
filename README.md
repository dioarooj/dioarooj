## Hi, I'm Arooj

I'm a cognitive scientist working on NLP and machine learning for conversations between people and robots, and between people and AI. I want to know how well language models pick up emotion, engagement and intent in dialogue, and I test them against human data.

Right now I'm a researcher at the University of Potsdam, running human–robot interaction studies with the Furhat social robot. I come to this from cognitive science and clinical psychology, and I also build and evaluate the models myself.

### Projects

| Project | What it is |
|---|---|
| [Emotion in Dialogue](https://github.com/dioarooj/emotion-in-dialogue) · [demo](https://huggingface.co/spaces/Aro231/emotion-in-dialogue) | Does emotion recognition trained on social media work on conversation? I compare TF-IDF, fine-tuned DistilRoBERTa, a zero-shot LLM and PyTorch models trained from scratch, including LoRA. One model runs as an API with Docker, Kubernetes manifests tested in CI, drift monitoring and A/B testing. There is also a time-series study of a published mood diary. |
| [Empathy in LLMs](https://github.com/dioarooj/empathy-in-llms) | Do small open LLMs respond with empathy, and can an LLM judge tell? I test the judge against a model trained on human empathy ratings, then try retrieval (RAG) and an agent that critiques and revises its own replies, written by hand and again in LangGraph. |
| [Conversation Emotion Timeline](https://github.com/dioarooj/conversation-emotion-timeline) · [demo](https://huggingface.co/spaces/Aro231/conversation-emotion-timeline) | A tool for HRI user studies. Upload a session transcript and see how each speaker's emotions change over the conversation. The model runs in the browser. A Node.js and SQLite backend handles studies with many sessions, and a DuckDB pipeline tests and transforms the research data. |
| [Emotion recognition on many devices](https://github.com/dioarooj/jax-parallel-training) | An emotion classifier trained with six parallel strategies in plain JAX, including tensor parallelism, ZeRO-1 and FSDP. Tests compare every strategy with single-device training. |
| [OwnPosture](https://github.com/dioarooj/ownposture) · [demo](https://ownposture-arooj.netlify.app) | Webcam posture feedback that runs in the browser and stores no video. The decision logic is tested on simulated people. |

### What I work with

- Research interests: dialogue systems, emotion and engagement recognition, evaluating large language models, NLP for mental health
- ML and NLP: Python, PyTorch, JAX, Hugging Face Transformers, scikit-learn, LoRA, RAG, LangChain, LangGraph
- Backend and data: FastAPI, Node.js, SQL (DuckDB, SQLite), Docker, Kubernetes, GitHub Actions
- Statistics: R, mixed-effects models, experimental design, A/B testing, time series
- Web: React, TypeScript, Transformers.js

MSc Cognitive Science. I speak English and German (B1), live in the Berlin area, and I'm open to roles in Berlin or remote.

### Contact

[LinkedIn](https://www.linkedin.com/in/aroojmushtaq25) · [Hugging Face](https://huggingface.co/Aro231)
