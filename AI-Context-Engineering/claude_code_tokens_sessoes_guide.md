# ⚡ Claude Code — Guia de Otimização de Sessões, Tokens e Limites (5 h + Semanal)

> **Como extrair mais trabalho útil de cada janela de 5 horas e de cada limite semanal no Claude Code Desktop/CLI.** Baseado na documentação oficial, com os mitos mais comuns corrigidos e cada afirmação marcada como documentada ou heurística.

[![Claude Code](https://img.shields.io/badge/-Claude%20Code-CC785C?style=flat-square&logo=anthropic&logoColor=white)](https://code.claude.com/docs)
[![Planos](https://img.shields.io/badge/Planos-Pro%20%7C%20Max%20%7C%20Ultra-blueviolet?style=flat-square)](https://claude.com/pricing)
[![Verificado](https://img.shields.io/badge/Verificado-Dez%202026-blue?style=flat-square)](.)
[![Método](https://img.shields.io/badge/Método-Pareto%2080%2F20-orange?style=flat-square)](.)
[![Nível](https://img.shields.io/badge/Nível-Intermediário%20a%20Avançado-green?style=flat-square)](.)
[![Idioma](https://img.shields.io/badge/Idioma-PT--BR-informational?style=flat-square)](.)

---

## 📋 Índice

- [Objetivo](#-objetivo)
- [Os 20% que entregam 80%](#-os-20-que-entregam-80)
- [Arquitetura: como a cobrança e o contexto funcionam](#️-arquitetura-como-a-cobrança-e-o-contexto-funcionam)
- [Configuração](#️-configuração)
- [Uso: fluxos de trabalho](#-uso-fluxos-de-trabalho)
- [Exemplos prontos](#-exemplos-prontos)
- [Boas Práticas (Cheat Sheet)](#-boas-práticas-cheat-sheet)
- [Segurança](#-segurança)
- [Troubleshooting](#-troubleshooting)
- [Mitos comuns e a realidade](#-mitos-comuns-e-a-realidade)
- [Referências](#-referências)
- [Créditos](#-créditos)
- [Licença](#-licença)

---

## 🎯 Objetivo

Aproveitar melhor a **janela de sessão de 5 horas** e o **limite semanal** de uma assinatura (Pro, Max ou Ultra) ao programar com o Claude Code, seja na aba **Code** do Claude Desktop ou no terminal (CLI). As duas interfaces leem os mesmos arquivos de configuração e consomem do mesmo saldo.

### Como ler este guia

| Marca | Significado |
|---|---|
| ✅ **Documentado** | Consta na documentação oficial da Anthropic (links em [Referências](#-referências)) |
| 🧪 **Heurística** | Regra prática de uso, **não** publicada pela Anthropic. Valide no seu fluxo com `/usage` |

> ⚠️ A Anthropic **não publica** quantos tokens ou mensagens cada plano concede. Qualquer número do tipo "X horas de Opus por semana" é estimativa. Limites e promoções mudam com frequência, então não faça hardcode de valores.

---

## 🎯 Os 20% que entregam 80%

Se você só vai aplicar sete coisas, aplique estas, nesta ordem:

| # | Ação | Por quê | Tipo |
|---|---|---|---|
| 1 | **Meça antes de otimizar:** `/usage` e `/context` | Mostram o que consome a janela e atribuem o uso a skills, subagents, plugins e servidores MCP, com recomendações | ✅ |
| 2 | **`/clear` entre tarefas** e `/compact <foco>` só entre marcos | Cada turno reprocessa o contexto acumulado. `/clear` não custa nada. `/compact` é, em si, uma requisição grande | ✅ |
| 3 | **Escolha modelo e effort no início da sessão**; planeje numa sessão, grave o plano em arquivo e execute em sessão limpa | Cada modelo tem o próprio cache. Trocar no meio faz o turno seguinte reler tudo sem cache | ✅ |
| 4 | **Delegue trabalho verboso a subagents** com `model:` explícito e `maxTurns` | A saída bruta fica na janela do subagent. Mas ele herda o modelo do pai por padrão | ✅ |
| 5 | **`CLAUDE.md` abaixo de 200 linhas** | É carregado em toda sessão, e instruções situacionais cabem melhor em skills | ✅ |
| 6 | **Bloqueie ruído com `permissions.deny`** (não existe `.claudeignore` funcional) e filtre saídas com hooks | Evita leituras inúteis de `node_modules`, lockfiles e logs gigantes | ✅ |
| 7 | **Pare o gasto invisível:** loops, check-ins e sugestões rodam mesmo com você longe | Sessões ociosas continuam consumindo. Veja [Consumo em segundo plano](#consumo-em-segundo-plano-o-que-gasta-enquanto-você-está-longe) | ✅ |

> 💡 **Regra de bolso, alinhada à documentação:** o modelo mais forte (Opus, ou Fable quando compensa) para trabalho complexo e de vários passos; Sonnet para tarefas leves e bem delimitadas; Haiku para subagents simples. O que mais poupa não é "sempre o menor": é **não usar o maior em tarefa mecânica**.

---

## 🏗️ Arquitetura: como a cobrança e o contexto funcionam

### Os limites

| Medidor | Como funciona | Reset | Estratégia |
|---|---|---|---|
| **Sessão (5 h)** ✅ | Começa na **1ª mensagem** e zera por completo 5 h depois. Contas **Ultra verificadas** não têm este limite | Rolante, por janela | Planeje blocos de trabalho intensos dentro de uma janela |
| **Semanal geral** ✅ | Teto acumulado em todos os modelos | Dia e hora fixos da sua conta (veja em `/usage` ou Settings > Usage) | Pausar **não** recupera. Só interrompe o gasto |
| **Por modelo** ✅ | Há mensagens de limite por família ("You've hit your Opus limit", "Sonnet limit") e, em Max/Ultra, um limite semanal próprio do **Fable** (a página de preços mostra *até 50% do limite semanal*; no Pro, via *usage credits*) | Mesmo ciclo semanal | Estourou uma **família**? Trocar para outra família com `/model` permite continuar. Estourou **sessão ou semanal geral**? Trocar de modelo **não** ajuda |

### Fatos que mudam decisões

- ✅ **Saldo único:** claude.ai, Claude Desktop (Chat, Cowork e Code) e Claude Code CLI consomem do mesmo pool. Subagents e teammates também contam
- ✅ **`/clear` não devolve cota** nem reinicia o relógio de 5 h. Ele só zera o contexto da conversa
- ✅ **Fan-out de subagents:** a documentação alerta que um burst muito grande (muitos subagents de uma vez) pode esgotar o semanal antes de a janela de 5 h resetar
- ✅ **Espera automática:** a partir da v2.1.234, o Claude Code pode **aguardar o reset e continuar a tarefa interrompida sozinho** (opção em `/rate-limit-options`; controle por `autoContinueAtUsageLimit` nas managed settings)
- ✅ **Usage credits:** `/usage-credits` abre a gestão de créditos para continuar além do limite do plano
- ✅ **Planos (dez/2026):** Pro, Max, Ultra (o Ultra é o antigo Max 20×, renomeado no fim de outubro de 2026), Team e Enterprise. Confirme multiplicadores e preços em [claude.com/pricing](https://claude.com/pricing)

### Contexto e prompt cache

A cada turno o Claude Code reenvia o contexto inteiro: system prompt, definições de ferramentas, `CLAUDE.md`, histórico e resultados de ferramentas. O **prompt cache** reaproveita o prefixo idêntico e cobra a releitura a uma taxa menor ✅. O custo real depende, portanto, do **tamanho do prefixo** e de **quantos cache misses** você provoca.

**O que invalida o cache (o próximo turno relê tudo sem desconto):**

| Ação | Observação |
|---|---|
| Trocar de modelo com `/model` | Cada modelo tem cache próprio. O Claude Code pede confirmação enquanto o cache está quente ✅ |
| Alternar o plan mode com `opusplan` | `opusplan` usa Opus no plan mode e Sonnet na execução. Cada alternância é uma troca de modelo ✅ |
| Mudar o effort | Nos modelos atuais (Fable 5.1+, Opus 5.5, Sonnet 5.5, Haiku 5.5) o cache é mantido. Em modelos mais antigos, não ✅ |
| `/compact` | Reescreve o prefixo: o turno seguinte é um *rebuild* esperado ✅ |
| Negar uma ferramenta inteira, atualizar o Claude Code, ligar fast mode no meio, acumular muitas imagens | Ver *Actions that invalidate the cache* na documentação ✅ |
| **Pausa maior que o TTL do cache** | O cache esfria e a primeira mensagem depois da pausa reprocessa tudo ✅ |

**Como enxergar isso na prática (v2.1.251 ou mais nova):** o `/usage` mostra a linha `Prompt cache (main)` com a % do input servida do cache, os misses (com a causa provável a partir da v2.1.260) e se o cache está `warm` ou `cold`, com o TTL em vigor (`5m` ou `1h`) ✅. Subagents não entram nessa estatística.

> 🧪 **Calibre a expectativa:** a documentação não detalha como tokens em cache entram na conta dos limites de assinatura. Trate cache hit como "mais rápido e mais barato", não como "grátis".

**Consequência prática:** contexto grande não pesa só no custo. Sessões longas também perdem qualidade. Por isso o ciclo ideal é **uma tarefa, uma sessão, um commit, `/clear`**.

### Consumo em segundo plano (o que gasta enquanto você está longe)

Uma sessão aberta pode consumir cota mesmo parada. Cada item abaixo envia o contexto completo ao disparar ✅:

| Fonte | Quando dispara | Como controlar |
|---|---|---|
| Tarefas agendadas da sessão (`/loop`) | No intervalo configurado, mesmo com a sessão ociosa | Pare o loop. O `/usage` lista os mais pesados na seção *Loops* |
| Check-ins de comando em background | Quando o comando para de produzir saída e você está longe | Pare o comando em `/tasks` |
| Mensagens de outras sessões | Entregues como novo turno quando a sessão está ociosa | `crossSessionInbound: "hold"` nos settings |
| Check-ins de *goal* | Até 3 por goal, entre seus prompts | `CLAUDE_CODE_GOAL_CHECKIN_MINUTES=0` |
| Resumo de sessão e *idle compaction* | Quando você deixa a sessão parada | Veja `idleCompaction` e *session recap* na documentação |
| Sugestões de próximo prompt | Após cada resposta (em geral leituras de cache + poucos tokens de saída) | Desligue *prompt suggestions* |
| Subagents, workflows e teammates | Cada um envia requisições próprias | Atribuição por origem no `/usage` |

---

## ⚙️ Configuração

### 1. `CLAUDE.md` enxuto

- ✅ Mantenha **abaixo de 200 linhas**, só com o essencial: comandos de build e teste, regras rígidas de estilo e mapa de pastas
- ✅ Instruções de fluxos específicos (revisão de PR, migrations) vão para **skills**, que carregam sob demanda. Uma skill `codebase-overview` também evita que o Claude gaste tokens explorando a estrutura
- ✅ `@arquivo` dentro do `CLAUDE.md` organiza, mas **não economiza**: o arquivo importado carrega junto
- ✅ Edições no `CLAUDE.md` no meio da sessão não se aplicam até a próxima. Edite e rode `/clear`
- ✅ O Claude Code **não lê `AGENTS.md`**. Se o projeto já usa `AGENTS.md` (Cursor, Codex), crie um `CLAUDE.md` que importe: `@AGENTS.md`

Instrua a compactação para não perder o que importa:

```markdown
## Compact instructions
Ao compactar, preserve: decisões de arquitetura e o porquê, arquivos alterados,
comandos de teste e tarefas pendentes. Descarte logs e saídas de comandos.
```

### 2. `permissions.deny` (o substituto real do `.claudeignore`)

> 🔴 **`.claudeignore` não tem efeito no Claude Code.** A documentação de permissões diz isso explicitamente. Use regras `Read(...)` em `permissions.deny`.

`.claude/settings.json` (projeto) ou `~/.claude/settings.json` (global). O Desktop lê os mesmos arquivos que o CLI ✅:

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./node_modules/**)",
      "Read(./dist/**)",
      "Read(./build/**)",
      "Read(./.next/**)",
      "Read(./coverage/**)",
      "Read(./package-lock.json)",
      "Read(./pnpm-lock.yaml)",
      "Read(./yarn.lock)",
      "Read(**/*.min.js)",
      "Read(**/*.map)",
      "Read(**/*.log)"
    ]
  }
}
```

- ✅ Arquivos que casam com a regra saem da descoberta de arquivos e dos resultados de busca
- ✅ O `Grep` respeita `.gitignore`. O `Glob`, por padrão, **não**. Para o `Glob` respeitar, inicie com `CLAUDE_CODE_GLOB_NO_IGNORE=false`

### 3. Hooks para filtrar saída ruidosa

Um hook `PreToolUse` pode reescrever o comando antes de ele rodar, mantendo só o fim da saída de testes ✅. Registro em `settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "~/.claude/hooks/filter-test-output.sh" }
        ]
      }
    ]
  }
}
```

`~/.claude/hooks/filter-test-output.sh` (adaptado do exemplo da documentação, com `pnpm` e `yarn` incluídos):

```bash
#!/bin/bash
input=$(cat)
cmd=$(echo "$input" | jq -r '.tool_input.command')

# Só reescreve comandos de teste simples, sem operadores de shell
pattern='^(npm test|pnpm test|yarn test|pytest|go test)( [^;&|<>`$#\\[:cntrl:]]*)?$'
if [[ "$cmd" =~ $pattern ]]; then
  filtered="set -o pipefail; $cmd 2>&1 | tail -n 100"
  echo "$input" | jq --arg c "$filtered" \
    '{hookSpecificOutput: {hookEventName: "PreToolUse", updatedInput: (.tool_input + {command: $c})}}'
else
  echo "{}"
fi
```

```bash
mkdir -p ~/.claude/hooks
chmod +x ~/.claude/hooks/filter-test-output.sh
```

- ✅ **Verifique:** rode `/hooks` e confirme o hook em `PreToolUse`. Para ver a reescrita, inicie com `claude --debug-file ./claude-debug.txt` e procure `modified tool input keys`
- 🧪 **O `set -o pipefail` é acréscimo meu:** sem ele, o código de saída do pipeline é o do `tail`, e uma falha de teste pode parecer sucesso. Teste no seu shell antes de confiar
- ℹ️ No Windows, os scripts `.sh` dependem do **Git Bash** e do `jq` instalados

**Alternativa sem script**, direto no `CLAUDE.md`:

```markdown
## Saída de comandos
Ao rodar testes ou builds, canalize a saída: `npm test 2>&1 | tail -n 80`.
Mostre apenas falhas e o resumo final.
```

### 4. Subagents sob medida

| Fato | Detalhe |
|---|---|
| Janela própria ✅ | O subagent trabalha em contexto isolado e devolve só o resumo |
| Mesma cota ✅ | Suas requisições contam para os mesmos limites da conversa principal |
| **Herda o modelo do pai** ✅ | Se o pai está em Opus, o subagent também. Defina `model:` no frontmatter ou `CLAUDE_CODE_SUBAGENT_MODEL` |
| Carrega `CLAUDE.md` ✅ | Exceto os built-in **Explore** e **Plan**. Em subagents customizados, `omitClaudeMd: true` desliga |
| Descrições custam contexto ✅ | Aviso na inicialização se a soma passar de 15.000 tokens. Mantenha-as curtas |
| Campos úteis ✅ | `model`, `tools`, `disallowedTools`, `maxTurns`, `omitClaudeMd`, `isolation: worktree`, `background`, `effort` |
| Explore barato ✅ | Defina um subagent chamado `Explore` com `model: haiku` para sobrescrever o built-in |

`.claude/agents/diff-auditor.md`:

```markdown
---
name: diff-auditor
description: Audita apenas o git diff (bugs lógicos e segurança). Use depois de commitar, nunca para escrever código.
tools: Read, Grep, Glob, Bash
model: sonnet
maxTurns: 20
---
Você audita SOMENTE as mudanças recentes obtidas com `git diff`.
Não leia arquivos que não aparecem no diff, a menos que seja indispensável.

Execute em uma única passagem:
1. Code review: bugs lógicos, edge cases, vazamentos e gargalos de performance.
2. Segurança: injeção (SQL/XSS/comando), segredos expostos, validação de entrada
   e falhas de controle de acesso (OWASP).

Regras de saída:
- NÃO altere nenhum arquivo.
- Devolva um resumo por severidade (Crítico, Médio, Baixo) com: arquivo, linha,
  risco em uma frase e correção sugerida.
```

> ⚠️ **Nunca dispare dois subagents para ler o mesmo escopo** (por exemplo, um de review e outro de segurança sobre o mesmo `git diff`). Você paga a leitura em dobro. Consolide num só. 🧪

### 5. Effort, thinking, MCP e plugins

| Alavanca | O que fazer | Tipo |
|---|---|---|
| **Effort / thinking** | O *extended thinking* vem ligado por padrão e é cobrado como **tokens de saída**. Em tarefas simples, reduza o effort com `/effort` ou em `/model`. `MAX_THINKING_TOKENS` só vale para modelos de orçamento fixo: modelos de raciocínio adaptativo ignoram valores diferentes de zero | ✅ |
| **Quando mudar** | Defina modelo e effort **no topo da sessão** e guarde `/compact` para pausas naturais entre tarefas | ✅ |
| **MCP** | As definições de ferramentas são adiadas por padrão (só os nomes entram no contexto). Desative servidores ociosos com `/mcp` e prefira CLIs (`gh`, `aws`, `gcloud`), que não adicionam listagem por ferramenta | ✅ |
| **Plugins de code intelligence** | Dão navegação precisa por símbolo (ir à definição) e evitam um `grep` seguido de leitura de vários candidatos. Também reportam erros de tipo após cada edição | ✅ |

### 6. Monitoramento

| Ferramenta | O que mostra | Tipo |
|---|---|---|
| `/usage` | Barras de sessão e semanal com horário de reset, tokens por modelo, **atribuição por skill, subagent, plugin e MCP**, recomendações e a linha `Prompt cache (main)`. Tecla `d`/`w` alterna 24 h e 7 dias. Na v2.1.305+, a tecla `f` aplica as recomendações que o Claude Code consegue aplicar | ✅ |
| `/context` | O que ocupa a janela agora (system prompt, `CLAUDE.md`, MCP, subagents, skills) | ✅ |
| `/insights` | Relatório HTML sobre **como você trabalha** (atritos, pedidos mal entendidos, sugestões), sobre até 200 sessões locais. Os tokens da análise contam na sua cota | ✅ |
| Status line | Barra no rodapé que roda um script **local e não consome tokens**. Recebe `rate_limits`, `context_window`, `prompt_cache`, `effort.level` e mais | ✅ |
| `npx ccusage@latest` | Lê os logs locais e relata tokens e custo por dia, sessão ou bloco de 5 h. Ferramenta da comunidade | 🧪 |

**Status line em 2 minutos:** rode `/statusline` e descreva o que quer, ou crie manualmente `~/.claude/statusline.sh` e registre:

```json
{
  "statusLine": { "type": "command", "command": "~/.claude/statusline.sh" }
}
```

```bash
#!/bin/bash
input=$(cat)
model=$(echo "$input" | jq -r '.model.display_name')
ctx=$(echo "$input" | jq -r '(.context_window.used_percentage // 0) | floor')
five=$(echo "$input" | jq -r '(.rate_limits.five_hour.used_percentage // empty) | floor')
week=$(echo "$input" | jq -r '(.rate_limits.seven_day.used_percentage // empty) | floor')
hit=$(echo "$input" | jq -r '(.prompt_cache.hit_ratio // empty) | (. * 100 | floor)')
warm=$(echo "$input" | jq -r '.prompt_cache.warm // empty')

out="[$model] ctx ${ctx}%"
[ -n "$five" ] && out="$out | 5h ${five}%"
[ -n "$week" ] && out="$out | 7d ${week}%"
[ -n "$hit" ]  && out="$out | cache ${hit}%"
[ "$warm" = "false" ] && out="$out | cache frio"
echo "$out"
```

- ✅ `rate_limits` só existe para assinantes **Pro, Max e Ultra** e **só depois da primeira resposta** da sessão. Por isso o `// empty`
- ✅ `prompt_cache` exige a v2.1.251+. Os campos `ttl` (`5m` ou `1h`), `warm` e `hit_ratio` resumem o estado do cache
- ✅ **Windows:** use barras `/` no `command` (barras invertidas são consumidas como escape no Git Bash). O script roda via Git Bash ou PowerShell
- ℹ️ A documentação descreve a status line como a barra do Claude Code no terminal. Não encontrei menção à aba Code do Desktop. No Desktop, use `/usage` ou **Settings > Usage**

---

## 🚀 Uso: fluxos de trabalho

### Ciclo Plan → Execute → Review

> 🧪 A documentação recomenda o modelo mais forte para trabalho complexo e de vários passos, e Sonnet para tarefas leves e bem delimitadas. O ciclo abaixo é um refinamento para poupar o semanal: **planejar caro, executar barato, revisar isolado**.

```text
[1. PLANEJAR]  sessão A · modelo mais forte do plano (Opus ou Fable) · Plan Mode
      │         saída: docs/plans/<feature>.md  (decisões, tasks, critérios de aceite)
      ▼         /clear  (ou nova sessão)
[2. EXECUTAR]  sessão B · Sonnet · lê só o plano · uma task por vez · testes locais
      │         commit a cada task concluída
      ▼         /clear
[3. REVISAR]   subagent diff-auditor (Sonnet) · só o git diff
                Opus apenas se o diff tocar pagamento, autenticação, cripto ou permissões
```

**Por que gravar o plano em arquivo e abrir sessão nova, em vez de `/model` no meio?** Trocar de modelo (ou alternar `opusplan`) faz o turno seguinte reler todo o histórico sem cache ✅. O arquivo de plano carrega a decisão sem carregar a conversa. 🧪 Quanto menor o contexto no momento da troca, menor o custo: troque cedo, não tarde.

### Roteamento de modelos

| Etapa | Modelo | Observação |
|---|---|---|
| Arquitetura, planejamento, bug difícil, auditoria de segurança crítica | **Opus 5.5** (ou **Fable 5.2** se o problema justificar) | Fable consome a cota semanal própria. Não use para leitura mecânica |
| Implementação e refatoração bem delimitadas | **Sonnet 5.5** | Melhor equilíbrio para tarefas com escopo claro |
| Testes, lint, boilerplate, renomeações, regex, subagents de lote | **Haiku 5.5** | Defina `model: haiku` no subagent |
| Code review e segurança | **Sonnet 5.5** em subagent isolado | Opus só quando o risco for alto |

> ⚠️ Lembre que a troca de modelo **também vale para subagents que herdam** o modelo da sessão ✅. Ir para Opus na sessão principal leva junto os subagents sem `model:` definido.

### Comandos de sessão: quando usar e o custo escondido

| Comando | Quando | Custo oculto |
|---|---|---|
| `/clear` | Mudou de assunto ou concluiu a tarefa | Nenhum. Não devolve cota. No terminal, `/clear <nome>` nomeia a sessão que você está deixando e o `/resume` volta a ela ✅ |
| `/compact <foco>` | Marco natural dentro de uma tarefa longa | **Lê a conversa inteira para resumir**, então compactar um contexto grande é uma requisição grande, e o turno seguinte é um rebuild sem cache ✅. Se vai recomeçar do zero de qualquer jeito, prefira `/clear` + handoff |
| Auto-compact | Perto do limite da janela | Instrua o foco em `## Compact instructions` no `CLAUDE.md` |
| `--resume` / `--continue` | Retomar uma sessão | Recarrega o histórico. Passado o TTL, o cache está frio. 🧪 Para sessões grandes, um arquivo de handoff costuma sair mais barato |
| `/rewind` (ou `Esc` `Esc` com o prompt vazio) | A IA tomou um caminho errado | Cada prompt cria um checkpoint. O menu restaura **código e conversa**, **só a conversa** ou **só o código**, e oferece **resumir** a conversa a partir de um ponto sem tocar nos arquivos ✅ |

**Limites do `/rewind` ✅:** ele **não rastreia** arquivos alterados por comandos Bash (`rm`, `mv`, `cp`), só edições feitas pelas ferramentas de arquivo da sessão, e **não substitui o git**. Os snapshots são limpos após cerca de 30 dias (`cleanupPeriodDays`).

> 💡 **Corrija cedo:** se o Claude começou a seguir na direção errada, pare com `Esc` e use `/rewind`. Mandar mensagens corretivas em cima do erro paga o desvio duas vezes. ✅

### Eficiência em tarefas complexas

- ✅ **Prompts específicos:** "adicione validação de entrada na função de login em `auth.ts`" faz menos leituras que "melhore este código"
- ✅ **Plan mode** antes de implementar: o Claude explora e propõe a abordagem, evitando retrabalho caro
- ✅ **Critérios de verificação:** inclua casos de teste, screenshots ou a saída esperada para o Claude se autocorrigir
- ✅ **Teste incremental:** escreva um arquivo, teste, continue

### Handoff entre sessões

```markdown
# HANDOFF — <feature> — <data>

## Estado atual
<o que está pronto e o que não está>

## Decisões e o porquê
- <decisão> — <motivo>

## Arquivos tocados
- <caminho> — <o que mudou>

## Próximo passo (um só)
<ação concreta>

## Como validar
<comando de teste ou verificação manual>
```

### Paralelismo: Desktop + worktrees

- ✅ Na aba **Code** do Desktop, cada conversa é uma **sessão independente** (histórico, pasta e mudanças próprios). A barra lateral permite rodar várias em paralelo e o app cria **uma worktree por nova sessão** automaticamente
- ✅ No CLI: `claude --worktree <nome>` (ou `-w`) cria a worktree em `.claude/worktrees/<nome>/`, numa branch `worktree-<nome>`. Em subagents: `isolation: worktree` no frontmatter
- ✅ **Arquivos ignorados pelo git** (como `.env`) não existem numa worktree nova. Liste-os em `.worktreeinclude` na raiz, com sintaxe de `.gitignore`: só são copiados os arquivos que casam com o padrão **e** estão no `.gitignore`. O Desktop também usa esse arquivo. Com um hook `WorktreeCreate`, ele deixa de ser processado
- ✅ Cada worktree precisa do **ambiente inicializado** (instalar dependências, criar virtualenv etc.)
- ✅ Worktrees de subagents e de sessões em background são removidas sozinhas depois do `cleanupPeriodDays` se estiverem limpas. As criadas com `--worktree` nunca entram nessa limpeza automática
- ✅ **Agent teams** (desligados por padrão, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) usam cerca de **7× mais tokens** que uma sessão comum quando os teammates rodam em plan mode. Cada um tem sua janela e o consumo cresce com o tamanho do time. A documentação recomenda Sonnet para teammates e times pequenos

| Aspecto | Sequencial (1 sessão) | Paralelo (2 a 3 worktrees) |
|---|---|---|
| Tokens totais 🧪 | Menor (lê a base uma vez) | Maior (cada sessão paga leitura inicial, `CLAUDE.md`, ferramentas) |
| Pico na janela de 5 h 🧪 | Linear e baixo | Elevado |
| Qualidade 🧪 | Cai conforme a sessão cresce | Contextos pequenos e focados |
| Velocidade 🧪 | 1× | Maior, mas **sem fator publicado**: meça no seu projeto |

**Regras:**

1. 🧪 **Comece com 2 sessões**; chegue a 3 só se a barra de 5 h aguentar. Acima disso o *cold start* repetido pesa
2. 🧪 **Fronteira rígida de arquivos** por sessão: conflito de merge obriga a sessão-pai a ler os dois lados
3. 🧪 **Contratos primeiro:** crie tipos e interfaces compartilhados na branch base **antes** de abrir as worktrees
4. 🧪 **Orquestração:** a sessão-pai cria worktrees, distribui tasks, revisa diffs e faz o merge. As filhas implementam e rodam testes locais

### Gerenciando o relógio

- ✅ A janela começa na 1ª mensagem. Uma pergunta trivial às 8h abre uma janela que só fecha às 13h. Abra a janela quando for trabalhar pesado
- ✅ **Bateu o limite no meio de uma tarefa?** Use a espera automática (v2.1.234+) em vez de ficar tentando de novo
- 🧪 **Reset semanal próximo e saldo sobrando:** é o momento de gastar o modelo pesado em refatorações grandes e documentação que valem o investimento. O que sobrar não acumula
- 🧪 **Bateu a janela de 5 h:** use o intervalo para trabalho sem IA (revisar diffs, escrever o SPEC do próximo bloco)
- ✅ **Antes de sair para almoçar:** se a sessão tem loops, check-ins ou comandos em background, pare-os (veja [Consumo em segundo plano](#consumo-em-segundo-plano-o-que-gasta-enquanto-você-está-longe))
- ✅ Feche chats pesados do claude.ai e do Desktop enquanto roda sessões intensas no Code: tudo consome do mesmo saldo

---

## 🧪 Exemplos prontos

### SPEC anti-conflito para sessões paralelas

```markdown
# SPEC: <Nome da funcionalidade>

## 1. Contratos compartilhados (executar ANTES do paralelismo)
- Tipos/Interfaces: `src/types/feature.ts` (criar na branch base)
- Contrato de API: `POST /api/v1/resource` → `{ id: string, status: boolean }`

## 2. Divisão de worktrees

### Frente A: Backend (`worktree-backend`)
- Modelo: Sonnet
- Escopo PERMITIDO: `src/api/controllers/resource.ts`, `src/services/resourceService.ts`, `tests/api/resource.test.ts`
- Escopo PROIBIDO: `src/frontend/**`, `src/types/**`
- Pronto quando: testes de `tests/api/` passando

### Frente B: Frontend (`worktree-frontend`)
- Modelo: Sonnet
- Escopo PERMITIDO: `src/frontend/components/ResourceCard.tsx`, `src/frontend/hooks/useResource.ts`
- Escopo PROIBIDO: rotas globais e arquivos de backend
- Pronto quando: componente renderiza com mock tipado por `src/types/feature.ts`

## 3. Integração (sessão-pai)
- Merge de `worktree-backend` e `worktree-frontend`
- Registrar a rota final em `src/routes.ts` (arquivo compartilhado, só a sessão-pai edita)
- Remover worktrees temporárias
```

### Prompt de auditoria (usa o subagent `diff-auditor`)

```text
Use o subagent diff-auditor para auditar as mudanças do último commit.
Devolva só o resumo por severidade. Não altere arquivos.
```

### `.worktreeinclude`

```text
# Arquivos ignorados pelo git que cada nova worktree precisa receber
.env
.env.local
```

---

## ✅ Boas Práticas (Cheat Sheet)

### Sessões e contexto

- [ ] Mudou de tarefa? `/clear`
- [ ] Tarefa longa? `/compact <foco>` só em marcos naturais e com contexto já grande
- [ ] Vai rodar testes pesados ou explorar muitos arquivos? Delegue a um subagent
- [ ] Vai revisar ou auditar? Subagent limpo, só `git diff`, qualidade e segurança no mesmo prompt
- [ ] Precisa retomar amanhã? Escreva o handoff e abra sessão nova
- [ ] Vai usar worktrees? 2 a 3 sessões, pastas exclusivas, contratos antes, `.worktreeinclude` configurado
- [ ] Vai sair? Pare loops, check-ins e comandos em background

### Modelos e economia

- [ ] Modelo e effort definidos **no início** da sessão
- [ ] Plano em arquivo, execução em Sonnet, revisão em subagent
- [ ] `model:` explícito em todo subagent (senão herda o do pai)
- [ ] Effort mais baixo em tarefas simples (`/effort`)
- [ ] Vários ajustes relacionados **num único prompt** em lista
- [ ] Arquivos referenciados pelo caminho exato em vez de pedir uma varredura
- [ ] Só o diagnóstico antes de autorizar reescritas grandes
- [ ] `/usage` antes de sessões paralelas pesadas e `/context` quando a sessão ficar lenta

### Higiene do projeto

- [ ] `CLAUDE.md` abaixo de 200 linhas, instruções situacionais em skills
- [ ] `permissions.deny` com `node_modules`, builds, lockfiles e segredos
- [ ] Hook (ou regra no `CLAUDE.md`) cortando a saída de testes
- [ ] Servidores MCP ociosos desativados
- [ ] Descrições de subagents curtas

---

## 🔒 Segurança

- 🔴 **`permissions.deny` não é um sandbox completo.** A regra `Read` cobre as ferramentas de arquivo e comandos de shell reconhecidos (como `cat`, `head`, `tail`), mas há caminhos que podem escapar. Para segredos de verdade, mantenha-os **fora do repositório** e considere *managed settings* ou hooks
- 🔴 `.worktreeinclude` **copia** o que você lista (como `.env`) para cada worktree. Liste só o necessário
- 🔴 Hooks executam comandos na sua máquina. Revise qualquer script de hook de terceiros antes de registrá-lo
- ⚠️ Não use modos que pulam permissões (`--dangerously-skip-permissions`) fora de ambiente isolado, principalmente com várias sessões em paralelo
- ⚠️ Nunca cole credenciais em prompts: elas ficam no histórico e são reenviadas a cada turno

---

## 🐛 Troubleshooting

| Sintoma | Causa provável | Ação |
|---|---|---|
| Estourei o semanal em poucos dias | Modelo pesado em tarefa mecânica, fan-out de subagents, sessões longas, `CLAUDE.md` ou MCP inflados | Veja a atribuição em `/usage` e corte o item que mais pesa. A tecla `f` aplica as recomendações possíveis |
| A cota caiu com a sessão parada | Loops, check-ins, sugestões ou *idle compaction* | Veja [Consumo em segundo plano](#consumo-em-segundo-plano-o-que-gasta-enquanto-você-está-longe) |
| Primeira mensagem depois de uma pausa saiu cara | Passou o TTL: cache frio, contexto reprocessado | Antes de pausar longo, `/clear` ou compacte. Acompanhe `warm`/`cold` no `/usage` |
| Turno lento e caro logo após `/model` | Troca de modelo invalidou o cache | Troque só no início da sessão, ou abra sessão nova |
| `/clear` e ainda estou sem cota | `/clear` não reseta limites nem o relógio | Espere o reset, ative a espera automática ou use usage credits |
| Bati o limite e trocar de modelo não adiantou | Era limite de sessão ou semanal geral | Só a mensagem por família ("Opus limit", "Sonnet limit") se resolve trocando de família |
| O `.claudeignore` não bloqueou o `.env` | O arquivo não tem efeito | Migre para `permissions.deny` com `Read(./.env)` |
| Subagent custou mais que o esperado | Herdou o modelo do pai, carregou `CLAUDE.md`, sem `maxTurns` | Defina `model`, `maxTurns` e avalie `omitClaudeMd` |
| Aviso de descrições de subagents acima de 15.000 tokens | Descrições longas demais | Encurte o `description` e mova o detalhe para o prompt do subagent |
| Perdi uma decisão no auto-compact | Resumo sem foco | `/compact <foco>` antes do limite e registre decisões em arquivo |
| Edição no `CLAUDE.md` não surtiu efeito | Não se aplica no meio da sessão | Salve e rode `/clear` |
| Worktree nova sem `.env` ou dependências | Arquivos ignorados não são copiados sozinhos e o ambiente não foi inicializado | Configure `.worktreeinclude` e instale as dependências |
| `.worktreeinclude` ignorado | Há um hook `WorktreeCreate` substituindo a lógica padrão | Copie os arquivos dentro do script do hook |
| `/rewind` não desfez uma mudança | O arquivo foi alterado por um comando Bash | Reverta com git. O rewind só cobre as ferramentas de arquivo |
| Status line em branco | Pasta sem trust, script com saída vazia ou código de saída diferente de 0, `jq` ausente, barras invertidas no Windows | `claude --debug`, teste o script com um JSON de exemplo e use barras `/` |
| `rate_limits` não aparece no script | Só existe para Pro/Max/Ultra e só após a 1ª resposta | Use `// empty` e espere a primeira resposta |
| Janela de contexto cheia logo no início | MCP, skills ou `CLAUDE.md` pesados | `/context` para achar o culpado |

---

## ❗ Mitos comuns e a realidade

| O que costuma circular | Realidade |
|---|---|
| "O `.claudeignore` impede o Claude de ler arquivos" ✅ | Não tem efeito. Use `permissions.deny` |
| "A sub-sessão nasce com 0 tokens" ✅ | Nasce sem o histórico da conversa-pai, mas carrega system prompt, ferramentas e `CLAUDE.md` (exceto Explore e Plan built-in) |
| "Subagents usam modelo barato automaticamente" ✅ | Herdam o modelo do pai, a menos que você defina `model` |
| "Trocar de modelo no meio é de graça" ✅ | Cada modelo tem cache próprio: o turno seguinte relê tudo sem cache |
| "Todo turno paga o histórico inteiro, sem desconto" ✅ | O prefixo idêntico é reaproveitado via prompt cache. O que pesa é prefixo grande e cache miss |
| "`/compact` é de graça" ✅ | Ele lê a conversa que resume. Num contexto grande, é uma requisição grande. `/clear` é que não custa nada |
| "O `CLAUDE.md` deve ter menos de 150 linhas" ✅ | A documentação recomenda abaixo de **200** |
| "Existe limite por modelo, não só geral" ✅ | Verdade: há mensagens por família (Opus, Sonnet) e limite próprio do Fable. Trocar de família resolve esses, mas não o limite geral |
| "Paralelo é 2,5 a 3× mais rápido" 🧪 | Não há número publicado. Meça no seu projeto |
| "O teto é de 3 agentes paralelos" 🧪 | É uma regra de bolso razoável, não um limite técnico |
| "Pausar até amanhã recupera o semanal" ✅ | O semanal reseta em dia e hora fixos da conta |
| "A sessão parada não gasta nada" ✅ | Loops, check-ins, sugestões e mensagens entre sessões enviam o contexto inteiro mesmo ociosos |

---

## 📚 Referências

- [Claude Code — Manage costs effectively](https://code.claude.com/docs/en/costs)
- [Claude Code — How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching)
- [Claude Code — Create custom subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Code — Desktop application](https://code.claude.com/docs/en/desktop)
- [Claude Code — Worktrees](https://code.claude.com/docs/en/worktrees)
- [Claude Code — Checkpointing](https://code.claude.com/docs/en/checkpointing)
- [Claude Code — Status line](https://code.claude.com/docs/en/statusline)
- [Claude Code — Model configuration](https://code.claude.com/docs/en/model-config)
- [Claude Code — Permissions](https://code.claude.com/docs/en/permissions)
- [Help Center — Understanding usage and length limits](https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits)
- [Planos e preços — claude.com/pricing](https://claude.com/pricing)
- [Pedido de suporte ao `.claudeignore` (anthropics/claude-code#4160)](https://github.com/anthropics/claude-code/issues/4160)

> ℹ️ Limites, nomes de planos e modelos mudam rápido, e novos recursos exigem versões recentes do Claude Code (`claude --version`). Antes de decisões de orçamento, revise `/usage` e a página de preços.

---

## 🤝 Créditos

A estrutura-base e o template de SPEC anti-conflito partiram de um rascunho gerado por IA (Gemini). O conteúdo foi revisado, corrigido e expandido com Claude, e conferido contra a documentação oficial do Claude Code em 16/12/2026.

<table>
<tr>
<td width="120">
<a href="https://bru.ia.br/">
<img src="https://bru.ia.br/001_repo_external/og-image.webp" width="100" alt="Bruno Goulart"/>
</a>
</td>
<td>

**Bruno Goulart** — AI Automation Specialist & Full Stack Developer

Uno a robustez de 18+ anos de código escrito na raça e forjado no braço à inteligência de LLMs, ferramentas hype de automação, DevOps e arquitetura full-stack — do MVP ao deploy em produção.

🔗 **[bru.ia.br](https://bru.ia.br/)**

</td>
</tr>
</table>

---

## 📜 Licença

MIT — use, adapte e distribua livremente, mantendo os créditos de autoria.
