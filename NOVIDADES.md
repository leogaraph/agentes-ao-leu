# Novidades

Mais recente em cima. Pra atualizar o seu time sem perder o que é seu, veja
[Atualizar pra versão nova](README.md#atualizar-pra-versão-nova).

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
