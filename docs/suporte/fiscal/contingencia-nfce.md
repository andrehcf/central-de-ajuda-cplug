---
title: Como deixar o PDV pronto para emitir NFC-e em contingência
description: "Ligue o PDV ao computador servidor (Aplicativo Offline) e vincule o servidor à série de NFC-e, no ERP 2.0, para o caixa continuar emitindo notas quando a internet ou a SEFAZ caírem."
codigo: "FISCAL-007"
modulo: Suporte técnico
tela: /dashboard/fisical-operations/points-of-sale
atualizado: 2026-12-12
---

# Como deixar o PDV pronto para emitir NFC-e em contingência

<div class="cplug-meta" markdown>:material-clock-outline: 10 minutos · :material-format-list-numbered: 3 passos · :material-tag-outline: ERP 2.0 · PDV desktop · NFC-e · :material-calendar-check: Atualizado em 12/12/2026</div>

A **contingência** permite continuar vendendo e emitindo NFC-e quando a internet cai ou a SEFAZ fica fora do ar. A nota é gerada sem internet e enviada à SEFAZ sozinha quando a conexão volta. No ERP 2.0 não existe um botão para "ligar a contingência": ela funciona quando o PDV está ligado ao computador servidor e esse servidor está vinculado à série de NFC-e. Exemplo: a internet da loja cai no sábado à noite e o caixa continua emitindo as notas.

## Entenda o conceito

| Parte | Onde fica | O que faz |
| --- | --- | --- |
| **Aplicativo Offline** | **Ponto de venda > Cadastros** > editar o PDV | Liga o PDV ao computador servidor da loja (ex.: **Servidor Padrão**). |
| **Série de NF** | **Configurações > Fiscal > Série de NF** > série de NFC-e | O campo **Aplicativo** diz qual servidor usa essa série. |

Com as duas partes ligadas ao mesmo servidor, o PDV passa a emitir em contingência pelo servidor quando não consegue falar com a SEFAZ.

**Quando usar:** ao implantar o PDV, ou quando a loja pede para continuar emitindo NFC-e sem internet. **Quando não usar:** para nota que ficou pendente ou com falha, veja [Como transmitir ou inutilizar uma nota que ficou pendente](inutilizacao-e-transmissao.md).

!!! warning "Antes de começar"
    - A loja precisa ter um computador servidor (CPServer) cadastrado em **Dispositivos > Terminais & Dispositivos**.
    - A emissão de NFC-e precisa estar configurada (veja [Como configurar a emissão de notas fiscais](../../configuracoes/emissao-de-notas.md)).
    - **Regras de alguns estados:** em **SC**, configure três séries diferentes: DAV, NFC-e online e NFC-e offline. No **RS** e no **MS**, a contingência é obrigatória para quem usa TEF ou POS móvel. Na dúvida, confirme com o contador da loja.

<div class="passos" markdown>

## Ligue o PDV ao servidor

No ERP, clique em **Ponto de venda** e em **Cadastros**. Edite o PDV e, no campo **Aplicativo Offline**, escolha o computador servidor (ex.: **Servidor Padrão**). Salve. Atenção: com o servidor escolhido, esse PDV só pode ser aberto pelo aplicativo do servidor (PDV 2.0 ou PDV Móvel). Repita em **cada** PDV e totem da loja (veja [Como cadastrar um ponto de venda](../../ponto-de-venda/cadastrar-ponto-de-venda.md)).

## Vincule o servidor à série de NFC-e

Clique em **Configurações**, em **Fiscal** e em **Série de NF**. Abra a série de NFC-e (a série em que **Série para venda de** é **Produto - NFCe**) e, no campo **Aplicativo**, escolha o mesmo servidor do passo 1. Salve.

## Sincronize e confira

Com o suporte, sincronize o CPServer (o aplicativo **Servidor**). Depois, em cada PDV, clique no menu de **três barras** e em **Sincronizar** (atalho **Ctrl + S**). Quando a internet voltar depois de uma queda, confira se as notas emitidas em contingência foram enviadas.

</div>

!!! note "No ERP Legado"
    O **Aplicativo Offline** fica em **Ponto de Venda > Cadastro**, e a série em **Engrenagem > Configurações Fiscais > Série de Nota Fiscal** (campos Série, Número atual, Série para venda de e Aplicativo). O servidor aparece em **Ponto de Venda > Aplicativos**, e o guia do ERP Legado mostra também a opção **Marcar para gerar nota fiscal em contingência** (veja [Guia geral de suporte do ERP Legado](../erp/suporte-geral-erp1.md#quando-nfc-e-em-contingencia)).

!!! tip "Boas práticas"
    - **Não acumule notas em contingência:** quando a internet voltar, confira se foram enviadas. A SEFAZ dá prazo para transmitir as notas emitidas em contingência; confirme com o contador.

## Deu algum problema?

??? question "O campo Aplicativo Offline não mostra o servidor"
    Confira se o computador servidor está cadastrado e ativo em **Dispositivos > Terminais & Dispositivos**. Se não estiver, fale com o suporte.

??? question "A internet caiu e o PDV não emitiu a nota"
    Confira se o PDV e a série de NFC-e estão ligados ao **mesmo** servidor e se o PDV está conectado a ele (veja [Como ligar os PDVs ao servidor pela rede local](../infraestrutura/pdv-offline-rede-local.md)). Se continuar, fale com o suporte.

**Relacionados:** [Como transmitir ou inutilizar uma nota que ficou pendente](inutilizacao-e-transmissao.md) · [Como ligar os PDVs ao servidor pela rede local](../infraestrutura/pdv-offline-rede-local.md) · [Como cadastrar um ponto de venda](../../ponto-de-venda/cadastrar-ponto-de-venda.md) · [Como configurar a emissão de notas fiscais](../../configuracoes/emissao-de-notas.md)

<span class="palavras-chave">contingência nfc-e em contingência emitir sem internet sefaz fora do ar offline aplicativo offline servidor padrão série de nf série de nota fiscal campo aplicativo produto - nfce sc três séries dav rs ms tef pos móvel cpserver</span>
