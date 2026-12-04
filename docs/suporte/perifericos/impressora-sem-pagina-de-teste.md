---
title: Como resolver a impressora que não imprime a página de teste do Windows
description: A impressora térmica USB não imprime nem a página de teste do Windows? Confira o papel, o cabo e a entrada USB e, com o suporte, reinstale o driver e limpe as portas COM presas no Windows.
codigo: "PER-001"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como resolver a impressora que não imprime a página de teste do Windows

<div class="cplug-meta" markdown>:material-clock-outline: 20 minutos · :material-format-list-numbered: 7 passos · :material-tag-outline: Windows 10 e 11 · ERP 2.0 e ERP Legado · :material-calendar-check: Atualizado em 04/12/2026</div>

A **página de teste** é uma folha que o próprio Windows manda para a impressora, sem passar pelo PDV nem pelo ERP. Se ela não sai, o problema está na impressora, no cabo ou no Windows, e o cupom também não vai sair. Exemplo: a impressora do caixa parou no meio do dia, nenhum cupom sai e a página de teste também não.

## Entenda o conceito

A impressão passa por um caminho: **PDV ou ERP > Windows > cabo > impressora**. A página de teste mostra em que parte está o problema:

| A página de teste | Onde está o problema | O que fazer |
| --- | --- | --- |
| **Sai** | No cadastro da impressora ou no PDV | Veja **Deu algum problema?**, no fim da página |
| **Não sai** | Na impressora, no cabo ou no Windows | Siga este manual |

As causas mais comuns são falta de papel ou papel ao contrário, cabo com mau contato, impressora travada, driver com defeito e porta presa no Windows.

Termos usados aqui:

- **Driver:** o programa do fabricante que ensina o Windows a usar a impressora.
- **Porta:** o caminho por onde o Windows fala com a impressora. Pode ser uma porta USB (ex.: `USB001`) ou uma porta de comunicação, chamada COM (ex.: `COM3`).
- **Fila de impressão:** a lista do que está esperando para ser impresso.

Os passos vão do mais simples ao mais delicado. **Pare assim que a página de teste sair.**

**Quando usar:** a impressora térmica está ligada na USB do computador e nem a página de teste sai. **Quando não usar:** a página de teste sai, mas o cupom ou o pedido não.

!!! warning "Antes de começar"
    - Os passos 1 a 4 são simples, e você pode fazer sozinho. Só o passo 4 pede atenção: trocar a entrada USB pode fazer o Windows criar outra impressora na lista.
    - Faça os passos 5 e 6 **com o suporte acompanhando**. O passo 6 mexe no Registro do Windows, e um erro ali pode fazer outros equipamentos ou o próprio Windows pararem de funcionar.
    - Se este computador é o **servidor da loja**, deixe o passo 6 para fora do horário de movimento: ele reinicia o computador, e os outros caixas ficam sem conexão até ele voltar.
    - Para os passos 5 e 6, use um usuário de administrador do Windows.

<div class="passos" markdown>

## Confira o papel, a tampa e o botão FEED

1. Veja se a impressora está ligada e se há alguma luz de erro acesa.
2. Abra a tampa e confira a bobina. O papel térmico só imprime de um lado, o mais brilhante, que é sensível ao calor. Esse lado deve ficar virado para a frente. Na dúvida, risque o papel com a unha: o lado que escurece é o que imprime.
3. Feche a tampa até ouvir o clique.
4. Aperte o botão **FEED** (em algumas impressoras, **Avanço**). Se o papel andar, a parte que puxa o papel funciona. Se não andar, veja **Deu algum problema?**.

## Imprima a página de teste

1. Pressione **Windows + R**, digite `control printers` e pressione **Enter**.
2. Na janela **Dispositivos e Impressoras**, clique com o botão direito na impressora térmica e em **Ver o que está sendo impresso**. Abre a fila de impressão. Deixe essa janela aberta, num canto da tela.
3. Clique de novo com o botão direito na impressora e em **Propriedades da impressora** (não é o **Propriedades** do fim da lista).
4. Na aba **Geral**, clique em **Imprimir Página de Teste** e olhe a fila.

Se abrir a tela **Impressoras e scanners**, clique na impressora: ali ficam a fila de impressão e as **Propriedades da impressora**.

Se a página sair, o Windows e a impressora estão conversando, e você pode parar aqui. Se não sair, siga para o próximo passo.

## Veja em qual porta a impressora está

Este passo é só para olhar e anotar, antes de mexer nos cabos. Você vai usar as anotações nos próximos passos, e elas ajudam o suporte.

1. Abra de novo as **Propriedades da impressora** (passo 2) e clique na aba **Portas**.
2. Anote a porta que está marcada. Exemplo: `USB001` ou `COM3`. Não mude a marcação.
3. Na aba **Compartilhamento**, anote o nome de compartilhamento, se houver. Exemplo: `caixa`.
4. Feche a janela. Pressione **Windows + R**, digite `devmgmt.msc` e pressione **Enter**. Abre o **Gerenciador de Dispositivos**.
5. Abra os grupos **Portas (COM e LPT)** e **Controladores USB (barramento serial universal)**. O grupo **Portas (COM e LPT)** pode não aparecer se o computador não tiver nenhuma porta desse tipo.
6. Procure a impressora ou um item com **USB Serial Port** no nome. Anote o que aparecer, com o número da porta.

Um **triângulo amarelo** com uma exclamação num item indica problema naquele equipamento, muitas vezes no driver. Tire uma foto e mostre ao suporte.

## Desligue a impressora e troque a entrada USB

Nesta ordem:

1. Desligue a impressora no botão.
2. Tire os cabos de trás dela: o de energia e o USB.
3. Espere 10 segundos.
4. Ligue os cabos de volta na impressora, bem firmes.
5. Veja em qual entrada do computador o cabo USB está, para saber voltar. Depois, ligue o cabo em **outra entrada do computador**, de preferência uma das de trás, sem usar adaptador ou extensão.
6. Ligue a impressora e repita a página de teste (passo 2).

Olhe também a lista de impressoras. Se aparecer **uma segunda impressora com nome igual ou parecido**, faça a página de teste nela também. Se a página sair só na nova, não apague nenhuma das duas: o cupom pode estar ligado à antiga. Volte o cabo para a entrada de antes e fale com o suporte.

Se tiver outro cabo USB igual, teste com ele também.

## Reinstale o driver com o suporte

Antes de remover, tenha em mãos o instalador do driver do **modelo exato** da impressora, do site do fabricante ou indicado pelo suporte.

1. Pressione **Windows + R**, digite `appwiz.cpl` e pressione **Enter**. Abre **Programas e Recursos**, do Painel de Controle.
2. Encontre o driver da impressora na lista. O nome costuma ter a marca ou o modelo. Clique nele e em **Desinstalar**. Se ele não aparecer na lista, ou se você não tiver certeza de qual é, não desinstale nada: pergunte ao suporte.
3. Instale o driver de novo e siga as instruções do instalador.
4. Abra as **Propriedades da impressora** (passo 2) e a aba **Compartilhamento**. Se você anotou um **nome de compartilhamento** no passo 3, a opção **Compartilhar esta impressora** precisa estar marcada, com o mesmo nome, letra por letra. Se não estiver, marque, digite o nome e clique em **OK**. O cadastro do ERP pode usar esse nome: se ele mudar, o cupom deixa de sair. Se antes não havia compartilhamento, deixe como está.
5. Repita a página de teste (passo 2).

## Limpe as portas COM presas, só com o suporte

O Windows guarda uma lista dos números de porta COM que já foram usados, num valor do Registro chamado **ComDB**. Com o tempo, essa lista pode ficar cheia de portas que não existem mais. Este passo apaga a lista.

Essa lista é só das portas **COM**. Se no passo 3 você anotou uma porta USB, como `USB001`, avise o suporte antes: talvez este passo não seja necessário.

!!! danger "Não faça este passo sozinho"
    O **Registro** guarda as configurações do Windows e não tem botão de desfazer. Apagar o item errado pode fazer o Windows parar de funcionar. A limpeza também pode afetar outros equipamentos que usam porta COM, como balança e pinpad (a maquininha ligada ao computador). Anote a porta de cada um antes de começar.

1. Feche o PDV. Se este computador é o **servidor da loja**, avise os outros caixas: eles ficam sem conexão enquanto o computador reinicia.
2. Pressione **Windows + R**, digite `regedit` e pressione **Enter**. Na autorização do Windows, clique em **Sim**. Abre o **Editor do Registro**.
3. Na barra de endereço, no alto da janela, apague o que estiver escrito, cole o caminho abaixo e pressione **Enter**:

    ```
    HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\COM Name Arbiter
    ```

4. Guarde uma cópia: com a pasta **COM Name Arbiter** selecionada à esquerda, clique em **Arquivo** e em **Exportar**. Em **Intervalo de exportação**, deixe marcado **Ramificação selecionada**. Dê um nome, como `portas-com-antes`, e salve na Área de Trabalho. Antes de seguir, confira se o arquivo apareceu lá.
5. No lado direito, encontre o valor **ComDB**. Clique com o botão direito nele e em **Excluir**. O Windows avisa que excluir valores do Registro pode causar instabilidade. Confira se é mesmo o **ComDB** e confirme. Não apague a pasta nem outros itens.
6. Feche o **Editor do Registro** e desconecte o cabo USB da impressora.
7. Reinicie o computador. Quando ele voltar, conecte o cabo da impressora de novo.

## Repita a página de teste

1. Faça o passo 2 mais uma vez.
2. Se a página sair, abra o PDV e confira se o cupom também sai.
3. Se você fez o passo 6, confira também a balança, o pinpad e os outros equipamentos do caixa.

Se a página não sair e você fez o passo 6, repita o passo 4 (desligar a impressora e trocar a entrada USB) mais uma vez. Se mesmo assim não sair, a impressora pode estar com defeito: veja a primeira pergunta abaixo.

</div>

!!! tip "Boas práticas"
    - **Comece sempre pelo papel e pelo cabo.** São as causas mais simples de resolver.
    - **Deixe a impressora sempre na mesma entrada USB.** Se precisar mudar, faça a página de teste logo depois.
    - **Guarde o instalador do driver** e o modelo da impressora anotado.
    - **Tenha uma bobina e um cabo USB de reserva** no caixa.

## Deu algum problema?

??? question "Como saber se a impressora está com defeito?"
    Dois sinais: o botão **FEED** não puxa o papel, mesmo com a bobina certa e a tampa fechada, ou a página de teste não sai nem com outro cabo e em outro computador. Nesses casos, acione a garantia ou leve a uma assistência técnica.

??? question "O papel anda, mas sai em branco"
    A bobina pode estar ao contrário ou não ser de papel térmico. Faça o teste da unha do passo 1. Se o papel estiver certo, fale com o suporte.

??? question "A página de teste fica parada na fila"
    Na janela da fila, abra o menu **Impressora**, se ele aparecer, e veja se **Pausar Impressão** ou **Usar Impressora Offline** está marcado. Se estiver, clique na opção para desmarcar. Se não for isso, siga para o passo 3.

??? question "A impressora não aparece na lista do Windows"
    Confira se ela está ligada e com o cabo USB firme, e teste outra entrada do computador. Se continuar sem aparecer, o driver pode não estar instalado: fale com o suporte.

??? question "A página de teste sai, mas o cupom não"
    O problema está no cadastro da impressora ou no PDV. Veja [Como cadastrar uma impressora USB no ERP 2.0](impressora-usb-erp2.md) ou, no ERP Legado, [Como cadastrar uma impressora USB no ERP Legado](impressora-usb-erp1.md). Se reinstalou o driver, confira primeiro o nome de compartilhamento (passo 5).

??? question "Minha impressora é de rede, e não USB"
    Os passos 1 e 2 também valem. No lugar do cabo USB, confira o cabo de rede e se a impressora está ligada no mesmo roteador do computador. O IP dela também pode ter mudado. Veja [Como cadastrar uma impressora de rede com driver do Windows no ERP 2.0](impressora-spooler-erp2.md). Não faça o passo 6: fale com o suporte.

??? question "Depois do passo 6, a balança ou o pinpad parou"
    O número da porta COM do equipamento pode ter mudado. Fale com o suporte, informe a porta que você anotou antes e diga que guardou a cópia `portas-com-antes`. Não abra esse arquivo sem o suporte pedir.

**Relacionados:** [Como cadastrar uma impressora USB no ERP 2.0](impressora-usb-erp2.md) · [Como cadastrar uma impressora de rede com driver do Windows no ERP 2.0](impressora-spooler-erp2.md) · [Como cadastrar uma impressora de rede direta no ERP 2.0](impressora-rede-erp2.md) · [Como cadastrar uma impressora USB no ERP Legado](impressora-usb-erp1.md)

<span class="palavras-chave">impressora não imprime impressora parou impressora travada cupom não sai página de teste do windows impressora térmica usb cabo usb entrada usb trocar entrada usb impressora duplicada bobina papel ao contrário sai em branco feed avanço control printers dispositivos e impressoras impressoras e scanners propriedades da impressora fila de impressão offline pausada porta com porta usb usb001 com3 usb serial port gerenciador de dispositivos devmgmt.msc triângulo amarelo driver reinstalar driver appwiz.cpl regedit editor do registro comdb com name arbiter portas com presas assistência técnica garantia</span>
