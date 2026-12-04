---
title: Como cadastrar uma impressora USB no ERP 2.0
description: Compartilhe no Windows a impressora térmica ligada na USB e cadastre no ERP 2.0 o caminho do compartilhamento, como ponto de impressão.
codigo: "PER-005"
modulo: Suporte técnico
tela: /dashboard/app/peripherals
atualizado: 2026-11-17
---

# Como cadastrar uma impressora USB no ERP 2.0

<div class="cplug-meta" markdown>:material-clock-outline: 5 minutos · :material-format-list-numbered: 5 passos · :material-tag-outline: ERP 2.0 · :material-calendar-check: Atualizado em 17/11/2026</div>

A impressora do caixa costuma ficar ligada no cabo USB do próprio computador. Nesse caso, a impressão chega até ela pelo **compartilhamento do Windows**: você dá um nome de compartilhamento para a impressora e cadastra esse caminho no ERP. Exemplo: a impressora **Caixa**, uma Epson TMT20 (TM-T20) ligada na USB, compartilhada no Windows com o nome `caixa`.

## Entenda o conceito

O cadastro da impressora no ERP se chama **ponto de impressão**. Para a impressora USB, o campo **Porta ou IP do periférico** recebe o caminho do compartilhamento, no formato `\\127.0.0.1\nome_do_compartilhamento`:

- `127.0.0.1` é o endereço do próprio computador. Se você encontrar um cadastro com `\\localhost\...`, é a mesma coisa: `localhost` também é o próprio computador.
- O **nome de compartilhamento** é o nome que o Windows dá à impressora compartilhada. Exemplo: `caixa`, que forma o caminho `\\127.0.0.1\caixa`.

Com o caminho do compartilhamento, o **Tipo de comunicação** é **Acesso direto**. A lista também tem **DLL**, **Serial**, **Spooler** e **USB**; para elas, fale com o suporte.

Outros campos da tela:

- **Porta do periférico na rede:** já vem com `9.100`. Deixe como veio, mesmo sendo impressora USB.
- **Informações do Servidor:** o computador que envia a impressão. Já vem com **IP** `127.0.0.1` (o próprio computador) e **Porta** `8.081`. Deixe como veio.

**Quando não usar este manual:** se a impressora está ligada no cabo de rede, com IP próprio (veja [Como cadastrar uma impressora de rede direta no ERP 2.0](impressora-rede-erp2.md)), ou se é de rede e foi instalada com driver no Windows (veja [Como cadastrar uma impressora de rede com driver do Windows no ERP 2.0](impressora-spooler-erp2.md)).

!!! info "Antes de começar"
    - A impressora está instalada no Windows do computador do caixa, e a página de teste do Windows sai normalmente. Se não sair, veja [Como resolver a impressora que não imprime a página de teste do Windows](impressora-sem-pagina-de-teste.md).
    - Se o Windows pedir permissão para compartilhar a impressora, use um usuário de administrador ou peça a quem cuida do computador.

Nos prints, o **quadrado vermelho** mostra onde você deve clicar ou digitar.

<div class="passos" markdown>

## Compartilhe a impressora no Windows

No computador onde a impressora está ligada:

1. Pressione **Windows + R**, digite `control printers` e pressione **Enter**.
2. Clique com o botão direito na impressora térmica e em **Propriedades da impressora**. Se abrir a tela **Impressoras e scanners**, clique na impressora e depois em **Propriedades da impressora**.
3. Na aba **Compartilhamento**, marque **Compartilhar esta impressora**.
4. No campo do nome de compartilhamento, use um nome curto, sem espaços nem acentos. Exemplo: `caixa`. Anote o nome exatamente como ficou: ele vai no cadastro do ERP, e uma letra diferente faz a impressão não sair.
5. Clique em **OK**.

## Abra os periféricos no ERP

No ERP, no menu do lado esquerdo, clique em **Configurações** e depois em **Periféricos**. Clique em **Novo periférico**.

![Menu Configurações com Periféricos e o botão Novo periférico destacados](../../imagens/PER-007/01-perifericos.png){ loading=lazy }

## Escolha o tipo Impressora

Abre a janela **Novo periférico**, com os tipos **Impressora**, **SAT**, **Etiquetadora** e **Balança**. Clique em **Impressora** e depois em **Avançar**.

![Janela Novo periférico com o tipo Impressora e o botão Avançar destacados](../../imagens/PER-005/01-tipo-impressora.png){ loading=lazy }

## Preencha os dados da impressora

Abre a tela **Novo ponto de impressão**. Em **Informações gerais**:

- **Nome:** como a equipe chama a impressora, com até 60 caracteres. Exemplo: **Caixa**.
- **Descrição:** obrigatória, com até 100 caracteres. Exemplo: "Impressora USB do caixa".
- **Fabricante** e **Modelo:** os da impressora. O **Modelo** só fica disponível depois de escolher o fabricante. Exemplo: **Epson** e **TMT20**.
- **Tipo de comunicação:** **Acesso direto**.
- **Porta ou IP do periférico:** o caminho do compartilhamento. Exemplo: `\\127.0.0.1\caixa`.
- **Porta do periférico na rede:** deixe `9.100`, como veio.

![Nome, Descrição, Fabricante, Modelo, Tipo de comunicação Acesso direto e Porta ou IP do periférico com o caminho do compartilhamento destacados](../../imagens/PER-005/02-dados-da-impressora.png){ loading=lazy }

## Confira o servidor e salve

Em **Informações do Servidor**, deixe **IP** `127.0.0.1` e **Porta** `8.081`, como vieram. Clique em **Salvar**, no canto de baixo, à direita. Enquanto não salvar, o rodapé avisa **Você tem alterações não salvas**; **Descartar alterações** desfaz o que foi preenchido.

![Informações do Servidor com IP 127.0.0.1 e Porta 8.081, e o botão Salvar destacado](../../imagens/PER-005/03-servidor-e-salvar.png){ loading=lazy }

</div>

!!! warning "Não troque o 127.0.0.1 sem falar com o suporte"
    Se a impressão precisar sair também pelo aplicativo de mesas ou por outro caixa, o IP do servidor pode mudar. Nesses casos, fale com o suporte antes de alterar.

!!! note "No ERP Legado"
    O cadastro fica em outra tela. Veja [Como cadastrar uma impressora USB no ERP Legado](impressora-usb-erp1.md).

!!! tip "Boas práticas"
    - **Dê nome pelo lugar**, não pela marca: "Caixa", "Caixa 2". Fica fácil para a equipe saber qual impressora é qual.
    - **Use o mesmo nome no compartilhamento e no cadastro** quando der (ex.: `caixa` e **Caixa**): ajuda a conferir o caminho depois.

## Deu algum problema?

??? question "Salvei, mas a impressão não sai"
    Confira se a impressora está ligada, com papel e com o cabo USB conectado, e se a página de teste do Windows sai. Confira também se o caminho em **Porta ou IP do periférico** tem o nome de compartilhamento exatamente como está no Windows. Se tudo estiver certo e mesmo assim não sair, fale com o suporte para conferir a comunicação entre o ERP e este computador.

??? question "Não aparece a aba Compartilhamento"
    Confira se abriu **Propriedades da impressora** (e não **Preferências de impressão**). Se o Windows pedir permissão, use um usuário de administrador ou peça a quem cuida do computador. Se continuar, fale com o suporte.

??? question "O campo Modelo está bloqueado"
    Escolha primeiro o **Fabricante**. A lista de modelos depende dele.

??? question "A porta aparece como 9.100 e o servidor como 8.081. Está certo?"
    Sim. A tela mostra os números com ponto. Deixe como vieram.

**Relacionados:** [Como cadastrar uma impressora USB no ERP Legado](impressora-usb-erp1.md) · [Como cadastrar uma impressora de rede direta no ERP 2.0](impressora-rede-erp2.md) · [Como cadastrar uma impressora de rede com driver do Windows no ERP 2.0](impressora-spooler-erp2.md) · [Como resolver a impressora que não imprime a página de teste do Windows](impressora-sem-pagina-de-teste.md) · [Como resolver a impressora que não aparece na impressão parcial de mesas](../erp/impressora-impressao-parcial.md)

<span class="palavras-chave">impressora usb cabo usb impressora do caixa impressora térmica impressora não imprime cupom não sai erp 2 periféricos novo periférico novo ponto de impressão compartilhamento compartilhar impressora compartilhar esta impressora nome de compartilhamento control printers 127.0.0.1 localhost 9100 8081 acesso direto informações do servidor epson tmt20 tm-t20</span>
