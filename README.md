# freeman-agentos-skills

Skills для AgentOS / Claude Code. Это рабочие реализации скиллов, которые используются в моих агентах (Homer, Marketer, Edith).

Автор: [Александр Фриман](https://github.com/FreemanAlexander).

## Содержимое

| Skill | Что делает | Состояние |
|---|---|---|
| _будет наполнено_ | | |

## Установка

```bash
git clone https://github.com/FreemanAlexander/freeman-agentos-skills.git
cd freeman-agentos-skills

# Один скилл:
ln -s "$(pwd)/skills/<skill-name>" ~/.claude/skills/<skill-name>

# Все сразу:
for d in skills/*/; do
  name=$(basename "$d")
  ln -s "$(pwd)/$d" ~/.claude/skills/$name
done
```

## Структура скилла

```
skills/<skill-name>/
├── SKILL.md           # frontmatter + описание + триггеры + примеры
├── scripts/           # исполняемые скрипты (если есть)
├── references/        # справочные .md (если есть)
└── README.md          # установка и настройка (опционально)
```

См. [spec/skill-format.md](spec/skill-format.md) для деталей.

## Лицензия

MIT. См. [LICENSE](LICENSE).
