<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ru-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/ru-light.svg">
  <img src="./assets/ru-dark.svg" width="100%" alt="Кирилл Зинченко · Инженер машинного обучения">
</picture>

[Резюме][Резюме] &emsp; [Telegram][Telegram] &emsp; [Почта][Почта] &emsp; [English][English]

В **Сбере** разрабатываю **мультиагентные системы**. Предобучил и внедрил модель для помощника аудиторов. Разработал логику распределения задач между агентами, выбора инструментов и проверки результатов. Запустил мультимодального агента, который помогает другим командам анализировать тексты и изображения.

Самостоятельно исследую **динамику агентов**. Предобучаю модель, которая прогнозирует действия агента и смену его состояний при выполнении задачи.

##  Избранные проекты

**[Celerity][Celerity]** &ensp; <samp>C++ · ONNX Runtime · CLIP</samp>
Поиск по изображениям, кадрам видео и расшифровкам речи. Написал собственный [индекс IVF‑PQ][индекс IVF‑PQ]. Для топ‑10 он отбирает до 200 кандидатов и пересчитывает расстояния по исходным векторам.

**[HR Docs][HR Docs]** &ensp; <samp>Qwen · FastAPI · PostgreSQL</samp>
Соискатель загружает документы с телефона. Qwen извлекает данные, а оператор видит их рядом с оригиналом. Для [проверки полей][проверки полей] система использует контрольные суммы или текстовый слой PDF.

**[Secure Chatbot][Secure Chatbot]** &ensp; <samp>FAISS · AliceAI</samp>
Ассистент ищет документы в базе знаний и проверяет запрос пользователя и ответ модели. По одному [trace ID][trace ID] видно, удалось ли получить контекст и на каком этапе сработала модерация.

##  Соревнования

**СберБизнесВайб 2026** &ensp; Победитель
Объединил собственную систему OCR и мультимодальную модель Qwen для разбора документов соискателей.

**«Я — профессионал»** &ensp; Победитель олимпиады по программированию

**Yandex Cup** &ensp; Топ‑40 в аналитике
**Yandex ML Challenge** &ensp; Топ‑50

##  Предыдущий опыт

**Exine** &ensp; <samp>2025</samp>
Внедрил маршрутизатор LLM. Для каждого запроса он выбирает модель и провайдера с учётом предметной области, контекста, стоимости и SLA.

**Eco Scan** &ensp; <samp>2024–2025</samp>
Отвечал за ML в системе обнаружения дефектов городской инфраструктуры. Составил инструкции по разметке, обучил модели детекции и сегментации на PyTorch и развернул их для пилотных запусков в городах.

[Celerity]: https://github.com/Norsaje/Celerity
[индекс IVF‑PQ]: https://github.com/Norsaje/Celerity/blob/62ed495fa6d997d6721d7d8355bcabe00f98572a/src/ann/IndexIVFPQ.cpp#L50-L94
[HR Docs]: https://github.com/Norsaje/HR_Docs
[проверки полей]: https://github.com/Norsaje/HR_Docs/blob/c093d6bd561e824e4f0d0d4d0ce54f7176adbf16/docs/architecture.md#пояснения
[Secure Chatbot]: https://github.com/Norsaje/Secure_chatbot
[trace ID]: https://github.com/Norsaje/Secure_chatbot/blob/cc8d91dab56df768c6415af1722a2bf17b66abc0/orchestrator/main.py#L40-L71
[Резюме]: ./Kirill_Zinchenko_ML_Engineer_RU.pdf
[Telegram]: https://t.me/MOJEMI
[Почта]: mailto:norsajeo@gmail.com
[English]: ./README.md
