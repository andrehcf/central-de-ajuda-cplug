---
title: Como centralizar o fechamento de caixa com vários PDVs
description: A loja tem mais de um PDV e quer receber tudo em um caixa só. Veja como escolher um PDV principal e organizar Balcão, mesas, comandas e delivery entre os caixas.
codigo: "PDV-005"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como centralizar o fechamento de caixa com vários PDVs

<div class="cplug-meta" markdown>:material-clock-outline: 10 minutos · :material-format-list-numbered: 6 passos · :material-tag-outline: PDV desktop · Balcão, mesas, comandas e delivery · :material-calendar-check: Atualizado em 04/12/2026</div>

A loja tem dois ou mais PDVs (os computadores de caixa) e quer conferir todos os recebimentos em um caixa só no fim do dia. Isso se resolve com organização: a equipe lança os pedidos onde for mais prático, mas todos os pagamentos são finalizados em um PDV só. Exemplo: o PDV 2 fica no salão, para lançar mesas e comandas, e o PDV 1 fica na saída, onde todo cliente paga.

## Entenda o conceito

Não há uma configuração para juntar dois caixas em um. Cada PDV tem o seu caixa, com a própria abertura e o próprio fechamento. Por isso, o que conta é **em qual PDV a venda é finalizada**, ou seja, onde o pagamento é recebido e a venda é encerrada.

A tela inicial do PDV desktop tem quatro formas de atendimento. Para concentrar os recebimentos em um caixa, trabalhe assim, depois de conferir que os pedidos aparecem no PDV principal (passo 3):

| Atendimento | Onde lançar | Onde finalizar |
| --- | --- | --- |
| **MESAS** | No PDV mais prático para a equipe | Sempre no PDV principal |
| **COMANDAS** | No PDV mais prático para a equipe | Sempre no PDV principal |
| **DELIVERY** | No PDV mais prático para a equipe | Sempre no PDV principal |
| **BALCÃO** | Só no PDV principal | No mesmo PDV em que começou |

O **PDV principal** não é uma opção do sistema: é um combinado da loja sobre qual computador recebe os pagamentos.

**A diferença do Balcão.** Trate o **BALCÃO** como separado em cada PDV: comece e termine a venda no mesmo computador. Se os dois PDVs venderem no Balcão, conte com **dois fechamentos**, um em cada um.

**Quando usar:** a loja quer conferir o dinheiro em um lugar só, e os outros PDVs servem para lançar pedidos. **Quando não usar:** se há dois operadores recebendo pagamento ao mesmo tempo, cada um com a sua gaveta. Nesse caso, faça um fechamento por PDV, para saber o que cada um recebeu.

!!! info "Antes de começar"
    - Pergunte ao suporte se os PDVs da sua loja estão preparados para mostrar as mesmas mesas, comandas e entregas. Não mude a rede nem o IP dos computadores só por causa deste manual.
    - Combine a mudança com toda a equipe e comece no início de um dia, com os caixas do dia anterior já fechados.

<div class="passos" markdown>

## Escolha o PDV principal

Defina qual computador vai receber todos os pagamentos. Escolha o que fica mais perto de onde o cliente paga e que tem a gaveta de dinheiro, a maquininha e a impressora. No exemplo, é o **PDV 1**.

## Deixe o Balcão só no PDV principal

Combine com a equipe: venda de **BALCÃO** só no PDV principal. Nos outros PDVs, use só **MESAS**, **COMANDAS** e **DELIVERY**.

## Confira se os pedidos aparecem no PDV principal

Com a primeira mesa ou comanda de verdade do dia, lance os produtos no PDV 2. Depois, no PDV 1, abra **MESAS** ou **COMANDAS** e veja se ela está lá, com os mesmos produtos. Faça o mesmo com o primeiro pedido de **DELIVERY**.

Se não aparecer, não lance o pedido de novo no PDV 1, para não duplicar. Receba no PDV em que ele foi lançado e, no fim do dia, feche também o caixa desse PDV. Até o suporte resolver, continue recebendo cada pedido no PDV em que ele foi lançado.

## Finalize todos os pagamentos no PDV principal

Se os pedidos apareceram no PDV principal (passo 3), a equipe pode continuar lançando nos outros PDVs. Na hora de receber, vá sempre ao PDV principal: abra a mesa, a comanda ou a entrega, receba o pagamento e encerre a venda ali.

## Confira os outros PDVs antes de fechar

No fim do dia, veja se não ficou mesa, comanda ou entrega em aberto. Pergunte também se alguém finalizou alguma venda fora do PDV principal. Se isso aconteceu, aquele PDV precisa do próprio fechamento.

## Feche o caixa e confira no ERP

Faça o fechamento no PDV principal. Se outro PDV também está com o caixa aberto, feche o dele, mesmo que não tenha recebido nada: informe só o que existe de verdade na gaveta dele.

Depois, confira no ERP 2.0, em **Relatórios** → **Financeiro** → **Fechamento de caixa**. Cada caixa aparece em uma linha, e o filtro **PDV** mostra só o computador que você escolher (veja [Como ver o fechamento de caixa](../../relatorios/fechamento-de-caixa.md)).

</div>

!!! tip "Boas práticas"
    - **Deixe um aviso perto dos outros PDVs:** "Só lançar pedidos. Pagamento no PDV 1".
    - **Dê nomes fáceis aos PDVs**, como "Caixa Principal" e "Salão", para não confundir no relatório (veja [Como cadastrar um ponto de venda](../../ponto-de-venda/cadastrar-ponto-de-venda.md)).
    - **Tenha um plano para o horário de pico:** se for preciso receber em dois PDVs, avise a equipe que naquele dia serão dois fechamentos.

## Deu algum problema?

??? question "Dá para juntar os dois caixas depois que o dia acabou?"
    Não há uma opção para isso. Feche cada PDV com os valores dele e some os dois na sua conferência. No dia seguinte, se os pedidos aparecem no PDV principal (passo 3), finalize tudo nele.

??? question "Alguém recebeu uma mesa no PDV errado"
    Não cancele a venda só para mudar de caixa. Deixe o dinheiro dela na gaveta do PDV em que foi recebida e feche também o caixa desse PDV.

??? question "Os dois PDVs venderam no Balcão"
    Faça dois fechamentos, um em cada computador. Para concentrar os recebimentos em um só, deixe o **BALCÃO** apenas no PDV principal (passo 2).

??? question "A mesa ou o pedido lançado no PDV 2 não aparece no PDV 1"
    Receba no PDV em que o pedido foi lançado (passo 3). Depois, nos dois PDVs, clique no ícone **Status do servidor**, na barra de cima, e veja se aparece **Você está conectado ao servidor**. Só olhe: não mude o IP nem a porta. Fale com o suporte e informe o nome dos dois PDVs e o que apareceu em cada um.

??? question "O PDV não deixa fechar o caixa porque há pedidos em aberto"
    A loja pode ter ligado a opção **Bloquear fechamento se houver pedidos em aberto**. Veja quais pedidos estão abertos e receba os que faltam. Se algum foi lançado por engano, chame o gerente antes de encerrar. A opção fica nas configurações do terminal (veja [Como configurar o terminal de vendas](../../ponto-de-venda/configurar-terminal.md)). Só mude com o responsável: ela vale para todos os caixas da loja.

**Relacionados:** [Como ver o fechamento de caixa](../../relatorios/fechamento-de-caixa.md) · [Como cadastrar um ponto de venda](../../ponto-de-venda/cadastrar-ponto-de-venda.md) · [Como usar comandas](../../ponto-de-venda/comandas.md) · [Como corrigir um crédito de cliente pago em dinheiro e lançado em outra forma de pagamento](corrigir-saldo-de-cliente.md) · [Como ligar os PDVs ao servidor pela rede local](../infraestrutura/pdv-offline-rede-local.md)

<span class="palavras-chave">dois caixas dois pdvs vários pdvs mais de um caixa fechamento de caixa fechar caixa unificar juntar caixas centralizar fechamento único mesas comandas delivery entregas balcão pdv principal pdv secundário terminal salão mesa não aparece no outro caixa</span>
