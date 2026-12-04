---
title: Como definir o saldo de abertura do caixa no ERP Legado
description: Defina no ERP Legado o valor que deve permanecer no caixa como troco para o dia seguinte e saiba o que fazer quando o fundo muda todo dia ou falta dinheiro na gaveta.
codigo: "ERP-005"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como definir o saldo de abertura do caixa no ERP Legado

<div class="cplug-meta" markdown>:material-clock-outline: 5 minutos · :material-format-list-numbered: 6 passos · :material-tag-outline: ERP Legado · PDV · Fechamento · :material-calendar-check: Atualizado em 04/12/2026</div>

O **saldo de abertura** é o dinheiro que já está na gaveta quando o caixa abre, para dar troco. No ERP Legado, você define o valor que deve ficar no caixa de um dia para o outro. Exemplo: a loja quer começar todo dia com R$ 100,00 de troco. No fechamento, R$ 100,00 ficam na gaveta e o resto é retirado.

## Entenda o conceito

Algumas palavras que aparecem no caixa:

| Termo | O que é | Exemplo |
| --- | --- | --- |
| **Saldo de abertura** (ou fundo de caixa, ou troco) | O dinheiro na gaveta no começo do dia | R$ 100,00 |
| **Reforço** (ou suprimento) | Dinheiro que entra na gaveta sem ser venda | R$ 50,00 em moedas |
| **Sangria** | Dinheiro retirado da gaveta durante o dia | R$ 30,00 levados ao cofre |
| **Vendas em dinheiro** | O que os clientes pagaram em dinheiro, sem contar as vendas canceladas | R$ 200,00 |

**A conta do dinheiro na gaveta** é esta:

saldo de abertura + reforços − sangrias + vendas em dinheiro = dinheiro na gaveta

Exemplo: 100 + 50 − 30 + 200 = **R$ 320,00**. Se o valor que deve permanecer é R$ 100,00, sobram R$ 220,00 para retirar.

**Só o dinheiro em espécie conta.** Cartão e PIX não ficam na gaveta, então não servem para o troco. Ao escolher o valor, pense em quanto a loja costuma receber em **dinheiro**, e não no total de vendas.

**E se faltar dinheiro?** Com poucas vendas em dinheiro ou muitas sangrias, a gaveta pode terminar o dia com menos do que o valor definido. Exemplo: o valor é R$ 100,00, mas só sobraram R$ 60,00. Não conte com os R$ 100,00 no dia seguinte. Conte a gaveta antes de começar a vender. Se for colocar mais R$ 40,00 para completar o troco, registre essa entrada como **reforço** no PDV. Se o valor com que o caixa abriu for diferente do que está na gaveta, fale com o suporte antes de lançar qualquer coisa.

**Quando usar:** a loja deixa sempre o mesmo valor de troco. **Quando não usar:** o troco muda todo dia. Nesse caso, deixe o campo em **0,00** e lance um reforço depois de abrir o caixa (veja **Deu algum problema?**).

!!! info "Antes de começar"
    - Combine com o responsável pela loja o valor que vai ficar na gaveta.
    - Se a loja tem mais de um caixa, escolha um valor que sirva para todos: você define uma vez no ERP e depois sincroniza cada PDV. Se os caixas precisam de valores diferentes, fale com o suporte antes de mudar.
    - Anote o valor que está na tela hoje, para poder voltar atrás.
    - Faça a mudança fora do horário de movimento.

Nos prints, as **setas vermelhas** e as **marcações em azul** mostram onde você deve clicar.

<div class="passos" markdown>

## Abra as Configurações do PDV

No ERP Legado, clique na **engrenagem**, no canto de cima, à direita (1). Clique em **Configurações do PDV** (2) e depois na aba **Configurações do PDV** (3). O menu e a aba têm o mesmo nome.

![Engrenagem, opção Configurações do PDV no menu e aba Configurações do PDV indicadas pelas setas 1, 2 e 3](../../imagens/ERP-012/img-103.png){ loading=lazy }

## Encontre a seção Fechamento

Role a página para baixo até a seção **Fechamento**. A página é longa: se preferir, pressione **Ctrl + F** e digite `permanecer` para achar o campo.

## Informe o valor que fica no caixa

No campo **Valor que deve permanecer no caixa**, digite o valor do troco. Exemplo: **100,00**. Antes de seguir, confira se a vírgula ficou no lugar certo.

## Confira as outras opções do fechamento

Na mesma seção ficam opções ligadas ao dinheiro que sai do caixa:

- **Transferência automática ao fechar:** serve para o valor que passa do troco ir sozinho para outra conta no fechamento. Exemplo: ficam R$ 100,00 no caixa e o restante vai para a conta escolhida.
- **Conta de destino:** a conta que recebe essa transferência. Exemplo: a conta "Cofre" ou a conta do banco da loja.
- **Exigir aprovação do fech. de caixa?:** serve para o fechamento passar pela conferência de um responsável.

Se a loja já fecha o caixa do jeito que quer, deixe essas opções como estão. Antes de ligar a transferência ou trocar a conta, combine com quem cuida do financeiro. A transferência é um lançamento no sistema: o dinheiro da gaveta continua precisando ser guardado por alguém.

## Salve a alteração

Clique em **Salvar**. Depois, volte à seção **Fechamento** e confira se o valor ficou gravado.

## Sincronize todos os PDVs

Sincronizar é fazer o caixa buscar no ERP o que mudou. Sem isso, o caixa pode continuar com o valor antigo. Em **cada** computador de caixa, abra o PDV, clique no menu de **três barras**, no canto de cima, à esquerda, e em **Sincronizar** (atalho **Ctrl + S**).

![Menu de três barras do PDV e a opção Sincronizar circulados em azul](../../imagens/ERP-012/img-088.png){ loading=lazy }

O valor é usado como referência no fechamento, para a abertura seguinte. Por isso, no próximo fechamento, conte o dinheiro que ficou na gaveta. Depois, no relatório de fechamento do caixa aberto em seguida, confira o campo **Valor de Abertura**.

</div>

!!! note "No ERP 2.0"
    A opção fica em **Ponto de venda > Configurações > Geral**, aba **Fechamento de caixa**: ligue **Transferir valores automaticamente no fechamento** para informar a conta de destino e o **Valor a permanecer no caixa**. Veja [Como configurar o terminal de vendas](../../ponto-de-venda/configurar-terminal.md).

!!! tip "Boas práticas"
    - **Conte o dinheiro na abertura e no fechamento**, sempre. O sistema mostra o valor esperado; quem confirma é a contagem.
    - **Lance toda sangria e todo reforço no PDV, na hora.** Dinheiro que entra ou sai sem registro vira diferença no fechamento.
    - **Escolha um troco que a loja consegue manter** com as vendas em dinheiro de um dia fraco.
    - **Evite sangria perto do fechamento** que deixe a gaveta com menos do que o troco combinado.

## Deu algum problema?

??? question "O troco da minha loja muda todo dia"
    Deixe **Valor que deve permanecer no caixa** em **0,00**, salve e sincronize os PDVs. Todo dia, logo depois de abrir o caixa, o operador lança um **reforço** com o valor do troco daquele dia. Na tela inicial do PDV, o botão é **SANGRIA / REFORÇO**.

??? question "O caixa abriu com um valor menor do que o configurado"
    Veja quanto dinheiro havia na gaveta no último fechamento. Com poucas vendas em dinheiro ou muitas sangrias, pode não ter sobrado o valor inteiro. Conte a gaveta e, se colocar mais dinheiro para completar o troco, lance um **reforço** só desse valor. Se havia dinheiro suficiente, fale com o suporte e informe a data e o caixa.

??? question "Mudei o valor, mas o caixa continua com o antigo"
    Confira se o valor ficou salvo na seção **Fechamento** e se **aquele** PDV foi sincronizado. O valor serve de referência na hora do fechamento, para a abertura seguinte: confira de novo depois de fechar e abrir o caixa. Se continuar, fale com o suporte.

??? question "O dinheiro da gaveta não bate com o do sistema"
    Refaça a conta: saldo de abertura + reforços − sangrias + vendas em dinheiro (sem as canceladas). Veja se alguma sangria ou algum reforço ficou sem lançar e se alguma venda foi cancelada. No ERP Legado, o relatório fica em **Relatórios > Fechamento de Caixa**.

??? question "Não encontro a seção Fechamento"
    Confira se você abriu a **aba** Configurações do PDV, e não outra, como **Pontos de Impressão**. Se a seção não aparecer, peça a um usuário administrador para olhar ou fale com o suporte.

**Relacionados:** [Como configurar o terminal de vendas](../../ponto-de-venda/configurar-terminal.md) · [Como centralizar o fechamento de caixa com vários PDVs](../pdv/fechamento-com-varios-pdvs.md) · [Como ver o fechamento de caixa](../../relatorios/fechamento-de-caixa.md) · [Guia geral de suporte do ERP Legado](suporte-geral-erp1.md)

<span class="palavras-chave">saldo de abertura saldo inicial valor de abertura fundo de caixa fundo de troco troco do caixa valor que deve permanecer no caixa abrir caixa fechamento de caixa fechar caixa transferência automática conta de destino exigir aprovação reforço suprimento sangria dinheiro na gaveta caixa abriu com valor errado caixa não bate sincronizar erp legado erp 1 versão antiga</span>
