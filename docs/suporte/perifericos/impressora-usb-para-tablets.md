---
title: Como imprimir pedidos dos tablets e celulares numa impressora USB do computador servidor
description: "Para o Cardápio Digital e o Atendimento PRO (Android ou iOS) imprimirem numa impressora USB, compartilhe a impressora pelo nome do computador, cadastre no ERP com o IP do servidor e faça a sincronização completa."
codigo: "PER-010"
modulo: Suporte técnico
tela: /dashboard/app/peripherals
atualizado: 2026-12-12
---

# Como imprimir pedidos dos tablets e celulares numa impressora USB do computador servidor

<div class="cplug-meta" markdown>:material-clock-outline: 20 minutos · :material-format-list-numbered: 6 passos · :material-tag-outline: ERP 2.0 · Windows · Cardápio Digital · Atendimento PRO · :material-calendar-check: Atualizado em 12/12/2026</div>

Tablets e celulares (Android ou iOS) não conseguem mandar a impressão direto para uma impressora ligada na USB de um computador Windows. Para o **Cardápio Digital** ou o **Atendimento PRO** imprimirem nessa impressora, a impressão passa pelo **CPServer**, o servidor da CPlug: o aparelho manda o pedido para o servidor, e o servidor imprime na USB. Exemplo: três tablets de Cardápio Digital imprimem os pedidos na impressora USB da cozinha, ligada no computador servidor.

## Entenda o conceito

| Parte | Onde fica | O que faz |
| --- | --- | --- |
| **Compartilhamento** | No Windows do computador servidor | Dá um nome de rede à impressora, no formato `\\nome-do-computador\nome-do-compartilhamento`. |
| **Ponto de impressão** | No ERP: **Configurações > Periféricos** | O cadastro da impressora, com o caminho do compartilhamento e o IP do servidor. |
| **CPServer** | No computador servidor | Recebe os pedidos dos aparelhos e imprime na USB. |

A diferença para o caixa com impressora USB comum (veja [Como cadastrar uma impressora USB no ERP 2.0](impressora-usb-erp2.md)) está em dois campos:

- **Porta ou IP do periférico:** use o **nome do computador** no caminho (ex.: `\\pcservidor\cozinha`), não `127.0.0.1`. Em muitos casos, a impressão pelo caminho com `127.0.0.1` falha quando o pedido vem dos aparelhos.
- **IP do servidor:** o endereço IPv4 do computador servidor na rede (ex.: `192.168.0.10`), não `127.0.0.1`. É por esse endereço que os aparelhos chegam ao servidor.

**Quando usar:** Cardápio Digital, Atendimento PRO ou outro aplicativo em tablet ou celular precisa imprimir numa impressora USB. **Quando não usar:** se a impressora é de rede (cabo de rede, com IP próprio), veja [Como cadastrar uma impressora de rede direta no ERP 2.0](impressora-rede-erp2.md).

!!! warning "Antes de começar"
    - Só funciona para aparelhos ligados ao CPServer pela rede local da loja. Aparelhos que se conectam direto à nuvem, sem ligação com o servidor, não imprimem por esse caminho.
    - A impressora precisa estar instalada no Windows do computador servidor, com a página de teste saindo normalmente (veja [Como resolver a impressora que não imprime a página de teste do Windows](impressora-sem-pagina-de-teste.md)).
    - Tenha um usuário de administrador no Windows.
    - Saiba o IP do computador servidor (veja [Como fixar o IP do computador no Windows](../infraestrutura/ip-fixo-no-windows.md)). Com IP fixo, a impressão não para quando o roteador troca o endereço.

<div class="passos" markdown>

## Compartilhe a impressora no Windows

No computador servidor:

1. Pressione **Windows + R**, digite `control printers` e pressione **Enter**.
2. Clique com o botão direito na impressora e em **Propriedades da impressora**.
3. Na aba **Compartilhamento**, marque **Compartilhar esta impressora** e dê um nome curto, sem espaços nem acentos. Exemplo: `cozinha`.
4. Anote o **nome do computador** na rede. Exemplo: `pcservidor`. O caminho fica `\\pcservidor\cozinha`.

## Cadastre a impressora no ERP

No ERP, clique em **Configurações** e em **Periféricos**. Clique em **Novo periférico**, escolha **Impressora** e clique em **Avançar**. Em **Informações gerais**:

- **Nome** e **Descrição:** exemplo: **Cozinha USB** e "Impressora USB da cozinha".
- **Fabricante** e **Modelo:** os da impressora.
- **Tipo de comunicação:** **Acesso direto**.
- **Porta ou IP do periférico:** o caminho com o nome do computador. Exemplo: `\\pcservidor\cozinha`.
- **Porta do periférico na rede:** `9.100`.

## Informe o IP do servidor e salve

Em **Informações do Servidor**, no campo **IP**, digite o endereço IPv4 do computador servidor (onde a impressora está ligada). Exemplo: `192.168.0.10`. Clique em **Salvar**.

## Vincule os produtos

Na lista de **Periféricos**, clique nos **três pontinhos** (⋮) da impressora e em **Vincular produtos**. Adicione os produtos que devem sair nessa impressora (veja [Como configurar uma impressora](../../dispositivos/impressora.md)).

## Faça o CPServer e o PDV abrirem como administrador

Se o CPServer é aberto pelo atalho da Área de Trabalho sem permissão de administrador, o Java dele pode não iniciar direito e a impressão não sai. Em muitas lojas o servidor roda pelo serviço **CPServerService** do Windows; se não houver atalho do CPServer na Área de Trabalho, confirme com o suporte se este passo é preciso. No computador servidor:

1. Na Área de Trabalho, clique com o botão direito no atalho do **CPServer** e em **Propriedades**.
2. Na aba **Compatibilidade**, marque **Executar este programa como administrador**.
3. Clique em **Aplicar** e em **OK**.
4. Faça o mesmo no atalho do **PDV**.

## Faça a sincronização completa

1. Abra o CPServer e o PDV. O Windows pede permissão de administrador para os dois: clique em **Sim**.
2. No PDV do servidor, clique no menu de **três barras** e em **Sincronizar** (atalho **Ctrl + S**).
3. Assim que a sincronização começar, pressione **Ctrl + R**. O PDV interrompe e avisa que é preciso uma **sincronização completa**. Clique em **SIM**.
4. Quando terminar, sincronize o aplicativo em **cada** tablet ou celular, para eles receberem a impressora nova.
5. Faça um pedido em um dos aparelhos e confira se ele sai na impressora.

</div>

!!! tip "Boas práticas"
    - **Fixe o IP do computador servidor:** se o IP mudar, os aparelhos param de imprimir.
    - **Dê nome pelo lugar** ("Cozinha USB", "Bar"), para a equipe saber qual é qual.

## Deu algum problema?

??? question "Os tablets não imprimem, mas o caixa imprime"
    Confira se o **IP** em **Informações do Servidor** é o do computador servidor (não `127.0.0.1`) e se os aparelhos estão na mesma rede. Veja também se o firewall do Windows não bloqueia (veja [Como desativar o firewall do Windows no servidor e nos caixas](../infraestrutura/desativar-firewall.md)).

??? question "Nada imprime depois de abrir o CPServer"
    Confira se o CPServer abriu como administrador (passo 5). Feche e abra de novo, clicando em **Sim** na permissão.

??? question "Onde vejo o nome do computador?"
    Pressione **Windows + R**, digite `cmd` e pressione **Enter**. Digite `hostname` e pressione **Enter**: aparece o nome do computador.

**Relacionados:** [Como cadastrar uma impressora USB no ERP 2.0](impressora-usb-erp2.md) · [Requisitos do Atendimento PRO e das mesas e comandas no celular](../erp/requisitos-atendimento-pro.md) · [Como fixar o IP do computador no Windows](../infraestrutura/ip-fixo-no-windows.md) · [Como configurar uma impressora](../../dispositivos/impressora.md)

<span class="palavras-chave">impressora usb tablet celular cardápio digital atendimento pro android ios imprimir pedido do tablet impressora do servidor cpserver compartilhamento nome do computador hostname ip do servidor informações do servidor acesso direto 9100 vincular produtos executar como administrador sincronização completa ctrl r</span>
