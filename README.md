# RTW-Mind — a IA que liga pro time de retenção antes do cliente cancelar

![.NET](https://img.shields.io/badge/.NET%209-512BD4?style=flat&logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-149ECA?style=flat&logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI%20API-412991?style=flat&logo=openai&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp%20API-25D366?style=flat&logo=whatsapp&logoColor=white)

> Sistema **em produção ativa**, rodando simultaneamente para múltiplos provedores de internet (ISP) reais, de forma whitelabel e isolada por cliente. Este repositório é uma apresentação do projeto para portfólio — mostra **o que o sistema faz e como está desenhado**, sem expor código-fonte, credenciais ou dados de clientes.
>
> Projeto desenhado e desenvolvido individualmente — da arquitetura (ingestão, orquestração, pipeline de IA em dois estágios, motor de retenção) até a operação multi-cliente em produção.

## Índice

- [O que é](#o-que-é)
- [Números da operação](#números-da-operação)
- [Como funciona, por trás da tela](#como-funciona-por-trás-da-tela)
- [Tour pelas telas](#tour-pelas-telas)
- [Desafios técnicos reais encontrados em produção](#desafios-técnicos-reais-encontrados-em-produção)
- [Autor](#autor)

---

## O que é

Toda ligação, chat ou mensagem de WhatsApp que um cliente manda pro suporte de um provedor de internet é uma pista sobre se ele vai cancelar ou não — na maioria das vezes essa pista se perde, porque ninguém tem tempo de reler milhares de atendimentos por semana procurando padrão.

O RTW-Mind lê **todo** atendimento automaticamente, cruza com o histórico do cliente no ERP (contratos, chamados técnicos, faturas) e com o estado da rede (sinal da ONU, conexão PPPoE), e usa IA para decidir: esse cliente está em risco de cancelar? Se sim, abre um caso de retenção com prioridade e prazo de resposta (SLA), e avisa o time no WhatsApp — muitas vezes antes de o próprio cliente ter certeza de que vai cancelar.

É uma plataforma **whitelabel**: a mesma base roda para vários provedores diferentes ao mesmo tempo, cada um com seu próprio banco de dados isolado, sua própria marca e sua própria combinação de integrações (CRM de atendimento, ERP, WhatsApp) — trocar de cliente é configuração, nunca cópia de código.

---

## Números da operação

Dados reais observados numa das instâncias em produção (nada inflado para o portfólio):

| Métrica | Valor |
|---|---|
| Atendimentos analisados por IA | 1.636 |
| Análises em alto risco de cancelamento (score ≥ 2) | 64 |
| Casos de retenção abertos simultaneamente | 33 |
| Casos com SLA de resposta estourado no momento do print | 26 |
| Clientes na base cruzada com o ERP | 588 |
| Fichas analisadas em uma única semana | 508 |
| Provedores diferentes rodando a mesma base de código, isolados | múltiplos, simultâneos |

---

## Como funciona, por trás da tela

Sem entrar em código — a ideia central é um pipeline com responsabilidades bem separadas, coordenado por um **orquestrador** central:

![Arquitetura do RTW-Mind](architecture.svg)

1. **Ingestão** — o sistema busca (por polling ou webhook, dependendo do CRM do cliente) os atendimentos concluídos. Cada atendimento novo vira um item numa fila de análise.
2. **Orquestração** — um componente central recebe cada item da fila e comanda o resto do pipeline: manda enriquecer, manda analisar, decide o que persistir, decide se abre um caso e dispara a notificação. É o único lugar que conhece o pipeline inteiro; os outros componentes só sabem fazer a própria parte.
3. **Enriquecimento** — antes de qualquer IA entrar em ação, o sistema busca no ERP do cliente (contratos, chamados, ordens de serviço dos últimos meses) e no estado técnico da rede (sinal óptico, status da conexão) — e também recupera análises anteriores desse mesmo cliente, pra dar contexto histórico.
4. **Análise de IA em dois estágios** — em vez de uma única IA tentando ler a conversa *e* decidir o score de risco ao mesmo tempo, o trabalho é dividido:
   - Um primeiro estágio lê a conversa inteira mais todo o contexto reunido, e só extrai fatos: resumo, problema relatado, causa raiz, sentimento do cliente, avaliação de cada atendente, menção a cancelamento — e um conjunto de sinais estruturados. Não decide nada de score.
   - Um segundo estágio recebe só esses sinais (não relê a conversa do zero) e aplica uma árvore de decisão fechada, em passos avaliados em ordem de prioridade, pra decidir o score final de risco e a tendência (piorando/estável/melhorando) — sempre com o passo aplicado e a justificativa registrados, pra dar pra auditar depois *por que* a IA decidiu aquilo.
   - Separar em dois estágios reduz o espaço de erro: o primeiro só precisa descrever bem os fatos, o segundo só precisa aplicar a regra certa em cima de sinais já claros.
5. **Persistência** — o resultado final vira uma ficha única no banco. Nunca existem duas fichas para o mesmo atendimento.
6. **Motor de retenção** — se o score for alto o suficiente, o sistema abre (ou atualiza, se já existir um aberto recente) um caso de retenção, com prioridade e prazo de primeira resposta.
7. **Notificação** — o time recebe um alerta no WhatsApp com o nível de risco, o resumo da IA e o link direto pra ficha — e quando o mesmo atendimento gera mais de um tipo de alerta pro mesmo destino, o sistema consolida numa mensagem só, em vez de floodar o grupo.
8. **Dashboard** — tudo isso alimenta um painel em tempo real: visão geral, fila de casos, análises individuais, relatórios agregados e cadastro de clientes cruzando CRM, ERP e rede.

---

## Tour pelas telas

### Login
Tela de entrada, com identidade visual própria do produto (marca white-label configurável por cliente).

![Login](screenshots/login.png)

### Visão Geral
Ponto de entrada do painel: total de análises, pendências, falhas, alto risco, casos abertos, SLA estourado, volume por canal (WhatsApp/VoIP), distribuição de risco e top reclamações técnicas — tudo atualizado automaticamente.

![Visão Geral](screenshots/visao_geral.png)

### Casos de Retenção
A fila de trabalho do time de retenção: prioridade, cliente, gatilho que abriu o caso, tendência de risco, status do SLA (com cor conforme o prazo) e quem é o dono do caso.

![Casos de Retenção](screenshots/casos.png)

### Análises
Todas as fichas geradas pela IA, uma por atendimento: cliente, atendente, canal, status do processamento, risco/tendência e tags automáticas (financeiro, técnico, cancelamento).

![Análises](screenshots/analises.png)

### Relatórios — Top Reclamações
Visão gerencial agregada por período: dispersão de problemas técnicos por alcance de clientes x severidade, separando rede/técnico de ruído comercial/operacional.

![Relatórios — Top Reclamações](screenshots/relatorios_reclamacoes.png)

<details>
<summary>Ver mais abas de Relatórios (Risco de Churn, Resumo Semanal)</summary>

**Risco de Churn** — lista de clientes por nível de risco, tendência, plano e volume de chamados/ordens de serviço:

![Relatórios — Risco de Churn](screenshots/relatorios_churn.png)

**Resumo Semanal** — auditoria automática da própria semana de atendimento: total de fichas, setor com mais problemas, taxonomia de erros recorrentes e desempenho por atendente (gerado por IA, sem intervenção manual):

![Relatórios — Resumo Semanal](screenshots/relatorios_resumo.png)

</details>

### Clientes
Cadastro consolidado cruzando dados do ERP com o histórico de atendimentos: nome, CPF, plano, contratos ativos, tickets abertos e total de análises — busca por nome, CPF ou login PPPoE.

![Clientes](screenshots/clientes.png)

---

## Desafios técnicos reais encontrados em produção

Alguns problemas reais — não hipotéticos — encontrados e corrigidos ao vivo, com dados de atendimentos de verdade:

- **Falso positivo: reincidência financeira sendo tratada como risco técnico.** Um cliente que só pediu a 2ª via de uma fatura via Pix — nada de reclamação de serviço — recebeu score de risco alto porque já tinha pedido fatura em outra data, e a regra de "cliente reincidente eleva o score" não distinguia reincidência financeira de reincidência técnica real. Corrigido com uma exceção explícita: reincidência puramente financeira/administrativa nunca eleva o score sozinha.

- **IA "importando" causa errada de um cadastro relacionado.** Numa conversa em que o cliente só disse que "a internet não tá prestando" — nada sobre falta de energia — a IA registrou a causa raiz como "queda de energia", porque puxou esse rótulo de uma ordem de serviço do mesmo dia que estava no histórico do cliente, mesmo sem o cliente ter mencionado isso na conversa atual. Corrigido proibindo explicitamente a IA de importar causa/rótulo de registros históricos para descrever o problema *atual* — só o que foi dito na conversa conta.

- **Arquitetura de IA dividida em dois estágios pra ganhar precisão.** O pipeline original tentava extrair fatos da conversa *e* decidir o score de risco numa única chamada de IA. Migrado para dois estágios sequenciais — um que só extrai sinais estruturados da conversa, outro que só aplica a árvore de decisão de score em cima desses sinais — isolando onde um erro pode acontecer e tornando cada decisão de score rastreável (fica registrado qual passo da árvore foi aplicado e por quê).

- **Duplicidade de notificação que não era bug.** O time reportou "chegam 2 fichas do mesmo atendimento no WhatsApp" — parecia um bug de análise duplicada, mas na verdade eram dois tipos de alerta diferentes (risco + caso de retenção) configurados pro mesmo destino, cada um mandando sua própria mensagem por design. Resolvido comparando os destinos de cada tipo de alerta antes de montar as mensagens: quando o destino é o mesmo, consolida numa única mensagem; quando é diferente (ex.: um time dedicado só pra casos), mantém as mensagens separadas.

- **Integração nova com CRM sem API — só banco de dados direto.** Um cliente usava um CRM sem API disponível; a única forma de saber que um atendimento novo tinha acontecido era consultar direto o banco MySQL dele. Implementado como um provider plugável de ingestão: consulta periódica só nos registros ainda não processados, enfileira o atendimento no pipeline interno, e só marca como "processado" no banco de origem depois de confirmar que o registro já foi salvo com segurança do lado de cá — evitando reprocessar o mesmo atendimento duas vezes se algo falhar no meio do caminho.

---

## Autor

**Luan Castelhano** — [LinkedIn](https://www.linkedin.com/in/luan-castelhano-797372304/) · [GitHub](https://github.com/luanca3213)

---

*Sistema em produção ativa, atendendo clientes reais de múltiplos provedores de internet. Este repositório contém apenas material de apresentação para fins de portfólio — sem código-fonte, credenciais ou dados de clientes. Nas capturas de tela, dados sensíveis (nome de cliente, CPF, telefone, nome de atendente) foram censurados antes da publicação.*
