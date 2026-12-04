---
title: Como configurar etiquetas nas etiquetadoras Elgin e Argox
description: Crie o modelo de etiqueta da etiquetadora Elgin ou Argox com as medidas certas, imprima as etiquetas dos produtos e resolva etiqueta pulando, colunas erradas e código de barras que não sai.
codigo: "PER-008"
modulo: Suporte técnico
tela: /dashboard/settings/label-models
atualizado: 2026-12-04
---

# Como configurar etiquetas nas etiquetadoras Elgin e Argox

<div class="cplug-meta" markdown>:material-clock-outline: 20 minutos · :material-format-list-numbered: 8 passos · :material-tag-outline: ERP 2.0 e ERP Legado · Periféricos · Etiquetas · :material-calendar-check: Atualizado em 04/12/2026</div>

A etiquetadora é a impressora que usa rolo de etiquetas adesivas. Para ela imprimir certo, o ERP precisa de um **modelo de etiqueta** com as medidas do seu rolo. Exemplo: a loja comprou um rolo com 3 etiquetas de 32 × 21 mm lado a lado e quer o nome, o preço e o código de barras do Refrigerante Lata em cada uma.

## Entenda o conceito

O **modelo de etiqueta** é o molde: diz o tamanho do papel, quantas etiquetas há lado a lado e o que sai escrito em cada uma. Se as medidas do modelo não forem as do rolo, a impressão sai torta, cortada ou pula etiquetas.

Cada marca entende uma linguagem de impressão, e por isso há um botão para cada uma:

| Etiquetadora homologada | Botão no ERP | Ribbon |
| --- | --- | --- |
| Elgin L42 DT | **Novo Modelo Elgin** (linguagem BPLB) | Não usa |
| Elgin L42 Pro e L42 Pro Full | **Novo Modelo Elgin** (linguagem BPLB) | Depende do papel |
| Argox OS214 plus | **Novo Modelo ArgoX** (linguagem PPLA) | Depende do papel |

Termos usados aqui:

- **Ribbon:** a fita de tinta da etiquetadora. Com **papel térmico**, a impressão é feita só com calor, sem ribbon. Com outro tipo de papel, o ribbon é obrigatório. Como a Elgin L42 DT não usa ribbon, compre papel térmico para ela.
- **Folha** (ou liner): o papel de trás do rolo, onde as etiquetas ficam coladas. A largura da folha é a do papel inteiro, com todas as colunas.
- **Coluna:** cada etiqueta lado a lado. Um rolo com 3 etiquetas na mesma linha tem 3 colunas.
- **GAP:** o espaço vazio entre uma linha de etiquetas e a de baixo.
- **Calibração:** o ajuste em que a própria etiquetadora aprende onde começa e termina cada etiqueta.

**Quando usar:** ao instalar a etiquetadora, ao trocar o tamanho do rolo ou quando a impressão sai errada. **Quando não usar:** para folhas de etiquetas (como as Pimaco) numa impressora comum. Nesse caso, veja [Como imprimir etiquetas](../../dispositivos/etiquetas.md).

**Sua etiquetadora não está na lista?** Dá para tentar com o **Novo Modelo Elgin**, mas sem garantia de que funcione. Se for comprar uma, prefira um dos modelos da tabela.

!!! info "Antes de começar"
    - A etiquetadora está ligada por cabo **USB**, instalada no Windows e com o rolo bem encaixado. Se o papel não é térmico, o ribbon também está no lugar.
    - A etiquetadora foi **calibrada** com o rolo que você vai usar (os vídeos estão em **A impressão está pulando etiquetas**, no fim da página).
    - A etiquetadora está cadastrada no ERP, para aparecer em **Ponto de Impressão**. No **ERP 2.0**, o cadastro fica em **Configurações > Periféricos > Novo periférico**, tipo **Etiquetadora**. No **ERP Legado**, veja a nota depois dos passos.
    - Os produtos têm **código de barras** no cadastro, se você quer que ele saia na etiqueta.
    - Tenha uma régua com milímetros.

Nos prints, os **quadrados vermelhos e azuis** mostram onde você deve clicar ou digitar.

<div class="passos" markdown>

## Meça a etiqueta

Com a régua, meça e anote, em milímetros (mm):

- a **largura e a altura de uma etiqueta**;
- a **largura da folha**, ou seja, do papel inteiro;
- o **número de colunas**;
- o **espaço entre as colunas** (na horizontal);
- o **espaço entre as linhas** (na vertical, o GAP).

Não use só a medida da embalagem: uma diferença de poucos milímetros já muda a impressão.

## Abra os modelos de etiqueta

- No **ERP 2.0:** no menu do lado esquerdo, clique em **Configurações** e depois em **Modelos de etiqueta**.
- No **ERP Legado:** clique na **engrenagem**, em **Configurações gerais** e na aba **Modelos de Etiquetas**.

A tela é a mesma nas duas versões. Clique em **Novo Modelo Elgin** ou em **Novo Modelo ArgoX**, conforme a sua etiquetadora. Se já existe um modelo para esse rolo, clique em **Editar** na linha dele.

## Preencha as medidas do modelo

Em **Dados do Modelo**, preencha o **Nome** e o **Código**. Os dois aparecem na lista de modelos e ajudam a achar o modelo certo. Use um nome que diga o tamanho. Exemplo: nome "Elgin 32 x 21 - 3 colunas" e código "32x21".

Depois, preencha as medidas que você anotou. Algumas mudam de uma marca para a outra:

| Campo | O que colocar | Elgin | Argox |
| --- | --- | --- | --- |
| **Folha > Largura (mm)** | A largura do papel inteiro, e não a de uma etiqueta | Tem | Não tem |
| **Número de Colunas** | Quantas etiquetas há lado a lado | Tem | Tem |
| **Espaçamento entre colunas (mm)** | O espaço horizontal entre as etiquetas | Tem | Tem |
| **Espaçamento entre linhas (mm)** | O GAP entre uma linha de etiquetas e a seguinte | Tem | Não tem |
| **Configurações da Impressora > Recuo da etiqueta (mm)** | O recuo da impressão. Deixe como veio e só mude com o suporte | Não tem | Tem |
| **Largura** e **Altura**, em **Etiqueta - Dimensões** | O tamanho de **uma** etiqueta | Tem | Tem |
| **Orientação** (**Horizontal** ou **Vertical**) | O sentido da impressão na etiqueta | Não tem | Tem |

Em **Etiqueta - Dimensões** ficam também as margens de dentro da etiqueta: **Espaçamento superior**, **inferior**, **da esquerda** e **da direita**. Comece com valores pequenos, de 0 a 2 mm.

**Exemplo para a Elgin, com etiqueta de 32 × 21 mm em 3 colunas.** Use como ponto de partida e ajuste com as suas medidas:

| Campo | Valor |
| --- | --- |
| Folha > Largura | 110 mm (ou 105 mm, conforme o papel) |
| Número de Colunas | 3 |
| Espaçamento entre colunas | 2 mm |
| Espaçamento entre linhas | 2 mm |
| Etiqueta > Largura e Altura | 32 mm e 21 mm |
| Espaçamento superior | 0 a 2 mm |
| Espaçamento da esquerda e da direita | 1 a 2 mm |
| Código de barras (em **Informações na Etiqueta**) | **C128**, ou **EAN13** se o produto usa o código da embalagem; barra grossa **2**, barra fina **1**, altura de 5 a 8 mm |

## Divida a etiqueta em seções (opcional)

**Seções da Etiqueta** serve para separar a etiqueta em partes. Exemplo: o nome do produto de um lado e o preço do outro. Para isso, clique em **Adicionar nova Seção** e preencha a **Largura** e o **Espaçamento da esquerda** de cada parte. Depois disso, cada linha da etiqueta ganha o campo **Seção**, para você dizer em qual parte ela sai.

Na maioria das etiquetas pequenas não é preciso: pule este passo.

## Escolha o que sai na etiqueta

Em **Informações na Etiqueta**, cada linha é uma informação impressa. Em **Campo**, escolha uma das opções:

- **Nome da Empresa**;
- **Código do Produto**, **Nome do Produto** ou **Código + Nome do Produto**;
- **Categoria do Produto**;
- **Valor do Produto** (o preço);
- **Código de barras**;
- **Texto personalizado** (um texto seu, como "Promoção");
- **QR-Code**, só no modelo **Argox**, com o **Tamanho do QR-Code (mm)**.

Para incluir outra informação, clique em **Adicionar nova linha**.

Nas linhas de texto, ajuste a letra e a posição: **Tipo da Fonte**, **Tamanho da fonte**, **Posição de quebra de texto** (onde um nome comprido passa para a linha de baixo), **Espaçamento entre linhas (mm)**, **Espaçamento inferior (mm)** e **Espaçamento da esquerda (mm)**.

## Ajuste o código de barras e salve

Se incluiu a linha **Código de barras**, preencha:

- **Tipo de Código:** **EAN13** para os códigos de 13 números, os mais comuns nas embalagens; **EAN8** para os de 8 números; **C128** para códigos próprios da loja, fora do padrão EAN. Também há o **C39**: use só se o seu leitor ou o suporte pedir.
- **Largura da barra grossa** e **Largura da barra fina:** a espessura das barras. Em etiqueta pequena, use **2** na grossa e **1** na fina. Barras mais largas podem invadir a etiqueta do lado.
- **Altura (mm):** a altura das barras. Em etiquetas baixas, como a de 21 mm, use de 5 a 8 mm.
- **Exibe o Código?:** mostra os números embaixo das barras. Ajuda quando o leitor falha e alguém precisa digitar.

Clique em **Salvar**.

## Abra a impressão de etiquetas

Na tela de modelos, clique em **Imprimir Etiquetas**.

![Tela Modelos de etiqueta com os botões Novo Modelo ArgoX e Novo Modelo Elgin e o botão Imprimir Etiquetas destacado com um quadrado vermelho](../../imagens/08.05/01-modelos.png){ loading=lazy }

Na tela que abre, escolha:

- **Modelo:** o modelo que você criou.
- **Começar na posição da etiqueta:** a posição da primeira etiqueta. Serve para aproveitar uma parte que já foi usada.
- **Ponto de Impressão:** a sua etiquetadora.
- **Lista de Preços:** a lista de onde vem o preço da etiqueta.

## Escolha os produtos e imprima

Em **Produtos**, informe o produto e a **Quantidade** de etiquetas. Para incluir outro, clique em **Adicionar mais produtos**.

Na primeira vez, imprima poucas etiquetas: uma linha basta. Clique em **Imprimir Etiquetas** e confira se o texto está inteiro e se o leitor do caixa lê o código de barras. Se precisar, volte ao modelo, mude **uma medida por vez** e imprima de novo.

O botão **Download do PDF** é para os modelos do tipo PDF, usados com folhas de etiquetas (veja [Como imprimir etiquetas](../../dispositivos/etiquetas.md)).

</div>

!!! note "No ERP Legado: como cadastrar a etiquetadora"
    O cadastro fica na **engrenagem** > **Configurações do PDV** > aba **Pontos de Impressão** > **Novo Ponto de Impressão**. A etiquetadora precisa estar ligada por **USB**.

    - **Nome/Descrição** e **Impressora:** o nome da etiquetadora exatamente como está no Windows. Use esse mesmo nome no compartilhamento dela, no Windows.
    - **Porta ou IP da Impressora:** `127.0.0.1`.
    - **Fabricante:** o da sua etiquetadora. No print, **ELGIN L-42 (Etiquetadora)**. Se a sua não estiver na lista, fale com o suporte.
    - **Servidor CPrint:** o servidor do computador onde ela está ligada. O CPrint é o aplicativo que leva a impressão do ERP até a impressora.
    - **Porta da Impressora de Rede**, **Tipo de Comunicação** e **Modelo:** no print, `9100`, **Acesso Direto** e **Não se aplica**.

    Depois de preencher, clique em **Salvar**.

    Para criar o Servidor CPrint e compartilhar a impressora no Windows, veja [Como cadastrar uma impressora USB no ERP Legado](impressora-usb-erp1.md). Uma coisa muda: na etiquetadora, **Porta ou IP da Impressora** leva só `127.0.0.1`, sem as barras e sem o nome do compartilhamento.

    ![Tela Cadastrar Ponto de Impressão do ERP Legado com Nome/Descrição, Impressora e Porta ou IP da Impressora 127.0.0.1 destacados com quadrados azuis e vermelho](../../imagens/ERP-012/img-015.png){ loading=lazy }

!!! tip "Boas práticas"
    - **Crie um modelo para cada tamanho de rolo** e ponha o tamanho no nome. Assim ninguém precisa mudar medidas ao trocar o rolo.
    - **Compre sempre o mesmo rolo.** Uma marca diferente pode ter outro espaço entre as etiquetas.
    - **Calibre ao trocar o tipo de rolo** e imprima uma linha antes de mandar a quantidade toda.
    - **Anote as medidas que deram certo**, para refazer o modelo se alguém mudar sem querer.

## Deu algum problema?

??? question "A impressão está pulando etiquetas"
    1. Confira se a **Altura** da etiqueta no modelo não está maior que a altura real.
    2. Calibre a etiquetadora de novo e compare com o vídeo do seu modelo. O papel e a impressora precisam se comportar como no vídeo:
        - Elgin L42 DT: [Calibrar etiqueta na impressora Elgin](https://www.youtube.com/watch?v=G0vY__Kb-GQ)
        - Elgin L42 Pro e Pro Full: [Como calibrar o rolo de etiqueta na Elgin L42 Pro Full](https://www.youtube.com/watch?v=nquKkM5IqNY)
        - Argox OS214 plus: [Calibração OS214plus](https://www.youtube.com/watch?v=7tQbtTVJe6Q)

    É comum parecer que calibrou, mas o papel ter parado fora do sensor (a peça que enxerga o espaço entre as etiquetas). Se a sua etiquetadora não reagir como no vídeo, a calibração não foi feita certo ou há um problema na impressora. Grave um vídeo da calibração e envie ao suporte.

??? question "A etiquetadora não imprime ou sai em branco"
    Confira a parte física:

    - se há etiqueta no rolo;
    - se o rolo está bem encaixado e do lado certo, e não ao contrário;
    - se há ribbon, quando o papel **não** é térmico.

    Confira também o cabo USB e se você escolheu a etiquetadora certa em **Ponto de Impressão**. Se a página de teste do Windows também não sair, veja [Como resolver a impressora que não imprime a página de teste do Windows](impressora-sem-pagina-de-teste.md).

??? question "O rolo tem 2 ou 3 colunas, mas só imprime em 1"
    1. Confira se o **Número de Colunas** do modelo é igual ao do rolo.
    2. No modelo **Elgin**, confira a **Largura** da folha e a **Largura** da etiqueta. Com mais de uma coluna, elas são diferentes. Exemplo: num rolo de 3 colunas, a folha tem cerca de **105 mm** e cada etiqueta, **33 mm**. Só com 1 coluna as duas ficam iguais ou próximas.
    3. No modelo **Argox** não há largura da folha: confira a largura da etiqueta e o **Espaçamento entre colunas**.

    Se tudo estiver certo, olhe o ribbon e a impressora: costuma dar para ver falhas no próprio impresso. Envie uma foto ao suporte.

??? question "O código de barras sai cortado em cima ou fora do lugar"
    Mude uma medida por vez e imprima uma linha depois de cada mudança:

    - diminua o **Espaçamento superior** da etiqueta (por exemplo, de 4 para 1 ou 0 mm), porque uma margem alta empurra tudo para baixo;
    - diminua a **Altura** do código de barras (por exemplo, de 8 para 6 mm) em etiquetas baixas, como as de 21 mm;
    - ajuste o **Espaçamento da esquerda** (1 a 2 mm).

??? question "O código de barras invade a etiqueta do lado"
    Diminua a espessura das barras no modelo: **2** em **Largura da barra grossa** e **1** em **Largura da barra fina**. Confira também a **Largura** da etiqueta e o **Espaçamento entre colunas**.

??? question "O código de barras não sai na etiqueta"
    1. Confira se o produto tem **código de barras** no cadastro. Se ele tem variações (como tamanho ou cor), o código precisa estar **na variação** (veja [Como cadastrar um produto com variações](../../produtos/cadastrar-produto-com-variacoes.md)).
    2. Confira se o **Tipo de Código** do modelo combina com o código do produto, normalmente **EAN13** ou **EAN8**.
    3. Se a loja usa códigos próprios, fora do padrão EAN, escolha **C128**, que aceita a maioria dos formatos.

??? question "A etiquetadora não aparece em Ponto de Impressão"
    Ela ainda não foi cadastrada no ERP. Veja o caminho em **Antes de começar** (ERP 2.0) ou na nota **No ERP Legado**. Se já está cadastrada e não aparece, fale com o suporte.

??? question "Preciso mudar o firmware da etiquetadora"
    O firmware é o programa interno da impressora. Fale com o **fabricante** para atualizar o firmware ou mudar as configurações internas dela.

**Relacionados:** [Como imprimir etiquetas](../../dispositivos/etiquetas.md) · [Como cadastrar uma impressora USB no ERP 2.0](impressora-usb-erp2.md) · [Como cadastrar uma impressora USB no ERP Legado](impressora-usb-erp1.md) · [Como resolver a impressora que não imprime a página de teste do Windows](impressora-sem-pagina-de-teste.md) · [Como cadastrar um produto com variações](../../produtos/cadastrar-produto-com-variacoes.md)

<span class="palavras-chave">etiqueta etiquetas etiquetadora impressora de etiquetas modelo de etiqueta modelos de etiqueta novo modelo elgin novo modelo argox elgin l42 dt l42 pro full bplb argox os214 plus ppla ribbon papel térmico calibração calibrar sensor gap pulando etiqueta pula etiqueta etiqueta torta etiqueta em branco colunas largura da folha liner código de barras código cortado ean13 ean8 c128 c39 qr-code imprimir etiquetas etiqueta de preço ponto de impressão barra grossa barra fina recuo orientação firmware</span>
