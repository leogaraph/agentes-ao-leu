# Novidades

Mais recente em cima. Pra atualizar o seu time sem perder o que é seu, veja
[Atualizar pra versão nova](README.md#atualizar-pra-versão-nova).

## 2026-12-08

- **Molde enxuto de agente** (`_template_agente/` e `orquestrador/`): o `AGENTS.md` é o texto
  único, curto (até umas 60 linhas), com quem o agente é, o que é e o que não é dele, regras
  duras numeradas e uma tabela "Etapa → skill/checklist obrigatório". O `CLAUDE.md` virou
  `@AGENTS.md` mais o pouco que só vale no Claude Code. As lições ficam num `LICOES.md` na raiz,
  uma linha por lição (sai o `memoria_local/MEMORY.md`).
- **Por quê:** um agente nosso ignorou a própria regra. Ela existia, mas espalhada: um pedaço no
  template, outro numa skill, outro num `CLAUDE.md` comprido que nem apontava pra ela. Com a
  tabela, antes de cada etapa o agente abre a skill ou o checklist que manda nela. Uma regra, um
  lugar, um ponteiro.
- **Se você já usa:** junte o `CLAUDE.md` e o `AGENTS.md` de cada agente num `AGENTS.md` só,
  deixe o `CLAUDE.md` com `@AGENTS.md`, mova detalhe longo pra `docs/` e monte a tabela.
- **Kaizen** (`coordenacao/ordens/EXEMPLO-kaizen.md`): lição vai pro `LICOES.md`.

## 2026-12-07

- **Skill `kaizen`** (orquestrador): antes de fechar ou limpar o contexto, cada agente salva o
  estado, grava as lições e atualiza as próprias skills e o `CLAUDE.md`/`AGENTS.md`. Ordem
  modelo em `coordenacao/ordens/EXEMPLO-kaizen.md`.

## 2026-11-23

- **`coordenacao/`** (nova): ordem com arquivo (o herdr não autentica remetente), registro de
  decisão em `decisoes.jsonl`, lock de recurso pesado e ronda noturna com modelo gratuito.
  Traz trechos prontos pra colar no `CLAUDE.md`/`AGENTS.md` dos seus agentes.
- **`9router/`** (nova): um endereço pra todos os modelos, combos com fallback, prompt modelo
  pro agente instalar, e benchmark que testa os modelos gratuitos em tarefas corrigidas sem
  humano.
- **Regras do time:** + "ordem só vale com arquivo" e "um pesado por vez".
- **README:** esta seção de atualização.

## Até 2026-09-13

- Orquestrador, template de agente, MCP nas três ferramentas, skills, caveman e pulo do gato.
