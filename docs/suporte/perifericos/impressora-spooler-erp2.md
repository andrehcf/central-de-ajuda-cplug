---
title: Como cadastrar uma impressora de rede com driver do Windows no ERP 2.0
description: Compartilhe no Windows a impressora de rede instalada com driver (spooler) e cadastre no ERP 2.0 o caminho do compartilhamento, como ponto de impressão.
codigo: "PER-006"
modulo: Suporte técnico
tela: /dashboard/app/peripherals
atualizado: 2026-11-30
---

# Como cadastrar uma impressora de rede com driver do Windows no ERP 2.0

<div class="cplug-meta" markdown>:material-clock-outline: 5 minutos · :material-format-list-numbered: 5 passos · :material-tag-outline: ERP 2.0 · :material-calendar-check: Atualizado em 30/11/2026</div>

Algumas impressoras de rede são instaladas no Windows com o driver do fabricante, configurado com o IP da impressora. Nesse caso, a impressão passa pela **fila de impressão do Windows** (o spooler) daquele computador: você compartilha a impressora no Windows e cadastra o caminho do compartilhamento no ERP. Exemplo: a impressora **Cozinha**, uma Epson TMT20 (TM-T20) de rede, instalada com driver no computador do caixa e compartilhada com o nome `cozinha`.

## Entenda o conceito

O cadastro da impressora no ERP se chama **ponto de impressão**. Para a impressora instalada com driver, o campo **Porta ou IP do periférico** recebe o caminho do compartilhamento, no formato `\\127.0.0.1\nome_do_compartilhamento`:

- `127.0.0.1` é o endereço do próprio computador. Se você encontrar um cadastro com `\\localhost\...`, é a mesma coisa: `localhost` também é o próprio computador.
- O **nome de compartilhamento** é o nome que o Windows dá à impressora compartilhada. Exemplo: `cozinha`, que forma o caminho `\\127.0.0.1\cozinha`.

Mesmo com a impressão passando pelo spooler do Windows, o **Tipo de comunicação** é **Acesso direto**, com o caminho do compartilhamento. A lista também tem **DLL**, **Serial**, **Spooler** e **USB**; para elas, fale com o suporte.

Outros campos da tela:

- **Porta do periférico na rede:** já vem com `9.100`. Deixe como veio.
- **Informações do Servidor:** o computador que envia a impressão. Já vem com **IP** `127.0.0.1` (o próprio computador) e **Porta** `8.081`. Deixe como veio.

Como a impressão passa pelo Windows deste computador, ele precisa estar ligado para a impressão sair.

**Como saber se é o seu caso:** a impressora de rede aparece na lista de impressoras do Windows (`control printers`) e imprime a página de teste por lá.

**Quando não usar este manual:** se a impressora de rede não tem driver instalado no Windows, cadastre direto pelo IP dela (veja [Como cadastrar uma impressora de rede direta no ERP 2.0](impressora-rede-erp2.md)). Se a impressora está na USB do computador, veja [Como cadastrar uma impressora USB no ERP 2.0](impressora-usb-erp2.md).

!!! info "Antes de começar"
    - O driver está instalado no computador do caixa, o mesmo de onde saem as impressões. Se o driver estiver em outro computador, fale com o suporte antes de cadastrar.
    - O driver está configurado com o IP da impressora (ex.: `192.168.15.200`), e a página de teste do Windows sai normalmente. Se não sair, veja [Como resolver a impressora que não imprime a página de teste do Windows](impressora-sem-pagina-de-teste.md).
    - Se o Windows pedir permissão para compartilhar a impressora, use um usuário de administrador ou peça a quem cuida do computador.

Nos prints, o **quadrado vermelho** mostra onde você deve clicar ou digitar.

<div class="passos" markdown>

## Compartilhe a impressora no Windows

No computador onde o driver da impressora está instalado:

1. Pressione **Windows + R**, digite `control printers` e pressione **Enter**.
2. Clique com o botão direito na impressora de rede e em **Propriedades da impressora**. Se abrir a tela **Impressoras e scanners**, clique na impressora e depois em **Propriedades da impressora**.
3. Na aba **Compartilhamento**, marque **Compartilhar esta impressora**.
4. No campo do nome de compartilhamento, use um nome curto, sem espaços nem acentos. Exemplo: `cozinha`. Anote o nome exatamente como ficou: ele vai no cadastro do ERP, e uma letra diferente faz a impressão não sair.
5. Clique em **OK**.

## Abra os periféricos no ERP

No ERP, no menu do lado esquerdo, clique em **Configurações** e depois em **Periféricos**. Clique em **Novo periférico**.

![Menu Configurações com Periféricos e o botão Novo periférico destacados](../../imagens/PER-007/01-perifericos.png){ loading=lazy }

## Escolha o tipo Impressora

Abre a janela **Novo periférico**, com os tipos **Impressora**, **SAT**, **Etiquetadora** e **Balança**. Clique em **Impressora** e depois em **Avançar**.

![Janela Novo periférico com o tipo Impressora e o botão Avançar destacados](../../imagens/PER-005/01-tipo-impressora.png){ loading=lazy }

## Preencha os dados da impressora

Abre a tela **Novo ponto de impressão**. Em **Informações gerais**:

- **Nome:** como a equipe chama a impressora, com até 60 caracteres. Exemplo: **Cozinha**.
- **Descrição:** obrigatória, com até 100 caracteres. Exemplo: "Impressora de rede da cozinha".
- **Fabricante** e **Modelo:** os da impressora. O **Modelo** só fica disponível depois de escolher o fabricante. Exemplo: **Epson** e **TMT20**.
- **Tipo de comunicação:** **Acesso direto**.
- **Porta ou IP do periférico:** o caminho do compartilhamento, e não o IP da impressora. Exemplo: `\\127.0.0.1\cozinha`.
- **Porta do periférico na rede:** deixe `9.100`, como veio.

![Nome, Descrição, Fabricante, Modelo, Tipo de comunicação Acesso direto e Porta ou IP do periférico com o caminho do compartilhamento destacados](../../imagens/PER-006/01-dados-da-impressora.png){ loading=lazy }

## Confira o servidor e salve

Em **Informações do Servidor**, deixe **IP** `127.0.0.1` e **Porta** `8.081`, como vieram. Clique em **Salvar**, no canto de baixo, à direita. Enquanto não salvar, o rodapé avisa **Você tem alterações não salvas**; **Descartar alterações** desfaz o que foi preenchido.

![Informações do Servidor com IP 127.0.0.1 e Porta 8.081, e o botão Salvar destacado](../../imagens/PER-006/02-servidor-e-salvar.png){ loading=lazy }

</div>

!!! warning "Não troque o 127.0.0.1 sem falar com o suporte"
    Se a impressão precisar sair também pelo aplicativo de mesas ou por outro caixa, o IP do servidor pode mudar. Nesses casos, fale com o suporte antes de alterar.

!!! note "No ERP Legado"
    O cadastro fica em outra tela. Veja [Como cadastrar uma impressora de rede com driver do Windows no ERP Legado](impressora-spooler-erp1.md).

!!! tip "Boas práticas"
    - **Dê nome pelo lugar**, não pela marca: "Cozinha", "Bar". Fica fácil para a equipe saber qual impressora é qual.
    - **Use o mesmo nome no compartilhamento e no cadastro** quando der (ex.: `cozinha` e **Cozinha**): ajuda a conferir o caminho depois.
    - **Peça a quem cuida da rede para fixar o IP da impressora**, para a porta do driver não apontar para um endereço errado.

## Deu algum problema?

??? question "Salvei, mas a impressão não sai"
    Confira se a impressora está ligada, com papel e com o cabo de rede conectado, se o computador onde o driver está instalado está ligado e se a página de teste do Windows sai. Confira também se o caminho em **Porta ou IP do periférico** tem o nome de compartilhamento exatamente como está no Windows. Se tudo estiver certo e mesmo assim não sair, fale com o suporte para conferir a comunicação entre o ERP e este computador.

??? question "Coloquei o IP da impressora em Porta ou IP do periférico"
    Troque pelo caminho do compartilhamento (ex.: `\\127.0.0.1\cozinha`) e salve. Com driver instalado, o IP da impressora fica no driver, no Windows. Para cadastrar só pelo IP, sem driver, veja [Como cadastrar uma impressora de rede direta no ERP 2.0](impressora-rede-erp2.md).

??? question "Devo escolher Spooler no Tipo de comunicação?"
    Não. Use **Acesso direto** com o caminho do compartilhamento, como no passo 4. Se o suporte orientar outra opção, siga o suporte.

??? question "Funcionava e parou depois que o roteador foi trocado ou reiniciado"
    O IP da impressora pode ter mudado. Nesse tipo de instalação, o IP fica no driver do Windows, não no ERP: o cadastro do ERP não muda. Peça a quem instalou a impressora para conferir o IP no driver ou fale com o suporte.

??? question "Não aparece a aba Compartilhamento"
    Confira se abriu **Propriedades da impressora** (e não **Preferências de impressão**). Se o Windows pedir permissão, use um usuário de administrador ou peça a quem cuida do computador. Se continuar, fale com o suporte.

??? question "O campo Modelo está bloqueado"
    Escolha primeiro o **Fabricante**. A lista de modelos depende dele.

??? question "A porta aparece como 9.100 e o servidor como 8.081. Está certo?"
    Sim. A tela mostra os números com ponto. Deixe como vieram.

**Relacionados:** [Como cadastrar uma impressora de rede com driver do Windows no ERP Legado](impressora-spooler-erp1.md) · [Como cadastrar uma impressora de rede direta no ERP 2.0](impressora-rede-erp2.md) · [Como cadastrar uma impressora USB no ERP 2.0](impressora-usb-erp2.md) · [Como resolver a impressora que não imprime a página de teste do Windows](impressora-sem-pagina-de-teste.md) · [Como resolver a impressora que não aparece na impressão parcial de mesas](../erp/impressora-impressao-parcial.md)

<span class="palavras-chave">impressora de rede com driver driver do windows spooler fila de impressão impressora cozinha impressora não imprime pedido não sai erp 2 periféricos novo periférico novo ponto de impressão compartilhamento compartilhar impressora compartilhar esta impressora nome de compartilhamento control printers 127.0.0.1 localhost 9100 8081 acesso direto informações do servidor aplicativo de mesas impressora compartilhada porta tcp/ip ip da impressora pedido da cozinha não sai epson tmt20 tm-t20</span>
