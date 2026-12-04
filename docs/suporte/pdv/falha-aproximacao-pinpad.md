---
title: Como resolver a falha na aproximação de cartão no PINPAD (SiTef)
description: Quando o PINPAD do caixa não lê o cartão por aproximação ou mostra erro de comunicação, renomeie a pasta CliSiTef, reinicie o servidor da CPlug e faça um novo pagamento, com o suporte acompanhando.
codigo: "PDV-001"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como resolver a falha na aproximação de cartão no PINPAD (SiTef)

<div class="cplug-meta" markdown>:material-clock-outline: 15 minutos · :material-format-list-numbered: 6 passos · :material-tag-outline: PDV desktop · TEF · Windows · :material-calendar-check: Atualizado em 04/12/2026</div>

Às vezes o cliente aproxima o cartão e o PINPAD não lê, ou mostra erro de comunicação. Uma causa possível é um arquivo estragado na pasta que o TEF guarda no computador do caixa. Nesse caso, o suporte orienta a deixar essa pasta de lado, reiniciar o servidor da CPlug e fazer um novo pagamento no cartão. Exemplo: no caixa 1, nenhum cartão passa por aproximação, mesmo com o PINPAD ligado.

## Entenda o conceito

| Termo | O que é |
| --- | --- |
| **PINPAD** | O aparelho do cartão, ligado ao computador do caixa. |
| **TEF** | O pagamento com cartão integrado ao PDV: o valor da venda vai direto para o PINPAD. |
| **SiTef** | Um dos sistemas de TEF usados com o PDV. |
| **CliSiTef** | A pasta do SiTef no computador do caixa, no disco `C:`. |
| **CPServer** | O aplicativo **Servidor** da CPlug, que conversa com os caixas da loja. Ele roda no Windows como o serviço **CPServerService** e usa o Java (`javaw.exe`). |
| **Carga de tabelas** | A atualização que o PINPAD recebe do TEF antes de aceitar os cartões. |

Um arquivo estragado na pasta **CliSiTef** pode atrapalhar a leitura dos cartões. Por isso o procedimento troca o nome da pasta, em vez de apagar: os arquivos antigos ficam guardados e o suporte pode voltar atrás, se precisar.

**Quando usar:** o PINPAD está ligado, mas não lê nenhum cartão por aproximação ou mostra erro de comunicação. **Quando não usar:** se só um cartão falha, peça ao cliente para inserir o cartão ou usar outro. Se a loja usa uma maquininha separada do PDV, fale com o suporte.

!!! warning "Antes de começar"
    - Faça este procedimento com o suporte acompanhando: ele mexe na pasta do TEF e para o servidor da loja.
    - Enquanto a pasta estiver com o nome trocado, o cartão pode parar de passar nesse caixa. Combine outra forma de receber até terminar.
    - Escolha um horário sem movimento. O servidor atende todos os caixas ligados a ele: avise os outros caixas e não deixe venda nem pagamento em andamento. Salve e feche o que estiver aberto no computador do servidor.
    - Tenha um usuário de administrador no Windows.
    - Confira se o cabo do PINPAD está bem encaixado no computador.
    - Se a loja tem vários caixas, a pasta **CliSiTef** é a do computador ligado ao PINPAD com defeito. O servidor pode estar em outro computador: confirme com o suporte antes do passo 3.

<div class="passos" markdown>

## Abra o disco C no computador do caixa

Pressione **Windows + E** para abrir o Explorador de Arquivos. Clique em **Este Computador** e abra o **Disco Local (C:)**.

## Renomeie a pasta CliSiTef

Encontre a pasta **CliSiTef**, clique nela com o botão direito e escolha **Renomear**. Digite `CliSiTef.old` e pressione **Enter**.

**Não apague a pasta.** Com o nome trocado, ela fica guardada, caso o suporte precise dela. Se já existir uma `CliSiTef.old` de outra vez, use outro nome, como `CliSiTef.old2`.

## Finalize o Java do servidor

Este passo é no computador onde está o servidor da CPlug. Em loja com um caixa só, costuma ser o mesmo computador.

Pressione **Ctrl + Shift + Esc** para abrir o Gerenciador de Tarefas e vá na aba **Detalhes**. Procure `javaw.exe` ou `java.exe`.

Outros programas também podem usar o Java. Para ter certeza, clique no processo com o botão direito e em **Abrir local do arquivo**. O do servidor fica em `C:\Program Files (x86)\CPServer\jre\bin`: veja o caminho no alto da janela, onde o Windows pode mostrar **Arquivos de Programas (x86)**. Se o caminho não tiver `CPServer`, não finalize esse processo.

Volte ao Gerenciador de Tarefas, clique no processo do servidor com o botão direito e em **Finalizar árvore de processos**. Confirme, se o Windows pedir.

Faça isso **uma vez só**. Se não der certo, não repita: finalizar o servidor várias vezes pode fazer o Windows reiniciar o computador. Fale com o suporte.

## Inicie o servidor de novo

No mesmo computador, pressione **Windows + R**, digite `services.msc` e pressione **Enter**. Na lista de serviços, encontre o **CPServerService** e clique nele com o botão direito:

- se a opção **Iniciar** estiver disponível, clique nela;
- se o serviço ainda aparecer **Em execução**, clique em **Reiniciar**.

Se o **CPServerService** não estiver na lista, peça ao suporte para abrir o servidor com você.

## Confira a conexão no PDV

No PDV, clique no ícone **Status do servidor**, na barra de cima, ao lado do sino. Abre a tela de conexão. Quando ela mostrar **Você está conectado ao servidor**, clique em **VOLTAR AO INÍCIO**.

Esse ícone só mostra a conexão: clicar nele não reinicia o servidor. Se a mensagem não aparecer, aguarde um pouco e confira de novo o passo 4.

## Faça um pagamento no cartão

Este pagamento é de verdade: o valor pode ser cobrado no cartão. Combine com o suporte o valor, qual cartão usar e, se for só para conferir, como cancelar depois.

Abra uma venda e inicie um pagamento em **Cartão de Débito** ou **Cartão de Crédito**. Se o PINPAD mostrar uma mensagem de atualização ou de carga de tabelas, aguarde terminar, sem desligar o aparelho nem fechar o PDV. Depois, aproxime o cartão.

Por fim, veja se há uma pasta **CliSiTef** nova no disco `C:`. Se não houver, avise o suporte.

</div>

!!! tip "Boas práticas"
    - **Anote a mensagem de erro** do PINPAD antes de começar: ela ajuda o suporte a achar a causa.
    - **Guarde a pasta `CliSiTef.old`** por alguns dias, até confirmar que os cartões estão passando.
    - **Se a falha voltar com frequência**, não repita o procedimento toda vez: peça ao suporte para procurar a causa.

## Deu algum problema?

??? question "Não encontro a pasta CliSiTef"
    Confira se você está no computador ligado ao PINPAD e no **Disco Local (C:)**. Se a pasta não estiver lá, fale com o suporte: o TEF desse caixa pode estar em outra pasta ou ser de outro tipo.

??? question "O Windows não deixa renomear a pasta"
    Algum programa pode estar usando a pasta. Feche o PDV e tente de novo. Se continuar, faça o passo 3, renomeie a pasta e siga do passo 4.

??? question "Não encontro o Java no Gerenciador de Tarefas"
    O servidor pode estar em outro computador da loja ou já estar parado. Veja com o suporte em qual computador ele fica e siga do passo 4 nesse computador.

??? question "O Windows diz que o acesso foi negado"
    Entre no Windows com um usuário de administrador e tente de novo.

??? question "O PDV não conecta no servidor"
    Confira no `services.msc` se o **CPServerService** está **Em execução**. Se o servidor fica em outro computador, veja também se ele está ligado e na mesma rede. Se continuar, fale com o suporte.

??? question "O PINPAD continua sem aceitar a aproximação"
    Para não perder a venda, peça ao cliente para inserir o cartão ou pagar de outra forma. Depois, fale com o suporte e informe o nome do caixa e a mensagem do PINPAD.

??? question "Depois de renomear a pasta, o TEF parou de vez"
    Não apague nada e não reinstale o TEF por conta própria. Fale com o suporte e conte que os arquivos antigos estão em `CliSiTef.old`: ele avalia se é o caso de voltar o nome da pasta. Até lá, receba de outra forma nesse caixa.

**Relacionados:** [Como configurar o TEF no ERP 2.0 e instalar no PDV](../erp/tef-erp2.md) · [Como vincular a maquininha Smart TEF ao PDV](vincular-smart-tef.md) · [Como trocar o computador servidor da loja no ERP 2.0](../erp/trocar-servidor-erp2.md)

<span class="palavras-chave">pinpad pin pad sitef clisitef pasta clisitef aproximação por aproximação contactless nfc cartão não lê cartão não passa não aproxima erro de comunicação maquininha do caixa cpserver cpserverservice services.msc reiniciar servidor java javaw.exe gerenciador de tarefas finalizar árvore de processos status do servidor carga de tabelas tef</span>
