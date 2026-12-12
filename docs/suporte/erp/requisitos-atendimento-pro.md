---
title: Requisitos do Atendimento PRO e das mesas e comandas no celular
description: "O que conferir para o Atendimento PRO e o mesa e comanda funcionarem no celular: mesma rede do servidor, firewall, HTTPS no servidor, contrato de cartões, métodos de pagamento e ponto de impressão com o IP do servidor."
codigo: "ERP-015"
modulo: Suporte técnico
atualizado: 2026-12-12
---

# Requisitos do Atendimento PRO e das mesas e comandas no celular

<div class="cplug-meta" markdown>:material-book-open-variant: Guia · Consulta · :material-tag-outline: Atendimento PRO · PDV PRO · Rede · :material-calendar-check: Atualizado em 12/12/2026</div>

O **Atendimento PRO** e as **mesas e comandas** no celular falam com o computador servidor da loja (o CPServer) pela rede local. Quando algo falha, quase sempre é um destes requisitos. Use esta lista para conferir antes de abrir chamado. Exemplo: o garçom lança o pedido no celular, mas ele não chega ao caixa; o celular estava na rede de visitantes.

## Conferências de rede e servidor

- **Mesma rede:** o celular precisa estar conectado à **mesma rede** do computador servidor (não na rede de visitantes nem nos dados móveis).
- **Firewall:** o firewall do servidor precisa estar desativado ou configurado para deixar a comunicação passar (veja [Como desativar o firewall do Windows no servidor e nos caixas](../infraestrutura/desativar-firewall.md)).
- **HTTPS:** a opção **HTTPS** precisa estar habilitada nas configurações do aplicativo servidor. Se não souber onde fica, peça ao suporte para conferir.
- **CPrint:** o CPrint instalado no computador pode atrapalhar a conexão. Se ele estiver instalado e a conexão falhar, fale com o suporte.

## Conferências de pagamento

- O **PDV PRO** e o **Atendimento PRO** exigem o **contrato de cartões ativo** com a operadora (adquirente) da maquininha POS usada pela loja (veja [Quais maquininhas POS são homologadas com o PDV PRO e o Atendimento PRO](pos-homologadas.md)).
- Os **métodos de pagamento** precisam estar vinculados ao aplicativo no ERP, do mesmo jeito que é feito para o totem de autoatendimento (veja [Como escolher as formas de pagamento de cada aparelho](metodos-de-pagamento-na-pos.md)).

## Ponto de impressão para aplicativos no celular

O celular não imprime direto na impressora: manda o pedido para o servidor, que imprime. Por isso, no cadastro da impressora (ponto de impressão), o **IP do servidor** precisa ser o IP do computador servidor (onde roda o CPServer), e não `127.0.0.1`.

- **Impressora de rede:** com o suporte, troque o `127.0.0.1` do servidor pelo IP do computador servidor no ponto de impressão (veja [Como cadastrar uma impressora de rede direta no ERP 2.0](../perifericos/impressora-rede-erp2.md)).
- **Impressora USB:** precisa de uma configuração própria, pelo nome do computador e pelo CPServer (veja [Como imprimir pedidos dos tablets e celulares numa impressora USB do computador servidor](../perifericos/impressora-usb-para-tablets.md)).

**Como ver o IP do computador servidor:** no computador servidor, pressione **Windows + R**, digite `cmd` e pressione **Enter**. Digite `ipconfig` e pressione **Enter**. O IP é o que aparece em **Endereço IPv4**. Copie e cole no campo do IP do servidor.

## Deu algum problema?

??? question "O pedido do celular não chega ao caixa"
    Confira se o celular está na mesma rede do servidor, se o firewall do servidor não bloqueia e se o HTTPS está habilitado no aplicativo servidor. Sincronize o aplicativo do celular e tente de novo.

??? question "O pedido chega, mas não imprime"
    Confira se o IP do servidor no ponto de impressão é o do computador servidor. Se o IP do computador mudou, atualize o cadastro (e fixe o IP: veja [Como fixar o IP do computador no Windows](../infraestrutura/ip-fixo-no-windows.md)).

**Relacionados:** [Quais maquininhas POS são homologadas com o PDV PRO e o Atendimento PRO](pos-homologadas.md) · [Como escolher as formas de pagamento de cada aparelho](metodos-de-pagamento-na-pos.md) · [Como imprimir pedidos dos tablets e celulares numa impressora USB do computador servidor](../perifericos/impressora-usb-para-tablets.md) · [Como cadastrar mesas e setores](../../dispositivos/mesas.md)

<span class="palavras-chave">atendimento pro mesa e comanda no celular garçom celular pedido não chega mesma rede firewall https aplicativo servidor cpserver cprint contrato de cartões ativo métodos de pagamento ponto de impressão ip do servidor ipconfig endereço ipv4 pdv pro</span>
