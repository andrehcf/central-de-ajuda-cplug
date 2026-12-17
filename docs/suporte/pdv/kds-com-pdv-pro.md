---
title: Como fazer as vendas do PDV PRO aparecerem no KDS
description: "Ligue o KDS no ERP, vincule os produtos, ligue o PDV PRO ao computador servidor com as opções Gerar número de venda offline e Gerar e imprimir venda no servidor offline, sincronize e vincule o servidor no aplicativo."
codigo: "PDV-010"
modulo: Suporte técnico
tela: /dashboard/apps
atualizado: 2026-12-17
---

# Como fazer as vendas do PDV PRO aparecerem no KDS

<div class="cplug-meta" markdown>:material-clock-outline: 15 minutos · :material-format-list-numbered: 6 passos · :material-tag-outline: PDV PRO · KDS · ERP 2.0 · :material-calendar-check: Atualizado em 17/12/2026</div>

O **PDV PRO** é o aplicativo de caixa da CPlug para aparelhos Android, como as maquininhas POS. Para as vendas dele aparecerem na tela da cozinha (**KDS**), não basta ligar o KDS: o PDV PRO precisa mandar as vendas pelo **computador servidor** da loja, que é quem entrega os pedidos ao KDS. Exemplo: o operador vende um lanche no PDV PRO e, na hora, o pedido aparece na tela **Preparação** do KDS para a equipe da cozinha iniciar e finalizar o preparo.

## Entenda o conceito

| Peça | Onde fica | O que faz |
| --- | --- | --- |
| **KDS** | No ERP: **Ponto de venda > Configurações > KDS** e **Ponto de venda > KDS** | Liga a função, define as opções de preparo e diz quais produtos vão para cada tela. |
| **Computador servidor (CPServer)** | No computador servidor da loja, aplicativo **Servidor** | Recebe as vendas dos caixas da loja e, nesta configuração, entrega os pedidos ao KDS. |
| **Caixa Servidor** | No cadastro do PDV PRO, em **Dispositivos > Terminais & Dispositivos** (tela **Dispositivo PDV Móvel**, o mesmo tipo de cadastro do PDV Mobile) | Diz qual servidor o PDV PRO usa e se as vendas dele passam por esse servidor. |
| **Servidor Offline** | No aplicativo PDV PRO: **Mais ações > Configurações** | Liga o aparelho ao servidor pela rede da loja. |
| **Tela do KDS** | No aplicativo **KDS** (tablet) ou no módulo KDS do PDV Desktop | Mostra os pedidos para a cozinha. No exemplo, a tela **Preparação**. |

**Por que o servidor.** Na loja com computador servidor, os KDS ficam ligados a ele. Com a opção **Gerar e imprimir venda no servidor offline** marcada, a venda do PDV PRO passa pelo servidor, que entrega o pedido ao KDS.

**Quando usar:** a loja vende pelo PDV PRO e quer os pedidos no KDS. **Quando não usar:** se o problema é um produto que não aparece no KDS vindo de qualquer caixa, comece pela configuração do KDS (veja [Como configurar a tela da cozinha (KDS)](../../dispositivos/kds.md)).

!!! warning "Antes de começar"
    - O computador servidor (CPServer) precisa estar instalado, aberto e cadastrado em **Dispositivos > Terminais & Dispositivos**.
    - O PDV PRO e o servidor precisam estar na **mesma rede** da loja.
    - O KDS da loja precisa estar cadastrado e com **Status** **Ativo** (veja [Como configurar a tela da cozinha (KDS)](../../dispositivos/kds.md)).
    - As opções do passo 1 ficam nas **Configurações do Ponto de Venda**. Combine com a equipe da cozinha antes de mudar com a loja aberta.

Nos prints, o **quadrado vermelho** mostra onde você deve clicar ou digitar.

<div class="passos" markdown>

## Ligue o KDS e escolha as opções de preparo

No ERP, clique em **Ponto de venda**, em **Configurações** e em **KDS**. Ligue a chave **Habilitar KDS** e marque as opções que combinam com a operação da cozinha. Neste exemplo, foram marcadas:

- **Exibir botão "Iniciar Preparo"**: o pedido chega com o botão para a cozinha avisar que começou.
- **Exibir nome do cliente**: o nome do cliente aparece no pedido.
- **Iniciar pedido item a item**: "a produção dos itens do pedido será iniciada item a item". Atenção: com ela marcada, "Produtos sem KDS não serão exibidos nos terminais de produção".
- **Finalizar pedido item a item**: "será necessário finalizar item a item para finalizar todo o pedido".

Clique em **Salvar**, no rodapé. O que cada opção faz está em [Como configurar a tela da cozinha (KDS)](../../dispositivos/kds.md#ligue-o-kds-no-ponto-de-venda).

![Configurações do KDS com a chave Habilitar KDS ligada e as opções Exibir botão Iniciar Preparo, Exibir nome do cliente, Iniciar pedido item a item e Finalizar pedido item a item marcadas](../../imagens/PDV-010/01-configuracoes-kds.png){ loading=lazy }

## Vincule os produtos ao KDS

Clique em **Ponto de venda** e em **KDS**. Na lista, encontre o KDS ativo (ex.: **Cozinha** ou **Preparação**), clique nos **três pontinhos** (⋮) e em **Vincular produtos**. Adicione **todos** os produtos que devem aparecer nessa tela. O passo a passo, com prints, está em [Como configurar a tela da cozinha (KDS)](../../dispositivos/kds.md#abra-os-produtos-do-kds).

![Menu dos três pontinhos de um KDS com a opção Vincular produtos destacada](../../imagens/08.02/03-vincular-produtos.png){ loading=lazy }

## Ligue o PDV PRO ao servidor no ERP

Clique em **Dispositivos** e em **Terminais & Dispositivos**. Na lista, encontre o PDV PRO pelo nome dado a ele e abra o cadastro: abre a tela **Dispositivo PDV Móvel**. Na seção **Caixa Servidor** ("Selecione qual computador servidor seu caixa irá utilizar"):

1. No campo **Caixa Servidor**, escolha o computador servidor da loja (ex.: **Servidor Padrao**).
2. Marque **Gerar número de venda offline**.
3. Marque **Gerar e imprimir venda no servidor offline**: a venda passa pelo servidor, que entrega o pedido ao KDS.
4. Clique em **Salvar**, no rodapé.

![Tela Dispositivo PDV Móvel com o campo Caixa Servidor preenchido com Servidor Padrao e as opções Gerar número de venda offline e Gerar e imprimir venda no servidor offline marcadas](../../imagens/PDV-010/02-caixa-servidor.png){ loading=lazy }

## Sincronize o servidor e o PDV PRO

As mudanças do ERP só chegam aos aparelhos depois da sincronização. A ordem é esta:

1. **O servidor:** no computador servidor, abra a janela do aplicativo **Servidor** da CPlug (o ícone dele é azul e fica perto do relógio do Windows) e clique em **Sincronizar**.
2. **O PDV PRO:** no aplicativo, toque em **Mais ações**, na barra de baixo, e em **Sincronização** (primeira tela do print do próximo passo). Espere terminar: embaixo do nome aparece **Última sincronização** com o tempo.

## Vincule o servidor no PDV PRO

Ainda em **Mais ações**, toque em **Configurações** e, em **Suporte técnico**, em **Configurações do Servidor Offline**. Vincule o computador servidor da loja. Quando o aparelho fica ligado a ele, a tela mostra **Conexão bem sucedida**, com o endereço (IP) do servidor. Toque em **Fechar**; não toque em **Desconectar**, que desfaz a ligação. Se a tela não chegar a **Conexão bem sucedida**, fale com o suporte.

![Três telas do PDV PRO: Mais ações com Sincronização e Configurações destacadas, Configurações com Configurações do Servidor Offline destacada, e a tela Conexão bem sucedida com o IP do servidor destacada](../../imagens/PDV-010/03-pdv-pro.png){ loading=lazy }

## Faça uma venda de teste

No PDV PRO, faça uma venda com um produto vinculado ao KDS e finalize o pagamento. Essa venda é de verdade: use um produto barato e combine com o suporte se ela deve ser cancelada depois. Com as opções marcadas no passo 1, a tela do KDS mostra:

1. O pedido, com o número e o nome do cliente. Clique em **INICIAR PREPARO**.
2. Aparecem os itens do pedido. Marque cada item pronto.
3. Com os itens marcados, clique em **FINALIZAR**.

![Pedido no KDS em três momentos: com o botão Iniciar Preparo, com a lista de itens para marcar e com o botão Finalizar, cada um destacado](../../imagens/PDV-010/04-kds.png){ loading=lazy }

</div>

!!! tip "Boas práticas"
    - **Teste antes do movimento:** depois de configurar, faça uma venda de teste com a equipe da cozinha olhando a tela.
    - **Fixe o IP do computador servidor:** se o IP do servidor muda, o PDV PRO pode perder a ligação com ele (veja [Como fixar o IP do computador no Windows](../infraestrutura/ip-fixo-no-windows.md)).
    - **Produto novo, vínculo novo:** ao cadastrar um produto que vai para a cozinha, vincule ao KDS no mesmo dia.

## Deu algum problema?

??? question "A venda foi feita no PDV PRO, mas não apareceu no KDS"
    Confira, nesta ordem:

    1. O cadastro do PDV PRO tem o **Caixa Servidor** escolhido e a opção **Gerar e imprimir venda no servidor offline** marcada (passo 3).
    2. O produto está vinculado ao KDS (passo 2). Com **Iniciar pedido item a item** marcada, produtos sem KDS não aparecem.
    3. O servidor e o PDV PRO foram sincronizados depois das mudanças (passo 4).
    4. O PDV PRO mostra **Conexão bem sucedida** em **Configurações do Servidor Offline** (passo 5).

    Se continuar, fale com o suporte.

??? question "O PDV PRO não conecta ao servidor"
    Confira se o aparelho está na mesma rede do computador servidor e se o aplicativo **Servidor** está aberto. Veja também se o firewall do servidor não bloqueia a conexão (veja [Como desativar o firewall do Windows no servidor e nos caixas](../infraestrutura/desativar-firewall.md)).

??? question "O servidor não aparece no campo Caixa Servidor"
    O computador servidor precisa estar cadastrado e ativo em **Dispositivos > Terminais & Dispositivos** (veja [Como cadastrar um terminal ou dispositivo](../../dispositivos/cadastrar-terminal.md)). Se não estiver, fale com o suporte.

**Relacionados:** [Como configurar a tela da cozinha (KDS)](../../dispositivos/kds.md) · [Como cadastrar um terminal ou dispositivo](../../dispositivos/cadastrar-terminal.md) · [Como ligar os PDVs ao servidor pela rede local](../infraestrutura/pdv-offline-rede-local.md) · [Como excluir pedidos de delivery e limpar o KDS no banco do servidor (MongoDB)](excluir-pedidos-mongodb.md)

<span class="palavras-chave">kds pdv pro pdv móvel pedido não aparece no kds venda não vai para a cozinha tela da cozinha preparação caixa servidor servidor offline configurações do servidor offline gerar número de venda offline gerar e imprimir venda no servidor offline conexão bem sucedida cpserver sincronizar sincronização habilitar kds iniciar preparo finalizar item a item vincular produtos</span>
