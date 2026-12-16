# ai-learning-from-feedback

# AI Learning from Feedback / Обучение ИИ на обратной связи

Цель: перенос корректирующего опыта между моделями через текстовые инструкции без изменения весов. Начните с [AGENTS.md](AGENTS.md).

Первый кейс: [Empirical Evidence First](experiences/0001-empirical-first/learned-rule.md). Цикл: задача → исходный ответ → обратная связь → улучшенный ответ → рефлексия → правило → независимый тест. Репозиторий methodology хранит общие методы; здесь хранится конкретный опыт. Статус: пользователь одобрил улучшенный подход; независимый перенос и исторические численные утверждения пока не проверены.

## Методологии

- [Sequential Dialogue Learning (SDL)](methodologies/sequential-dialogue-learning/README.md) — пошаговое обучение на истории диалога с обновлением памяти после каждого шага. [Промпт](methodologies/sequential-dialogue-learning/PROMPT.md), [формат состояния](methodologies/sequential-dialogue-learning/STATE.md).
