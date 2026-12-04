---
title: Como trocar o computador servidor da loja no ERP Legado
description: Troque o computador servidor da loja (CPServer e MongoDB) no ERP Legado, fechando os caixas, limpando a máquina antiga, cadastrando o novo servidor e ligando os PDVs a ele, com o suporte acompanhando.
codigo: "ERP-003"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como trocar o computador servidor da loja no ERP Legado

<div class="cplug-meta" markdown>:material-clock-outline: 60 minutos · :material-format-list-numbered: 12 passos · :material-tag-outline: ERP Legado · Infraestrutura · Banco de dados · :material-calendar-check: Atualizado em 04/12/2026</div>

Quando o computador servidor da loja precisa ser trocado, o servidor novo começa do zero: os caixas são fechados, a máquina antiga é limpa, e um novo servidor é cadastrado no ERP e instalado na máquina nova. Exemplo: o servidor da loja queimou a placa ou ficou lento demais, e um computador novo vai assumir o lugar dele.

## Entenda o conceito

O **computador servidor** é o computador da loja que guarda os dados locais e conversa com os caixas. Estas são as peças da troca:

| Peça | O que é | Onde fica |
| --- | --- | --- |
| **CPServer** | O aplicativo **Servidor** da CPlug. | No computador servidor, roda como o serviço do Windows **CPServerService**. |
| **MongoDB** | O banco de dados local do servidor. | No computador servidor, roda como o serviço **MongoDB**, com os dados na pasta `C:\data`. |
| **PDV Desktop** | O aplicativo do caixa. | No computador do caixa, guarda os dados na pasta `ConnectPlug PDV`, dentro de `%appdata%`. |
| **Aplicativos** | Os cadastros do servidor e dos terminais (os computadores com o PDV). | No ERP Legado, em **Ponto de Venda > Aplicativos**. |
| **Cadastro** | Os PDVs da loja e o servidor que cada um usa. | No ERP Legado, em **Ponto de Venda > Cadastro**. |
| **PIN** | O código que liga o aplicativo instalado no computador ao cadastro dele. | Gerado em **Ponto de Venda > Aplicativos**. |

Dois pedaços da troca ficam escondidos no ERP Legado: o botão de forçar o fechamento do caixa e o campo do servidor de cada PDV. O suporte mostra os dois pelo **console**, uma janela técnica do navegador que executa comandos na página.

**Quando usar:** quando o servidor vai ser trocado por outro computador (defeito ou lentidão extrema), ou quando o banco local corrompeu e o suporte pediu para refazer o servidor. **Quando não usar:** se o problema é só um caixa travado, fale com o suporte antes: esta troca refaz o servidor da loja inteira.

!!! danger "Antes de começar"
    - Confirme com a loja se há **mesas, comandas ou entregas (delivery) abertas**. Esses dados ficam no servidor local e **se perdem** na troca. Só comece depois de fechar todas as movimentações.
    - Feche todos os caixas pelo PDV, do jeito normal, enquanto o servidor antigo ainda funciona.
    - Confira com o suporte se as vendas do dia já aparecem no ERP, antes de mexer na máquina antiga.
    - **Deixe a máquina nova pronta antes de começar:** ligada, na rede da loja, com internet e com os instaladores que o suporte passar (passo 9). Do passo 3 até o fim do passo 12, **a loja não deve vender nos caixas**.
    - Faça a troca com o suporte acompanhando do começo ao fim.
    - **Use o console só com o suporte na linha.** Um comando errado pode mudar dados da loja. Digite só os comandos desta página, na tela indicada. Nunca cole ali um comando recebido de outra pessoa.
    - Tenha um usuário de administrador no Windows dos dois computadores.
    - Se algum caixa usa TEF (o cartão integrado ao PDV), avise o suporte antes de criar um terminal novo: o TEF é configurado em cada terminal.
    - Se a máquina antiga também é um caixa e vai continuar sendo, veja antes **Quero continuar usando a máquina antiga como caixa**, em **Deu algum problema?**.
    - Se a máquina antiga queimou ou não liga, não comece pelo passo 1: veja antes **A máquina antiga queimou ou não liga**, em **Deu algum problema?**.

Nos prints, o **quadrado vermelho** mostra onde você deve clicar ou digitar.

<div class="passos" markdown>

## Procure caixas abertos no ERP

No ERP Legado, no menu de cima, clique em **Ponto de Venda** e depois em **Gerência**. Em **Período**, apague a data de início, para a busca pegar também os caixas antigos, e clique em **Filtrar**.

![Primeira data do Período vazia e botão Filtrar apontado na tela Gerência](../../imagens/ERP-012/img-002.jpg){ loading=lazy }

Na lista **PDV - Aberturas e Fechamentos**, procure as linhas com a etiqueta **Aberto**. Para achar mais rápido, pressione **Ctrl + F** e digite `aberto`.

![Linha de um caixa com a etiqueta Aberto destacada na lista de aberturas e fechamentos](../../imagens/ERP-012/img-003.jpg){ loading=lazy }

Se não houver nenhum caixa aberto, vá para o passo 3. Se houver e o PDV ainda funcionar, feche o caixa pelo PDV e confira a lista de novo.

## Force o fechamento do caixa que ficou aberto

Faça este passo **só com o suporte acompanhando**, e só se não der para fechar o caixa pelo PDV (por exemplo, porque o servidor queimou). Se o PDV ainda abre, pergunte ao suporte se dá para forçar o fechamento por ele, sem usar o console. Antes, conte o dinheiro da gaveta e anote o valor. Trate o fechamento forçado como uma ação sem volta.

1. Na tela **Gerência**, clique na linha do caixa **Aberto**, para ela abrir.
2. Pressione **F12**. Abre a janela técnica do navegador. Clique na aba **Console**. Se ela não aparecer, clique nas duas setas (**>>**) ao lado das abas.
3. Digite `showBtnPosForceClosure();` e pressione **Enter**. Se aparecer `undefined` embaixo, é normal.
4. Pressione **F12** de novo, para fechar a janela técnica.
5. Na página, abaixo da linha do caixa, clique em **Forçar Fechamento do Caixa** (no quadrado azul do print). Se aparecer uma mensagem de confirmação, confira com o suporte se é o caixa certo antes de confirmar.

![Aba Console e comando destacados em vermelho, e o botão Forçar Fechamento do Caixa em azul](../../imagens/ERP-012/img-004.jpg){ loading=lazy }

Repita enquanto houver caixa com a etiqueta **Aberto**.

## Tire o servidor antigo de cada PDV

Este passo também usa o console: faça **só com o suporte acompanhando**. Antes, confira de novo se não há mesa, comanda ou entrega aberta e se a máquina nova está pronta. A partir daqui, a loja não deve vender nos caixas até o fim da troca.

1. No menu de cima, clique em **Ponto de Venda** e depois em **Cadastro**.
2. Abra o primeiro PDV da lista.
3. Pressione **F12** e clique na aba **Console**.
4. Digite `editServerPos();` e pressione **Enter**. O comando serve para mostrar o campo **Applicativo Offline** (escrito assim mesmo na tela), que fica escondido.
5. Pressione **F12** de novo, para fechar a janela técnica.
6. Anote o servidor que está em **Applicativo Offline** e deixe o campo vazio.
7. Clique em **Salvar**.

Repita em **todos os PDVs** que usam o servidor antigo. Anote o nome de cada um: você vai voltar neles no passo 11. Se algum PDV mostra outro servidor, que não vai ser trocado, não mexa nele antes de perguntar ao suporte.

## Pare o servidor e o banco na máquina antiga

Feche o PDV em todos os caixas. Depois, na máquina servidora antiga, pressione **Windows + R**, digite `services.msc` e pressione **Enter**. Na lista de serviços, clique com o botão direito em **CPServerService** e em **Parar**. Faça o mesmo no serviço **MongoDB**.

Os dois serviços abrem junto com o Windows. Se o computador reiniciar antes do fim do passo 6, pare de novo os que estiverem em execução.

Se o **CPServerService** não estiver na lista, use o Gerenciador de Tarefas, com o suporte: pressione **Ctrl + Shift + Esc**, abra a aba **Detalhes**, clique com o botão direito em `CPServer.exe` e em **Finalizar árvore de processos**.

## Desinstale o MongoDB da máquina antiga

Abra o **Painel de Controle** > **Programas** > **Desinstalar um programa**. Encontre o **MongoDB** na lista (o nome tem a versão, como **MongoDB 3.2.22**) e desinstale.

Na mesma lista fica o **CPServer**. Pergunte ao suporte se ele também deve ser desinstalado: enquanto está instalado, o serviço dele volta a abrir junto com o Windows.

## Renomeie as pastas antigas

No Explorador de Arquivos, abra o disco `C:` e renomeie a pasta `data` para `data.old`.

![Pasta data destacada no disco C do Windows](../../imagens/ERP-012/img-099.png){ loading=lazy }

Depois, entre no Windows com o mesmo usuário que usa o caixa, pressione **Windows + R**, digite `%appdata%` e pressione **Enter**. Renomeie a pasta `ConnectPlug PDV` para `ConnectPlug PDV.old`. Não faça isso se a máquina vai continuar como caixa, a não ser que o suporte peça. Se essa pasta não existir, o caixa não é usado nesse computador com esse usuário: siga em frente.

**Não apague as pastas.** Com o nome trocado, elas ficam guardadas, caso o suporte precise delas. Se já existir uma pasta com o mesmo nome e `.old`, não apague: use outro nome, como `data.old2`.

## Troque o servidor no ERP

No ERP Legado, clique em **Ponto de Venda** e depois em **Aplicativos**. Encontre o servidor antigo, anote o nome dele e confirme com o suporte se é o certo. Cuidado para não excluir um terminal ou o servidor de outra loja. Só então exclua: trate a exclusão como uma ação sem volta.

Depois, clique em **Cadastrar novo aplicativo** e em **Novo Servidor**. Preencha com o suporte, use um nome fácil de reconhecer, como "Servidor da loja", e salve. Se a tela não deixar cadastrar, anote a mensagem e fale com o suporte.

## Cadastre o terminal do caixa

O terminal é o cadastro do computador que tem o PDV. Os outros caixas da loja, que continuam nos mesmos computadores, podem não precisar de um terminal novo. Pergunte ao suporte antes de criar ou excluir o terminal deles.

Se a máquina nova **não** vai ser um caixa, vá para o passo 9.

Se ela vai ser um caixa no lugar da máquina antiga, pergunte ao suporte se a loja tem licença para mais um terminal e o que fazer com o terminal antigo. Não exclua nada por conta própria. Abra o terminal antigo e, sem salvar nada, anote como ele está configurado, para repetir no novo.

Depois, ainda em **Aplicativos**, clique em **Cadastrar novo aplicativo** e em **Novo Terminal**, preencha com o suporte e salve. Se o caixa usa TEF, ele é configurado no novo terminal depois do passo 12, com o suporte: veja [Como configurar o TEF e instalar no PDV no ERP Legado](tef-erp1.md).

## Instale os aplicativos na máquina nova

Use os instaladores do **CPServer** (o servidor) e do **PDV Desktop** (o caixa) que o suporte passou, na **versão atual**. Não use um instalador antigo, guardado no computador ou num pen drive.

Na máquina nova, instale o CPServer. Se ela também vai ser um caixa, instale o PDV Desktop. Se tiver dúvida em alguma tela do instalador, ou se o **MongoDB** não aparecer depois na lista de programas do Painel de Controle, fale com o suporte.

## Vincule o servidor e o caixa com o PIN

1. No ERP, em **Ponto de Venda > Aplicativos**, encontre a linha do novo servidor e clique no ícone verde de seta (**Gerar Pin para acessar o aplicativo**).
2. Na máquina nova, abra o **CPServer** e informe o PIN do servidor. O ícone dele é azul e fica perto do relógio do Windows.
3. Se não cadastrou um terminal no passo 8, pare aqui e vá para o passo 11. Se cadastrou, gere do mesmo jeito o PIN dele.
4. Na máquina nova, abra o **PDV Desktop** e informe o PIN do terminal.

Cada PIN vale para o seu aplicativo: não troque um pelo outro. Não mande o PIN para ninguém de fora da loja ou do suporte.

## Ligue o novo servidor a cada PDV

Este passo usa o console de novo: faça **só com o suporte acompanhando**. Em **Ponto de Venda > Cadastro**, abra o primeiro PDV, pressione **F12**, digite `editServerPos();` na aba **Console** e pressione **Enter**, como no passo 3. Feche a janela técnica com **F12**.

Em **Applicativo Offline**, escolha o **novo servidor** e clique em **Salvar**. Repita em todos os PDVs que você anotou no passo 3. Não deixe nenhum deles com o campo vazio.

## Ligue os caixas, sincronize e confira

1. Deixe um IP fixo na máquina nova, como em [Como fixar o IP do computador no Windows](../infraestrutura/ip-fixo-no-windows.md), e anote o número.
2. Em cada um dos outros caixas, informe o IP do servidor novo, como em [Como ligar os PDVs ao servidor pela rede local](../infraestrutura/pdv-offline-rede-local.md). No PDV instalado no próprio servidor, o endereço é `localhost`, que quer dizer "este computador".
3. Com o suporte, sincronize primeiro o **CPServer**. Sincronizar é trazer do ERP os produtos e as configurações. Como o banco é novo, pode demorar: não desligue o computador.
4. Em cada caixa, abra o PDV, clique no menu de três barras, no canto de cima, à esquerda, e em **Sincronizar** (atalho **Ctrl + S**). Espere terminar.

Antes de voltar a vender, confira com o suporte:

- se os PDVs aparecem para abrir o caixa;
- se os produtos e os preços estão certos;
- se as impressoras e os outros aparelhos que estavam ligados na máquina antiga, como a balança e o Pinpad, funcionam na nova;
- se a emissão de NFC-e está certa, também sem internet, se a loja usa a contingência.

</div>

!!! note "No ERP 2.0"
    Os menus são outros, e a troca não usa o console. Veja [Como trocar o computador servidor da loja no ERP 2.0](trocar-servidor-erp2.md).

!!! tip "Boas práticas"
    - **Combine a troca para um horário sem movimento**, com todas as mesas, comandas e entregas fechadas.
    - **Anote o IP do servidor novo** e deixe perto dos caixas.
    - **Guarde as pastas `.old`** por alguns dias, até confirmar que está tudo certo.
    - **Anote os nomes** do servidor, dos terminais e dos PDVs antes de excluir ou mudar qualquer coisa.

## Deu algum problema?

??? question "A máquina antiga queimou ou não liga"
    Antes de tudo, pergunte ao suporte se dá para recuperar algo do disco da máquina antiga, e guarde esse disco. As mesas, comandas e entregas abertas ficam só nela, e pode haver vendas que ainda não foram para o ERP. Separe os cupons e as anotações do dia para conferir.

    Depois, com o suporte, force o fechamento dos caixas que ficaram abertos (passos 1 e 2) e tire o servidor antigo de cada PDV (passo 3). Pule os passos 4 a 6 e siga do passo 7 em diante, com a máquina nova.

??? question "O computador é o mesmo: o banco corrompeu ou ele vai ser formatado"
    Faça com o suporte todos os passos, usando o mesmo computador como máquina antiga e nova. No passo 5, pergunte se o CPServer também deve ser desinstalado, antes de instalar de novo no passo 9. Se vai formatar, faça isso só depois do passo 6. Antes de formatar, copie a pasta `data.old` e a pasta do PDV para um pen drive ou HD externo: a formatação apaga o que está no disco.

??? question "A máquina nova veio de outra loja (outra conta no mesmo computador)"
    Confirme antes que a loja antiga **não usa mais esse computador**: a limpeza tira dele o servidor e o caixa dela, com as mesas, comandas e entregas abertas.

    O computador tem arquivos da conta anterior. Com o suporte acompanhando, faça nele os passos 4 a 6, usando nas pastas o nome da loja antiga (ex.: `data.loja_antiga.old` e `ConnectPlug PDV.loja_antiga.old`). Depois, entre no ERP da **nova conta** e siga do passo 7 em diante. Se a nova conta já tinha um servidor em uso, faça antes os passos 1 a 6 nela, com o servidor que vai sair.

??? question "Quero continuar usando a máquina antiga como caixa"
    Avise o suporte antes de começar. Nesse caso, o PDV não precisa ser desinstalado: faça os passos 4 a 6, mas **não renomeie a pasta `ConnectPlug PDV`**, e não exclua o terminal desse caixa. No passo 12, troque o endereço do servidor nele, de `localhost` para o IP do servidor novo. Pergunte ao suporte se é preciso instalar o CPServer de novo nessa máquina.

??? question "A tecla F12 não abre a janela técnica"
    Em alguns notebooks é preciso segurar a tecla **Fn** junto com **F12**. No Chrome e no Edge, **Ctrl + Shift + J** também abre o console.

??? question "Digitei o comando e o botão ou o campo não apareceu"
    Confira se você está na tela certa (**Gerência**, com a linha do caixa aberta, para o fechamento; o cadastro de um PDV, para o servidor) e se o comando está igual ao da página, com as letras maiúsculas e minúsculas. Se continuar, pare e fale com o suporte. Não tente outros comandos.

??? question "Não consigo renomear uma pasta"
    A pasta está em uso. Para a pasta `data`, confira se os serviços **CPServerService** e **MongoDB** foram parados (passo 4). Para a pasta `ConnectPlug PDV`, feche o PDV. Se continuar, fale com o suporte.

??? question "O caixa não conecta no servidor novo"
    Confira se o servidor recebeu o PIN dele (passo 10), se o PDV está com o novo servidor em **Applicativo Offline** (passo 11) e se o caixa usa o IP do servidor novo (passo 12). Veja também se os dois computadores estão na mesma rede. O firewall do Windows na máquina nova também pode bloquear a conexão: não mude nada nele sem o suporte. Se continuar, fale com o suporte e informe o nome do servidor e do caixa.

??? question "A loja emite NFC-e sem internet (contingência)"
    A série de notas da NFC-e também pode estar ligada ao servidor antigo. Antes de voltar a vender, peça ao suporte para conferir, na série da NFC-e, nas configurações fiscais, se o servidor novo está escolhido no campo do aplicativo. Não mude o número nem a série da nota.

**Relacionados:** [Como trocar o computador servidor da loja no ERP 2.0](trocar-servidor-erp2.md) · [Como ligar os PDVs ao servidor pela rede local](../infraestrutura/pdv-offline-rede-local.md) · [Como fixar o IP do computador no Windows](../infraestrutura/ip-fixo-no-windows.md) · [Como configurar o TEF e instalar no PDV no ERP Legado](tef-erp1.md) · [Guia geral de suporte do ERP Legado](suporte-geral-erp1.md)

<span class="palavras-chave">trocar servidor migração computador servidor computador novo formatar erp legado erp 1 versão anterior cplug server cpserver cpserverservice services.msc parar serviço mongodb banco corrompido pasta data appdata connectplug pdv forçar fechamento do caixa caixa aberto gerência console f12 showbtnposforceclosure editserverpos applicativo offline aplicativo offline novo servidor novo terminal gerar pin vincular instalador mesas comandas delivery perdidos</span>
