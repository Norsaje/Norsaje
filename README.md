![Kirill Zinchenko · Machine Learning Engineer](./assets/en-dark.svg#gh-dark-mode-only)![Kirill Zinchenko · Machine Learning Engineer](./assets/en-light.svg#gh-light-mode-only)

[CV in Russian][CV in Russian] &emsp; [Telegram][Telegram] &emsp; [Email][Email] &emsp; [Русский][Русский]

I build **multi-agent systems at Sber**. I pretrained and deployed a model for our audit assistant and designed how agents divide the work, choose tools and verify results. I also deployed a multimodal agent that other teams use to analyze images and text.

In my own research, I’m pretraining an **agent dynamics model** to predict what an agent will do next and how that action will change its state.

##  Selected projects

**[Celerity][Celerity]** &ensp; <samp>C++ · ONNX Runtime · CLIP</samp>
One query searches images, video frames and speech transcripts. I built an [IVF‑PQ index][IVF‑PQ index] that selects up to 200 candidates for a top‑10 query, then reranks them using the original vectors.

**[HR Docs][HR Docs]** &ensp; <samp>Qwen · FastAPI · PostgreSQL</samp>
Applicants upload documents from their phones. Qwen extracts the fields, and the reviewer sees them alongside the scan. A field is [verified][verified] only when a checksum or the PDF’s text layer confirms the value.

**[Secure Chatbot][Secure Chatbot]** &ensp; <samp>FAISS · YandexGPT</samp>
A knowledge base assistant with moderation before and after generation. A single [trace ID][trace ID] shows which checks ran, whether retrieval succeeded and where a request was blocked.

##  Recognition

**SberBusinessVibe 2026** &ensp; Winner
I paired my own OCR system with Qwen to extract data from job applicants’ documents.

**I Am a Professional** &ensp; Programming olympiad winner

**Yandex Cup** &ensp; Top 40 in analytics
**Yandex ML Challenge** &ensp; Top 50

##  Earlier work

**Exine** &ensp; <samp>2025</samp>
I shipped an LLM router that selects a model and provider for each request based on domain, context, cost and service-level requirements.

**Eco Scan** &ensp; <samp>2024–2025</samp>
I led the ML work on detecting defects in urban infrastructure. I wrote labeling guidelines, trained detection and segmentation models in PyTorch and deployed them for city pilots.

[Celerity]: https://github.com/Norsaje/Celerity
[IVF‑PQ index]: https://github.com/Norsaje/Celerity/blob/62ed495fa6d997d6721d7d8355bcabe00f98572a/src/ann/IndexIVFPQ.cpp#L50-L94
[HR Docs]: https://github.com/Norsaje/HR_Docs
[verified]: https://github.com/Norsaje/HR_Docs/blob/c093d6bd561e824e4f0d0d4d0ce54f7176adbf16/docs/architecture.md#пояснения
[Secure Chatbot]: https://github.com/Norsaje/Secure_chatbot
[trace ID]: https://github.com/Norsaje/Secure_chatbot/blob/cc8d91dab56df768c6415af1722a2bf17b66abc0/orchestrator/main.py#L40-L71
[CV in Russian]: ./Kirill_Zinchenko_ML_Engineer_RU.pdf
[Telegram]: https://t.me/MOJEMI
[Email]: mailto:norsajeo@gmail.com
[Русский]: ./README_ru.md
