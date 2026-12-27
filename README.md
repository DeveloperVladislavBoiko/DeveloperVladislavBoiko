<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:7c3aed&height=220&section=header&text=Владислав%20Бойко&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Senior%20NLP%20Engineer%20·%20Deep%20Learning&descAlignY=60&descSize=20)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=1000&color=7C3AED&center=true&vCenter=true&width=760&lines=Строю+LLM-системы+для+понимания+и+генерации+текста;Fine-tuning+трансформеров+и+RAG-пайплайны;От+исследования+до+продакшена+на+Python+и+PyTorch)](https://git.io/typing-svg)

</div>

---

## 🧠 О себе

Senior NLP-инженер с фокусом на **большие языковые модели**, **извлечение знаний** и **ML-системы, которые работают в проде**. Я соединяю исследовательский подход с инженерной дисциплиной: эксперименты воспроизводимы, модели оптимизированы под latency и стоимость, а сервисы наблюдаемы и масштабируемы.

- 🎯 **Задачи:** классификация, NER, семантический поиск, суммаризация, QA, диалоговые агенты
- ⚙️ **Инженерия:** пайплайны обучения и инференса, MLOps, A/B-тестирование моделей
- 🔬 **Исследования:** дообучение (LoRA / PEFT, RLHF/DPO), оценка качества, работа с датасетами
- 🚀 **Продакшен:** API на FastAPI, контейнеризация, мониторинг дрейфа данных

---

## 📊 Ключевые результаты

<div align="center">

| Направление | Результат |
|:---:|:---:|
| 🧩 Точность классификации | **[+X]%** относительно baseline |
| ⚡ Ускорение инференса | **[X]×** за счёт квантизации и батчинга |
| 💸 Снижение стоимости | **[X]%** экономии на GPU |
| 🗂️ Качество retrieval | **[X]** nDCG@10 в RAG-системе |

</div>

---

## 🛠️ Технологический стек

<div align="center">

**Языки и ML**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/🤗_Transformers-FFD21E?style=for-the-badge&logoColor=black)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=for-the-badge&logo=spacy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

**LLM и данные**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

**Инфраструктура**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---
## 🧭 Избранные проекты

### 🔹 LLM-агент для разбора недоставленных документов в ЭДО
Мультиагентный разбор обращений поставщиков: агент по номеру обращения читает карточку и статус отправки, при неполном статусе сам решает, нужно ли читать журнал попыток, а затем проверяет ссылки на события и собирает черновик рекомендации со ссылками для оператора.
- **Архитектура:** граф на LangGraph с одной модельной развилкой; вычисление активной попытки по связям событий в коде; проверка ответа перед выдачей
- **Модель:** GigaChat 3 Lightning (10B / 1.8B active), локальный vLLM на 2× L40S, function calling с валидацией аргументов
- **Дообучение:** PEFT LoRA (rank 16, alpha 32) на обезличенных траекториях, экспертная разметка, MLflow для воспроизводимости
- **Результат:** 82% → 92% на разрешимом holdout относительно правил; p50 в секундах, p99 в пределах бюджета ~10 с
- **Наблюдаемость:** трейсы по шагам графа, Prometheus / Grafana, еженедельный разбор с экспертами поддержки

`Python` `LangGraph` `FastAPI` `vLLM` `PEFT / LoRA` `MLflow` `PostgreSQL` `Prometheus` `Grafana`

### 🔹 Подсказки по подписи и МЧД
RAG-сервис, который по вопросу пользователя находит применимое правило в справочных материалах и формирует ответ на его основе.
- **Retrieval:** Qdrant, поиск по справке с последующей генерацией через GigaChat
- **Результат:** [X] — добавьте метрику, если она есть

`Python` `GigaChat` `Qdrant` `RAG`

---

## 📈 Статистика GitHub

<div align="center">

![Stats](https://github-readme-stats.vercel.app/api?username=DeveloperVladislavBoiko&show_icons=true&theme=tokyonight&hide_border=true)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=DeveloperVladislavBoiko&layout=compact&theme=tokyonight&hide_border=true)

</div>

---

## 🎓 Образование

- **Казанский (Приволжский) федеральный университет** — Математика и компьютерные науки
- **Югорский физико-математический лицей** — углублённая математика и информатика

---

## 📫 Связаться

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/VladislavBoikoTelegram)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vladislavboikowork@mail.ru)
[![VK](https://img.shields.io/badge/VK-0077FF?style=for-the-badge&logo=vk&logoColor=white)](https://vk.com/vladislavboikovk)

**Открыт к интересным NLP / LLM-проектам и консультациям.**

</div>
