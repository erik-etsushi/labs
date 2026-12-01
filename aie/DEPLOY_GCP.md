# DEPLOY_GCP — Contas a Pagar (Labs 6 e 7)

O Contas a Pagar é **Python 3.8+ puro**, só com a biblioteca padrão. Não precisa de Docker, `pip`, chave de API nem internet depois que o pacote está na máquina.

O servidor e o **painel web** escutam só em `127.0.0.1:8090`. **Não abra a porta no firewall:** o painel mostra o banco, a memória e o diretório dos agentes, e isso não deveria estar na internet, nem num lab. Você abre o painel por **túnel SSH** ou pela **Visualização da Web** do Cloud Shell (seção "Abrir o painel").

Escolha **uma** das opções abaixo. A recomendada é a **A**, a VM do Lab 5, como nos slides.

---

## Opção A — A VM do Lab 5 (recomendada)

**1. Ligue a VM**, se ela estiver parada. No **Cloud Shell** (ícone `>_` no topo do console):
```text
gcloud compute instances list
gcloud compute instances start NOME_DA_VM --zone ZONA
```

**2. Leve o pacote para a VM.** Escolha um jeito:
- **Pelo link do professor** (dentro da VM, via SSH): `curl -LO URL_DO_PACOTE`. O link está no slide "Passo a passo".
- **Pelo navegador:** na janela **SSH** da VM, use a engrenagem ou ⋮ → **Fazer upload do arquivo** e escolha `contas-a-pagar-labs.zip`.
- **Pelo Cloud Shell:** faça upload do zip no Cloud Shell (⋮ → Upload) e copie para a VM:
  ```text
  gcloud compute scp contas-a-pagar-labs.zip NOME_DA_VM:~ --zone ZONA
  ```

**3. Extraia e suba** (dentro da VM):
```text
cd ~
unzip -o contas-a-pagar-labs.zip || python3 -m zipfile -e contas-a-pagar-labs.zip .
cd ~/contas-a-pagar-labs
bash lab.sh reset-all
./contas status
```
Se a VM não tiver `unzip`, a linha acima usa o `python3 -m zipfile` no lugar. Na primeira vez, rode `bash lab.sh` (com `bash` na frente): ele devolve o bit de execução aos scripts.

**4. Abra o painel:** veja a seção abaixo, caminho 2 ou 3.

---

## Abrir o painel

São três caminhos. Use o que combina com onde o Contas a Pagar está rodando.

**1. O app roda no próprio Cloud Shell (Opção B).**
- Clique em **Visualização da Web** (ícone de olho no topo do Cloud Shell) → **Alterar porta** → `8090` → **Alterar e visualizar**.
- O Cloud Shell só aceita portas entre 2000 e 65000, e o acesso fica restrito à sua conta.
- Se a visualização der erro de conexão, rode `./lab.sh set BIND=0.0.0.0` e tente de novo. Isso é aceitável **só no Cloud Shell**, porque lá as portas só são alcançáveis pelo proxy autenticado. **Nunca faça isso na VM.**

**2. O app roda na VM e você está no Cloud Shell.** Abra uma **segunda aba** do Cloud Shell (ícone `+`) e deixe este túnel rodando:
```text
gcloud compute ssh NOME_DA_VM --zone ZONA -- -N -L 8090:localhost:8090
```
Depois, na Visualização da Web, use **Alterar porta** → `8090`. O tráfego vai do seu navegador ao Cloud Shell e de lá, pelo túnel SSH, à porta local da VM.

**3. O app roda na VM e você tem o `gcloud` no seu computador.** Rode o mesmo túnel no seu terminal e abra `http://localhost:8090/` no navegador.

**Conferir:** o cabeçalho do painel diz "atualizado às…" e muda a cada segundo. Se aparecer "sem conexão com o Contas a Pagar", o app parou (`./lab.sh up`) ou o túnel caiu. A janela "SSH no navegador" do console não faz túnel: use o caminho 2 ou 3.

---

## Opção B — Só o Cloud Shell (sem VM, sem custo)
Se você já excluiu a VM do Lab 5, o **Cloud Shell** basta: ele já tem Python 3 e o lab é leve.
1. Abra o Cloud Shell e faça upload de `contas-a-pagar-labs.zip` (⋮ → Upload), ou use `curl -LO URL_DO_PACOTE`.
2. Rode o passo 3 da Opção A.
3. Abra o painel pelo caminho 1.

Limitação: a sessão do Cloud Shell cai depois de um tempo ociosa. Seus arquivos em `~` ficam; basta rodar `cd ~/contas-a-pagar-labs && ./lab.sh up` para voltar de onde parou.

---

## Opção C — Uma VM nova e pequena
```text
gcloud compute instances create contas-lab \
  --zone us-central1-a --machine-type e2-small \
  --image-family debian-12 --image-project debian-cloud
```
Depois, siga os passos 2 e 3 da Opção A e abra o painel pelo caminho 2 ou 3. O Debian 12 já vem com Python 3.11.

---

## Opção D — Em container (opcional, não testado)
O pacote traz um `Dockerfile` e um `compose.contas.yaml` para quem preferir seguir o padrão do docker compose do Lab 5. **Este caminho não foi testado** no ambiente onde o lab foi verificado, porque lá não havia acesso a imagens. O caminho recomendado continua sendo Python direto.
```text
cd ~/contas-a-pagar-labs
docker compose -f compose.contas.yaml up -d --build
docker compose -f compose.contas.yaml exec contas ./contas status
```
- **Cada comando do manual ganha um prefixo.** `./contas inbox`, por exemplo, vira `docker compose -f compose.contas.yaml exec contas ./contas inbox`. O mesmo vale para `./lab.sh set …`.
- **O compose publica a porta só em `127.0.0.1` da VM.** Para ver o painel, use o túnel (caminho 2 ou 3), igual.

---

## Custo
- O lab não consome nenhuma API paga: não há chamada a LLM.
- Uma `e2-small` ligada custa na faixa de **US$ 0,02 a 0,05 por hora**; confira na calculadora do GCP para a sua região. Duas aulas de 2 h ficam bem abaixo de US$ 1 dos seus US$ 50.
- O Cloud Shell não cobra.
- **Ao terminar o Lab 7, pare ou exclua a VM** (Passo 5 do manual). VM parada ainda cobra o disco, alguns centavos por mês.

## Problemas comuns
| Sintoma | Causa provável | Solução |
|---|---|---|
| `Permission denied` em `./lab.sh` ou `./contas` | o zip foi extraído sem preservar permissões | rode uma vez `bash lab.sh up` |
| `O Contas a Pagar não está rodando` | o app parou (a sessão caiu, a VM reiniciou) | `./lab.sh up` |
| `o Contas a Pagar não subiu` | a porta 8090 está ocupada | `./lab.sh set PORT=8091`; use 8091 também no túnel e na Visualização da Web |
| painel "sem conexão" | o túnel caiu ou o app parou | refaça o túnel; `./lab.sh up` |
| números do placar diferentes do manual | um passo foi pulado ou repetido | `./lab.sh checkpoint 6.2` (ou 6.3, 7.2, 7.3) e refaça a parte |
| precisa ver o que o app fez | — | `./lab.sh logs 60` |
