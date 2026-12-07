# Oria Plataforma de Agentes

> Memória de projeto do Claude Code. Curta de propósito: carregada em toda sessão.

Este repositório é **a plataforma que executa o Oria Digital com agentes de IA**: o robô em turnos
(`.claude/robo/`, `.claude/commands/`) e o painel do dono (`painel/`, Vercel). **Não é o produto.**
O produto (pipeline financeiro, banco, n8n, portal) vive em `rodrigovaroto-wq/Oria-Digital`, o
**alvo**: o robô trabalha lá, e daqui só saem scripts, comandos, quadros e o painel.

## Estilo de resposta

- Direto ao ponto: a resposta vem na primeira frase. Frases curtas, um assunto por parágrafo.
- Se faltar informação para executar, pergunte ANTES de fazer.

## Qual repositório é qual (a confusão que este arquivo evita)

| Coisa | Mora em |
|---|---|
| `turno`, `integrador`, `fechamento-do-dia`, `relatorio-semanal`, `checkpoint.sh`, prompts das tarefas agendadas | **aqui** |
| Quadros do robô (`.claude/robo/QUADRO.md`, `raias/N/`) e a chave `Merge automático:` | **aqui** |
| Painel do dono (`painel/`) | **aqui** |
| Central Oria e Atlas (`Apresentações/`) | **aqui** (o Atlas também existe no alvo) |
| Código do produto, migrations, workflows do n8n, portal, `ESTADO.md`, o plano de execução | **alvo** (Oria-Digital) |
| Branches `claude/robo-*`, issues `Robô:`, PRs de fatia | **alvo** |
| `autopilot`, `rodada`, `revisar`, `fechar` e os agentes de desenvolvimento | **alvo** |

Regras:

1. **Nunca edite código do produto a partir deste repositório.** Mudança no alvo é PR no alvo.
2. **Quadro tem commit próprio, só pelo modo `quadro` do `checkpoint.sh`.** Ele recusa a linha
   `Merge automático:` (só o dono liga o merge) e qualquer arquivo que não seja quadro.
3. **O clone da plataforma numa sessão do robô fica em `/home/user/oria-plataforma-agentes`.** Os
   comandos usam esse caminho absoluto. O diretório de trabalho do robô é o alvo.
4. **Os arquivos do plano e da Fase A que o painel lê são do alvo.** Mudar o formato deles quebra o
   painel; os testes do painel precisam de `ORIA_ALVO=<clone do Oria-Digital>`. Sem a variável,
   aparecem como PULADOS, nunca verdes.

## Comandos

```bash
bash .claude/robo/testar-checkpoint.sh                    # checkpoint: 5 seções, todas devem passar
ORIA_ALVO=/caminho/do/Oria-Digital node --test painel/test/painel.test.mjs
```

Não há CI neste repositório ainda: rode os dois acima antes de todo PR.

## As regras que vieram junto

1. **Nunca apresentar ausência como dado.** Quadro ilegível é erro, não "merge desligado".
2. **Todo invariante novo é MEDIDO não-vazio**: desligue a correção, veja reprovar, religue; o
   número de asserts que reprovaram vai na mensagem do commit.
3. **Uma fatia por commit**, com a mensagem contando o defeito, a causa e a medição.
4. **Estágio que não rodou parece estágio que rodou e não achou nada.** Diga o que NÃO foi medido.
