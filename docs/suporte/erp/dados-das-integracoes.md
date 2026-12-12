---
title: Como encontrar os dados das integrações de delivery
description: "Onde o lojista encontra o ID da loja ou o token no iFood, Rappi, Anota Aí, 99Food e Keeta, e como deixar o aceite e a impressão dos pedidos com o PDV."
codigo: "ERP-014"
modulo: Suporte técnico
atualizado: 2026-12-12
---

# Como encontrar os dados das integrações de delivery

<div class="cplug-meta" markdown>:material-book-open-variant: Guia · Consulta · :material-tag-outline: ERP 2.0 · ERP Legado · Integrações · :material-calendar-check: Atualizado em 12/12/2026</div>

Para ligar um aplicativo de delivery ao ERP, a integração precisa de um dado que só o lojista vê no portal do parceiro: o **ID da loja** ou o **token**. Esta página diz onde fica esse dado em cada aplicativo e como deixar o aceite e a impressão dos pedidos com o PDV da CPlug. Exemplo: para abrir o chamado da integração com o iFood, o suporte pede o ID da loja, que fica no Portal iFood.

## Onde fica o dado de cada integração

| Aplicativo | Onde encontrar |
| --- | --- |
| **iFood** | Portal iFood > **Configurações** > **Perfil da Loja** > **ID da Loja**. |
| **Rappi** | Portal Rappi > **Minhas Lojas** (ou **Store Settings** / **Perfil**) > **ID da Loja**. |
| **Anota Aí** | **Configurações** > **Integrações** > **Chave de Integração** (o token). |
| **99Food** | **Lojas** > **Configurações** > **ID da Loja**. |
| **Keeta** | O **ID da Loja** e o **Código de Autorização** só aparecem no momento em que a loja autoriza a integração com a CPlug. Anote na hora. |

Com o dado em mãos, o suporte abre o chamado no formulário padrão de integrações. O token, a chave de integração e o código de autorização dão acesso aos pedidos da loja: trate como senha e não mande em grupo ou rede social.

## Aceite automático: deixe o PDV no comando

Para o aceite do pedido e a mudança de status ficarem no PDV da CPlug:

- **No ERP:** ligue **Aceitar os pedidos automaticamente** na configuração da integração (veja [Como ativar integrações](../../configuracoes/integracoes.md)).
- **No gestor de pedidos do parceiro:** **desligue** o aceite automático.

## Impressão dos pedidos da integração

Para o pedido da integração sair na impressora da CPlug, a impressora precisa estar cadastrada no ERP (veja [Como configurar uma impressora](../../dispositivos/impressora.md)) e informada aqui:

- **ERP 2.0:** **Ponto de venda > Configurações > Modos de pedidos > Delivery** > **Impressão do pedido de integração delivery**. Só funciona com o aceite automático ligado.
- **ERP Legado:** **Engrenagem > Configurações do PDV** > aba **Configurações do PDV** > grupo **IMPRESSÃO** > **Impressão do Pedido de Integração Delivery**.

## Deu algum problema?

??? question "O lojista não acha o ID da loja"
    O nome do menu pode mudar no portal do parceiro. Peça ao lojista para procurar em **Configurações** ou **Perfil da loja**, ou falar com o suporte do próprio aplicativo.

??? question "Os pedidos chegam, mas não imprimem"
    Confira se o aceite automático está ligado no ERP e se a impressora está escolhida em **Impressão do pedido de integração delivery**.

**Relacionados:** [Como ativar integrações](../../configuracoes/integracoes.md) · [Como configurar uma impressora](../../dispositivos/impressora.md) · [Como configurar o terminal de vendas](../../ponto-de-venda/configurar-terminal.md#ligue-o-delivery-em-modos-de-pedidos)

<span class="palavras-chave">id da loja token chave de integração ifood rappi anota aí anotaai 99food keeta código de autorização integração delivery abrir chamado integração aceite automático aceitar os pedidos automaticamente gestor de pedidos impressão do pedido de integração delivery modos de pedidos</span>
