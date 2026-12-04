---
title: Como corrigir um crédito de cliente pago em dinheiro e lançado em outra forma de pagamento
description: O cliente pagou o crédito em dinheiro, mas o operador lançou em PIX ou em outra forma. Veja como conferir o Histórico, deixar o saldo certo no PDV desktop e justificar a diferença no fechamento do caixa.
codigo: "PDV-003"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como corrigir um crédito de cliente pago em dinheiro e lançado em outra forma de pagamento

<div class="cplug-meta" markdown>:material-clock-outline: 10 minutos · :material-format-list-numbered: 7 passos · :material-tag-outline: PDV desktop · Crédito de clientes · Fechamento de caixa · :material-calendar-check: Atualizado em 04/12/2026</div>

O cliente pagou em **dinheiro** para deixar de crédito na loja, mas o operador escolheu outra forma de pagamento na hora de lançar. Às vezes, ele ainda tenta consertar com a função **REMOVER**. Este manual mostra como deixar o saldo do cliente certo e como explicar a diferença no fechamento do caixa. Exemplo: o cliente entregou R$ 50,00 em dinheiro, e o operador lançou em PIX.

## Entenda o conceito

O **crédito do cliente** (ou saldo do cliente) é um valor que a loja guarda para ele usar numa próxima compra. No PDV desktop, ele fica na tela **CRÉDITO DOS CLIENTES**, que tem:

| Parte da tela | Para que serve |
| --- | --- |
| Aba **ADICIONAR** (tecla **F3**) | Colocar crédito na conta do cliente. Em **Método de Pagamento**, você escolhe como ele pagou. |
| Aba **REMOVER** (tecla **F4**) | Tirar crédito da conta do cliente. Aqui o **Método de Pagamento** fica travado em **Dinheiro**: não dá para escolher outro. |
| **Histórico** | A lista do que já foi lançado para aquele cliente. |

**Por que remover não desfaz o erro.** O sistema não tem cancelamento direto desse lançamento. Como a remoção é sempre em **Dinheiro**, ela não tira o valor do PIX. A tabela mostra as contas de quem já removeu e adicionou de novo, no exemplo de R$ 50,00. Ela não é um passo a passo:

| Lançamento | PIX no sistema | Dinheiro no sistema |
| --- | --- | --- |
| 1. Adição errada, em PIX | + R$ 50,00 | |
| 2. Remoção, sempre em Dinheiro | | - R$ 50,00 |
| 3. Adição certa, em Dinheiro | | + R$ 50,00 |
| **Resultado** | **R$ 50,00** | **R$ 0,00** |

Na vida real, os R$ 50,00 estão na gaveta e nada entrou no PIX. Por isso, no fechamento, **sobra** em Dinheiro e **falta** em PIX, no mesmo valor. O total do caixa está certo: só a divisão entre as formas de pagamento ficou trocada.

Quem só fez a adição errada, sem remover, chega à mesma diferença: R$ 50,00 no PIX e R$ 0,00 em Dinheiro no sistema. Por isso, não vale a pena remover.

**Quando usar:** o cliente pagou em **dinheiro**, o valor do crédito está certo, mas ele foi lançado em outra forma de pagamento (como PIX). Serve para quem já usou a função **REMOVER** e para quem ainda não usou. **Quando não usar:** se o cliente pagou em PIX ou cartão, ou se o erro foi no **valor** do crédito ou no **cliente** escolhido. Nesses casos, fale com o suporte antes de lançar qualquer coisa.

!!! warning "Antes de começar"
    - **Não use a aba REMOVER.** Nenhum passo deste manual pede uma remoção.
    - Avise o gerente: a diferença vai aparecer no fechamento e precisa de justificativa.
    - Tenha em mãos o nome do cliente, o valor e a forma de pagamento que foi lançada por engano.
    - Confira o **Histórico** antes de clicar em **CONFIRMAR**, para não lançar o mesmo crédito duas vezes.

<div class="passos" markdown>

## Abra o crédito do cliente

Na tela inicial do PDV, clique em **CRÉDITO DOS CLIENTES** (ou aperte a tecla **C**). Escolha o cliente.

## Confira o que já foi lançado

Olhe o **Histórico**, do lado direito da tela, e veja em qual situação você está. Compare também o valor e a data de cada lançamento.

| O que aparece no Histórico | O que fazer |
| --- | --- |
| Só a **adição errada** (no exemplo, em PIX) | Não remova e não adicione nada: o saldo já está certo. Vá para o passo 5. |
| A adição errada e a **remoção** (em Dinheiro) | Falta a nova adição. Siga para o passo 3. |
| A adição errada, a remoção e a **nova adição** em Dinheiro | Não lance mais nada. Vá para o passo 4. |
| Qualquer outra combinação, ou valores diferentes | Fale com o suporte antes de lançar. |

## Faça a nova adição, só se estiver faltando

Este passo é só para quem tem, no Histórico, a adição errada e a remoção, sem a nova adição. Faça no mesmo PDV e só se o caixa em que o erro e a remoção aconteceram **ainda está aberto**. Se ele já foi fechado, ou se a remoção foi feita em outro caixa, não lance: fale com o suporte.

Clique na aba **ADICIONAR** (ou aperte **F3**). Informe o mesmo valor que foi removido. Em **Método de Pagamento**, escolha **Dinheiro**. Confira os dois e clique em **CONFIRMAR** uma vez só. Se ficar na dúvida se deu certo, olhe o **Histórico** antes de clicar de novo.

## Confira o saldo do cliente

O saldo precisa ser o valor que o cliente pagou, somado ao crédito que ele já tinha, menos o que ele já usou. No exemplo, quem não tinha crédito e não usou nada fica com R$ 50,00. Se o saldo não bater, não lance nada: fale com o suporte. Não tente apagar os lançamentos antigos: eles mostram o erro e a correção, e ajudam quem for conferir depois.

## Não faça reforço no caixa

**Reforço** (ou suprimento) é colocar dinheiro na gaveta e registrar isso no sistema. Aqui ele **não é necessário**: o dinheiro do cliente já está na gaveta. Se houve a remoção e a nova adição, as duas são em Dinheiro e se anulam.

## Feche o caixa com os valores reais

No fim do turno, conte a gaveta e informe o que existe de verdade em cada forma de pagamento. Não mude os números para "bater" com o sistema. No exemplo, a diferença esperada é:

- **Dinheiro:** sobra de R$ 50,00 (há mais dinheiro na gaveta do que o sistema indica);
- **PIX:** falta de R$ 50,00 (o sistema indica o recebimento, mas o valor não entrou na conta).

Se o seu fechamento não tiver uma linha de PIX, pergunte ao gerente em qual linha ele é conferido.

Se a tela mostrar as diferenças e a sobra e a falta não forem do mesmo valor, pode haver outra diferença no caixa. Confira antes de fechar. Se a tela não mostrar, informe só o que você contou e avise o gerente.

## Escreva a justificativa

Registre o motivo no campo de observação ou justificativa do fechamento. Use este texto e troque o que está entre colchetes:

> Divergência de valor entre as modalidades Dinheiro (sobra) e PIX (falta), devido a erro de lançamento manual na adição de crédito do cliente [nome do cliente], no valor de [valor]. O saldo do cliente e o valor total do caixa estão corretos.

Se a forma lançada por engano não foi PIX, troque também o PIX do texto. Se não encontrar o campo no seu fechamento, escreva a justificativa num papel, junte aos comprovantes do caixa e entregue ao gerente.

</div>

!!! tip "Boas práticas"
    - **Confira o Método de Pagamento antes do CONFIRMAR.** É o jeito mais simples de evitar esse erro.
    - **Percebeu o erro na hora? Avise o gerente e não remova.** Anotar a justificativa resolve; a remoção só cria mais lançamentos.
    - **Anote no momento do erro** o cliente, o valor e a forma de pagamento lançada por engano. No fim do turno, é fácil esquecer.

## Deu algum problema?

??? question "Lancei errado, mas ainda não removi nada. Preciso corrigir o saldo?"
    Não, se o valor está certo. Não remova e não adicione nada: o cliente pode usar o crédito. O que fica trocado é só a forma de pagamento no caixa: siga os passos 5 a 7.

??? question "Na aba REMOVER, não consigo trocar o Método de Pagamento"
    É assim mesmo: na remoção, o campo fica travado em **Dinheiro**. Só na aba **ADICIONAR** você escolhe a forma de pagamento.

??? question "O cliente não pagou em dinheiro (pagou em PIX ou cartão e lancei em outra forma)"
    As contas do fechamento mudam nesse caso. Não remova nem adicione nada. Fale com o suporte e informe o cliente, o valor, a forma certa e o que já foi lançado.

??? question "O saldo do cliente ficou maior ou menor do que devia"
    Compare o **Histórico** com a tabela do passo 2 e veja se o cliente já usou parte do crédito. Se algum lançamento foi feito duas vezes, ou se a sua situação não está na tabela, não lance nada por tentativa: fale com o suporte e conte o que aparece no histórico.

??? question "O caixa em que o erro aconteceu já foi fechado"
    Não lance nada para tentar acertar o caixa antigo: um lançamento de hoje entra no caixa de hoje e pode criar outra diferença. Entregue a justificativa ao gerente. Se o crédito do cliente foi removido e não foi lançado de novo, fale com o suporte antes de adicionar.

??? question "Não encontro CRÉDITO DOS CLIENTES no PDV"
    Peça ao responsável para conferir no ERP 2.0 se **Permitir Crédito de clientes no Ponto de Venda** está ligado, na aba **Cliente** (veja [Como configurar o terminal de vendas](../../ponto-de-venda/configurar-terminal.md)). Confira também se o perfil do operador tem a permissão **Crédito de Cliente** (veja [Como criar perfis de acesso](../../configuracoes/perfis-de-acesso.md)).

??? question "O gerente quer conferir a diferença depois"
    No ERP 2.0, o relatório de fechamento de caixa mostra o valor registrado, o informado e a diferença de cada caixa (veja [Como ver o fechamento de caixa](../../relatorios/fechamento-de-caixa.md)). O relatório **Crédito de clientes** mostra as movimentações de crédito (veja o [Guia dos relatórios](../../relatorios/guia-dos-relatorios.md)).

**Relacionados:** [Como configurar o terminal de vendas](../../ponto-de-venda/configurar-terminal.md) · [Como ver o fechamento de caixa](../../relatorios/fechamento-de-caixa.md) · [Como centralizar o fechamento de caixa com vários PDVs](fechamento-com-varios-pdvs.md)

<span class="palavras-chave">saldo do cliente crédito de cliente crédito dos clientes lançamento incorreto correção lançamento errado adição de crédito adicionar remover saldo pagou em dinheiro lancei em pix lancei no cartão crédito pago em dinheiro forma de pagamento errada método de pagamento travado em dinheiro sobra falta diferença no caixa divergência fechamento de caixa justificativa reforço suprimento histórico do cliente</span>
