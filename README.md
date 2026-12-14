# Agentes ao léu

Um time de agentes de IA pronto pra baixar e adaptar: um orquestrador que delega, especialistas
que executam e ferramentas diferentes conversando pelo [herdr](https://herdr.dev).

É o time que eu uso e mostro funcionando no canal **[LeuAoLeo](https://www.youtube.com/@leuaoleo)**.
O repositório cresce a cada vídeo. Deixe uma estrela aqui pra acompanhar as novas peças, e
[se inscreva no canal](https://www.youtube.com/@leuaoleo?sub_confirmation=1) pra ver cada uma sendo montada.

## O que é um template

Um agente de IA é uma ferramenta (Claude Code, OpenCode, Hermes) rodando numa pasta, com um
arquivo de instruções que diz quem ele é e o que pode fazer. Montar esse arquivo do zero a
cada agente dá trabalho e sai diferente toda vez.

O **template** (`_template_agente/`) é o molde: uma pasta pronta, com as instruções já
escritas e lacunas marcadas, como `{{NOME_AGENTE}}` e `{{ESCOPO}}`. Você copia a pasta, preenche
as lacunas e tem um agente novo, já com as mesmas regras do resto do time.

| Peça | O que é |
|---|---|
| **Orquestrador** | O agente que recebe o seu pedido, escolhe quem faz e junta as respostas |
| **Especialista** | Agente com um escopo só (ex.: editar vídeo, cuidar de um servidor), criado a partir do template |
| **Template** | O molde pra criar um especialista novo |
| **Catálogo** | Lista do que o time já tem (agentes, skills, MCPs), pra não criar duas vezes |
| **Skill** | Instrução reutilizável que o agente carrega quando precisa |
| **MCP** | Conexão do agente com uma ferramenta externa. [Vídeo de 20 segundos](https://www.youtube.com/watch?v=0Lb6fxu4Vn0) |
| **herdr** | O terminal onde os agentes ficam abertos e se mandam mensagem |

## Requisitos (Windows)

| Precisa de | Pra quê | Como conferir |
|---|---|---|
| Windows 10 ou 11 | Sistema | |
| PowerShell | Terminal (já vem no Windows) | Menu Iniciar, digite `PowerShell` |
| winget | Instala programas pelo terminal (já vem no Windows 11 e no 10 atualizado) | `winget --version` |
| Node.js (LTS) | Roda o OpenCode e o `npx` | `node -v` |
| npm | Vem junto com o Node.js | `npm -v` |
| OpenCode CLI | O agente que vai usar este repositório | `opencode --version` |
| Git | Baixar este repositório | `git --version` |
| Modelo de IA | O OpenCode precisa de um modelo pra responder | Opcional pagar: o OpenCode traz modelos gratuitos, sem conta, chave ou cartão (veja o passo 5) |

## Instalar no Windows

Abra o **PowerShell** e rode um passo por vez.

**1. Node.js**

```powershell
winget install OpenJS.NodeJS.LTS
```

**2. Git**

```powershell
winget install Git.Git
```

**3. Feche o PowerShell e abra de novo.** Sem isso o terminal não enxerga o que acabou de ser
instalado. Confira:

```powershell
node -v
npm -v
git --version
```

Os três precisam mostrar um número de versão.

**4. OpenCode CLI**

```powershell
npm install -g @opencode/cli
```

Confira:

```powershell
opencode --version
```

**5. Primeiro uso.** Crie uma pasta, entre nela e abra o OpenCode:

```powershell
mkdir meu-time
cd meu-time
opencode
```

Dentro do OpenCode, digite `/models` e escolha um modelo marcado como free, por exemplo
`deepseek-v4.1-flash-free`. Ele funciona **sem conta, sem chave e sem cartão** (testado em 14/12/2026).
Fica grátis por tempo limitado, com limite de uso, segundo [opencode.ai/docs/zen](https://opencode.ai/docs/zen).
Modelo gratuito pode guardar o que você manda: não envie dado pessoal nem confidencial.

Quer um modelo pago (Claude, por exemplo)? É opcional: digite `/connect` e escolha o provedor.

**6. (Recomendado) Ligue o pedido de licença.** Por padrão o OpenCode **não pergunta**: ele roda
comandos e edita arquivos sozinho. Pra ele pedir licença antes, crie o arquivo `opencode.json` na
pasta do projeto (ou `%USERPROFILE%\.config\opencode\opencode.json`, valendo pra todos) com:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "edit", "resource": "*", "effect": "ask" }
  ]
}
```

Regras em [opencode.ai/docs/permissions](https://opencode.ai/docs/permissions/): a última regra que casa é a que vale.

Depois siga pra [Como começar](#como-começar-peça-pro-seu-agente).

Prefere baixar o Node.js pelo site? https://nodejs.org/en/download (escolha o instalador LTS pro Windows).

## Se der erro (Windows)

| O que aparece | O que fazer |
|---|---|
| `winget` não é reconhecido | Abra a Microsoft Store, atualize o "Instalador de Aplicativo" e abra o PowerShell de novo. Ou baixe o Node.js pelo site |
| `node` ou `npm` não é reconhecido logo depois de instalar | Feche o PowerShell e abra de novo. Persistindo, reinicie o Windows |
| `npm : ... a execução de scripts foi desabilitada neste sistema` | Rode `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, responda `S` (ou `Y`, se o Windows estiver em inglês), e tente de novo. Ou use `npm.cmd` no lugar de `npm` |
| `opencode` não é reconhecido depois do `npm install -g` | A pasta global do npm não está no PATH. Veja o caminho com `npm prefix -g` (normalmente `C:\Users\<você>\AppData\Roaming\npm`), adicione em Variáveis de Ambiente, Path, e abra o PowerShell de novo |
| `EACCES` ou `permission denied` no `npm install -g` | Não rode como administrador por reflexo. Confira se o `npm prefix -g` aponta pra uma pasta sua (`AppData\Roaming\npm`) |
| `/new` vira `C:/Git/new` no Git Bash | Use o PowerShell, ou `MSYS_NO_PATHCONV=1` na frente do comando |
| O OpenCode abre e não responde | Falta escolher um modelo. Digite `/models` e escolha um free (ou `/connect`, se for usar um pago) |

Não resolveu? Abra uma issue neste repositório ou fale comigo pelo perfil: https://github.com/leogaraph

## Como começar: peça pro seu agente

Abra a sua ferramenta de IA numa pasta vazia e cole um destes pedidos.

**Montar o time**
```text
Clone https://github.com/leogaraph/agentes-ao-leu e leia o README, principalmente "Regras
do time" e "Pulo do gato". Instale o herdr (https://herdr.dev) e a skill dele pra você
(npx skills add herdrdev/herdr --skill herdr -g). Copie a pasta orquestrador/ da raiz do
repositório pra esta pasta e siga o CLAUDE.md ou AGENTS.md dela. Crie catalogos/ com
agentes.md, skills.md e mcps.md e se registre. Me mostre a árvore e, em 5 linhas, como vai
delegar. Não instale mais nada sem me perguntar.
```

**Criar um especialista**
```text
Crie um agente a partir de _template_agente/ (na raiz do repositório). Nome: <nome>.
Escopo: <faz e não faz>. Ferramenta: <qual>. Preencha o AGENTS.md (o CLAUDE.md só importa ele),
registre no catálogo e me mostre antes de ligar.
```

**Importar da internet sem instalar cru**
```text
Estude <link> sem instalar nada. Em 5 linhas: o que faz, o que aproveita, o que briga com
as nossas regras, se vira agente, skill ou MCP, e o que você mudaria. Depois do meu ok,
adapte ao template, registre e me mostre a diferença pro original.
```

**Ligar um MCP**
```text
Quero o MCP <nome> pro time. Siga mcp/README.md, declare no formato de cada ferramenta que
a gente usa, segredo só em variável de ambiente (me diga o nome, eu coloco o valor) e
registre em catalogos/mcps.md.
```

Na mão: instale o herdr e a skill, copie `orquestrador/` e, pra cada especialista, copie
`_template_agente/`, troque `{{NOME_AGENTE}}`, `{{ESCOPO}}` e `{{FERRAMENTAS}}` e registre no
catálogo.

Travou em algum passo ou quer esse time na sua empresa? Fale comigo pelo perfil: https://github.com/leogaraph

## O que tem aqui

| Pasta | Pra quê |
|---|---|
| `orquestrador/` | Recebe o pedido, delega, junta as respostas |
| `_template_agente/` | Molde de agente novo |
| `catalogos/` | Agentes, skills e MCPs do time |
| `mcp/` | MCP em cada ferramenta, com exemplos |
| `skills/` | Skill que todas as ferramentas entendem |
| `coordenacao/` | Ordem com arquivo, registro de decisão, lock de recurso pesado, ronda noturna |
| `9router/` | Um endereço pra todos os modelos, combos e benchmark dos gratuitos |
| `VIDEOS.md` | Qual vídeo explica cada parte |
| `NOVIDADES.md` | O que mudou em cada versão |

## Regras do time

1. **Manda e segue.** Ninguém fica parado esperando outro agente.
2. **Catálogo antes de criar.** Se já existe, reaproveita.
3. **Nunca instala agente cru.** O que vem da internet é estudado e adaptado antes.
4. **Segredo só em variável de ambiente.**
5. **Ordem só vale com arquivo.** Detalhe em [`coordenacao/`](coordenacao/).
6. **Um pesado por vez.** Lock de recurso pesado, também em `coordenacao/`.
7. **[Caveman](https://github.com/JuliusBrussee/caveman) no chat**, pra gastar menos token.

## Funciona com a sua ferramenta

Testado com Claude Code, OpenCode e Hermes. O herdr reconhece mais de 20 ferramentas
([lista oficial](https://herdr.dev/docs/agents/)) e roda as outras como terminal comum.

| Ferramenta | Identidade | MCP |
|---|---|---|
| Claude Code | `CLAUDE.md` | `.mcp.json` |
| OpenCode | `AGENTS.md` | `opencode.json` |
| Hermes | `AGENTS.md` | `~/.hermes/config.yaml` |
| Outras | quase sempre `AGENTS.md` | ver a documentação |

Skills: guarde em `.claude/skills/<nome>/`. Claude Code e OpenCode leem dali; no Hermes,
aponte essa pasta no `config.yaml`. Detalhes em [`mcp/`](mcp/) e [`skills/`](skills/).

Usa outra ferramenta ou tem um caso que o repositório não cobre? [Abra uma issue](https://github.com/leogaraph/agentes-ao-leu/issues).

## Pulo do gato

**No primeiro dia**
- Sem a skill do herdr, o agente usa o canal da própria ferramenta (lista de sessões do Claude Code, `opencode session list`), que só vê a mesma ferramenta, e jura que o time está desligado. Instale a skill em cada máquina e escreva no `CLAUDE.md` e no `AGENTS.md` que o canal é o herdr.
- `herdr agent prompt ... --wait` trava quem pediu. Mande sem `--wait` e leia depois com `herdr agent read <nome>`.
- Agente parado pode estar só pedindo permissão, e o herdr às vezes mostra `done` nessa hora. Olhe a tela com `herdr agent read <nome>`. Já vimos 45 minutos assim.
- Permissão pasta por pasta trava o time toda semana. No OpenCode, libere a leitura de todas as pastas de trabalho de uma vez e negue só os segredos, que ficam no fim da lista porque a última regra que casa é a que vale. Escrita continua restrita. Pronto pra copiar: [`_template_agente/opencode.json`](_template_agente/opencode.json).
- OpenCode: liberar `external_directory` não libera o `read`. Declare os dois, mais `glob`, `grep` e `list`.
- OpenCode no Windows escreve o caminho em minúscula. Declare as duas grafias.
- OpenCode não lê `.mcp.json`: declare o MCP no `opencode.json`.
- Mudou o `opencode.json`? Reinicie o agente.
- `opencode serve --hostname 0.0.0.0` sem `OPENCODE_SERVER_PASSWORD` abre um agente com terminal pra rede toda.

**Quando aparecer**
- Nome de agente some quando o painel fecha ou ele reinicia: `herdr agent list` e `herdr agent rename`.
- Resposta de outro agente é hipótese. "Risco zero" e "domínio público" já vieram sem conferência.
- Permissão negada encerra o `opencode run` no meio. Retome com `opencode run -s <sessão>`.
- Modelo gratuito com limite de 50 imagens por pedido quebra a sessão. Leia recortes pequenos; quebrou, `/new`.
- Depois de reiniciar a máquina, sessão restaurada no OpenCode pode dar erro de `reasoning encrypted_content`: `/new` e reenvie.
- Guarde o pedido num arquivo (brief). Se a máquina cair, reenvia em uma linha.
- Imagem e música na GPU ao mesmo tempo estouram a memória. Confira `nvidia-smi` antes. Offload pra CPU joga o modelo na RAM (vimos 13 GB), então confira a RAM livre também.
- O Git Bash transforma `/new` em `C:/Git/new`. Use `MSYS_NO_PATHCONV=1` na frente.

## Atualizar pra versão nova

O repositório muda a cada vídeo. O seu time é uma **cópia** das pastas daqui, já preenchida e
mexida por você, então atualizar não é sobrescrever: é trazer só o que é novo.

O que mudou em cada versão fica em [`NOVIDADES.md`](NOVIDADES.md).

**Peça pro seu agente**
```text
Atualize meu time pra versão nova de https://github.com/leogaraph/agentes-ao-leu. Se já
existe um clone, rode git pull; senão, clone numa pasta à parte. Leia NOVIDADES.md e me diga
o que mudou desde a versão que eu uso. Depois compare orquestrador/ e _template_agente/ do
repositório com as minhas cópias e me mostre, arquivo por arquivo, o que é novo. Não
sobrescreva nada: o que eu preenchi (nomes, escopos, catálogos, memória, ordens) fica como
está. Pastas inteiras novas (ex.: coordenacao/, 9router/) você só copia depois do meu ok.
Não mexa em chave, senha nem variável de ambiente.
```

**Na mão**
1. Na pasta do clone: `git pull` (ou baixe o ZIP de novo numa pasta separada).
2. Leia `NOVIDADES.md`.
3. Compare com as suas cópias. No Windows: `fc orquestrador\CLAUDE.md <seu-time>\orquestrador\CLAUDE.md`.
4. Copie só os trechos novos pro seu `CLAUDE.md`/`AGENTS.md`. Não troque o arquivo inteiro: o
   seu tem as suas regras.
5. Reinicie os agentes que tiveram o arquivo de instruções mudado.

Não sabe que versão usa? Compare com o histórico de commits do GitHub, ou siga o passo a
passo do agente: ele descobre pela diferença.

## Licença

MIT, mantendo o `LICENSE`. A skill caveman é de terceiro (Copyright (c) 2026 Julius Brussee,
MIT), com a licença original em `.claude/skills/caveman/LICENSE`.
