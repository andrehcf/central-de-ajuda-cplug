---
title: Como ajustar um caixa com saldo negativo no ERP
description: "Com o caixa fechado e o servidor desvinculado do PDV, faça uma transferência da conta padrão para a conta do caixa, em dinheiro, para zerar o saldo negativo."
codigo: "FINAN-002"
modulo: Suporte técnico
tela: /dashboard/finance/financial-transaction
atualizado: 2026-12-12
---

# Como ajustar um caixa com saldo negativo no ERP

<div class="cplug-meta" markdown>:material-clock-outline: 10 minutos · :material-format-list-numbered: 4 passos · :material-tag-outline: ERP 2.0 · Finanças · :material-calendar-check: Atualizado em 12/12/2026</div>

Às vezes a conta de um caixa fica com **saldo negativo** no ERP. Para regularizar, faça uma **transferência** de outra conta da empresa para a conta desse caixa, no valor que falta. Exemplo: a conta do Caixa 1 está com -R$ 150,00; uma transferência de R$ 150,00 da conta padrão deixa o caixa zerado.

## Entenda o conceito

| Termo | O que é |
| --- | --- |
| **Conta do caixa** | A conta bancária do ERP que recebe o movimento de um PDV. |
| **Transferência** | O lançamento que leva dinheiro de uma conta para outra da própria empresa. Gera uma saída e uma entrada, já pagas, na categoria **Transferência**. |
| **Aplicativo Offline** | O campo do cadastro do PDV que liga o caixa ao computador servidor. |

A transferência não cria receita nem despesa: só move o valor entre contas. Por isso ela é o jeito certo de acertar o saldo, em vez de lançar uma conta a receber.

**Quando usar:** a conta de um caixa está com saldo negativo e o suporte confirmou que é preciso ajustar. **Quando não usar:** se o saldo está errado porque um lançamento foi feito errado, corrija o lançamento (veja [Como lançar uma conta a pagar ou a receber](../../financas/contas-a-pagar-e-receber.md)).

!!! warning "Antes de começar"
    - O caixa a ser ajustado precisa estar **fechado**.
    - Tenha o valor exato que falta para zerar (ou ajustar) o saldo.
    - Faça com o suporte acompanhando: o passo 1 mexe no cadastro do PDV.

<div class="passos" markdown>

## Feche o caixa e desvincule o servidor

Confira se o caixa está fechado. No ERP, clique em **Ponto de venda** e em **Cadastros**. Edite o PDV do caixa e anote o que está no campo **Aplicativo Offline** (ex.: **Servidor Padrão**). Com o suporte, deixe o campo vazio e salve. O suporte orienta esse passo como pré-requisito antes de movimentar valores na conta do caixa: não pule.

## Abra as transferências

Clique em **Finanças** e em **Lançamentos**. Clique em **Mais ações** e em **Transferências**. Abre a janela **Cadastrar transferência entre contas bancárias**.

## Preencha a transferência

- **Conta de Saída:** a conta padrão da empresa.
- **Conta de Entrada:** a conta do caixa a ser ajustado.
- **Valor:** o valor que falta para zerar o saldo. Exemplo: **150,00**.
- **Data:** a data do ajuste.
- **Método de pagamento:** **Dinheiro**.
- **Descrição:** "Ajuste de caixa negativo" e a data. Exemplo: "Ajuste de caixa negativo 12/12/2026".

## Transfira e confira

Clique em **Transferir**. Aparece **Transferência cadastrada com sucesso**. Confira o saldo da conta do caixa (veja [Como consultar o extrato](../../financas/extrato.md)). Depois, com o suporte, volte o campo **Aplicativo Offline** do PDV para o servidor anotado no passo 1 e salve.

</div>

!!! note "No ERP Legado"
    A transferência fica em **Financeiro > Extrato** > seta do botão **Registrar** > **Transferência**, na janela **Cadastrar Transferência** (Conta Saída, Conta Entrada, Valor, Data, Método e Descrição). O **Aplicativo Offline** fica em **Ponto de Venda > Cadastro**.

!!! tip "Boas práticas"
    - **Escreva sempre "Ajuste de caixa negativo" na descrição**, para o contador achar o lançamento.
    - **Procure a causa com o suporte:** ajustar sem achar a causa pode fazer o problema voltar.

## Deu algum problema?

??? question "Não encontro a conta do caixa na lista"
    Confira em **Finanças > Contas bancárias** o nome da conta ligada ao caixa. Se não souber qual é, fale com o suporte.

??? question "O saldo continua negativo"
    Confira o valor e se a **Conta de Entrada** é a do caixa certo. Se transferiu para a conta errada, fale com o suporte antes de fazer outra transferência.

**Relacionados:** [Como lançar uma conta a pagar ou a receber](../../financas/contas-a-pagar-e-receber.md#transfira-dinheiro-entre-contas-bancarias) · [Como consultar o extrato](../../financas/extrato.md) · [Como cadastrar um ponto de venda](../../ponto-de-venda/cadastrar-ponto-de-venda.md)

<span class="palavras-chave">caixa negativo saldo negativo ajuste de caixa ajustar caixa zerar caixa transferência entre contas cadastrar transferência entre contas bancárias conta de saída conta de entrada conta padrão mais ações transferências aplicativo offline desvincular servidor</span>
