# OpenAI Cookbook для HR: Руководство по созданию ассистента анализа резюме

Адаптация OpenAI Cookbook для создания HR-ассистента, который анализирует резюме и сопоставляет навыки кандидатов с требованиями вакансий.

## 🎯 Цель проекта

Создать интеллектуального ассистента для рекрутеров, который:
- Автоматически извлекает навыки из резюме
- Сопоставляет их с требованиями вакансий
- Оценивает соответствие кандидата позиции
- Предоставляет структурированную обратную связь

## 📚 Ключевые техники из OpenAI Cookbook

### 1. Семантический поиск с эмбеддингами
**Файл:** `examples/Semantic_text_search_using_embeddings.ipynb`
**Применение:** Поиск похожих навыков и опыта работы

```python
def match_skills(resume_skills, job_requirements):
    resume_embedding = get_embedding(resume_skills)
    job_embedding = get_embedding(job_requirements)
    
    similarity = cosine_similarity(resume_embedding, job_embedding)
    return similarity
```

### 2. Классификация с использованием эмбеддингов
**Файл:** `examples/Classification_using_embeddings.ipynb`
**Применение:** Категоризация кандидатов по уровню соответствия

### 3. Мета-промптинг для улучшения качества
**Файл:** `examples/Enhance_your_prompts_with_meta_prompting.ipynb`
**Применение:** Создание структурированных промптов для анализа резюме

## 🚀 Quick Start

1. **Установка зависимостей:**
```bash
pip install openai pandas numpy scikit-learn
```

2. **Базовый анализ резюме:**
```python
import openai
from sklearn.metrics.pairwise import cosine_similarity

def analyze_resume(resume_text, job_requirements):
    # Получение эмбеддингов
    resume_embedding = get_embedding(resume_text)
    job_embedding = get_embedding(job_requirements)
    
    # Расчет соответствия
    similarity = cosine_similarity([resume_embedding], [job_embedding])[0][0]
    
    return {
        "match_score": similarity,
        "status": "good_match" if similarity > 0.8 else "partial_match"
    }
```

3. **Улучшенный HR-промпт:**
```python
def create_hr_prompt(resume, vacancy):
    return f"""
Ты опытный HR-специалист. Проанализируй соответствие кандидата вакансии.

РЕЗЮМЕ:
{resume}

ТРЕБОВАНИЯ ВАКАНСИИ:
{vacancy}

ЗАДАЧА: Оцени по критериям:
1. Технические навыки (0-10)
2. Опыт работы (0-10) 
3. Образование (0-10)
4. Мягкие навыки (0-10)

Ответ в JSON:
{{
  "technical_skills": {{"score": X, "details": "..."}},
  "experience": {{"score": X, "details": "..."}},
  "education": {{"score": X, "details": "..."}},
  "soft_skills": {{"score": X, "details": "..."}},
  "overall_match": X,
  "missing_skills": ["навык1", "навык2"],
  "recommendation": "accept/reject/interview"
}}
"""
```

## 📁 Полезные файлы из Cookbook

- `examples/Semantic_text_search_using_embeddings.ipynb` - Семантический поиск навыков
- `examples/Classification_using_embeddings.ipynb` - Классификация кандидатов
- `examples/Enhance_your_prompts_with_meta_prompting.ipynb` - Улучшение промптов
- `examples/Question_answering_using_embeddings.ipynb` - Q&A система для HR
- `examples/Entity_extraction_for_long_documents.ipynb` - Извлечение данных из резюме

## 🛠️ Следующие шаги

1. Изучить базовые примеры с эмбеддингами
2. Создать датасет резюме и вакансий для тестирования
3. Разработать систему оценки качества сопоставлений
4. Добавить поддержку множественных критериев оценки
5. Интегрировать с системами учета кандидатов (ATS)

## 💡 Дополнительные возможности

- **Анализ тональности** для оценки мотивации кандидата
- **Извлечение именованных сущностей** для структурирования данных резюме
- **Многоязычная поддержка** для международного рекрутинга
- **Интеграция с API рекрутинговых платформ**

---

**Автор:** Evgenii Ivanov (@patriot-33)
**Базируется на:** OpenAI Cookbook