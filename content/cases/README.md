# Кейсы файлами

Каждый файл `*.md` в этой папке становится страницей `/cases/<slug>/` и попадает в список кейсов
(после кейсов из `content.py`). Черновики готовит CRO-агент Офиса; Олег проверяет и загружает файл сюда.

Чтобы спрятать кейс, не удаляя файл: `status: draft`.

```markdown
---
slug: first-ai-agent-in-three-days
short: First AI agent in three days        # короткое имя (хлебные крошки, «Other cases»)
title: Длинный заголовок кейса
seo_title: Case: ... (≤ 62 символов)
seo_desc: 140–160 символов для Google
industry: B2B services
client: Описание клиента без названия, города и сумм
role: Fractional Chief Innovation Officer
duration: 3 weeks
badge: AI                                  # Flagship / Data & Ops / Revenue / Finance / Strategy / AI …
metrics: 3 days | to the first working agent ;; 6 h | saved per week ;; 100% | drafts reviewed by people
scope: 4 | data sources ;; 2 | teams          # необязательно
stack: Python, Google Sheets, Claude API
date: 2026-12-15
status: publish
---

## Challenge
Один-два абзаца.

## What we did
### Заголовок шага
Текст шага.

### Ещё шаг
Текст.

## Results
- Результат один
- Результат два

## What didn't go to plan
Честно, что пошло не так.

## Lesson
Одна фраза-вывод.
```
