---
title: Como resolver a impressora que não aparece na impressão parcial de mesas
description: "Confira o cadastro da impressora em Periféricos, a porta do servidor (8081) e as telas do ERP 2.0 em que se escolhe onde sai o resumo da conta das mesas."
codigo: "ERP-001"
modulo: Suporte técnico
tela: /dashboard/app/peripherals
atualizado: 2026-12-04
---

# Como resolver a impressora que não aparece na impressão parcial de mesas

<div class="cplug-meta" markdown>:material-clock-outline: 10 minutos · :material-format-list-numbered: 6 passos · :material-tag-outline: ERP 2.0 · Periféricos · Impressão · :material-calendar-check: Atualizado em 04/12/2026</div>

A impressora já está cadastrada, mas não aparece na hora de escolher onde sai a **impressão parcial** da mesa. Este manual mostra o que conferir no ERP, nesta ordem: o cadastro da impressora, a porta do servidor e as telas em que se escolhe a impressora da conta. Exemplo: o restaurante quer que a conta da Mesa 2 saia na impressora do caixa, mas essa impressora não aparece na lista.

## Entenda o conceito

**Impressão parcial** é a conta da mesa impressa antes do pagamento, para o cliente conferir. No ERP 2.0, as telas chamam de **resumo da conta** a impressão da conta das mesas. Por isso, este manual confere também as opções com esse nome.

Outros termos deste manual:

- **Periféricos:** a tela do ERP com os aparelhos que trabalham junto com o caixa, como impressoras e balanças.
- **Ponto de impressão:** o cadastro de uma impressora no ERP.
- **Setor:** um grupo de mesas, como o Salão ou a Varanda.
- **Informações do Servidor:** a parte do cadastro da impressora com o **IP** (o endereço na rede) e a **Porta** do computador que envia a impressão. Num cadastro novo, já vem com **IP** `127.0.0.1` (o próprio computador) e **Porta** `8.081`.

**Duas portas no mesmo cadastro.** Não confunda:

| Campo | O que é | Como vem num cadastro novo |
| --- | --- | --- |
| **Porta do periférico na rede** | A porta da **impressora**. | `9.100` |
| **Porta**, em **Informações do Servidor** | A porta do **computador** que envia a impressão. | `8.081` |

**Onde se escolhe a impressora da conta.** São dois lugares no ERP:

| Onde | O que define |
| --- | --- |
| **Ponto de venda > Configurações > Modos de pedidos** | O **Ponto de impressão do resumo da conta** do atendimento. |
| **Ponto de venda > Mesas > Gerenciar Setores** | O **Resumo da Conta** de cada setor de mesas. |

**Quando usar:** a impressora da conta das mesas não aparece na lista, ou a conta sai na impressora errada. **Quando não usar:** se a impressora está instalada no Windows e não imprime nem a página de teste, comece por [Como resolver a impressora que não imprime a página de teste do Windows](../perifericos/impressora-sem-pagina-de-teste.md).

!!! warning "Antes de começar"
    - É preciso ter acesso, no ERP, aos periféricos, às configurações do ponto de venda e às mesas.
    - Se a sua conta tem mais de uma loja, confira no alto do menu se a loja escolhida é a certa.
    - Anote como cada campo está **antes** de mudar. Assim dá para voltar ao que era.
    - Se essa impressora já imprime os pedidos normalmente, fale com o suporte antes de trocar a **Porta** do servidor: uma mudança ali pode parar a impressão que já funciona.
    - Se a loja cobra **taxa de entrega por bairro**, leia o aviso do passo 4 antes de clicar em **Salvar**: salvar aquela tela pode mudar a taxa.

Nos prints, o **quadrado vermelho** mostra onde você deve clicar ou digitar.

<div class="passos" markdown>

## Abra o cadastro da impressora

No menu do lado esquerdo, clique em **Configurações** e depois em **Periféricos**. Procure a impressora na lista. A coluna **Tipo de periférico** precisa mostrar **Impressora**.

Clique nos **três pontos** (⋮) dela e em **Editar**.

![Menu Periféricos, três pontos da impressora Cozinha e a opção Editar destacados](../../imagens/ERP-001/01-editar-periferico.png){ loading=lazy }

Se a impressora não está na lista, confira no alto do menu se a loja é a certa. Se for, a impressora ainda precisa ser cadastrada. Use o manual do seu tipo de ligação:

- no cabo USB do computador: [Como cadastrar uma impressora USB no ERP 2.0](../perifericos/impressora-usb-erp2.md);
- no cabo de rede, com IP próprio: [Como cadastrar uma impressora de rede direta no ERP 2.0](../perifericos/impressora-rede-erp2.md);
- na rede, instalada com driver no Windows: [Como cadastrar uma impressora de rede com driver do Windows no ERP 2.0](../perifericos/impressora-spooler-erp2.md).

## Confira os dados gerais

Abre a tela **Editar ponto de impressão**. Em **Informações gerais**, confira:

- **Nome:** é com esse nome que a impressora aparece nas listas. Exemplo: **Cozinha**.
- **Descrição:** é obrigatória. Se estiver vazia, escreva algo simples. Exemplo: "Impressora de rede da cozinha".
- **Fabricante**, **Modelo**, **Tipo de comunicação** e **Porta ou IP do periférico:** precisam estar preenchidos conforme o manual do seu tipo de ligação (veja a lista do passo 1).

## Confira a porta do servidor

Role a tela até **Informações do Servidor** e veja o campo **Porta**. O valor que vem num cadastro novo é `8.081`.

- **Se já está `8.081`:** não mude nada e siga para o passo 4.
- **Se está em branco ou com outro número, e a impressora já imprime os pedidos:** não mude. Fale com o suporte antes.
- **Se está em branco ou com outro número, e a impressora ainda não imprime nada pelo sistema:** anote o que está lá e digite `8081`. A tela mostra com ponto: **8.081**.

![Campo Porta das Informações do Servidor com 8.081 destacado](../../imagens/ERP-001/02-porta-do-servidor.png){ loading=lazy }

Quando você muda alguma coisa, aparece no rodapé o aviso **Você tem alterações não salvas**. Clique em **Salvar**, no canto de baixo, à direita. **Descartar alterações** volta para como estava antes.

## Escolha a impressora em Modos de pedidos

No menu, clique em **Ponto de venda**, depois em **Configurações** e em **Modos de pedidos**.

!!! warning "Antes de salvar, confira a Taxa de Entrega"
    Nesta mesma tela fica a **Taxa de Entrega**. Se a loja cobra **taxa por bairro**, veja se **Taxa por bairro** está escolhida. A tela pode abrir mostrando **Taxa fixa** mesmo com os bairros configurados e, se você salvar assim, a entrega passa a custar R$ 0,00. Se isso acontecer, não clique em **Salvar** nem aqui nem no painel da impressora: siga para o passo 5 e fale com o suporte (veja [Como configurar o terminal de vendas](../../ponto-de-venda/configurar-terminal.md)).

Role até o fim da tela. Deixe marcado **Imprimir resumo ao fechar conta** se a loja quer que a conta saia ao fechar a mesa. Em **Ponto de impressão do resumo da conta**, clique em **Selecionar**.

![Menu Modos de pedidos e o botão Selecionar do Ponto de impressão do resumo da conta destacados](../../imagens/ERP-001/03-resumo-da-conta.png){ loading=lazy }

Abre o painel **Selecionar Periférico**, com as impressoras cadastradas. Clique na impressora da conta e em **Salvar**. Se ela não estiver no painel, clique em **Cancelar** e volte ao passo 1 para conferir o cadastro.

![Painel Selecionar Periférico com a impressora Cozinha marcada e o botão Salvar destacados](../../imagens/ERP-001/04-selecionar-periferico.png){ loading=lazy }

De volta à tela, se o rodapé mostrar **Você tem alterações não salvas**, clique em **Salvar** ali também.

## Confira a impressora do setor das mesas

Se as mesas da loja estão separadas em setores, cada setor também tem a sua impressora da conta. No menu, clique em **Ponto de venda**, depois em **Mesas** e em **Gerenciar Setores**. No quadro de cada setor, **Resumo da conta** mostra a impressora escolhida.

Para mudar, clique no **lápis** do setor. Em **Resumo da Conta** ("Selecione onde imprimir o resumo de contas desse setor"), escolha a impressora e clique em **Salvar**. Mude só esse campo: na mesma tela ficam as mesas do setor e as impressoras de pedidos.

![Campo Resumo da Conta do setor Salão com a lista aberta e a impressora Cozinha destacados](../../imagens/ERP-001/05-resumo-do-setor.png){ loading=lazy }

Para saber onde a conta de cada mesa vai sair, use o **Simulador de impressão**, em **Gerenciar Setores**, com o evento **Resumo da Conta** (veja [Como cadastrar mesas e setores](../../dispositivos/mesas.md)).

## Confira no caixa

No PDV, abra o menu de **três barras**, no canto de cima, à esquerda, e clique em **Sincronizar** (atalho **Ctrl + S**), para o caixa buscar as mudanças do ERP. Depois, abra o atendimento de mesas e confira se a impressora aparece na lista da impressão parcial. Peça a parcial de uma mesa e veja se ela sai na impressora certa.

Se a impressora não aparecer, ou a conta não sair, fale com o suporte (veja **Deu algum problema?**).

</div>

!!! note "No ERP Legado"
    As telas são outras: a impressora da parcial é o ponto de impressão do atendimento, dentro das **Configurações do PDV**, e vale para a conta toda da empresa. Veja o [Guia geral de suporte do ERP Legado](suporte-geral-erp1.md).

!!! tip "Boas práticas"
    - **Dê nome pelo lugar:** "Caixa", "Cozinha", "Bar". Fica fácil escolher a impressora certa na lista.
    - **Mande a conta para perto de quem atende:** em geral a impressora do caixa, e não a da cozinha.
    - **Mude uma coisa por vez** e confira no caixa antes de mudar a próxima.
    - **Confira fora do horário de movimento**, com uma mesa só.

## Deu algum problema?

??? question "A porta está 8.081 e a impressora continua sem aparecer no caixa"
    Confira se o PDV foi sincronizado (passo 6) e se a impressora foi escolhida em **Modos de pedidos** (passo 4) e no setor das mesas (passo 5). Se continuar, fale com o suporte: a porta certa depende de como o servidor da loja está instalado, e o suporte confere isso no computador. Não fique testando outros números.

??? question "A impressora aparece na lista do ERP, mas a parcial não sai"
    Aparecer na lista só mostra que a impressora está cadastrada, não que a conexão está certa: ela aparece em **Modos de pedidos** mesmo com outro número na **Porta** do servidor. Confira se a impressora está ligada, com papel, e se a página de teste sai, quando ela está instalada no Windows. Se tudo estiver certo, fale com o suporte e informe o **IP** e a **Porta** que estão em **Informações do Servidor**.

??? question "Troquei a porta e a impressora parou de imprimir"
    Volte a **Porta** para o número que você anotou, clique em **Salvar** e sincronize o PDV. Depois, fale com o suporte.

??? question "A tela não salva o cadastro da impressora"
    Veja se a **Descrição** está preenchida: ela é obrigatória. Se continuar, anote a mensagem que aparece e fale com o suporte.

??? question "A conta sai na impressora errada"
    Compare a impressora de **Modos de pedidos** (passo 4) com a do setor da mesa (passo 5) e use o **Simulador de impressão** para ver onde a conta daquela mesa vai sair.

**Relacionados:** [Como configurar uma impressora](../../dispositivos/impressora.md) · [Como cadastrar uma impressora USB no ERP 2.0](../perifericos/impressora-usb-erp2.md) · [Como cadastrar uma impressora de rede direta no ERP 2.0](../perifericos/impressora-rede-erp2.md) · [Como cadastrar uma impressora de rede com driver do Windows no ERP 2.0](../perifericos/impressora-spooler-erp2.md) · [Como cadastrar mesas e setores](../../dispositivos/mesas.md) · [Como configurar o terminal de vendas](../../ponto-de-venda/configurar-terminal.md)

<span class="palavras-chave">impressão parcial parcial da mesa conta parcial pré-conta resumo da conta conta da mesa não imprime impressora não aparece na lista mesas comandas atendimento de mesas periféricos editar ponto de impressão informações do servidor porta do servidor porta 8081 8.081 9100 modos de pedidos imprimir resumo ao fechar conta ponto de impressão do resumo da conta selecionar periférico gerenciar setores setor simulador de impressão sincronizar</span>
