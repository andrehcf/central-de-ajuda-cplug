---
title: Como importar uma planilha de contas a pagar e a receber
description: "Baixe a planilha modelo, preencha com os mesmos nomes dos cadastros do ERP e importe várias contas a pagar ou a receber de uma vez, inclusive as já pagas."
codigo: "FINAN-001"
modulo: Suporte técnico
tela: /dashboard/finance/financial-transaction
atualizado: 2026-12-04
---

# Como importar uma planilha de contas a pagar e a receber

<div class="cplug-meta" markdown>:material-clock-outline: 15 minutos · :material-format-list-numbered: 6 passos · :material-tag-outline: ERP 2.0 e ERP Legado · Financeiro · :material-calendar-check: Atualizado em 04/12/2026</div>

Tem muitas contas para lançar? Em vez de digitar uma por uma, preencha a **planilha modelo** do sistema e envie tudo de uma vez. Cada linha da planilha é um lançamento. Exemplo: a loja está começando a usar a CPlug e tem 80 boletos de fornecedores anotados numa planilha.

## Entenda o conceito

**Lançamento** é uma conta da empresa: o que você tem **a pagar** (aluguel, luz, fornecedor) ou **a receber** (uma encomenda, um cliente que paga depois). Para entender os status e as datas, veja [Como lançar uma conta a pagar ou a receber](../../financas/contas-a-pagar-e-receber.md).

**São duas planilhas, uma para cada tipo de conta:**

| O que você quer lançar | Opção no ERP 2.0 | Planilha |
| --- | --- | --- |
| Contas a pagar | **Importar despesas** | **Planilha Modelo - Contas a Pagar** |
| Contas a receber | **Importar recebimentos** | **Planilha Modelo - Contas a Receber** |

**Dois tipos de coluna.** Algumas colunas são livres: você digita o valor, a data ou o texto. Outras são ligadas aos cadastros do ERP, e o nome precisa ser **idêntico** ao cadastrado:

| Tipo | Colunas |
| --- | --- |
| **Livres** | **Valor Original**, **Descontos/Taxas**, **Juros/Multa**, **Vencimento**, **Data da Competência**, **Data de Pagamento**, **Observações** e **Pago** |
| **Ligadas aos cadastros** | **Conta**, **Método de Pagamento** e **Categoria** |

Idêntico quer dizer com as mesmas letras, os mesmos espaços e os mesmos acentos. Se no ERP está **Despesas Administrativas** e na planilha está "Despesa administrativa", os nomes não batem e a importação pode dar erro.

**Quando usar:** para lançar muitas contas de uma vez, como na mudança de outro sistema. **Quando não usar:**

- para poucas contas: lançar na tela é mais rápido e mostra os erros na hora;
- para contas que se repetem todo mês: use a opção **Recorrente** do lançamento;
- para as parcelas de uma compra lançada no ERP: elas já entram sozinhas nos lançamentos, e importar de novo deixa a conta em dobro.

!!! warning "Antes de começar"
    - **Cada linha enviada pode virar uma conta de verdade no Financeiro.** Não conte com um botão para desfazer a importação inteira: as contas erradas são excluídas uma a uma, ou com a ajuda do suporte.
    - Se a sua conta tem mais de uma loja, confira no alto do menu se a loja escolhida é a certa.
    - Cadastre antes, no ERP, as [contas bancárias](../../financas/conta-bancaria.md), as [formas de pagamento](../../financas/formas-de-pagamento.md) e as [categorias](../../financas/plano-de-contas.md) que vai usar na planilha.
    - **Não exclua, não renomeie e não mude a ordem das colunas** da planilha modelo.
    - Na primeira vez, envie um arquivo com **uma ou duas linhas**, confira o resultado (passo 6) e só depois envie o resto.
    - Cuidado com contas já pagas: uma conta com status **Pago** entra no saldo da conta bancária. Se o saldo do ERP já está certo, fale com o suporte antes de importar contas pagas antigas.
    - Você vai precisar de um programa de planilhas, como o **Excel** ou o **Google Planilhas**.

Nos prints, o **quadrado vermelho** mostra onde você deve clicar ou digitar.

<div class="passos" markdown>

## Abra a importação

No menu do lado esquerdo, clique em **Finanças** e depois em **Lançamentos**. No canto de cima, à direita, clique em **Mais ações** e escolha:

- **Importar despesas**, para contas a pagar;
- **Importar recebimentos**, para contas a receber.

![Menu Lançamentos, botão Mais ações e as opções Importar recebimentos e Importar despesas destacados](../../imagens/FINAN-001/01-mais-acoes.png){ loading=lazy }

## Baixe a planilha modelo

Abre o painel **Importar Planilha**. Confira o nome do modelo: **Planilha Modelo - Contas a Pagar** ou **Planilha Modelo - Contas a Receber**. Se for o modelo errado, clique em **Cancelar** e escolha a outra opção no passo 1.

Clique na **setinha para baixo**, à direita do nome, para baixar o arquivo.

![Painel Importar Planilha com a seta de baixar a Planilha Modelo - Contas a Pagar destacada](../../imagens/FINAN-001/02-planilha-modelo.png){ loading=lazy }

A planilha aceita até **10.000 linhas** ou **5 MB** e precisa ser do tipo **XLSX**, o formato do Excel.

## Preencha as contas

Abra o arquivo baixado e preencha **uma linha por lançamento**. Se o nome de alguma coluna vier um pouco diferente do que está aqui, siga o da planilha. Se houver uma coluna que não está nesta lista e você não souber o que pôr, fale com o suporte antes de enviar.

- **Valor Original:** o valor da conta, antes de descontos e juros.
- **Descontos/Taxas:** o que é descontado do valor, se houver.
- **Juros/Multa:** o que é somado ao valor, se houver.
- **Vencimento:** o dia de pagar ou de receber.
- **Data da Competência:** a data do mês a que a conta pertence. Exemplo: a conta de luz de outubro, que vence em novembro, tem competência em outubro.
- **Observações:** um recado que explique a conta. Exemplo: "Conta de luz de outubro".
- **Conta:** o nome da conta bancária, idêntico ao de **Finanças > Contas bancárias**.
- **Método de Pagamento:** o nome da forma de pagamento, idêntico ao de **Configurações > Formas de pagamento**.
- **Categoria:** o nome da categoria, idêntico ao de **Finanças > Plano de contas**. Em contas a pagar, use categorias de despesa; em contas a receber, de receita.

Use só cadastros **ativos** no ERP. Para não errar, copie o nome da tela do ERP e cole na planilha.

Se a planilha vier com linhas de exemplo, apague essas linhas (sem mexer nos nomes das colunas), para elas não virarem contas.

## Marque as contas já pagas e salve o arquivo

Nas contas que já foram pagas ou recebidas, preencha também:

- **Pago:** digite exatamente **SIM**.
- **Data de Pagamento:** o dia em que o dinheiro saiu ou entrou, mesmo que seja uma data antiga.

Nas contas que ainda não foram pagas, não escreva **SIM** nem a data de pagamento.

Com ou sem contas pagas, salve o arquivo no formato **XLSX**, sem mudar as colunas. No Google Planilhas, use **Arquivo > Fazer download > Microsoft Excel (.xlsx)**.

## Envie a planilha

Volte ao painel **Importar Planilha**, do mesmo tipo do modelo que você preencheu (passo 1). Clique em **Escolha os arquivos** e selecione a planilha, ou arraste o arquivo para essa área.

Antes de continuar, confira:

- a loja, no alto do menu;
- o nome do modelo no painel: **Contas a Pagar** ou **Contas a Receber**;
- o arquivo: é o certo e, na primeira vez, tem só uma ou duas linhas;
- as contas com **SIM** em **Pago**: já foram mesmo pagas ou recebidas.

Se algo estiver errado, clique em **Cancelar**. Se estiver tudo certo, clique **uma vez só** em **Importar**, no canto de baixo, à direita.

![Área Escolha os arquivos e o botão Importar destacados no painel Importar Planilha](../../imagens/FINAN-001/03-enviar.png){ loading=lazy }

Leia as mensagens que aparecerem na tela. Se alguma falar de erro, anote o texto antes de fechar e não envie de novo: primeiro veja, no passo 6, se alguma conta já entrou.

## Confira os lançamentos

Na tela **Lançamentos**, use as abas **A pagar** e **A receber** para ver só o tipo que você importou. Compare com a planilha:

- **Vencimento**, **Valor original** e **Valor final**;
- **Categoria** e **Método pgto.** (a forma de pagamento);
- **Status:** as linhas com **SIM** na coluna **Pago** devem estar como **Pago**.

Nas contas pagas, abra uma delas pelos **três pontos** (⋮) > **Editar** e confira, em **Pagamentos**, se a **Data do pagamento** é a da planilha, e não a de hoje. Confira também se a **Conta** é a conta bancária certa. Depois, saia sem salvar.

- **Se tudo estiver certo:** apague da planilha as linhas que já entraram e importe o resto.
- **Se algo estiver errado:** não importe mais nada e veja **Importei errado. Como desfaço?**, em **Deu algum problema?**.

</div>

!!! note "No ERP Legado"
    Acesse **Financeiro > Contas a Pagar** (ou **Contas a Receber**) > **Importar** e clique no link azul **Modelo de planilha**. Preencha do mesmo jeito, volte a essa tela, envie o arquivo e clique em **Importar**. Se as contas com **Pago** igual a **SIM** não entrarem como pagas, selecione esses lançamentos na lista e faça a baixa depois da importação.

!!! tip "Boas práticas"
    - **Separe em arquivos menores**, por mês ou por tipo de conta. Fica mais fácil conferir e achar um erro.
    - **Copie os nomes do ERP** em vez de digitar. Um espaço a mais no fim do nome já é uma diferença.
    - **Guarde uma cópia da planilha enviada.** Ela é o registro do que foi importado.
    - **Na dúvida sobre categoria e competência, pergunte ao seu contador.**

## Deu algum problema?

??? question "Importei errado. Como desfaço?"
    1. **Pare.** Não envie a planilha de novo.
    2. Abra a planilha enviada e, em **Finanças > Lançamentos**, ache as contas que vieram dela pelo vencimento, pelo valor e pela categoria.
    3. **Se só um dado está errado** (valor, data ou categoria) e a conta não está paga, corrija pelos **três pontos** (⋮) > **Editar**.
    4. **Se são poucas contas e nenhuma está paga**, exclua uma a uma pelos **três pontos** (⋮) > **Excluir**. Antes de confirmar, veja se é mesmo uma conta da planilha, e não uma que já existia.
    5. **Se são muitas contas, ou se alguma está como Pago**, não exclua nada. Fale com o suporte e envie a planilha, o dia e a hora da importação.

??? question "A importação deu erro"
    Confira, nesta ordem:

    1. **Conta**, **Método de Pagamento** e **Categoria** estão idênticos aos cadastros, com os mesmos acentos e sem espaço sobrando no fim.
    2. Nenhuma coluna foi excluída, renomeada ou mudada de lugar.
    3. O arquivo é **XLSX** e tem até 10.000 linhas ou 5 MB.
    4. A planilha é a do tipo certo: despesas com o modelo **Contas a Pagar**, recebimentos com o modelo **Contas a Receber**.

    Antes de tentar de novo, veja em **Lançamentos** se alguma conta já entrou. Se não achar o erro, baixe o modelo outra vez, copie para ele só uma linha que ainda não entrou e envie. Se continuar, fale com o suporte e envie o texto da mensagem.

??? question "A conta já paga entrou em aberto"
    Confira na planilha se a coluna **Pago** tem exatamente **SIM** e se a **Data de Pagamento** está preenchida. Para corrigir no ERP 2.0, abra o lançamento pelos **três pontos** (⋮) > **Editar** e registre o pagamento em **Pagamentos** (veja [Como lançar uma conta a pagar ou a receber](../../financas/contas-a-pagar-e-receber.md)). Se forem muitas contas, fale com o suporte.

??? question "Importei e o saldo da conta bancária ficou errado"
    As contas com status **Pago** entram no saldo da conta bancária. Veja quais contas pagas vieram da planilha e em qual **Conta** elas caíram. Antes de excluir lançamentos, fale com o suporte.

??? question "Posso enviar a mesma planilha de novo para corrigir um erro?"
    Antes, veja na lista de **Lançamentos** quais contas já entraram. Tire essas linhas da planilha e envie só as que faltam, para as contas não ficarem em dobro. Para corrigir uma conta que já entrou, use **Editar** no próprio lançamento.

??? question "Importei despesas no lugar de recebimentos"
    O tipo da conta não muda depois de salvo: é preciso excluir e importar de novo, com o modelo certo. Siga **Importei errado. Como desfaço?**, acima.

**Relacionados:** [Como lançar uma conta a pagar ou a receber](../../financas/contas-a-pagar-e-receber.md) · [Como organizar o plano de contas e os grupos financeiros](../../financas/plano-de-contas.md) · [Como cadastrar uma conta bancária](../../financas/conta-bancaria.md) · [Como cadastrar formas de pagamento](../../financas/formas-de-pagamento.md)

<span class="palavras-chave">importar planilha importar contas importação financeira contas a pagar contas a receber importar despesas importar recebimentos planilha modelo modelo de planilha excel xlsx lançamentos em massa em lote várias contas de uma vez boletos migrar de outro sistema pago sim conta já paga data de pagamento retroativa data antiga baixa conta método de pagamento categoria erro na importação conta em dobro importei errado desfazer importação excluir contas importadas</span>
