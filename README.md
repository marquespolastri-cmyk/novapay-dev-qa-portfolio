# NovaPay — Correção de Bug e Testes de Regressão na AWS conduzidos com Agentes de IA

**Papel:** Software Engineer (Dev & QA) · **Contexto:** projeto prático baseado em um cenário real de fintech, plataforma de
pagamentos implantada na minha própria conta AWS · **Stack:** Python · AWS Lambda · API Gateway · DynamoDB · pytest ·
Claude Code · Git/GitHub

![Arquitetura da solução](architecture.png)

## O problema
Um lojista reportou uma diferença numa compra de $10.59: o recibo dizia **$10.59**, o dashboard registrou **$10.58**.
Numa plataforma de pagamentos, um centavo a menos é um defeito de precisão financeira. A regra do time para dinheiro:
todo valor é um número inteiro de centavos, nunca um float.

## O que eu fiz (dirigindo um time de agentes de IA)
- Montei um time de agentes de função no Claude Code (`qa-engineer` e `backend-developer`, definidos como arquivos em
  `.claude/agents/`) e um `CLAUDE.md` que diz a regra do dinheiro.
- Reproduzi o defeito com o carrinho exato: $4.85 + $3.55 + $2.19.
- Pedi ao agente `qa-engineer` que provasse o defeito com um teste de regressão que falhou (vermelho) antes de qualquer
  correção.
- Pedi ao agente `backend-developer` a análise de causa raiz e a correção da conta do dinheiro, numa branch só dele
  (`fix/one-cent-rounding`).
- Revisei cada plano antes de dizer go, revisei o pull request eu mesmo e fiz o merge.

  ## Como eu conduzi os agentes

  ### O formato das instruções

  Todo pedido seguiu o mesmo modelo:

  1. **Qual agente usar.** Por exemplo: "Use o agente `qa-engineer`" ou "Use o agente `backend-developer`". Cada tarefa ia para o
  especialista certo: o QA escreve *****s e o backend corrige e publica.
  2. **O que fazer, de forma objetiva e com escopo fechado.** Por exemplo: "Escreva um ***** com esse carrinho exato esperando 1059
  centavos. **Não corrija nada.**"
  3. **Os limites, ditos de forma explícita:**
     - "sem nunca mostrar o valor" do `GH_TOKEN`;
     - "não mude nada ainda";
     - "não faça commit de nada ainda";
     - "não faça o merge: eu mesmo vou revisar e fazer o merge";
     - "só se [os *****s] passarem, publique".
  4. **"Planeje primeiro e espere o meu OK."** Nenhuma ação que mudasse arquivos, o Git ou a AWS rodou sem eu ler o plano e
  responder "pode seguir".
  5. **O formato da resposta, quando eu precisava de algo rápido.** Por exemplo: "no máximo quatro linhas, sem tabela" ou
  "exatamente nestas 4 linhas com rótulo".

  ### O que eu conferi nos planos

  Em cada plano eu verificava:

  - **O que muda e o que não muda:** arquivos, Git, AWS, app no ar.
  - **Se o plano mexia no app no ar.** No último deploy, pedi uma linha específica: "Muda o app no ar: sim/não".
  - **Se havia um jeito de desfazer.** Por exemplo, voltar para a `main` e publicar de novo.
  - **Se a mudança precisava de aprovação.** Pela política do time, qualquer mudança em dinheiro precisa do OK da gerente de
  pagamentos.

  Os planos também me levaram a tomar decisões:

  - **6 *****s ou 8?** Perguntei por que apareciam 6 *****s e não 8. A resposta foi que o pytest conta funções, não asserts, e os
  três carrinhos estavam no mesmo *****. Escolhi separar cada carrinho com `@pytest.mark.parametrize`, para que cada um falhe ou
  passe pelo próprio nome.
  - **Compra ao vivo:** o PR ia citar uma compra no ar que ninguém tinha feito ainda. Decidi fazer essa compra **eu mesmo** antes de
  abrir o PR, em vez de deixar o agente gravar um pagamento no app em produção.
  - **Vermelho de verdade:** pedi para rodar os *****s novos contra o código antigo antes do PR. Assim o "vermelho → verde" dos três
  carrinhos ficou provado (3 failed → 8 passed), e não apenas calculado.

  ### O que eu conferi no código e no app

  - **A causa do bug**, com as linhas exatas antes da correção: a soma em `float` e o `int(price * 100)`, que cortava em vez de
  arredondar.
  - **O diff da correção:** `Decimal` com `ROUND_HALF_UP`, soma só de centavos inteiros e o recibo gerado a partir dos mesmos
  centavos.
  - **A saída dos *****s** em cada etapa: `1 failed, 5 passed` → `6 passed` → `8 passed`.
  - **O app no ar:** comprei Oat Milk Latte + Blueberry Muffin + Chocolate Chip Cookie com o cartão de ***** e conferi **$10.59 no 
  recibo e no dashboard**.
  - **O pull request:** revisei e fiz o merge eu mesmo.

  ### O que o Claude conferiu a cada passo

  O Claude não confiou só no relato dos agentes. Depois de cada tarefa, ele refez a verificação por conta própria:

  - rodou os *****s de novo e conferiu o `git status`, para garantir que só os arquivos esperados tinham mudado;
  - confirmou a porta e o processo do servidor local com `ss` e `curl`;
  - conferiu que o token não ficou gravado no `.git/config` depois de cada clone, push e pull;
  - conferiu o estado do PR (aberto, sem merge) antes de me passar o link.

  Antes de instalar a ferramenta da NovaPay, ele também **leu o script de instalação e o código Python** que o script baixa, em vez
  de rodar `curl | bash` direto. Só depois instalou, e conferiu que o arquivo instalado era idêntico ao que tinha lido.

## Resultados
- **Causa raiz encontrada:** o Python soma 4.85 + 3.55 + 2.19 como `10.589999999999998`, e o `int(price * 100)` cortou
  para 1058 centavos.
- **Correção:** dinheiro contado em centavos inteiros desde o início (`Decimal` com `ROUND_HALF_UP` explícito), no
  `app/api/novapay_api.py`.
- **Teste de regressão:** `1 failed` (`assert 1058 == 1059`) antes da correção, **8 passed** depois.
- **Validado de ponta a ponta no deploy no ar:** deploy com `novapay deploy`, mesma compra de novo: **$10.59** no
  recibo e no dashboard.
- **Entregue com revisão:** um pull request com a descrição em palavras simples, revisado e com merge feito.

## O teste
  ## O *****

  ~~~python
  @pytest.mark.parametrize("items, cents", [
      # Bean & Bloom ticket: 485 + 355 + 219 = 1059 cents. Receipt says $10.59, dashboard said $10.58.
      (("oat-latte", "blueberry-muffin", "choc-cookie"), 1059),
      # One oat latte: 485 cents.
      (("oat-latte",), 485),
      # 485 + 355 + 300 = 1140 cents.
      (("oat-latte", "blueberry-muffin", "espresso"), 1140),
  ])
  def test_cart_is_exact_cents(items, cents):
      _, payment, _ = buy(*items)
      assert payment["amount_cents"] == cents
  ~~~

  **Como ele funciona:**
  - **Um ***** para cada carrinho:** com `@pytest.mark.parametrize`, o mesmo ***** roda uma vez para cada carrinho. Se um deles
  falhar, aparece pelo próprio nome, e os outros continuam sendo testados.
  - **Só centavos inteiros:** o valor esperado é sempre um `int`, como 1059, e nunca um float como 10.59. O próprio ***** segue a
  regra do dinheiro.
  - **Carrinhos reais do cardápio:** a compra passa pelo helper `buy(...)`, que usa o mesmo caminho da API de verdade: cardápio,
  cartão de *****, pagamento e recibo.

  **Vermelho: os *****s novos rodados contra o código antigo**
  ~~~
  test_cart_is_exact_cents[items0-1059] FAILED    assert 1058 == 1059
  test_cart_is_exact_cents[items1-485]  FAILED    assert 484 == 485
  test_cart_is_exact_cents[items2-1140] FAILED    assert 1139 == 1140
  3 failed, 5 passed
  ~~~

  **Verde: os mesmos *****s com a correção**
  ~~~
  test_cart_is_exact_cents[items0-1059] PASSED
  test_cart_is_exact_cents[items1-485]  PASSED
  test_cart_is_exact_cents[items2-1140] PASSED
  8 passed
  ~~~

## Evidências
| O que mostra | Print |
|---|---|
| O plano do agente e o meu "go" | ![plano](01-plano-e-go.png) |
| Os agentes e o CLAUDE.md com a regra do dinheiro | ![agentes](02-agentes-e-claude-md.png) |
| O defeito: recibo $10.59, dashboard $10.58 | ![bug](03-recibo-vs-dashboard.png) |
| O teste de regressão, vermelho e depois verde | ![teste](04-teste-vermelho-e-verde.png) |
| O dashboard no ar com $10.59 depois do deploy | ![no ar](05-dashboard-no-ar.png) |
| O pull request com merge e o histórico | ![pr](06-pr-e-historico.png) |

## Como funciona
1. Reproduzir o defeito com o carrinho exato numa cópia do app.
2. Provar o defeito com um teste que falha.
3. Corrigir a conta do dinheiro, rodar os testes até passarem, e fazer o deploy.
4. Comprar o mesmo carrinho de novo no app no ar, depois revisar e fazer o merge do pull request.

## O que eu aprendi
  ## O que eu aprendi

  - **Dirigir agentes de IA:** o agente faz bem o que é pedido de forma clara e com limites explícitos. Por isso, todo pedido meu
  dizia qual agente usar, o que fazer, o que **não** fazer ("não corrija nada", "não faça o merge", "nunca mostre o token") e
  terminava com "planeje primeiro e espere o meu OK". Separar os papéis também ajudou: o `qa-engineer` escreve o ***** que falha e o
  `backend-developer` corrige. Assim, quem prova o bug não é o mesmo agente que o conserta.

  - **Revisar o plano e o código de um agente:** revisar não é só ler e dizer "ok", é procurar o que o plano está assumindo sem
  provar. Nos planos e nos resultados encontrei três coisas assim. O pytest mostrava 6 *****s onde eu esperava 8, porque os três
  carrinhos estavam dentro de um único *****. A descrição do PR ia citar uma compra no ar que ninguém tinha feito. E o "vermelho"
  dos três carrinhos tinha sido calculado, não visto falhar. Em cada caso pedi a prova real antes de seguir: separei os *****s com
  parametrize, fiz a compra eu mesmo e rodei os *****s contra o código antigo.

  - **Dinheiro e ponto flutuante:** o computador não guarda 4,85 de forma exata. Ele guarda 4,8499…, então somar preços como `float`
  e depois cortar com `int(x * 100)` faz um centavo sumir, até com um único café (485 virava 484). O pior é que o erro fica
  escondido: o recibo arredondava e mostrava $10.59, enquanto o valor gravado era 1058. A regra que fica: dinheiro é sempre um
  número inteiro de centavos desde o início. O texto do preço vira centavos com `Decimal` e um arredondamento explícito, e só
  centavos inteiros são somados.

---
[Marques Polastri] · [https://www.linkedin.com/in/marquespolastri/]

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).
