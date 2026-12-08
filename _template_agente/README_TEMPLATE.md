# Como instanciar um agente novo a partir deste template

Só com ok do usuário (ver `../orquestrador/AGENTS.md`).

1. Copiar esta pasta inteira para onde o time de agentes mora, com o nome do agente novo.
2. `AGENTS.md` é o texto único (molde enxuto, até ~60 linhas): preencher todo `{{...}}`
   (quem é, escopo, regras específicas, tabela "Etapa → skill/checklist"). Toda etapa de
   trabalho aponta a skill, template ou checklist que manda nela.
3. `CLAUDE.md` fica `@AGENTS.md` + só o que vale no Claude Code. Nunca duplicar texto:
   o Claude Code lê `CLAUDE.md` (que importa o `AGENTS.md`); OpenCode e Hermes leem `AGENTS.md`.
4. `opencode.json`: se tiver o campo `instructions`, só `["AGENTS.md"]`. Troque a pasta de
   exemplo pelas suas.
5. `LICOES.md` na raiz: 1 linha por lição. `memoria_local/` fica só com o `LEIA-ME.md`.
6. Skill específica do agente vai em `.claude/skills/<nome-skill>/`.
7. Detalhe longo (tabelas, passo a passo) vai em `docs/detalhe.md`, apontado por 1 linha.
8. Registrar o agente novo em `../catalogos/agentes.md`.
