---
title: Como vincular a maquininha Smart TEF ao PDV
description: Ligue a maquininha Smart TEF ao caixa lendo o QR Code da tela CPlug Pay do PDV e vincule o contrato de cartões da loja.
codigo: "PDV-002"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como vincular a maquininha Smart TEF ao PDV

<div class="cplug-meta" markdown>:material-clock-outline: 10 minutos · :material-format-list-numbered: 6 passos · :material-tag-outline: PDV desktop · TEF · Smart TEF · :material-calendar-check: Atualizado em 04/12/2026</div>

Para a maquininha Smart TEF trabalhar junto com o caixa, ela precisa ser ligada ao PDV. Isso é feito com um QR Code: o PDV mostra o código na tela e a maquininha lê com a câmera. Depois, você vincula o contrato de cartões da loja. Exemplo: chegou uma maquininha Smart TEF para o caixa 1 e ela precisa ser ligada ao PDV desse caixa.

## Entenda o conceito

| Termo | O que é |
| --- | --- |
| **TEF** | O pagamento com cartão integrado ao PDV. |
| **Smart TEF** | O TEF feito com uma maquininha inteligente (também chamada de POS), que tem tela, câmera e aplicativos. |
| **CPlug Pay** | O aplicativo que lê o QR Code do PDV. É também o nome da tela do PDV que mostra o código. |
| **Contrato de cartões** | O cadastro do ERP com a operadora, as taxas e os prazos dos cartões. |
| **Área administrativa** | A parte do PDV com as configurações do caixa, que pede usuário de gerente ou administrador. |

São duas ligações diferentes: o **QR Code** liga a maquininha ao caixa, e o **contrato de cartões** liga o TEF às condições da operadora. Faça as duas.

**Quando usar:** ao colocar uma maquininha Smart TEF nova num caixa, ou quando o suporte pedir para vincular de novo. **Quando não usar:** se o caixa usa um PINPAD, o aparelho do cartão ligado por cabo ao computador, veja [Como configurar o TEF no ERP 2.0 e instalar no PDV](../erp/tef-erp2.md).

!!! info "Antes de começar"
    - Confirme com o suporte se o **Smart TEF** está contratado para a loja e se o TEF já está instalado nesse caixa, ou se a instalação precisa ser feita antes.
    - Tenha o **contrato de cartões** cadastrado e **Ativo** no ERP 2.0, em **Finanças > Contrato de cartões e Outros** (no menu, o nome aparece cortado). Veja [Como cadastrar as taxas do cartão](../../financas/taxas-do-cartao.md).
    - Confirme com o suporte se o modelo da maquininha é homologado, ou seja, aprovado para funcionar com o PDV.
    - Tenha um usuário de gerente ou administrador do PDV.
    - Deixe a maquininha carregada e com internet.
    - Se for a primeira vez que a loja usa o Smart TEF, faça com o suporte acompanhando.

<div class="passos" markdown>

## Abra o CPlug Pay na maquininha

Na maquininha, abra o aplicativo **CPlug Pay** e escolha a opção de ler QR Code. Se a maquininha pedir permissão para usar a câmera, autorize. Deixe o aparelho à mão.

## Abra a Área administrativa do PDV

No computador do caixa, com o PDV aberto, clique no menu de três barras, no canto de cima, à esquerda, e em **Área administrativa** (atalho **F11**). Entre com o usuário e a senha de gerente ou administrador.

## Abra a tela CPlug Pay no PDV

No menu da esquerda, abra **Operações TEF** e depois **CPlug Pay**. A tela mostra um QR Code e pede a leitura pelo aplicativo **CPlug Pay**. Em algumas versões do PDV, essa opção pode se chamar **Smart TEF**.

## Leia o QR Code com a maquininha

Aponte a câmera da maquininha para o QR Code, na tela do computador, e espere a leitura. Depois, veja na tela da maquininha se ela mostra que está conectada. Se não mostrar, ou se aparecer uma mensagem de erro, anote o texto e fale com o suporte.

## Abra Habilitar / Desabilitar

Ainda na **Área administrativa** do PDV, em **Operações TEF**, abra **Habilitar / Desabilitar**.

Se a tela mostrar a mensagem **TEF não instalado.**, falta instalar o TEF nesse caixa. Pare aqui e fale com o suporte: a instalação fica em **Operações TEF > Instalação** e depende de dados que o suporte confere com você.

## Vincule o contrato de cartões e salve

Encontre na tela o contrato de cartões da loja (exemplo: "Maquininha Stone") e ligue-o ao TEF da maquininha, o **CPlug Pay**. Antes de trocar uma opção que já está preenchida, anote o que está lá. Se houver mais de um contrato ou mais de um TEF e você não souber qual usar, pergunte ao suporte antes de salvar. Depois, clique em **Salvar**.

Por fim, sincronize o PDV: volte à tela inicial, clique no menu de três barras e em **Sincronizar** (atalho **Ctrl + S**).

</div>

!!! note "No ERP Legado"
    O que muda é o cadastro do contrato de cartões. Veja [Como cadastrar o contrato de cartões no ERP Legado](../erp/contrato-de-cartoes-legado.md).

!!! tip "Boas práticas"
    - **Identifique cada maquininha** com o nome do caixa (ex.: uma etiqueta "Caixa 1"), para não trocar os aparelhos.
    - **Dê ao contrato um nome fácil de reconhecer** no ERP, como "Maquininha Stone".
    - **Acompanhe a primeira venda no cartão** e confira se o valor chega certo na maquininha.

## Deu algum problema?

??? question "A tela mostra TEF não instalado."
    O TEF ainda não foi instalado nesse caixa. Fale com o suporte para fazer a instalação. Veja como ela funciona em [Como configurar o TEF no ERP 2.0 e instalar no PDV](../erp/tef-erp2.md).

??? question "Não encontro o aplicativo CPlug Pay na maquininha"
    Em algumas maquininhas, o aplicativo tem outro nome. Exemplo: nas da Vindi, pode ser o **Tray POS**, com o botão **VINCULAR PDV**. Se não encontrar, fale com o suporte e informe a marca e o modelo do aparelho.

??? question "A maquininha não lê o QR Code"
    Limpe a câmera, aumente o brilho da tela do computador e afaste um pouco a maquininha. Confira também se ela está com internet e se a leitura foi aberta pelo aplicativo **CPlug Pay**. Se continuar, fale com o suporte.

??? question "Não encontro Operações TEF no PDV"
    Confira se você entrou na **Área administrativa** com um usuário de gerente ou administrador. Se a opção não aparecer, fale com o suporte.

??? question "O contrato de cartões não aparece na tela"
    Confira no ERP se o contrato está **Ativo**. Depois, sincronize o PDV: no menu de três barras, clique em **Sincronizar** (atalho **Ctrl + S**). Se continuar, fale com o suporte.

??? question "Vinculei, mas o valor da venda não chega na maquininha"
    Confira se a maquininha está ligada e com internet e se você salvou o contrato (passo 6). Sincronize o PDV e tente de novo. Se continuar, receba de outra forma e fale com o suporte.

**Relacionados:** [Como cadastrar as taxas do cartão](../../financas/taxas-do-cartao.md) · [Como configurar o TEF no ERP 2.0 e instalar no PDV](../erp/tef-erp2.md) · [Como resolver a falha na aproximação de cartão no PINPAD (SiTef)](falha-aproximacao-pinpad.md)

<span class="palavras-chave">smart tef smarttef pos maquininha maquininha inteligente vincular maquininha conectar maquininha no caixa parear sincronizar maquininha qr code qrcode cplug pay tray pos vindi vincular pdv operações tef área administrativa f11 habilitar desabilitar tef não instalado contrato de cartões frente de caixa</span>
