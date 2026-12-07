---
name: kaizen
description: Pede a cada agente do time que salve o que sabe e melhore a si mesmo (memória, skills, CLAUDE.md/AGENTS.md) antes de fechar ou limpar o contexto. Use quando o usuário disser "kaizen", pedir pra salvar e limpar as sessões, ou na ronda, quando um agente terminou e está com o contexto cheio.
---

# kaizen

Melhoria contínua: toda sessão que termina deixa o agente um pouco melhor do que encontrou.
O contexto some no `/clear`; o que fica é o que foi escrito em arquivo.

A ordem permanente fica em `coordenacao/ordens/kaizen.md` (copie de
`coordenacao/ordens/EXEMPLO-kaizen.md`). Pela regra "ordem só vale com arquivo", o prompt
aponta pra ela.

1. `herdr agent list` e escolha os alvos. Pule:
   - agente `working` ou com o lock de recurso pesado;
   - agente fora do seu time ou do seu escopo.
2. Pra cada alvo:
   ```
   herdr agent prompt <agente> "[[CHAMADA de=orquestrador motivo=\"kaizen\" tipo=execucao]] Ordem: <caminho>/coordenacao/ordens/kaizen.md"
   ```
   Se a sessão tem pendência (esperando decisão, navegador logado, render no meio), acrescente:
   "Tem pendência: salve, mas não dê /clear."
3. Na ronda seguinte, `herdr agent read <agente>` e procure a linha `KAIZEN:`.
4. Sessão sem pendência que respondeu `KAIZEN:`: mande `/clear`. O herdr pode entregar
   `/clear` como texto; se a sessão responder em vez de limpar, avise o usuário pra limpar na
   própria pane.
5. Anote na sua ronda quem fez, o que mudou e quem ficou aberto, e por quê.
