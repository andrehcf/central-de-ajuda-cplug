---
title: Como cadastrar o contrato de cartões no ERP Legado
description: Cadastre no ERP Legado o contrato da maquininha, com a conta onde a operadora deposita, a taxa de cada bandeira e o prazo de recebimento do débito, do crédito e do PIX.
codigo: "ERP-004"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como cadastrar o contrato de cartões no ERP Legado

<div class="cplug-meta" markdown>:material-clock-outline: 10 minutos · :material-format-list-numbered: 7 passos · :material-tag-outline: ERP Legado · Financeiro · :material-calendar-check: Atualizado em 04/12/2026</div>

Quando o cliente paga no cartão, a operadora da maquininha desconta uma **taxa** e deposita o dinheiro depois de alguns dias. O **contrato de cartões** é onde você registra essas condições no ERP Legado. Exemplo: a loja tem uma maquininha Stone e quer registrar a taxa do Visa débito, a do Visa crédito e a conta do banco onde a Stone deposita.

## Entenda o conceito

Cada operadora que a loja usa é um **contrato**. Dentro dele ficam as regras de cada forma de pagamento:

| Parte do contrato | O que é | Exemplo |
| --- | --- | --- |
| **Provedor** | A operadora da maquininha ou do PIX | Stone |
| **Conta para Crédito** | A conta bancária onde a operadora deposita | Conta do banco da loja |
| **Método** e **Bandeira** | Para qual forma de pagamento e bandeira vale a regra | Cartão de Débito, Visa |
| **Taxa** | A porcentagem que a operadora desconta de cada venda | 2% |
| **Tarifa** | Um valor fixo em reais por venda, se a operadora cobrar | R$ 0,00 |
| **Dias do 1º pagamento** | Em quantos dias o dinheiro cai depois da venda | 30 dias |

Os números da tabela são só exemplos. Use sempre os do contrato da sua loja.

**Dias úteis ou dias corridos?** Dias corridos contam todos os dias do calendário. Dias úteis pulam sábado, domingo e feriado. Exemplo: numa venda na sexta-feira, 2 dias corridos dão domingo; 2 dias úteis dão terça-feira, se não houver feriado.

**Conciliação** é conferir se o que a operadora depositou bate com o que a loja vendeu, já com a taxa descontada. O contrato preenchido certo ajuda nessa conferência.

**Quando usar:** ao começar a usar uma maquininha ou o PIX de uma operadora, quando a operadora mudar as taxas ou os prazos, e antes de configurar o TEF (o pagamento com cartão integrado ao caixa). **Quando não usar:** se a loja usa o ERP 2.0. Nele, o contrato fica em **Finanças > Contrato de cartões e Outros**, com nomes de campo diferentes: veja [Como cadastrar as taxas do cartão](../../financas/taxas-do-cartao.md).

!!! info "Antes de começar"
    - Tenha em mãos a **tabela de taxas e prazos** da operadora, que fica no contrato ou no painel da maquininha. As taxas mudam de loja para loja e de bandeira para bandeira.
    - Saiba em qual **conta bancária** a operadora deposita. Ela precisa estar cadastrada no ERP, em **Financeiro > Contas Bancárias**.
    - Faça uma lista de **todas as bandeiras** que a loja aceita no débito e no crédito (Visa, Mastercard, Elo...).
    - Vai mudar um contrato que já está em uso? Anote antes como ele está.

Nos prints, as **marcações em azul** mostram onde você deve clicar ou preencher.

<div class="passos" markdown>

## Abra os contratos de cartões

No menu de cima do ERP Legado, clique em **Financeiro** e depois em **Contratos de Cartões e Outros**.

![Menu Financeiro do ERP Legado aberto, com Contratos de Cartões e Outros circulado em azul](../../imagens/ERP-012/img-081.png){ loading=lazy }

## Crie ou edite um contrato

Para cadastrar uma operadora nova, clique em **Nova Configuração**. Para mudar uma que já existe, abra o contrato dela para editar. Antes de criar, veja se a operadora já está na lista, para não ficar com dois contratos iguais.

## Preencha os dados do contrato

No alto da tela:

- **Título:** um nome para reconhecer o contrato. Exemplo: "Stone" ou "PIX".
- **Código:** a tela também tem este campo. Se a loja não usa um código próprio para os contratos, deixe em branco. Se a tela não aceitar, fale com o suporte.
- **Provedor:** a operadora. Escolha a mesma que aparece no contrato da maquininha.
- **Conta para Crédito:** a conta bancária onde a operadora deposita.
- **Ativo:** deixe marcado, para o contrato ficar em uso. Na tela de criação, confira essa caixa: no print, ela aparece desmarcada.

O print mostra a tela inteira, com um provedor de exemplo. As taxas zeradas e os 30 dias também são só exemplo: troque pelos da sua operadora nos próximos passos.

![Tela Criar Configuração com Título, Provedor, Conta para Crédito e Ativo no alto, as regras de recebimento no meio, e o Provedor, os modos Débito e Cartão de Crédito e o botão Salvar marcados em azul](../../imagens/ERP-012/img-083.png){ loading=lazy }

## Escolha as regras de recebimento

Em **Recebimentos - Configurações das Parcelas**, siga o que diz o contrato da operadora:

- **Agrupamento automático** ou **Agrupar por bandeira:** servem para juntar os lançamentos no financeiro, em vez de ver venda por venda. Escolha junto com quem confere os depósitos da loja. Exemplo: se a conferência é separada por Visa, Mastercard e outras, o que interessa é **Agrupar por bandeira**. Se não souber qual usar, pergunte ao suporte.
- **Definir como pago todas as entradas nesse método:** serve para a baixa automática, ou seja, para o recebimento já entrar como pago, sem alguém marcar um por um. Combine com quem cuida do financeiro antes de marcar. Com ela marcada, olhe também o extrato do banco para saber se o dinheiro caiu mesmo.
- **Deposita pagamento apenas em dias úteis:** marque se a operadora só deposita em dia útil.
- **Contagem de data de vencimento:** em **Dias 1º Pagamento** e **Dias entre parcelas**, escolha como os dias são contados (por exemplo, **Dias Úteis**). Aqui não vai o número de dias: ele fica nos próximos passos.
- **Vencimento apenas em dias úteis:** marque se o contrato diz que o pagamento só vence em dia útil.
- **Dias úteis considerando feriados:** marque **Municipais**, **Estaduais**, **Nacionais** e **Internacionais** conforme os feriados que a operadora considera na cidade da loja.

Se o contrato da operadora não deixar claro, pergunte a ela antes de marcar.

## Cadastre o débito e o PIX

Em **Modo Débito**, clique em **+ Configuração Débito** e preencha a linha da bandeira:

- **Método:** a forma de pagamento. Exemplo: cartão de débito ou **PIX**.
- **Bandeira:** Visa, Mastercard, Elo... No PIX, escolha **Não se aplica**.
- **Taxa (%):** a porcentagem que a operadora desconta.
- **Tarifa (R$):** o valor fixo por venda. Se não houver, deixe **0,00**.
- **Dias 1º Pag.:** em quantos dias o dinheiro cai.

Repita para **cada bandeira** de débito que a loja aceita: uma linha para cada uma. O botão vermelho com a lixeira, no fim da linha, é para tirar uma linha incluída por engano.

## Cadastre o crédito e salve

Em **Modo Cartão de Crédito**, clique em **+ Configuração Crédito**. Os campos são parecidos com os do débito, com uma diferença: em **Quant. de Parcela**, você diz para quais parcelas vale a taxa. Exemplo: **1 até 1** para o crédito à vista e, em outra linha, **2 até 6** para o parcelado de 2 a 6 vezes.

No crédito há dois campos de dias, um ao lado do outro. O primeiro é o **Dias 1º Pag.**; o segundo aparece sem título no print. Antes de salvar, confirme com o suporte o que colocar no segundo, principalmente se a loja vende parcelado. Deixe **Cobrar taxa por configuração de parcela** como veio e só mude com a orientação do suporte.

Repita para **cada bandeira** de crédito. Confira a lista que você fez no começo e clique em **Salvar**, no fim da página.

## Sincronize os PDVs

Sincronizar é fazer o caixa buscar no ERP o que mudou. Em cada computador de caixa, abra o PDV, clique no menu de **três barras**, no canto de cima, à esquerda, e em **Sincronizar** (atalho **Ctrl + S**).

![Menu de três barras do PDV e a opção Sincronizar circulados em azul](../../imagens/ERP-012/img-088.png){ loading=lazy }

Se a loja recebe direto na maquininha, pergunte ao suporte como atualizar também o aplicativo dela.

Nos primeiros dias, confira no financeiro se a taxa, a data e a conta dos recebimentos batem com o que a operadora depositou.

</div>

!!! warning "A loja recebe direto na maquininha (PDV PRO ou Atendimento PRO)?"
    Nesse caso, é **obrigatório** cadastrar no contrato **cada bandeira** que a loja aceita, no débito e no crédito, e deixar o contrato **Ativo**. Se a maquininha não pedir para aproximar ou inserir o cartão, a primeira coisa a conferir é se a bandeira daquele cartão está no contrato.

!!! tip "Boas práticas"
    - **Um contrato para cada operadora.** Se a loja tem Stone e Cielo, são dois contratos.
    - **Copie as taxas da tabela da operadora**, linha por linha, e peça para outra pessoa conferir.
    - **Revise o contrato quando a operadora mudar as condições** (renovação, promoção, troca de plano).
    - **Compare com o extrato do banco** uma vez por mês, para perceber logo uma taxa diferente.

## Deu algum problema?

??? question "A maquininha não pede para aproximar ou inserir o cartão"
    Abra o contrato e veja se a **bandeira** daquele cartão está cadastrada no modo certo (débito ou crédito) e se o contrato está **Ativo**. Se faltava, inclua, salve e sincronize. Se continuar sem pedir, fale com o suporte e informe a bandeira e o nome do aparelho.

??? question "O valor que caiu no banco é diferente do que está no financeiro"
    Compare a **Taxa** e a **Tarifa** do contrato com a tabela da operadora, para a bandeira e o número de parcelas daquela venda. Se a operadora mudou a taxa, atualize o contrato. Para corrigir lançamentos antigos, fale com o suporte.

??? question "A data do recebimento está errada"
    Confira o **Dias 1º Pag.** da bandeira, a forma de contar (dias úteis ou corridos) e os feriados marcados.

??? question "Não sei qual Provedor escolher"
    Veja o nome da operadora no contrato ou na própria maquininha. Se ele não aparecer na lista, fale com o suporte antes de escolher outro. Se a loja usa TEF, confirme também o provedor com o suporte.

??? question "Minha tela é diferente da que está aqui"
    Você pode estar no ERP 2.0, que tem o menu do lado esquerdo. Veja [Como cadastrar as taxas do cartão](../../financas/taxas-do-cartao.md).

**Relacionados:** [Como cadastrar as taxas do cartão](../../financas/taxas-do-cartao.md) · [Como configurar o TEF e instalar no PDV no ERP Legado](tef-erp1.md) · [Como vincular a maquininha Smart TEF ao PDV](../pdv/vincular-smart-tef.md) · [Como escolher as formas de pagamento de cada aparelho](metodos-de-pagamento-na-pos.md)

<span class="palavras-chave">contrato de cartões contratos de cartões e outros nova configuração erp legado erp 1 versão antiga taxa da maquininha taxas do cartão operadora adquirente provedor stone cielo rede pix conta para crédito agrupamento automático agrupar por bandeira definir como pago baixa automática conciliação bandeira visa mastercard elo débito crédito parcelas tarifa dias úteis dias corridos feriados prazo de recebimento pos pdv pro atendimento pro maquininha não pede cartão sincronizar</span>
