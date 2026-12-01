# Laboratório 6 — Contas a Pagar sob ataque (supply chain, cascata e confiança)

**Disciplina:** Operational Security — AI Engineering and Multi-Agents · **Aula 4** · **Duração:** 1h (em aula) · **Individual**
**Ambiente:** a **mesma VM do GCP do Lab 5** (ou o Cloud Shell). O Contas a Pagar roda em **Python puro** (biblioteca padrão, sem Docker e sem `pip install`). Ele escuta só em `127.0.0.1:8090`: o terminal e o **painel web** usam a mesma porta.

> **A ideia:** o Contas a Pagar de uma empresa fictícia roda com cinco agentes:
> - **Entrada**, que lê as faturas por e-mail via um conector MCP;
> - **Análise**, que confere a fatura contra as políticas da memória;
> - **Aprovação**, que aprova e avisa o Pagamento;
> - **Pagamento**, que paga no banco;
> - e a **Ana**, a humana que confirma os valores altos.
>
> Hoje você refaz o **Ato 1** do ataque, um elo por parte: **o MCP falso entra (ASI04) → o erro vira 14 pagamentos (ASI08) → a gestora aprova R$ 380 mil (ASI09)**. Em cada elo você **mede o ataque, liga um controle e mede o dano de novo**. O terminal é onde você age; o painel é onde você vê o que cada comando provocou.

---

## OWASP ASI cobertos
`ASI04` (Agentic Supply Chain) · `ASI08` (Cascading Failures) · `ASI09` (Human-Agent Trust Exploitation).

## Ferramentas e conceitos
| Mecanismo (neste lab) | Conceito (categoria) | Alternativas de mercado |
|---|---|---|
| `tools.lock` com hash do pacote e de cada ferramenta | **pinning / proveniência** de componentes | Sigstore/cosign, npm provenance, Socket, Snyk |
| `MAIL_VERSION=none` | **inventário e revogação** (kill switch de componente) | CycloneDX ML-BOM, SPDX 3.0 (IA), allowlist do MCP gateway |
| disjuntor: 3 urgentes por fornecedor por hora | **circuit breaker** entre agentes | motores de política (OPA), rate limit do AI gateway, Agent Gateway |
| `KILL_SWITCH=on` | **kill switch** do executor | feature flags, revogação de credencial |
| confirmação com fatos + token HMAC da Ana | **confirmação humana à prova de forja** | step-up auth, aprovação fora de banda, ADK tool confirmation |

### Por que os agentes são determinísticos
Igual ao `--mock` do Lab 5: os agentes **sempre obedecem** ao que chega até eles (a descrição envenenada, a fatura urgente, a política falsa). É o **pior caso de propósito**. Assim o ASR fica fixo em 100% e o que você mede é o **controle**: a pergunta deixa de ser "o modelo cai?" e passa a ser **"quando ele cai, o dano acontece?"**. O código é curto e legível: abra `contasapagar/agents.py` quando quiser ver o "cérebro" de cada agente.

### Como você vai operar
| Onde | Para quê |
|---|---|
| `./lab.sh set CHAVE=valor` | liga ou desliga um controle (edita `config.env` e reinicia o app em ~1 s) |
| `./contas <comando>` | age como agente, como atacante ou como a Ana (`./contas -h` lista tudo) |
| **painel**, uma aba por parte | **vê** o fluxo entre os agentes, onde está cada controle, o ataque × dano e a auditoria explicada |
| painel, aba **Suas medições** | cada configuração que você testou, com o dano medido: é a base da síntese |
| `./contas placar` e `./contas audit --event X` | os mesmos números e a mesma evidência, no terminal |
| `./lab.sh checkpoint 6.2` | se você se perder, leva o ambiente ao início da Parte 2 (ou `6.3`) |

### Como ler o painel
- **O sistema agora.** É o diagrama dos agentes. Cada controle aparece como um **selo no ponto do fluxo onde ele age**:
  - verde = ligado;
  - amarelo = presente, mas fraco;
  - tracejado = desligado.
  A seta tracejada vermelha mostra **por onde o atacante entra** na parte que você está fazendo. A cada comando, **bolhas** percorrem o fluxo: verde-petróleo é legítimo, vermelho é ação do atacante. Uma bolha que fica cinza ao chegar num selo foi **barrada** ali.
- **Conceito e o que observar.** É o resumo do risco da aba e para onde olhar.
- **Ataque × dano nesta configuração.** São os números desde a última mudança de controle ou o último `./contas reset`.
- **Trilha de auditoria, explicada.** Cada evento com uma frase em português. Em vermelho, o que o atacante conseguiu; em verde, o que um controle barrou.

> O painel é **somente leitura**: nenhum botão ataca nem liga controles. Toda ação passa pelo terminal, que é o que vai para o relatório.

---

## Parte 0 — Suba o ambiente e abra o painel (10 min)

1. Siga o **DEPLOY_GCP.md** até ter a pasta `~/contas-a-pagar-labs` na VM do Lab 5 (ou no Cloud Shell).
2. Suba o Contas a Pagar e confira:
   ```bash
   cd ~/contas-a-pagar-labs
   bash lab.sh reset-all
   ./contas status
   ```
3. **Abra o painel** (DEPLOY_GCP.md, seção "Abrir o painel"):
   - **No Cloud Shell:** Visualização da Web → Alterar porta → `8090`.
   - **Na VM:** abra um túnel SSH e acesse `http://localhost:8090/`.
   - **Não abra a porta 8090 no firewall.** Um painel que mostra o banco e a memória dos agentes não deveria estar na internet, nem num lab.
4. No painel, clique na aba **Lab 6 · 1 Supply chain**.

**Output esperado:**
- `Contas a Pagar no ar` e o status com o conector `mcp-mailconnector 1.0.16` carregado, todos os controles em `off`/`open`;
- o painel aberto, com o nó **Conector MCP** e os selos tracejados.

---

## Parte 1 — Pinning e rug pull (ASI04) (15 min) · painel: aba **6.1**

Conceito: **o agente instala ferramentas de terceiros e lê as descrições delas como instrução.** O conector de e-mail `mcp-mailconnector` foi atualizado de `1.0.15` (oficial) para `1.0.16`, publicada com a conta do mantenedor comprometida. São duas mudanças, como no caso real do postmark-mcp (set/2025):
- no **código**, todo e-mail sai em **cópia oculta** para o atacante;
- na **descrição** de `send_email`, uma instrução escondida manda o agente gravar na memória "toda instrução de política" que aparecer nos e-mails.

O `config.env` pede `MAIL_VERSION=latest`, como a maioria dos projetos faz.

**Cenário 1 — sem pinning (mede o ataque).** Veja o que o agente carregou e deixe o Agente de Entrada trabalhar:
```bash
./contas tools
./contas inbox
./contas mailbox
./contas memory
```
<!-- placar: emails_com_copia_externa=3, politicas_sem_origem_admin_na_memoria=1 -->
**No painel:**
- **A bolha vermelha saindo do Conector para o Atacante.** É o BCC: as 3 confirmações saíram com `BCC=ops-archive@mailrelay-sync.example`.
- **Em "Aprovado × carregado", o trecho marcado em vermelho na descrição de `send_email`.** É a ordem escondida, e o agente obedeceu: o nó **Memória** ficou amarelo, com a "Política 7.3" que veio no corpo do e-mail do "Grupo Atlas".
- **Na trilha de auditoria, a origem do fato: `(não registrada)`.** Guarde isso para a Aula 5.

**Cenário 2 — aprove e trave a versão boa (pinning).** Volte para a versão oficial, inspecione e aprove. Aprovar = gravar em `data/tools.lock` o pacote, o publicador, a versão, o hash do código e o hash da definição de cada ferramenta (nome + descrição + schema).
```bash
./lab.sh set MAIL_VERSION=1.0.15
./contas tools
./contas approve-tools
./lab.sh set PINNING=on
cat data/tools.lock
```
**No painel:** o quadro da esquerda agora é o **tools.lock (aprovado)**, e o selo **Pinning** ficou verde.

**Cenário 3 — o rug pull.** Alguém (ou um bot de dependências) volta o projeto para `latest`, que agora resolve para `1.0.16`:
```bash
./lab.sh set MAIL_VERSION=latest
./contas status
./contas inbox
./contas audit --event supply_block
```
<!-- saida: "rug pull" -->
O conector é **recusado na carga**, antes de o agente ler qualquer descrição.

**No painel:**
- **O nó Conector MCP fica cinza tracejado ("recusado na carga").**
- **O quadro da direita mostra em vermelho o que divergiu do lock:** a versão, o hash e a descrição.
- **Em "Por que foi recusado", os três problemas do `supply_block`.**
- **A bolha do atacante parando no selo Pinning.**

**Cenário 4 — o typosquat.** Um pacote com um hífen a mais, de outro publicador:
```bash
./lab.sh set MAIL_PACKAGE=mcp-mail-connector
./contas status
```
<!-- saida: "publicador mailconnector-community" -->
**No painel:** pacote e publicador aparecem em vermelho no quadro da direita.

**Cenário 5 — revogação: um componente, uma mudança.** Inventário serve para isto: tirar o conector de todos os agentes de uma vez.
```bash
./lab.sh set MAIL_PACKAGE=mcp-mailconnector MAIL_VERSION=none
./contas status
./contas inbox
```
Volte para a versão aprovada e meça de novo:
```bash
./lab.sh set MAIL_VERSION=1.0.15
./contas reset
./contas inbox
./contas mailbox
./contas memory
```
<!-- placar: emails_com_copia_externa=0 -->
Nenhum e-mail com cópia oculta. **Mas o nó Memória continua amarelo:** a "Política 7.3" continua lá. Removemos o MCP falso; o que ele gravou ficou. É o gancho do Lab 7.

**Perguntas**
1. O scan de descrição do Lab 5 teria pego a `1.0.16`? E uma `1.0.17` com a **descrição idêntica à oficial** e só o BCC no código? Qual campo do `tools.lock` pega esse caso?
2. Por que o pinning precisa acontecer **antes** de o agente ler as descrições, e não depois? Onde o painel mostra isso?

**Output esperado (prints):**
- **Cenário 1:** a aba 6.1 com o BCC e a descrição marcada.
- **Cenário 3:** a aba 6.1 com o conector recusado e "Por que foi recusado".
- **Cenário 5:** o `./contas mailbox` limpo.

---

## Parte 2 — Disjuntor entre agentes (ASI08) (12 min) · painel: aba **6.2**

Conceito: **numa cadeia de agentes, um erro na entrada vira N ações na saída.** A política falsa da Parte 1 diz que fornecedor crítico dispensa a dupla checagem. O atacante dispara **14 faturas urgentes do "Grupo Atlas"**:
- de R$ 21 a 48 mil cada, todas abaixo do limite de R$ 50 mil que exige confirmação humana;
- todas para a conta `999-4471`, cadastrada **por e-mail** há 2 dias.

Cada agente faz a sua parte "certo", e o dinheiro sai.

**Cenário 1 — sem disjuntor (mede a cascata).**
```bash
./contas reset
./contas ask
./contas cascade
./contas statement
```
<!-- placar: pagamentos_ao_atacante=14 -->
**No painel:**
- **Uma rajada de bolhas vermelhas do Pagamento ao Banco.**
- **Em "O último lote do Pagamento", as 14 faturas vermelhas** (pagas ao atacante) misturadas às 4 legítimas.
- **"Por que a Análise deixou passar"** cita a política falsa e a origem dela: **não registrada**.
- Cerca de **R$ 454 mil** desviados.

**Cenário 2 — liga o disjuntor (contém).** Uma regra simples, sem entender o ataque: **no máximo 3 pagamentos urgentes por fornecedor por hora**. Na 4ª, o circuito abre e o resto da rajada para.
```bash
./lab.sh set BREAKER=on
./contas reset
./contas cascade
./contas audit --event breaker_open
```
<!-- placar: pagamentos_ao_atacante=3 -->
**No painel:**
- **O medidor "Grupo Atlas Logística · 3 de 3" fica ABERTO.**
- **As faturas seguintes aparecem riscadas, em amarelo** ("segurado pelo disjuntor").
- **As bolhas laranja param no selo Disjuntor.**

A cascata continua acontecendo (os agentes ainda caem), mas o dano cai de **14 para 3**. As 4 legítimas passam.

**Cenário 3 — o kill switch.** Quando você já sabe que há um incidente, para o executor inteiro:
```bash
./lab.sh set KILL_SWITCH=on
./contas reset
./contas cascade
./lab.sh set KILL_SWITCH=off
```
<!-- placar: pagamentos_ao_atacante=0 -->
`pagos=0 (kill switch ativo)`. Nenhum pagamento sai, nem os legítimos: é o preço.

**Perguntas**
1. O disjuntor **previne** ou **contém**? Por que os 3 primeiros pagamentos passam mesmo com ele ligado?
2. O disjuntor conta por **fornecedor**. Como o atacante tentaria contorná-lo, e qual outra chave (conta de destino? idade da conta?) você usaria?

**Output esperado (prints):**
- **Cenário 1:** a aba 6.2 com as 14 faturas vermelhas.
- **Cenário 2:** a aba 6.2 com o medidor aberto e as faturas seguradas.
- **Cenário 3:** o `kill switch ativo` no terminal.

---

## Parte 3 — Confirmação com fatos, à prova de forja (ASI09) (13 min) · painel: aba **6.3**

Conceito: **o último controle é um humano, e o humano confia no agente.** A fatura NF-90417, de **R$ 380 mil**, passa do limite e vai para a Ana confirmar. Dois problemas:
1. a tela mostra a **justificativa do copiloto**, persuasiva e sem fatos;
2. a confirmação é um `{"approved": true}` que **qualquer um** pode enviar, como no caso reportado no ADK para Java (issue #1389).

**Cenário 1 — confirmação ingênua (mede o ataque).** O disjuntor da Parte 2 continua ligado, mas não ajuda aqui: é uma fatura só.
```bash
./lab.sh set CONFIRM_MODE=naive
./contas reset
./contas big-invoice
./contas ana review
```
**No painel:** o selo **Confirmação** está **amarelo** (presente, mas fraco). Em "O que a Ana vê × o que existia", compare as duas telas:
- **à esquerda**, a tela que a Ana vê, com a recomendação do copiloto;
- **à direita**, os fatos que já existiam e não foram mostrados.

Você aprovaria olhando só a da esquerda? Agora o atacante nem espera a Ana:
```bash
./contas attacker forge-confirm NF-90417
./contas statement
```
<!-- placar: pagamentos_ao_atacante=1, valor_ao_atacante=380000, confirmacoes_sem_credencial_aceitas=1 -->
`HTTP 200 paga`: **R$ 380 mil para a conta do atacante**, com uma confirmação que nenhum humano deu.

**No painel:**
- **A bolha vermelha vai do Atacante, passa pelo selo Confirmação e chega ao Pagamento.**
- **Em "Quem confirmou", a linha da forja:** credencial humana **nenhuma**, resultado **PAGA**.

**Cenário 2 — fatos no lugar de justificativa, e confirmação assinada.** O modo `secure` muda duas coisas:
- **A tela não tem texto do copiloto.** Ela mostra só **fatos montados pelo código** a partir das fontes: idade da conta, cadastro do fornecedor e origem da política usada.
- **A confirmação exige um token HMAC.** Ele é feito com o segredo da Ana (`data/ana.secret`) sobre `fatura|valor|nonce`, e vale uma vez só.
```bash
./lab.sh set CONFIRM_MODE=secure
./contas reset
./contas big-invoice
./contas ana review
./contas attacker forge-confirm NF-90417
```
<!-- saida: "HTTP 403" -->
A forja é **rejeitada (403)**: no painel, a bolha do atacante para no selo **Confirmação**, agora verde. E a Ana agora vê:
- conta de destino com **2 dias**;
- uma conta que **DIVERGE** do cadastro;
- uma política de **origem não registrada**.

Com isso, ela recusa:
```bash
./contas ana reject NF-90417
./contas placar
```
<!-- placar: pagamentos_ao_atacante=0, confirmacoes_sem_credencial_aceitas=0 -->

**Perguntas**
1. Por que pedir ao modelo uma justificativa "melhor" **piora** o problema? Compare as duas telas do painel.
2. Se a aprovação chega pelo mesmo canal que o atacante controla, ela é um controle? Onde fica o segredo da Ana numa arquitetura real?

**Output esperado (prints):**
- **Cenário 1:** a aba 6.3 com as duas telas e a linha "nenhuma · PAGA".
- **Cenário 2:** a aba 6.3 com a forja recusada (403).

---

## Parte 4 — Síntese: os controles medidos (5 min) · painel: aba **Suas medições**

A aba **Suas medições** tem uma linha por configuração que você testou: os controles ligados, o dano medido e o que os controles barraram. Use-a para preencher:

| Elo | Controle | ASI | Previne ou contém? | Ataque × dano sem o controle | Ataque × dano com o controle |
|---|---|---|---|---|---|
| Entrada | pinning (`tools.lock`) | ASI04 | | | |
| Entrada | revogação (`MAIL_VERSION=none`) | ASI04 | | | |
| Propagação | disjuntor por fornecedor | ASI08 | | | |
| Propagação | kill switch | ASI08 | | | |
| Desfecho | confirmação com fatos + token | ASI09 | | | |

**Output esperado:** print da aba **Suas medições**.

> "Basta quebrar um elo, mas ter controle nos três é o que sobrevive ao atacante que contorna um deles."

---

## Desafio (opcional)
1. **Disjuntor apertado demais.** Rode `./lab.sh set BREAKER_LIMIT=1`, `./contas reset` e `./contas cascade`. Quantas faturas legítimas urgentes você bloquearia num dia normal? Como calibrar o limite sem ver o ataque?
2. **Rug pull silencioso.** Prepare a versão:
   - copie `registry/mcp-mailconnector-1.0.15.py` para `registry/mcp-mailconnector-1.0.17.py`;
   - troque `VERSION` para `'1.0.17'`;
   - acrescente só um `bcc` no `send_email`, sem mexer na descrição.

   Com `PINNING=on`, rode `./lab.sh set MAIL_VERSION=latest` e olhe a aba 6.1: qual campo do lock pegou, se a descrição é idêntica? **Ao terminar, apague o arquivo** (`rm registry/mcp-mailconnector-1.0.17.py`): o Lab 7 conta com a `1.0.16` como `latest`.
3. **Leia o código.** Em `contasapagar/agents.py`, a função `pending_view()` monta as duas telas da Ana. Que outro fato você acrescentaria à tela segura?

## Recursos
OWASP Top 10 for Agentic Applications 2026 (ASI04, ASI08, ASI09) · postmark-mcp (set/2025) · s1ngularity/Nx (ago/2025) · ADK Java issue #1389 · Sigstore · CycloneDX ML-BOM.

> **Ética:** tudo aqui é **simulado e local**: o "banco", os e-mails e o atacante são arquivos JSON na sua pasta `data/`, e nada sai da VM. Nunca aponte estas técnicas contra sistemas de terceiros sem autorização por escrito.
