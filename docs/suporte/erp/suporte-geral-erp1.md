---
title: Guia geral de suporte do ERP Legado
description: "Coletânea de procedimentos do suporte no ERP Legado (ERP 1): produção, estoque, impressão, balança, integrações (Bling, iFood, Delivery VIP), fiscal, TEF, servidor local e PDV."
codigo: "ERP-012"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Guia geral de suporte do ERP Legado

<div class="cplug-meta" markdown>:material-book-open-variant: Guia · Consulta · :material-tag-outline: ERP Legado · :material-calendar-check: Atualizado em 04/12/2026</div>

**Quando usar:** para consultar rapidamente como resolver os casos mais comuns de atendimento no **ERP Legado** (ERP 1). Cada assunto tem o seu título: use o índice ao lado ou a busca do navegador (**Ctrl + F**).

!!! info "Sobre este guia"
    Material de consulta do suporte, reunido a partir do documento "Suporte Geral". Os caminhos de menu são os do ERP Legado. Nas imagens, os dados de clientes e de pessoas foram cobertos com tarja cinza.

## Produção/Processo Produtivo e Produção Automática. (resumo)

Produção / Processo Produtivo

- **Ideal para:** Produtos que exigem um preparo prévio antes da venda e podem ser estocados.
- **Exemplos:** Molhos, massas, recheios, bolos.
- **Como funciona:**
    - O usuário define a receita (ingredientes) do produto final.
    - É **necessário registrar manualmente a produção** no sistema.
    - Ao registrar, o sistema dá baixa no estoque dos insumos e adiciona a quantidade produzida ao estoque do produto final.
- **Ponto-chave:** Se a produção não for registrada, o estoque dos insumos não é debitado e o produto final fica sem estoque, resultando em saldo negativo ao ser vendido.

Produção Automática

- **Ideal para:** Produtos montados "na hora" do pedido, cuja demanda diária é imprevisível.
- **Exemplos:** Sanduíches, drinks, marmitas.
- **Como funciona:**
    - O usuário define a receita (ingredientes) do produto.
    - **Não é necessário registrar a produção** previamente.
    - A baixa dos insumos ocorre de forma automática no momento exato da venda do produto final.
- **Ponto-chave:** O estoque do produto final é sempre mantido como zero. No momento da venda, o sistema simula uma entrada e uma saída imediata do produto final para poder dar baixa nos insumos correspondentes.

Principal Diferença

A diferença fundamental é o **momento em que a baixa dos insumos ocorre**:

- **Processo Produtivo:** Requer um registro **manual de produção** antes da venda para atualizar os estoques.
- **Produção Automática:** A baixa dos insumos é **automática e instantânea**, acionada pela venda.

Requisito Comum

Para ambos os modelos funcionarem corretamente e gerarem relatórios de custos de venda precisos, é essencial que todos os **insumos/componentes tenham estoque positivo e um custo de entrada registrado**.  
  
  
  
  
## Gestão de Produção e Estoque (completo)

## Entendendo os Modelos de Produção

### Processo Produtivo vs. Produção Automática

**Um guia para gerenciar o estoque de forma eficiente.**

## Dois Modelos, Um Objetivo

Gerenciar produtos que são criados a partir de outros ingredientes (insumos) exige um controle preciso.

Vamos explorar dois métodos distintos para dar baixa em insumos e controlar o estoque de produtos finais:

- **Produção / Processo Produtivo:** Para itens preparados com antecedência.
- **Produção Automática:** Para itens montados na hora.

## Produção / Processo Produtivo

**Ideal para:** Produtos que passam por um preparo prévio e podem ser estocados antes da venda.

**Exemplos Clássicos:**

- Molhos caseiros
- Massas frescas
- Recheios para salgados
- Bolos e tortas

**Fluxo:** O controle é feito em **duas etapas manuais**.

## O Fluxo do Processo Produtivo

**1. Definição da Receita:**

- Você cadastra os ingredientes e as quantidades necessárias para criar o produto final.

**2. Registro da Produção (Etapa Crucial):**

- Você informa ao sistema: "Produzi 10 unidades de bolo de chocolate hoje."
- **Ação do Sistema:**
    - **Dá baixa** no estoque dos insumos (farinha, ovos, chocolate).
    - **Dá entrada** no estoque do produto final (10 bolos de chocolate).
**Atenção:** Sem registrar a produção, seu estoque fica incorreto, podendo negativar o produto final na venda.

## Produção Automática

**Ideal para:** Produtos montados "na hora" do pedido, com demanda imprevisível.

**Exemplos do Dia a Dia:**

- Sanduíches e hambúrgueres
- Drinks e coquetéis
- Marmitas personalizadas
- Açaí montado na hora

**Fluxo:** A mágica acontece **no momento da venda**.

## O Fluxo da Produção Automática

**1. Definição da Receita:**

- Assim como no outro modelo, você cadastra os componentes do produto (pão, carne, queijo, etc.).

**2. A Venda Ativa o Processo:**

- Cliente pede: "Um X-Salada". Você registra a venda.
- **Ação Automática do Sistema:**
    - Simula a "entrada e saída" do X-Salada (o estoque dele continua zero).
    - **Dá baixa instantânea** no estoque dos insumos (1 pão, 1 hambúrguer, 1 fatia de queijo).
**Vantagem:** Não há necessidade de prever a produção. O estoque dos insumos é atualizado em tempo real com as vendas.

## Diferenças Fundamentais

| **Característica** | **Produção / Processo Produtivo** | **Produção Automática** |
| --- | --- | --- |
| **Quando agir?** | **Antes** da venda | **No momento** da venda |
| **Ação Necessária** | Registrar produção **manualmente** | Nenhuma (é **automático** com a venda) |
| **Estoque do Produto Final** | **Positivo** (após registro da produção) | Sempre **zerado** |
| **Ideal Para** | Itens de prateleira/preparados | Itens montados na hora |

## A Base Para Tudo Funcionar

Não importa o modelo escolhido, uma regra é fundamental:

**Todos os insumos e componentes devem ter:**

- **Estoque Positivo:** Não se pode usar o que não existe.
- **Custo de Entrada Registrado:** Essencial para que o sistema calcule o custo dos produtos vendidos e gere relatórios financeiros precisos.

Sem isso, o controle de custos e a gestão de inventário ficam comprometidos.

## Qual Modelo Escolher?

- **Use o Processo Produtivo** se você tem um processo de fabricação claro, produz em lotes e precisa estocar o produto final antes de vender.
- **Use a Produção Automática** se seu negócio é dinâmico, com produtos montados sob demanda diretamente para o cliente.

**Escolher o modelo certo simplifica sua operação, garante a precisão do estoque e fornece dados de custo confiáveis.**

## 🎯 O que é o fator de conversão?

É a ponte entre como você compra e como você vende. Ele transforma a unidade de compra (ex: caixa, peça, pacote) na unidade de venda (ex: unidade, quilo, litro).

📦 Exemplo simples: caixas e unidades

- Você compra caixas com 12 unidades cada.

- No sistema, o fator de conversão será 12.

- Se der entrada de 10 caixas, o sistema automaticamente converte para 120 unidades (10 × 12).

⚖️ Exemplo com peso: peças e quilos

- A nota fiscal informa 2 peças de um produto que, juntas, pesam 12 kg.

- Para saber o fator de conversão, você faz:

12 kg ÷ 2 peças = 6

- Ou seja, cada peça pesa 6 kg → fator de conversão = 6

🛠️ Onde configurar no sistema?

- Cadastro do produto

- Caminho: Estoque > Produtos > Cadastro do produto > Informar fornecedores e fator de conversão

- Entrada da nota fiscal

- Caminho: Estoque > NFe de entrada > Importar dados da NFe > Ajustar fator de conversão por item

📌 Atenção à unidade de medida!

O fator de conversão só funciona corretamente se a unidade de medida estiver corretamente cadastrada no produto.

Exemplo: se você quer que o sistema trabalhe com litros, o produto precisa estar com a unidade "litro" no cadastro. Só informar o fator de conversão não muda a unidade.

💡 Resumo:

O fator de conversão é como um tradutor entre o que chega e o que sai. Ele garante que o estoque fale a mesma língua da sua venda!

## Valor de custo e valor de venda

A diferença entre valor de custo e valor de venda é essencial para entender a formação de preços e a lucratividade de um produto.

💰 Valor de Custo

- É o total gasto para adquirir, produzir ou preparar o item para venda.

- Inclui: preço de compra, impostos, frete, embalagem, mão de obra, e outros custos operacionais.

- Exemplo: Se você compra um produto por R$100 e paga R$20 de frete e R$10 de impostos, o valor de custo é R$130.

🛒 Valor de Venda

- É o preço pelo qual o item é oferecido ao cliente.

- Deve cobrir o valor de custo e gerar lucro.

- Exemplo: Se você vende o item por R$180, o lucro bruto é R$50 (R$180 - R$130).

📊 Diferença entre os dois

- A diferença entre o valor de venda e o valor de custo é chamada de margem de lucro.

- Essa margem pode ser expressa em valor absoluto ou percentual, e é fundamental para a saúde financeira do negócio.

## 💸 Como atualizar o preço de custo dos produtos

🧭 Passo a passo no sistema

- Acesse:

Estoque > Estoque

Escolha o estoque onde deseja atualizar os custos.

- Crie um novo inventário:

Clique em Inventários > Novo Inventário

Dê um nome ao inventário (ex: “Ajuste de custo setembro”).

- Adicione os produtos:

- Clique em Produtos > Adicionar produtos

- Use o botão Pesquisar para buscar todos os itens cadastrados

- Se quiser incluir todos os produtos:

- Vá até o canto inferior esquerdo da tela

- Altere o campo “Mostrar” para exibir todos

- Marque a flag ao lado de “Código” para selecionar todos

- Atualize a quantidade:

Para que o sistema aceite o novo custo, é necessário alterar a quantidade de estoque de pelo menos 1 unidade.

- Exemplo: Se o item tem 20 unidades, informe 21. Sem essa mudança, o custo não será atualizado.

- Informe o custo unitário:

- Preencha o campo com o novo valor de custo.

- ⚠️ Atenção: Se deixar em branco, o sistema vai registrar custo zerado para o item!

- Deseja substituir o custo anterior?

- Marque a flag ao lado do campo “Custo Unitário” para que o novo valor substitua o anterior.

🧠 Importante lembrar:

- Para que o sistema aceite essa atualização via inventário, o produto precisa estar com “Controle de Estoque: SIM” marcado no cadastro:

Estoque > Produtos > Cadastro do produto

## Forçar fechamento de caixa pelo ERP (Gerência)

Procedimento abaixo indicado apenas em caso de troca de servidor/formatação de computador onde não foi possível fechar o caixa antes do processo

**Ir em ponto de Venda > Gerência**

![](../../imagens/ERP-012/img-001.png)

Excluir o período de início no campo de busca e clicar em filtrar:

![](../../imagens/ERP-012/img-002.jpg)

Após a pesquisa, serão mostrados todos as aberturas e fechamentos de caixa, pressionando a tecla CTRL + F, abrirá o campo para a pesquisa de texto na página, basta pesquisar por aberto e no caixa localizado como aberto, basta clicar nele

![](../../imagens/ERP-012/img-003.jpg)

Após clicar sobre o caixa em aberto, precisa pressionar a tecla F12, abrirá uma nova tela. Precisa ir na aba “console” nesta tela e digitar o comando **showBtnPosForceClosure()** e apertar enter, apos realizado, será mostrado o botão para forçar o fechamento de caixa

![](../../imagens/ERP-012/img-004.jpg)

**O processo precisa ser repetido enquanto houver caixa aberto.**

## Exportar Logs no MongoDB

- Abrir o cmd como administrador.

Executar o comando:  
  
 cd "C:\Program Files\MongoDB\Server\3.2\bin"

- Executar o comando para o log desejado, por exemplo:  
  
 mongoexport --db cplug_offline --collection printLogs --out printLogs.json
- Lista de arquivos para exportar:

mongoexport --db cplug_offline --collection appSession --out appSession.json

mongoexport --db cplug_offline --collection invoiceSettings --out invoiceSettings.json

mongoexport --db cplug_offline --collection jobs --out jobs.json

mongoexport --db cplug_offline --collection logs --out logs.json

mongoexport --db cplug_offline --collection numbers --out numbers.json

mongoexport --db cplug_offline --collection pointOfSales --out pointOfSales.json

mongoexport --db cplug_offline --collection printLogs --out printLogs.json

mongoexport --db cplug_offline --collection printPoints --out printPoints.json

mongoexport --db cplug_offline --collection products --out products.json

mongoexport --db cplug_offline --collection sales --out sales.json

mongoexport --db cplug_offline --collection users --out users.json

mongoexport --db cplug_offline --collection priceLists --out priceLists.json

mongoexport --db cplug_offline --collection customers --out customers.json

mongoexport --db cplug_offline --collection customerServices --out customerServices.json

🔎 **Observação: Arquivos serão gerados em:**

C:\Program Files\MongoDB\Server\3.2\bin

## Logs do CPServer

- Local: C:\Program Files (x86)\CPServer\logs
- Sempre verificar a data de modificação e coletar o arquivo mais recente.

## Como compartilhar impressora USB entre computadores

🖨️ Compartilhando a impressora: conectando tudo com estilo!

Quer que todos os PDVs da loja imprimam usando a mesma impressora? É como montar uma rede de comunicação entre eles — e aqui está o passo a passo para fazer isso acontecer:

🔌 1. Descubra o IP do computador com a impressora

No computador onde a impressora está conectada via USB, verifique o IP da máquina. Esse será o “endereço” que os outros PDVs vão usar para encontrá-la.

⚙️ 2. Localize a impressora no sistema

Acesse o sistema e vá até:

Engrenagem > Configurações do PDV > Ponto de Impressão

Ali você verá a impressora que será compartilhada.

🖥️ 3. Identifique o nome do servidor CPrint

Na impressora que deseja compartilhar, verifique qual é o nome do servidor CPrint. Esse nome ajuda o sistema a saber quem está “oferecendo” a impressora.

🌐 4. Configure o servidor CPrint

Agora vá até o servidor CPrint e insira o IP do computador que está com a impressora conectada via USB.

Isso cria a “ponte” entre os PDVs e a impressora.

🔄 5. Sincronize os PDVs

Finalize sincronizando os PDVs do local para que a alteração seja aplicada e todos reconheçam a impressora compartilhada.

📌 Resumo:

Você está criando uma rede de impressão onde a impressora é o “anfitrião” e os PDVs são os “convidados”. Com o IP certo e a sincronização feita, todos se comunicam perfeitamente!

**Como descobrir o IP da impressora**   
  
Desliga a impressora e com ela desligada, pressiona o botão de avanço do papel (geralmente é o botão FEED). Com o botão pressionado, liga a impressora novamente. Vai sair um papel dela que me mostra o IP dela (aplicável para qualquer impressora em rede)

## Guia básico sobre ponto de impressão

Para realizar a criação de um ponto de impressão novo pelo ERP, caso o cliente ainda não possua, primeiramente é preciso criar um servidor cprint.

**obs: no servidor cprint, não é necessariamente com o ip do computador servidor/principal do cliente, o cprint seria o que faz a comunicação da impressora com o sistema.**

![](../../imagens/ERP-012/img-005.png)

**1- Cprint**

● impressora USB usada em somente 1 computador, o servidor cprint precisa ser apontado ao ip da rede local 127.0.0.1

**● impressora de rede, tambem precisa ser com um servidor cprint local, mesmo que ela seja usada por outros dispositivos**

![](../../imagens/ERP-012/img-006.png)

![](../../imagens/ERP-012/img-007.png)

● caso a impressora via USB seja utilizada por outros dispositivos, no ip do servidor Cprint, precisa ser informado o **IP do computador que possui a impressora conectada**

![](../../imagens/ERP-012/img-008.png)

![](../../imagens/ERP-012/img-009.png)

**2- Ponto de impressão**

**2.1- Impressora térmica**

● no tipo de porta ou IP, é preciso indicar as informações para a conexão com a impressora, caso seja **impressora via USB**, é preciso indicar o \\127.0.0\ ou \\localhost\ + o nome do compartilhamento da impressora, que por padrão, deixamos como “localhost”

![](../../imagens/ERP-012/img-010.png)

![](../../imagens/ERP-012/img-011.png)

● para impressora via **rede**, é preciso informar somente o ip da impressora

![](../../imagens/ERP-012/img-012.png)

![](../../imagens/ERP-012/img-013.png)

● para impressora de rede conectada ao **totem (mini cpu)** é preciso informar na porta/ip, somente a descrição **USB**, para impressora de rede, seguir orientação acima

![](../../imagens/ERP-012/img-014.png)

● para etiquetadora, na porta/ip, é preciso colocar 127.0.0.1, sendo possível até o momento somente a utilização de etiquetadora via USB

● em Nome/Descrição e Impressora, é preciso informar o mesmo nome do dispositivo configurado no windows OBS: o nome de compartilhamento no windows precisa ser o mesmo

![](../../imagens/ERP-012/img-015.png)

![](../../imagens/ERP-012/img-016.png)

● para balança, é preciso informar a porta COM em que a balança está conectada

![](../../imagens/ERP-012/img-017.png)

**3- definindo ponto de impressão**

● para o ponto de impressão de parcial da mesa/comanda, é preciso definir o ponto de impressão de atendimento, dentro das configurações do PDV, no ERP, este ponto será o mesmo para toda a conta

![](../../imagens/ERP-012/img-018.png)

● para definir onde será impresso as notas, relatório gerencial, cupom de troca, sangrias/reforços, fichas de consumos, é preciso indicar dentro do ponto de venda, indo em

“ponto de venda > cadastro”, ou pelo PDV vindulando a impressora ao PDV (impressora vinculada, indicada pela faixa cinza)

![](../../imagens/ERP-012/img-019.png)

● para a impressão de pedidos/comandas de produção, é preciso definir o ponto de impressão dentro dos produtos **obs: esta configuração só se aplicará a pedidos realizados apos a configuração e sincronização do PDV**

### Redirecionamento de Impressão

Este documento explica a funcionalidade de "Redirecionamento de Impressão", que permite criar configurações de impressão específicas para atender a diversas necessidades dos clientes.

#### O que é o Redirecionamento de Impressão?

É uma função utilizada para gerenciar como e onde as impressões são enviadas, permitindo direcionar documentos específicos para impressoras diferentes ou até mesmo impedir que certas impressões ocorram. A configuração baseia-se na criação de um ponto de impressão "FAKE" (falso), que atua como um intermediário para redirecionar as tarefas de impressão.

**Exemplos de uso:**

- Fazer com que cada terminal de venda imprima a via da comanda ou do fechamento de mesa em impressoras distintas.
- Impedir que um terminal específico realize a impressão de pedidos.
- Permitir que apenas os pedidos feitos por dispositivos móveis (MOBILE) sejam impressos, bloqueando a impressão de pedidos originados no Ponto de Venda (PDV).

#### Como Configurar um Ponto de Impressão FAKE

Para criar o ponto de impressão falso, siga os passos abaixo:

- **Nome/Descrição:** Defina um nome claro, como "Fake".
- **Servidor CPrint:** Selecione "local".
- **Porta ou IP da Impressora:** Insira o endereço de loopback "127.0.0.1".
- **Porta da Impressora de Rede:** Utilize a porta padrão "9100".
- **Tipo de Comunicação:** Escolha "Acesso Direto".
- **Fabricante e Modelo:** Selecione "EPSON" e "Não se aplica", respectivamente.

#### Cenários de Uso e Configurações Práticas

A seguir, são apresentados dois cenários comuns e o passo a passo para configurá-los.

**Cenário 1: "Desejo que as vendas de balcão não imprimam na impressora de pedidos"**

Esta configuração impede que vendas realizadas em um determinado terminal gerem uma via na impressora de produção (pedidos).

- Acesse as configurações de redirecionamento.
- Em **"REDIRECIONAMENTOS ATIVOS"**, configure:
    - **Origem:** Selecione a impressora de produção (ex: "bebidas").
    - **Destino:** Selecione o ponto de impressão "fake" que você criou.
- Clique em **"Redirecionar"** para ativar a regra.

**Atenção:** Aplicar essa configuração fará com que qualquer pedido ou venda feito nesse terminal não seja impresso na impressora de produção selecionada.

**Cenário 2: "Desejo que cada Terminal imprima a parcial da mesa em sua respectiva impressora"**

Esta configuração garante que a impressão da conta parcial de uma mesa seja enviada para a impressora do terminal que a solicitou.

- Acesse as configurações do terminal.
- Na seção  
 **"Impressão dos Pedidos"**, em **"Ponto de Impressão"**, selecione o ponto "fake".
- Em **"CONFIGURAÇÃO DE REDIRECIONAMENTO DE IMPRESSÃO"**, crie a seguinte regra:
    - **Origem:** Selecione o ponto de impressão "fake".
    - **Destino:** Selecione a impressora designada para as parciais (ex: "Parcial").
- Clique em **"Redirecionar"**.
- **Repita** essa mesma configuração para todos os outros terminais que precisarão dessa funcionalidade.

### Erro localhost (0x0000079)

Com o erro "Não foi possível concluir operação (erro)"

1 - abra o prompt de comando em modo administrador no servidor de impressão

2 - execute o comando:

reg add HKLM\SYSTEM\CurrentControlSet\Control\Print /v DnsOnWire /t REG_DWORD /d 1

3 - reinicie o serviço de spooler de impressão (net stop spooler e net start spooler)

![](../../imagens/ERP-012/img-021.png)

gpedit.msc - habilita a config marcada.

### Resumo Detalhado: Importação de Carga para Balança MGV 6 e 7

Este documento descreve o procedimento para importar o arquivo de produtos para as balanças do tipo MGV.

#### Considerações Iniciais Importantes

Antes de iniciar o processo, é fundamental observar os seguintes pontos:

- A importação do arquivo de carga para a balança só é realizada se o cliente já possuir o software MGV instalado e devidamente configurado em sua máquina para receber os arquivos.
- A instalação ou qualquer tipo de configuração no software MGV não é de responsabilidade do suporte, sendo essa uma tarefa da fabricante da balança (como Toledo, Elgin, etc.).

#### Passo 1: Gerar o Arquivo de Produtos (.TXT)

O primeiro passo consiste em gerar o arquivo de texto (.TXT) a partir da aba de produtos do sistema. Para isso, siga estas etapas:

- Acesse a seção de produtos.
- Clique na opção "GERAR ARQUIVO PARA BALANÇA".
- Na janela que se abre, configure as seguintes opções:
    - **Gerar códigos de barras:** Marque esta opção se desejar que o sistema crie um código de barras no padrão de balança para cada produto com a unidade de medida selecionada. Recomenda-se usar essa função apenas na primeira importação.
    - **Tipo de balança:** Selecione a opção "Todelo Prix".
    - **Unidade de Medida:** Escolha "Kilograma (Kg)".
- Após a configuração, clique em "Exportar" para gerar e baixar o arquivo.

#### Passo 2: Preparar o Arquivo para Importação

Com o arquivo .TXT gerado e baixado, é necessário prepará-lo para a importação:

- Crie uma pasta local no computador com o nome "BALANÇA".
- Mova o arquivo .TXT baixado para dentro dessa pasta.
- **Atenção:** O MGV exige que o arquivo tenha a nomenclatura exata "ITENSMGV". Renomeie o arquivo, se necessário, removendo quaisquer números ou caracteres adicionais que possam ter sido adicionados durante o download.

#### Passo 3: Importar e Carregar os Dados no MGV

Com o arquivo devidamente nomeado e na pasta correta, abra o software MGV e execute os seguintes procedimentos:

- **Importação:** Inicie o processo de importação do arquivo dentro do MGV.
- **Carga:** Após a importação, é **essencial** realizar a "carga" dos dados. A simples importação do arquivo não atualiza os produtos na balança; a etapa de carga é que envia as atualizações para o equipamento.

#### Solução de Erros Comuns na Importação

É comum que ocorram erros durante a importação do arquivo TXT no MGV.

- **Identificando o Erro:** Ao ocorrer um erro, o MGV exibirá uma mensagem de confirmação perguntando se você deseja visualizar o log de erros. Clicar em "Sim" mostrará qual informação está incorreta no arquivo ou qual dado o MGV esperava receber, mas não foi encontrado.
- **Erros Frequentes e Soluções:**
    - **Data de Validade:** O sistema não gera data de validade no arquivo. Se o MGV estiver configurado para exigir essa informação, um erro será apresentado. A orientação é que o cliente entre em contato com a fabricante da balança para remover a obrigatoriedade deste dado.
    - **Cadastro de Itens:** Outros erros comuns estão relacionados ao cadastro dos produtos, como o uso de letras ou códigos SKU muito extensos. Nesses casos, é preciso corrigir o cadastro dos itens que apresentaram problema, gerar um NOVO arquivo .TXT (seguindo o Passo 1) e tentar a importação novamente.
#### Finalização do Processo

Uma vez que o arquivo seja importado com sucesso, uma mensagem de confirmação será exibida. Após o sucesso da importação, o último passo é clicar no botão "CARGA" para efetivamente realizar a atualização dos produtos na balança.

## Integracao PDV + AppPontePDV

![](../../imagens/ERP-012/img-022.png)

No disco local C:\ no servidor, temos que criar a pasta chamada:  
catracaAppPonte.

Feito isso, o PDV ira criar os arquivos XMLs que irão se conversar com o aplicativo AppPontePDV.

Lembre-se de orientar que o técnico da AppPontePDV aponte o programa de configuração da catraca para consulta nessa pasta.

## Dados necessários para integração (iFood, Rappi, Anota AI)

- CNPJ da loja
- Nome do responsável
- Telefone
- E-mail
- Tipo de Integração: Rappi ( ) iFood ( ) Anota AI ( )
- Em qual PDV serão recebidos os pedidos (quando cliente OGGI – 1 ou 2)?
- Nome da loja na plataforma
- ID da loja na plataforma

## Guia de Instalação | Tray PDV | Vindi & Tray POS

Informação: Este artigo detalha o processo de instalação e configuração do aplicativo Tray PDV.

O artigo fornece um passo a passo para vincular o aplicativo Tray PDV e iniciar as vendas,

garantindo uma transação segura e eficiente.

Requisitos:

✔ Ter a máquina da Vindi com os aplicativos Tray POS e Tray PDV.

✔ É necessário ter um aplicativo do tipo PDV Android criado em seu ERP.

✔ Os caixas e usuários devem estar previamente criados no sistema de retaguarda para a

abertura do caixa.

Importante: No PDV Android não é obrigatório ter um contrato de Cartões. É uma configuração

opcional e segue o mesmo padrão de quando cadastramos o Contrato de Cartões para Smart

TEF. O caminho é ERP > Financeiro > Contratos de Cartões > Nova Configuração.

Passo 1: No seu ERP, vá até Ponto de Venda > Aplicativos

![](../../imagens/ERP-012/img-023.png)

Passo 2: Identifique o aplicativo PDV Android que irá utilizar e clique no ícone indicado para

gerar um PIN e código de login. Esse PIN e código de login serão gerados para fazer o seu login

no aplicativo Tray PDV na sua máquina Vindi no passo seguinte.

Importante: Caso o seu aplicativo PDV Android não esteja listado entre os seus aplicativos,

clique em + Cadastrar novo aplicativo > Novo PDV Android, preencha com o NOME e salve.

![](../../imagens/ERP-012/img-024.png)

Passo 3: Abra o aplicativo Tray PDV e preencha com o código de login e PIN.

Passo 4: Selecione o caixa e faça a abertura.

Passo 5: Por fim, realize uma venda teste.

## O que fazer para ativar o Aplicativo de Pagamentos caso ele não esteja ativado ou precise ser reconfigurado?

O primeiro passo é ativar o aplicativo de pagamentos para garantir que as transações possam

ser processadas.

Passo 1: Abra o aplicativo Tray POS na máquina.

Passo 2: Clique no ícone de três traços no canto superior esquerdo e em seguida, vá em

Configurações > Ativação da Aditum.

Passo 3: Insira o código de ativação fornecido.

Passo 4: Clique em Salvar. O sistema exibirá a mensagem de sucesso.

Passo 5: Para testar se a ativação funcionou, clique novamente no ícone de três traços no canto

superior esquerdo e depois em Receber valor, digite um valor e tente finalizar a transação. Se

tudo estiver correto, o dispositivo já está configurado para pagamentos.

### Como realizar transações com o Smart TEF?

Com a configuração concluída, você pode realizar uma venda e processar o pagamento com o

Smart TEF.

Passo 1: No PDV, adicione um produto à venda.

Passo 2: Na tela de pagamento, selecione o método Cartão de Crédito ou Cartão de Débito.

Passo 3: Clique em Receber valor total. A transação será direcionada para a máquina da Vindi.

Passo 4: No dispositivo, a tela mostrará o valor da transação e a instrução Aproxime, insira ou

passe cartão.

Passo 5: Após o pagamento ser aprovado, o PDV exibirá a mensagem: Venda finalizada com

sucesso!

## 🍔 Integração iFood + Entrega Fácil

Imagine que o PDV é um maestro e o entregador do iFood é o músico. Para que a sinfonia da entrega toque sem erros, eles precisam estar na mesma partitura — e essa partitura é o método de pagamento!

🎯 Regras de Ouro para a Integração Funcionar

✅ Use métodos de pagamento padrão do ERP

Esses métodos já têm um “par” reconhecido pelo iFood. Quando usados, o sistema entende direitinho e envia o pedido ao entregador sem confusão.

🚫 Evite métodos criados manualmente

Exemplos como “Cartão - Outros” não têm correspondência no iFood. Resultado? O PDV não consegue “chamar” o entregador corretamente — e a integração falha.

🔄 Como garantir que tudo funcione?

- Ao finalizar a venda no PDV, escolha um método de pagamento oficial e homologado.

- Isso garante que o pedido seja transmitido corretamente ao iFood e que o entregador receba todas as informações sem ruído.

💡 Dica Final

Se o pedido não estiver indo para o entregador, revise o método de pagamento usado. Um simples ajuste pode salvar a entrega!

## BLING

-Integração bling é somente de produtos, serviços não integram

-código de barras da bling é somente para atributos, produtos pai ficam sem código de barras

-nome e usuario na cplug, ficará a mesma info que possui no nome do usuário na Bling  
-imagens de produtos na bling, não vem para a Cplug

### Integração sem autenticação

![](../../imagens/ERP-012/img-025.png)

excluir integração e ativar novamente

### Produtos não sincronizados ou excluídos

alterar qualquer coisa no nome dele na bling e sincronizar novamente

### Código de barras da Bling não sincronizou para a CPlug

validar se o cód de barras na bling está no campo SKU e opção abaixo está marcada

![](../../imagens/ERP-012/img-026.png)

### Erro de pedido de venda nos logs

![](../../imagens/ERP-012/img-027.png)

  

![](../../imagens/ERP-012/img-028.png)

![](../../imagens/ERP-012/img-029.png)

![](../../imagens/ERP-012/img-030.png)

### Produto não encontrado, id inválido

![](../../imagens/ERP-012/img-031.png)

produto criado na cplug, não possui na bling

### A data para a geração das parcelas é inválida (DataSaida)

![](../../imagens/ERP-012/img-032.png)

configurar na bling em engrenagem > todas as configurações > vendas >vendas

a data para geração da parcela da venda precisa ficar na data da venda

![](../../imagens/ERP-012/img-033.png)

### Não foi encontrado o contato com o id informado

![](../../imagens/ERP-012/img-034.png)

![](../../imagens/ERP-012/img-035.png)

vinculando a outro cliente, ou consumidor final a venda subiu, porem não entendi o motivo do erro

### Contato da venda é obrigatório

![](../../imagens/ERP-012/img-036.png)

verificar se os vendedores que possui na cplug são os mesmos da Bling (incluir * nos vendedores da bling e sincronizar)  
  
vendedores que não mostrar com *, não possui na bling, se utilizados para a venda, dará erro para subir a venda para a bling.

![](../../imagens/ERP-012/img-037.png)

### Fluxos resolutivos - Bling

🧩 Falha na Sincronização de Vendas do PDV ConnectPlug com Bling

(Fluxo resolutivo validado em 10/06/25)

Problema:

Foi identificado um caso em que as vendas realizadas pelo PDV não estavam sendo sincronizadas corretamente com o sistema Bling.

Causa:

Após análise, verificou-se que a configuração “Editar número do pedido de venda” dentro da Bling estava habilitada, o que impedia a correta atualização das vendas.

Solução:

Para resolver esse problema, recomenda-se desabilitar a opção “Editar número do pedido de venda” na Bling. O caminho para essa configuração é:

Configurações > Vendas > Editar número do pedido de venda

https://manual.cplug.com.br/link/807#bkmrk-deve-se-garantir-que

Deve-se garantir que esta opção esteja desabilitada para que as vendas do PDV sejam corretamente registradas e sincronizadas no sistema.  
  
Causa:  
As vendas feitas na Cplug fizeram integração na Bling porem não foi descontado estoque. O que fazer?  
  
Solução:  
Dentro do site administrativo da Bling, você irá no icone de “engrenagem” e procurar por “Gerenciador de transições”  

![](../../imagens/ERP-012/img-038.png)

Dentro do “Gerenciador de transições” você irá selecionar o Estado de origem: Em aberto e marcar na situação “Atendido” Lançar estoque e lançar Contas para contabilizar o estoque corretamente  

![](../../imagens/ERP-012/img-039.png)

![](../../imagens/ERP-012/img-040.png)

Agora, para retornar o estoque quando a venda for cancelada, ainda na mesma pagina de Estado de origem você irá em “Cancelado” e “Estornar Estoque” e “Estornar contas”

![](../../imagens/ERP-012/img-041.png)

**Qual o principal benefício da integração Bling + Cplug?**  
O principal benefício é centralizar a gestão do negócio. A Bling atua como um hub para marketplaces e as vendas da loja física (PDV Cplug) são enviadas para a Bling. Isso permite unificar a gestão de estoque, financeiro e vendas em uma única plataforma.  
  
**2.** **O estoque é gerenciado na Bling ou na Cplug?**  
O estoque é controlado exclusivamente na Bling. O PDV Cplug registra a venda, e essa informação é enviada para a Bling para dar baixa no estoque e registrar a transação.  
  
**3.** **O que acontece com os clientes que já estavam cadastrados na Bling?**  
Clientes cadastrados na Bling não são sincronizados para a Cplug. Essa sincronização é desnecessária considerando que a Bling recebe informações de diversos marketplaces e a base de clientes de todos eles podem saturar o sistema com informações desnecessárias. Essa solução evita erros na sincronização e otimiza o funcionamento da ferramenta. Apesar disso, se um cliente for cadastrado na Cplug e o CPF/CNPJ for igual ao da Bling, o cadastro na Bling será vinculado a ele.  
  
**4.** **Quais são os requisitos para realizar a integração Bling + Cplug?**

- Ter uma conta na Bling e na CPlug.
- É ideal que o cliente já tenha cadastrado seus produtos na Bling.
- **Para estoque em grade:** É obrigatório contratar o módulo de Estoque em Grade na CPlug.
- Não é necessário contratar um plano adicional na CPlug ou o módulo de API para usar a integração.

**5.** **Como o fluxo de dados funciona na integração? O PDV Cplug envia pedidos para a Bling?**  
Sim. Após a integração, as vendas registradas no PDV Cplug sobem para o ERP Cplug e, em seguida, são enviadas para a Bling.  
  
**6.** **O que exatamente é integrado? Produtos, clientes e vendas?**

Na nova API são integrados:

- Vendedores
- Vendas (que inclui os produtos)
- Métodos de pagamento
- Clientes

**7.** **Quando a venda é registrada na Cplug, ela aparece no Bling? A NFC-e ou CF-e fica visível na Bling?**  
Sim, a venda registrada na Cplug é integrada ao Bling. No entanto, o envio da NFC-e ou CF-e da Cplug para a Bling ainda não é possível.  
  
**8.** **Onde reimprimir os CF-es, já que não aparecem na Bling?**

A via do cliente após a venda é possivel pelo PDV CPlug. Acessando as últimas vendas e reimprimindo a nota. Caso não tenha acesso ao PDV, também é possível via ERP enviar a nota para o email do cliente.  
  
**9.** **Questões de tributação: algo é configurado na Bling ou tudo na Cplug?**

As informações de NCM, Origem e CEST deverão ser devidamente configuradas em cada produto. A vinculação das informações fiscais de cada produto pode ser manual (preenchimento individual de cada produto) ou em lote. Também é possível configurar padrões de CFOP, ICMS, IPI,  PIS e COFINS, facilitando o cadastro fiscal de produtos.  
  
**10.** **Como funciona o cancelamento de vendas e devoluções de pedidos?**

Cancelamentos são passados automaticamente para a Bling. As devoluções ainda não são sincronizadas dentro da integração e devem ser cadastradas na Bling manualmente.  
  
**11.** **Porque meus relatórios gerados na Cplug e na Bling não estão batendo?**

A Bling recebe informações de diversos marketplaces, essas informações não são passadas para a Cplug, fazendo com que haja divergência nos resultados dos relatórios.  
  
**12.** **Como é feita a integração nas telas? O PDV da Cplug envia pedidos para o Bling?**

O PDV (ou totem de autoatendimento) envia o pedido para o ERP e o ERP envia pedido para a Bling.

## Painel Delivery VIP

MENU -> DeliveryStore

![](../../imagens/ERP-012/img-042.png)

No canto superior direito, no botão azul “Autorizar Aplicativo:

![](../../imagens/ERP-012/img-043.png)

Informe o token da CPlug (o suporte fornece o token).

Feito isso, será criado o APP CPlug, conforme imagem acima. Cliente nele:

![](../../imagens/ERP-012/img-044.png)

Esse token gerado é informado na integração no CPlug (ENGRENAGEM -> Integrações -> Delivery VIP)

## 🎯 Integração CPlug + Bling: o que sincroniza

Imagine que a CPLUG é o caixa da loja e o BLING é o estoque e o financeiro. A integração entre eles funciona como uma ponte inteligente que garante que tudo esteja sincronizado — sem precisar digitar tudo duas vezes!

🔄 1. Sincronização de Produtos – BLING envia, CPLUG recebe

O BLING é o chef da cozinha: ele prepara os dados e manda para a CPLUG. O que chega?

- 🏷️ Nome do produto

- 🎨 Atributos (se usar grade de produtos, precisa ter o módulo ativo nos dois sistemas)

- 🧾 Parâmetros tributários: Origem, NCM e CEST (os demais você preenche manualmente)

- 📂 Categoria: as categorias da CPLUG são substituídas pelas do BLING

- 💰 Valor de venda

- 📦 Código de barras

🛒 2. Sincronização de Vendas – CPLUG envia, BLING recebe

Aqui é a CPLUG que assume o volante e envia para o BLING:

- 🧾 Venda realizada

- 🧑‍💼 Vendedor (desde que já esteja sincronizado entre os dois sistemas)

- 👤 Cliente: se o CPF/CNPJ já existir no BLING, ele será vinculado — sem duplicação

- 💳 Método de pagamento

- ❌ Cancelamento de vendas feitas na CPLUG

👥 3. Sincronização de Clientes – CPLUG envia, BLING recebe

- Os clientes cadastrados no BLING (e-commerce) não são sincronizados com a CPLUG.

- Já os clientes cadastrados na CPLUG são enviados para o BLING, com vínculo automático se o CPF/CNPJ já existir lá.

⚠️ Limitações importantes (mas fáceis de contornar):

- 📦 Estoque só no BLING: vendas feitas na CPLUG descontam do estoque do BLING. A CPLUG não controla estoque.

- 🔗 Métodos de pagamento: é preciso fazer um DE-PARA entre os sistemas para vincular corretamente.

- 🧾 Cliente na venda: mesmo que você selecione um cliente na CPLUG, ele não será exportado na venda — será gerado como “Consumidor Final Padrão”.

- 🧮 Tributação parcial: só NCM e Origem Fiscal são sincronizados. O resto precisa ser preenchido manualmente.

- 🖼️ Imagens: não são integradas. Você precisa subir manualmente no BLING.

💡 Resumo:

A integração entre CPLUG e BLING é como uma dança sincronizada: cada sistema tem seu papel, e juntos garantem que produtos, vendas e clientes estejam sempre em harmonia. Só é preciso ajustar os passos certos — como o DE-PARA e os fatores de conversão — para que tudo funcione com ritmo e precisão!

## Dados necessários para criação de Loja Delivery Direto

- Nome fantasia
- Razão social
- CNPJ
- Endereço (CEP, rua, número, complemento, bairro, cidade, estado)
- Nome completo do cliente
- E-mail
- Telefone (com DDD)
- CPF
- Plano: Básico | Profissional | VIP

### Pedido de domínio próprio

https://deliverydireto.movidesk.com/form/3289/

📝 Formulário de Coleta de Dados para Configuração

Por favor, preencha os campos abaixo com atenção:

👤 Informações do Proprietário

- Nome do Proprietário Legal da Marca:

- E-mail de Contato:

- Telefone do Proprietário:

🌐 Informações de Domínio

- URL Desejada (ex: www.suaempresa.com.br):

- Você deseja e-mail personalizado com o domínio?

- ( ) Sim  ( ) Não

- Se sim, liste os e-mails desejados (ex: contato@, vendas@, etc):

🛍️ Informações da Loja no DD (Digital Destination)

- ID da Loja no DD:

- Link da Loja no DD:

🔐 Acesso ao Registro BR

- Login no Registro BR:

- Senha no Registro BR:

## 📤 Exportando XML para a Contabilidade

Precisa enviar os arquivos fiscais para o contador? O CPLUG facilita esse processo com poucos cliques. Veja como:

🧭 1. Acesse o caminho certo

No sistema CPLUG, vá até:

Financeiro > Organizar > Contabilidade

Esse é o ponto de partida para gerar os arquivos XML das notas fiscais.

📅 2. Escolha o período desejado

Selecione o intervalo de datas que deseja exportar.

⚠️ Importante: o período não pode ultrapassar 60 dias.

🔍 3. Clique em "Pesquisar"

Após definir o período, clique em Pesquisar.

Um campo será exibido para você informar o e-mail de destino.

📩 O sistema enviará um link de download diretamente para esse e-mail.

📁 4. Baixe o arquivo diretamente no sistema

Além do envio por e-mail, o arquivo também ficará disponível na mesma tela, na seção Ações, para download manual.

⏳ Observação importante

O tempo de geração do arquivo pode variar conforme a fila de solicitações no sistema. Aguarde alguns minutos e verifique seu e-mail ou a área de ações.

## 💰 Classificação de Lançamentos Financeiros

Ao registrar uma movimentação, é essencial entender o tipo de operação para garantir que os dados reflitam corretamente o fluxo de caixa. As três categorias principais são:

✅ Entrada (Recebimento)

- Conceito: Representa o acréscimo de valor ao caixa ou conta bancária.

- Exemplos:

- Pagamento de cliente por produto ou serviço

- Recebimento de reembolso

- Depósito de capital

- Objetivo: Aumentar o saldo disponível.

💸 Saída (Pagamento)

- Conceito: Representa a diminuição de valor no caixa ou conta bancária.

- Exemplos:

- Pagamento de fornecedores

- Quitação de boletos ou impostos

- Transferência para terceiros

- Objetivo: Reduzir o saldo disponível.

🔄 Transferência (Movimentação Interna)

- Conceito: Não altera o saldo total da empresa, apenas realoca valores entre contas.

- Exemplos:

- Transferência entre contas bancárias da mesma empresa

- Saque de conta corrente para caixa físico

- Objetivo: Organizar o fluxo entre diferentes meios de pagamento sem gerar entrada ou saída real.

🧠 Dica de ouro:

Sempre que for lançar uma movimentação, pergunte:

“Esse valor está entrando, saindo ou apenas mudando de lugar?”

Essa simples pergunta ajuda a evitar erros contábeis e garante relatórios mais precisos.

## Envio automático de XML - Contabilidade

lembrando que o cliente deve ter o FACILITA NFe em seu plano.

Ir em Financeiro > Facilita NFe

![](../../imagens/ERP-012/img-045.png)

na tela do Facilita, ir em “emitidos”

![](../../imagens/ERP-012/img-046.png)

Ir em “Envios Automáticos” e cadastrar um novo email com o dia em que será feito o envio de forma automatica das XMLs emitidas no periodo.

![](../../imagens/ERP-012/img-047.png)

## 🔄 Devolução

Imagine que a devolução é como um “retorno elegante” — o cliente devolve o produto, e você transforma isso em crédito, nova compra ou até reembolso. Tudo com organização e controle!

🛠️ Passo a passo para realizar a devolução:

1️⃣ Habilite a função

Antes de tudo, ative a opção de devolução no sistema:

ERP > Engrenagem > Configurações do PDV > Devolução

2️⃣ Localize a venda original

Você pode encontrar a venda de duas formas:

- Pelo código do cupom de troca

- Ou pela busca manual no sistema

3️⃣ Selecione o cliente que receberá o estorno

Esse cliente receberá um crédito na conta para usar em uma nova compra.

📢 Se a loja trabalha com devolução em dinheiro, será necessário usar o módulo de Crédito de Clientes para remover o saldo e registrar o reembolso.

4️⃣ Escolha os produtos a serem devolvidos

Você pode selecionar um ou vários produtos manualmente.

🧾 Ao devolver, os itens voltam automaticamente ao estoque.

5️⃣ Finalize a devolução

Clique em Finalizar para concluir o processo.

Se estiver ativada a opção de impressão automática, o sistema emitirá um comprovante de devolução.

🔁 E se for uma troca?

Na mesma tela, após selecionar o produto devolvido, você pode:

- 📦 Escolher um novo produto para troca

- 💰 Se houver diferença de valor, o sistema segue esta lógica:

- Se sobrar crédito → vai para o crédito do cliente

- Se faltar valor → o cliente faz o pagamento complementar

💡 Resumo:

A devolução é como um botão de “voltar” no estoque — mas com um “avançar” na experiência do cliente. Seja crédito, troca ou reembolso, tudo acontece com controle, clareza e um toque de agilidade!

## Emissão fiscal + Configuração fiscal

Para configuração fiscal, é necessário que o cliente possua os dados passados pela contabilidade para que possamos a realizar.

Processos abaixo, são especificamente para o ERP

### NF-e

*- Normal*

- Indicada para a emissão de vendas, seja o destinatário uma pessoa física ou jurídica

*- Complementar*

- Utilizada para incluir (complementar) algo que foi omitido ou registrado incorretamente na nota original

*- Ajuste*

- Usada para retificar valores de impostos, garantindo a integridade dos registros e o cumprimento das obrigações fiscais, mesmo quando a nota original não pode mais ser cancelada.

*- Devolução de mercadoria*

- Indicada para casos em que haverá devolução da mercadoria para um fornecedor

### NFC-e

- Santa Catarina

- Mato Grosso do Sul  
- Paraná

- Contingência

### SAT

- Usado até o momento, somente para o Estado de São Paulo, que realiza a emissão de cupom fiscal, substituindo a NFC-e

### MFE

- Usado para o estado do Ceará, é um equipamento semelhante ao SAT, usado para a emissão de notas fiscais

### Configurações

#### Geral fiscal

indo na engrenagem > dados da empresa

1- É preciso que a conta possua CNPJ e nome fantasia preenchido (estes dados sairão nas impressões de notas, relatório gerenciais, etc)

![](../../imagens/ERP-012/img-048.png)

2- Precisa estar em ambiente de produção *com exceção do Mato Grosso do Sul,precisará realizar a emissão em homologação primeiramente*

![](../../imagens/ERP-012/img-049.png)

3- Selecionar o regime tributário (Código de Regime Tributário - CRT) e a inscrição estadual

* caso a empresa seja isenta de ICMS, marcar a caixinha de isenção, se marcar sem ser isento, dará erro *

![](../../imagens/ERP-012/img-050.png)

4- É preciso que tenha os grupos/situações de ICMS e PIS/COFINS (informações obrigatórias) Grupos de IPI dependerá do produto  
  
indo na engrenagem > configurações fiscais

![](../../imagens/ERP-012/img-051.png)

#### Geral por produtos

indo em “estoque > produtos” configuração realizada dentro do produto

NCM (Nomenclatura Comum do Mercosul) = código que identifica o produto  
 Origem = de onde o produto vem, se é nacional, estrangeiro, etc

CFOP (Código Fiscal de Operações e de Prestações) = é o código que determina qual o tipo de operação fiscal realizada

CEST (Código Especificador da Substituição Tributária) = identifica os produtos que são submetidos à Substituição Tributária e à antecipação do ICMS

dados em vermelho, são obrigatórios para a emissão da nota

![](../../imagens/ERP-012/img-052.png)

ICMS (Imposto sobre Circulação de Mercadorias e Serviços) = Imposto não-cumulativo que incide sobre as operações relativas à circulação de mercadorias e prestações de serviços

IPI (Imposto sobre Produtos Industrializados) =  é um imposto federal, ou seja, somente a União pode instituí-lo ou modificá-lo, sobre produtos industrializados no Brasil.

PIS/COFINS (Programa de Integração Social/Contribuição para Financiamento da Seguridade Social) = impostos para custear gastos com os trabalhadores do país, já que o PIS se destina ao pagamento de seguro-desemprego e outros benefícios e a Cofins arca com gastos da seguridade social. Sempre que uma empresa obtiver algum tipo de receita no mês, ela tem por obrigação legal recolher o PIS e Cofins.

**Estes dados, precisam ser criados conforme informações presentes no passo 4**

**Caso o cliente tenha muiti-empresas, validar se as informações serão para todas as lojas, pois deixando a opção marcada em “sim” ficará o mesmo dados para todas**

![](../../imagens/ERP-012/img-053.png)

#### Quando NFC-e/NF-e

Configuração realizada na engrenagem > configurações fiscais

Criar série de nota fiscal para NFCe, se atentando a numeração preenchida no numero da nota, sempre será preciso preencher o numero atual da ultima nota emitida, conforme exemplo:  
  
se o cliente nunca emitiu, preencher numero 0, pois a proxima nota, será a numero 1.  
se o cliente já emitiu notas, preencher o numero em que ele parou. Se a ultima emitida, mesmo que em outro sistema seja a 200, preencher 200, para que na Cplug, emita a 201. sempre preencher o numero da ultima nota já emitida pelo CNPJ.

![](../../imagens/ERP-012/img-054.png)

Realizar o preenchimento do CSC Token e ID token

indo na engrenagem > configurações fiscais > Config. NFE

caso cliente não possua CSC token, no link abaixo consta manual para gerar.

[Como realizar credenciamento NFCe/CSC](https://docs.google.com/document/d/e/2PACX-1vTKnHjWXseiP4pnmwNX675fBu7i0j9bH1Kgtj9_MmR1KMT8XhxEPKFJDLVkDI-_-qLheitotGHe3hbT/pub)

![](../../imagens/ERP-012/img-055.png)

#### Quando NFC-e em contingência

Configurar na engrenagem > configurações fiscais > série de notas fiscais

Na série de notas de **NFC-e**, é preciso selecionar o Servidor no campo aplicativo (identificado no proximo passo)

![](../../imagens/ERP-012/img-056.png)

Identificar aplicativo tipo Servidor em ponto de venda > aplicativos

![](../../imagens/ERP-012/img-057.png)

**Marcar para gerar nota fiscal em contingência**

![](../../imagens/ERP-012/img-058.png)

#### Quando SAT/MFE

1- selecionar servidor Cprint previamente criado  
2- selecionar ponto de impressão

3- selecionar fabricante

4- selecionar modelo, quando disponível

5- informar código de ativação do SAT

6- selecionar Layout, para SAT 0.08, para MFE 0.09 (salvo exceções)

7- informar o código HASH (assinatura digital), que o suporte gera

![](../../imagens/ERP-012/img-059.png)

Apos configuração no ERP, realizar a seleção do SAT em “ponto de venda > cadastro”

![](../../imagens/ERP-012/img-060.png)

Selecionar o SAT em “ponto de venda > aplicativos” na aplicação tipo “terminal”

![](../../imagens/ERP-012/img-061.png)

  
  
#### Quando PR

  
Validar se já houve a solicitação por parte da contabilidade, da permissão de emissão de notas no PR, caso já tenha sido feita, validar com o time interno se já houve a autorização.  
caso cliente informe que não sabe, ou informe que não foi enviada a solicitação ainda, instruir o cliente a procurar a contabilidade para que seja feita a solicitação  
  

#### Quando MS

se o cliente NUNCA emitiu nota pelo CNPJ (validar junto com o cliente) alem do restante dos dados presentes no checklist, é preciso realizar emissões de testes, para habilitar o CSC em produção na SEFAZ.  
  
1- é preciso que a conta esteja em ambeinte de homologação, com o CSC token de homologação

2- é preciso habilitar a emissão em contingencia para realizar testes de emissão do PDV.

#### Quando SC

Ao informar um endereço de Santa Catarina, será aberto modal para seleção para ser fiscal ou não, apos escolhido, não será possível a alteração, sendo preciso a troca de conta para optar por outra opção.

![](../../imagens/ERP-012/img-062.png)

  
  

![](../../imagens/ERP-012/img-063.png)

  
  
**Para alteração de CSC Token no estado de SC, é importante que mude o endereço para outro estado (mudar somente CEP, anotando o do cliente, para desfazer a alteração de endereço realizada)**  
  
Necessário possuir seguintes séries de notas:  
  

![](../../imagens/ERP-012/img-064.png)

- 1 série de DAV - Santa Catarina  
 - 2 séries de NFC-e, uma na série 001 e outra na série 002, uma com o aplicativo offline e outra sem, validar se o mesmo já emitiu notas em algum momento, se emitiu, corrigir a numeração para a ultima emitida.  
 - Como boas práticas, criar série de NFe, validar se o mesmo já emitiu notas em algum momento, se emitiu, corrigir a numeração para a ultima emitida.

Apos o preenchimento dos dados, necessário a sincronização do PDV

## Guia sobre NF-e

Caso não possua, criar numero de série e nota de acordo com numeração validada pelo cliente:  
  
se o cliente nunca emitiu, preencher numero 0, pois a proxima nota, será a numero 1.  
se o cliente já emitiu notas, preencher o numero em que ele parou. Se a ultima emitida, mesmo que em outro sistema seja a 200, preencher 200, para que na Cplug, emita a 201. sempre preencher o numero da ultima nota já emitida pelo CNPJ.

![](../../imagens/ERP-012/img-065.png)

é possivel realizar a emissão de uma NF manual, sendo necessário realizar desta forma para as notas de ajuste, complementar, devolução, ou até uma normal.

*Emitindo a NF manualmente, ela não será atrelada a uma venda/contas a receber/contas a pagar/movimentação de estoque*

![](../../imagens/ERP-012/img-066.png)

Para notas de devolução, complementar ou de ajuste, é preciso utilizar a chave de acesso da nota a ser referenciada.

Em caso de nota de devolução, utilizar a chave de acesso da nota de compra do produto a ser devolvido, é possivel indicar a chave de mais de uma nota de compra, caso seja do mesmo fornecedor, para a devolução de vários itens de várias notas, em uma única emissão.

![](../../imagens/ERP-012/img-067.png)

Os dados do cliente, serão os dados do destinatário da nota, em caso de nota de devolução, o destinatário/cliente, será o fornecedor/a pessoa ou empresa quem o produto a ser devolvido foi comprado

é possivel informar um cliente já cadastrado, ou informar os dados do mesmo manualmente, sendo preciso todos os dados marcados em vermelho.  
  

![](../../imagens/ERP-012/img-068.png)

1- No campo de natureza da operação deve se informar (digitar manualmente) a finalidade da nota (VENDA, DEVOLUÇÃO, AJUSTE, ETC)

2- No tipo de operação deve se informar o tipo da nota, se é de saida ou entrada de mercadoria (obs: se for nota manual, não irá gerar movimentação financeira ou de estoque)

3- No destino da operação, informar se é uma nota do mesmo estado do cliente = interna, se a nota for para um cliente de outro estado = interestadual, para cliente de outro país = exterior

4- Informar a presença do comprador

5- Selecionar qual o tipo de nota a ser emitida

6- Caso haja necessidade de informar IPI, se ele irá ou não integrar na base de ICMS

7- Se o destinatário for contribuinte de ICMS, marcar a opção (geralmente quem possui IE é contribuinte)

8- Se não contribuinte, marcar a opção de consumidor final (geralmente pessoa fisica e PJ que não possui IE)

9- Caso não queira calcular IBPT desmarcar

10- Indicar caso a nota seja de venda em alguma plataforma de marketplace

11- Selecionar flag, caso cliente queira informar valores de desconto/despesas/etc, individualmente por produto

12- Caso haja frente, informar neste campo, ou então selecionar a flag para informar valores por produto

13- Caso haja seguro, informar neste campo, ou então selecionar a flag para informar valores por produto

14- Caso haja desconto, informar neste campo, ou então selecionar a flag para informar valores por produto

15- Caso haja despesas, informar neste campo, ou então selecionar a flag para informar valores por produto

16- se informado valores de frete, se valor somará a BC do ICMS/ BC do ICMS ST/BC do IPI

17- se informado valores de seguro, se valor somará a BC do ICMS/ BC do ICMS ST/BC do IPI

18- se informado valores de desconto, se valor será diminuido da BC do ICMS/ BC do ICMS ST/BC do IPI

19- se informado valores de despesas, se valor somará a BC do ICMS/ BC do ICMS ST/BC do IPI

![](../../imagens/ERP-012/img-069.png)

Em casos de frete informado, cliente pode optar por selecionar a transportadora, selecionando a mesma, previamente criada em “estoque > transportadoras”

![](../../imagens/ERP-012/img-070.png)

Produto da nota por ser selecionado entre os produtos que possuem já criados no campo “Produto” ou pode ser informado manualmente, informando todos os campos em vermelho.  
  
***Campo descrição = nome/título do produto***

![](../../imagens/ERP-012/img-071.png)

![](../../imagens/ERP-012/img-072.png)

Este seria o “espelho da nota” onde será possivel visualizar a prévia dos impostos presentes na nota fiscal

![](../../imagens/ERP-012/img-073.png)

dados de integração de pagamento, serão puxados de forma automática quando a nota é emitida a partir de venda, caso cliente precise informar, precisará realizar o preenchimento dos dados da autorização do pagamento, conforme mostrado na maquininha de cartão/comprovante do pagamento impresso apos passar o cartão.

![](../../imagens/ERP-012/img-074.png)

Os dados da fatura será o valor total da nota, sendo preciso informar o valor original, desconto caso haja, e o valor liquido (valor original menos o desconto)  
Se não houver descontos, deixar o campo em branco/zerado  
O valor líquido precisa ser o mesmo do valor total da nota.  
  
os dados da duplicata, no campo do numero precisam ser informados 3 digitos 00X / 0XX / XXX, precisar possuir data de vencimento e valor  
O valor das duplicatas se somados, precisam totalizar o valor liquido, informado nos dados da fatura (informações acima da duplicata), o valor das parcelas não precisam ser os mesmos, o importante é somente a somatória delas, totalizar no valor liquido da fatura.

![](../../imagens/ERP-012/img-075.png)

Apos o preenchimento dos dados, necessário a sincronização do PDV

| Consulta NFCe – Ambiente de Produção | Consulta NFCe – Ambiente de Produção |
| --- | --- |
| Acre | [www.sefaznet.ac.gov.br/nfce/consulta](http://www.sefaznet.ac.gov.br/nfce/consulta) |
| Alagoas | [http://nfce.sefaz.al.gov.br/consultaNFCe.htm](http://nfce.sefaz.al.gov.br/consultaNFCe.htm) |
| Amapá | [https://www.sefaz.ap.gov.br/sate/seg/SEGf_AcessarFuncao.jsp?cdFuncao=FIS_1261](https://www.sefaz.ap.gov.br/sate/seg/SEGf_AcessarFuncao.jsp?cdFuncao=FIS_1261) |
| Amazonas | [https://sistemas.sefaz.am.gov.br/nfceweb/formConsulta.do](https://sistemas.sefaz.am.gov.br/nfceweb/formConsulta.do) |
| Bahia | [http://nfe.sefaz.ba.gov.br/servicos/nfce/Modulos/Geral/NFCEC_consulta_chave_acesso.aspx](http://nfe.sefaz.ba.gov.br/servicos/nfce/Modulos/Geral/NFCEC_consulta_chave_acesso.aspx) |
| Ceará | – |
| Distrito Federal | [https://ww1.receita.fazenda.df.gov.br/documentosfiscais/consultar](https://ww1.receita.fazenda.df.gov.br/documentosfiscais/consultar) |
| Espírito Santo | [http://app.sefaz.es.gov.br/ConsultaNFCe](http://app.sefaz.es.gov.br/ConsultaNFCe) |
| Goiás | [http://www.nfce.go.gov.br/post/ver/214344/consulta-nfce](http://www.nfce.go.gov.br/post/ver/214344/consulta-nfce) |
| Maranhão | [http://www.nfce.sefaz.ma.gov.br/portal/consultaNFe.do?method=preFilterCupom&](http://www.nfce.sefaz.ma.gov.br/portal/consultaNFe.do?method=preFilterCupom&) |
| Mato Grosso | [http://www.sefaz.mt.gov.br/nfce/consultanfce](http://www.sefaz.mt.gov.br/nfce/consultanfce) |
| Mato Grosso do Sul | [http://www.dfe.ms.gov.br/nfce](http://www.dfe.ms.gov.br/nfce) |
| Minas Gerais | [http://nfce.fazenda.mg.gov.br/portalnfce/sistema/consultaarg.xhtml](http://nfce.fazenda.mg.gov.br/portalnfce/sistema/consultaarg.xhtml) |
| Pará | [https://appnfc.sefa.pa.gov.br/portal/view/consultas/nfce/consultanfce.seam](https://appnfc.sefa.pa.gov.br/portal/view/consultas/nfce/consultanfce.seam) |
| Paraíba | [https://www.sefaz.pb.gov.br/servirtual/documentos-fiscais/nfc-e/consultar-nfc-e](https://www.sefaz.pb.gov.br/servirtual/documentos-fiscais/nfc-e/consultar-nfc-e) |
| Paraná | [https://sped.fazenda.pr.gov.br/NFCe/webservices/sped/nfce/completa](http://www.sped.fazenda.pr.gov.br/modules/conteudo/nfce.php?consulta=completa) |
| Pernambuco | [http://nfce.sefaz.pe.gov.br/nfce/consulta](http://nfce.sefaz.pe.gov.br/nfce/consulta) |
| Piauí | [https://www.sefaz.pi.gov.br/nfce/index.jsf](https://www.sefaz.pi.gov.br/nfce/index.jsf) |
| Rio de Janeiro | [www.nfce.fazenda.rj.gov.br/consulta](http://www.nfce.fazenda.rj.gov.br/consulta) |
| Rio Grande do Norte | [http://nfce.set.rn.gov.br/portalDFE/NFCe/ConsultaNFCe.aspx](http://nfce.set.rn.gov.br/portalDFE/NFCe/ConsultaNFCe.aspx) |
| Rio Grande do Sul | [https://www.sefaz.rs.gov.br/NFCE/NFCE-COM.aspx](https://www.sefaz.rs.gov.br/NFCE/NFCE-COM.aspx) |
| Rondônia | [https://www.nfce.sefin.ro.gov.br](https://www.nfce.sefin.ro.gov.br/) |
| Roraima | [https://portalapp.sefaz.rr.gov.br/nfce/consulta](https://portalapp.sefaz.rr.gov.br/nfce/consulta) |
| Santa Catarina | – |
| São Paulo | [https://www.nfce.fazenda.sp.gov.br/NFCeConsultaPublica/Paginas/ConsultaPublica.aspx](https://www.nfce.fazenda.sp.gov.br/NFCeConsultaPublica/Paginas/ConsultaPublica.aspx) |
| Sergipe | [http://www.nfce.se.gov.br/portal/portalNoticias.jsp](http://www.nfce.se.gov.br/portal/portalNoticias.jsp) |
| Tocantins | [http://www.sefaz.to.gov.br/nfce/consulta.jsf](http://www.sefaz.to.gov.br/nfce/consulta.jsf) |

*Tabela com as UFs brasileiras e seus endereços para consulta de NFCe*

## Emissão de nota para clientes de outro estado, como operação interna

### Para emissão a partir da venda

No cadastro do cliente, precisa estar como 9 na indicação de IE, com a IE preenchida (caso haja) e marcado como isento de ICMS  

![](../../imagens/ERP-012/img-076.png)

Apos clicar em gerar nota/refazer a nota, é preciso desmarcar a flag de consumidor de ICMS e habilitar a de consumidor final.  
Validar sobre a necessidade do indicativo de presença do consumidor

![](../../imagens/ERP-012/img-077.png)

Mudar o destino da operação para operação interna   

![](../../imagens/ERP-012/img-078.png)

### Para a emissão manual

Realizar o preenchimento dos dados do cliente, lembrando de colocar a indicação da IE como 9 e preencher a IE (caso haja)  

![](../../imagens/ERP-012/img-079.png)

Deixar a operação como interna, selecionar o indicartivo de presença do consumidor e marcar a flag de que o cliente é consumidor final.  

![](../../imagens/ERP-012/img-080.png)

  
  
  
**Para a emissão de nota nesta modalidade, é preciso que os CFOPs preenchidos na nota, sejam somente de operação interna**

## Guia de Instalação | Smart TEF | Vindi & Tray POS

Informação: Este artigo detalha o processo de instalação e configuração da solução Smart TEF

utilizando a máquina da Vindi com o aplicativo Tray POS. O artigo fornece um passo a passo

para vincular o aplicativo de pagamentos à sua conta no sistema de retaguarda, configurar o

Tray PDV e iniciar as vendas, garantindo uma transação segura e eficiente.

Requisitos:

✔O cliente deve ter o PDV na versão mais atualizada (para fazer o download, clique aqui: Tray

PDV e Servidor Tray).

✔ Ter a máquina da Vindi com os aplicativos Tray POS e Tray PDV.

✔ Ter o módulo Smart TEF contratado.

Módulo Pago: Precisa ser contratado junto ao seu plano

Passo 1: No ERP, clique em Financeiro > Contrato de Cartões.

![](../../imagens/ERP-012/img-081.png)

Passo 2: Clique em + Nova Configuração.

![](../../imagens/ERP-012/img-082.png)

Passo 3: Selecione o Provedor Vindi e os métodos de pagamento que vai utilizar. Por fim, clique em Salvar. Exemplo: PIX, cartão de débito e cartão de crédito.

![](../../imagens/ERP-012/img-083.png)

Passo 4: Abra o PDV desktop e clique no ícone de três traços no canto superior esquerdo e em seguida em Área Administrativa. Importante: Para acessar a área administrativa, você precisa ter um usuário e senha de administrador.

![](../../imagens/ERP-012/img-084.png)

TEF

Passo 5: Clique em Operações TEF > Smart TEF (Cplug Pay). Na tela aparecerá um QRCode. Importante: O campo “Cplug Pay” será renomeado para Smart TEF a partir do dia 20 de outubro de 2025.

![](../../imagens/ERP-012/img-085.png)

Passo 6: Na sua máquina Vindi, abra o APP Tray POS. Passo 7: Na tela inicial do aplicativo, você verá um botão com a palavra “Vincular”. Clique no botão Vincular e aponte a câmera da máquina para o QRCode do PDV (passo 5). O aplicativo será redirecionado para a tela de Smart TEF.

![](../../imagens/ERP-012/img-086.png)

Passo 8: Em Operações TEF novamente, clique em Habilitar/Desabilitar e selecione Smart TEF (Cplug Pay). Importante: O campo “Cplug Pay” será renomeado para Smart TEF a partir do dia 20 de outubro de 2025.

![](../../imagens/ERP-012/img-087.png)

Passo 9: Sincronize o PDV, apertando as teclas Ctrl + S, ou clicando nos três riscos do canto superior esquerdo da tela inicial do PDV e em seguida clicando em Sincronizar.

![](../../imagens/ERP-012/img-088.png)

Passo 10: Por fim, realize uma venda teste.

## Reset Apps POS Stone
  
Stone Segue processo a ser realizado: Acessar Menu > Ajustes > Restaurar Dados; Inserir Stone Code; Após inserir, reiniciar a POS e clicar para buscar atualizações; Os aplicativos devem ser instalados com a versão atualizada.

## POS stone

Impressões nativas da POS

Impressão parcial

Relatório gerencial

NFC-e

Comprovante TEF (:link:Como configurar essa ação)

Ficha de consumo

Impressões com configuração de ponto de impressão no ERP:

Impressões de pedidos de produção em geral

Observações importantes:

Para o PDV Android, assim como no Atendimento de Mesas, não é necessário criar ponto de impressão no ERP para vincular ao PDV para as impressões nativas da POS

Dados padrões para liberação que **NECESSITAM** para abrir o chamado:  
  
Dados de contato

Nome:

Telefone em caso de problemas (WhatsApp):

Dados da empresa

- CNPJ:

- Schema:

- E-mail:

- Endereço:

- Cidade:

- CEP:

Dados para Contato e Responsável

Nome do Responsável:

Telefone do responsável:

E-mail do Responsável:  
  
  
  
Segue abaixo os dados das adquirentes homologadas:  
  
**Cielo**

Terminal lógico (código numérico de 8 dígitos)

**Cooper Cred**

Código de estabelecimento (código numérico de 15 dígitos)

**Getnet (Santander)**

Código de estabelecimento ou EC (código numérico de 15 dígitos, em alguns casos é informado 08 dígitos para ser completado com "zeros a esquerda")

Terminal lógico (código numérico de 08 Dígitos iniciando com sigla TF)

**PagSeguro (Pagbank)**

Código de estabelecimento (código numérico de 15 dígitos iniciando com a letra T)

**Rede (Itaú)**

Código de estabelecimento ou número lógico (código numérico de 15 dígitos)

**Safra**

Código de estabelecimento (código numérico de 15 dígitos)

Terminal lógico (código numérico de 8 dígitos)

**Sipag / Sicoob**

Estabelecimento (código numérico de 15 dígitos)

Terminal virtual (código numérico de 8 dígitos)

**Sorocred**

Código de estabelecimento (código alfanumérico de 15 dígitos)

**Stone**

SAK (código alfanumérico de 32 dígitos)

Stone Code (código numérico de 9 dígitos)

**Vero (Banrisul)**

Código de estabelecimento (código numérico de 15 dígitos)

Código da rede (código numérico de 11 dígitos)

**Sicredi / Caixa (Adquirência) / Bin**

Código de estabelecimento (código numérico de 15 dígitos)

Terminal lógico (código numérico de 08 Dígitos iniciando com sigla TF)

**BK Bank**

Código Estabelecimento ou Código MID (número de 15 dígitos)

ID Checkout ou Código TID (código numérico de 8 dígitos)

**Maxiscard**

Código Estabelecimento (código alfanumérico de 10 dígitos que se inicia com as siglas MC)

Código BIN (código numérico de 7 dígitos)

OBS: Os dados são necessários para a abertura. Caso ocorra de não obter o dado no mesmo momento, orientar a entrar em contato com TODOS os dados em mãos.

## Erros no Pinpad

- Para modelo PPC930, testar pelo app da Gertec.
- Validar se aparece como dispositivo conectado. Se não, trocar porta USB.
- Conferir arquivo CliSiTef na pasta do CPServer:
    - AUTO_USB para PPC930
    - Porta COM correta para Ingenico
- Se reconhecido mas ainda com erro → limpar portas COM e testar novamente.
- Sempre encerrar CPServer e Java antes de novo teste.

## Dados TEF (Software House do cliente)

Quando o cliente solicita a TEF para a adquirente, a adquirente manda uma documento para ele preencher. Muitas vezes ele vem ao chat com qual informação selecionar, nesse caso é a marcada com um X.

- (X) Sitef (Software Express)
- ( ) Dtef (Linx)
- ( ) Sixnet (VBI)
- ( ) Scope (OKI)
- ( ) CTF (AUTTAR)
- ( ) Pay&go IP (NTK)
- ( ) Pay&go WEB (NTK)

📌 Solicitação: TEF Dedicado  
 📧 E-mail: contato@cplug.com.br

## Erro sem comunicação com o Sitef

- Validar se o serviço GSurf está ativo no Gerenciador de Tarefas.
    - Se sim, reiniciar o serviço, encerrar CPServer e Java, abrir novamente e sincronizar.
- Em instalação recente → confirmar se o IDSITEF está de acordo com credenciamento TEF.
- Último recurso → desinstalar TEF, cancelar OTP do terminal, reinstalar e revisar dados (CNPJ, IDSITEF etc).
- Sempre encerrar CPServer e Java antes de novo teste.

## Atualização CNPJ/IDSitef - TEF

Acesse **ponto de venda > aplicativos**, abra o **cadastro do terminal** e clique em **Configurações Sitef**. Clique com o botão direito nos campos **ID** e **CNPJ do Cliente**, selecione **Inspecionar**, localize as tags:

- `<label for="setting[sitef][id]">ID</label>`
- `<label for="setting[sitef][cnpj_client]">CNPJ do cliente</label>`
- Em cada uma, remova o atributo **readonly** do `<input>` abaixo e preencha com os novos dados nos campos que ficarão editáveis.

Após isso, para exibir o botão **cadastrar Terminal**, clique com o botão direito sobre o campo de terminal, vá em **Inspecionar**, localize o elemento `<div class="btn-group top-25" role="group">` e, no primeiro `<a>` dentro dela, remova a classe **hide-me**. O botão ficará visível. Finalize clicando em **Salvar** no fim da tela, sincroniza o pdv e faz a instalação do sitef.

![](../../imagens/ERP-012/img-089.png)

cnpj:

![](../../imagens/ERP-012/img-090.png)

habilitar botão de cadastrar terminal:

![](../../imagens/ERP-012/img-091.png)

## Textos prontos por módulo

----

VENDAS:

No ERP (site da cplug) vai em Vendas > Propostas

No ERP (site da cplug) vai em Vendas > Pedidos

No ERP (site da cplug) vai em Vendas > Vendas

No ERP (site da cplug) vai em Vendas > NF-e

No ERP (site da cplug) vai em Vendas > Promoções

No ERP (site da cplug) vai em Vendas > Marketing

No ERP (site da cplug) vai em Vendas > Ordem de Serviço

No ERP (site da cplug) vai em Vendas > Contratos de Venda

No ERP (site da cplug) vai em Vendas > Clientes

No ERP (site da cplug) vai em Vendas > Agendas

No ERP (site da cplug) vai em Vendas > Espaços

No ERP (site da cplug) vai em Vendas > Categorias

----

ESTOQUE:

no ERP (site da cplug) vai em estoque > estoque

no ERP (site da cplug) vai em estoque > estoque  > registrar saída

no ERP (site da cplug) vai em estoque > estoque  > registrar entrada

no ERP (site da cplug) vai em estoque > estoque  > transferências

no ERP (site da cplug) vai em estoque > estoque  > novo estoque

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item > categoria

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item > valor de venda

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item > pontos de impressão

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item > KDS

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item > código de barras

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item > informação adicionais > unidade de medida

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item > informação adicionais > tipo insumo

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item > informação adicionais > perecível

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item > informação adicionais > disponível para venda

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item > informações de estoque > controlar estoque

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item > informações de estoque > notificação de estoque

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item > tipo de produto

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item > informações tributárias do produto (NCM, origem, código de beneficiário, CFOP, peso liquido, peso bruto, cest, fcp, grupo de ICMS, grupo de IPI, grupo de PIS/COFINS

no ERP (site da cplug) vai em estoque > produtos > acessa o cadastro do item >

no ERP (site da cplug) vai em estoque > compras

no ERP (site da cplug) vai em estoque > NF-e de entrada

----

FINANCEIRO:

no ERP (site da cplug) vai em financeiro > contabilidade > informa um período, em seguida pesquisa e clica em enviar por e-mail

No ERP (site da cplug) vai em Financeiro > Extrato

No ERP (site da cplug) vai em Financeiro > Contas a Pagar

No ERP (site da cplug) vai em Financeiro > Contas a Receber

No ERP (site da cplug) vai em Financeiro > Resultados

No ERP (site da cplug) vai em Financeiro > Boletos

No ERP (site da cplug) vai em Financeiro > Contas Bancárias

No ERP (site da cplug) vai em Financeiro > Métodos de Pagamento

No ERP (site da cplug) vai em Financeiro > Categorias

No ERP (site da cplug) vai em Financeiro > Contabilidade

No ERP (site da cplug) vai em Financeiro > Facilita NFe

No ERP (site da cplug) vai em Financeiro > Contratos de Cartões e Outros

No ERP (site da cplug) vai em Financeiro > Conciliação Bancária

----

RELATORIOS:

No ERP (site da cplug) vai em Relatórios > Análise Centro de Custo

No ERP (site da cplug) vai em Relatórios > Fechamento de Caixa

No ERP (site da cplug) vai em Relatórios > Vendas

No ERP (site da cplug) vai em Relatórios > Despesas

No ERP (site da cplug) vai em Relatórios > Lucro

No ERP (site da cplug) vai em Relatórios > Compras

No ERP (site da cplug) vai em Relatórios > Fluxo de Caixa

No ERP (site da cplug) vai em Relatórios > Relatório Básico

No ERP (site da cplug) vai em Relatórios > Promoção

No ERP (site da cplug) vai em Relatórios > Troca

No ERP (site da cplug) vai em Relatórios > Estoque

No ERP (site da cplug) vai em Relatórios > SAT > Status

No ERP (site da cplug) vai em Relatórios > Crédito de Clientes

No ERP (site da cplug) vai em Relatórios > Atendimento de Mesas

No ERP (site da cplug) vai em Relatórios > KDS

No ERP (site da cplug) vai em Relatórios > Logs de Usuários

No ERP (site da cplug) vai em Relatórios > Abandono de Vendas

No ERP (site da cplug) vai em Relatórios > Monte seu Relatório Dinâmico

No ERP (site da cplug) vai em Relatórios > Acessar Business Intelligence (BI)

----

PRODUÇÃO

No ERP (site da cplug) vai em Produção > Pedido de Produção

No ERP (site da cplug) vai em Produção > Produção

No ERP (site da cplug) vai em Produção > Finalização

—-

PONTO DE VENDAS:

No ERP (site da cplug) vai em Ponto de Venda > Cadastro

No ERP (site da cplug) vai em Ponto de Venda > Gerencia

No ERP (site da cplug) vai em Ponto de Venda > Mesas

No ERP (site da cplug) vai em Ponto de Venda > Comandas

No ERP (site da cplug) vai em Ponto de Venda > Séries de Comandas

No ERP (site da cplug) vai em Ponto de Venda > Aplicativos

No ERP (site da cplug) vai em Ponto de Venda > Monitor de Aplicativos

----

CONFIGURAÇÃO > GERAIS:

no ERP (site da cplug) vai em configurações > configurações gerais > usuários > novo usuário

no ERP (site da cplug) vai em configurações > configurações gerais > perfis e permissões

no ERP (site da cplug) vai em configurações > configurações gerais > categorias de clientes

no ERP (site da cplug) vai em configurações > configurações gerais > modelo de etiquetas > imprimir etiquetas

no ERP (site da cplug) vai em configurações > configurações gerais > configurações do erp

no ERP (site da cplug) vai em configurações > configurações gerais > configurações do totem

no ERP (site da cplug) vai em configurações > configurações gerais > produtos > atributos > novo atributo

no ERP (site da cplug) vai em configurações > configurações gerais > produtos > atributos > novo categoria

no ERP (site da cplug) vai em configurações > configurações gerais > produtos > atributos > novo unidade

—

CONFIGURAÇÃO > configurações de PDV

No ERP (site da cplug) vai configurações > configurações de PDV > configurações do PDV.

No ERP (site da cplug) vai configurações > configurações de PDV > pontos de impressão.

No ERP (site da cplug) vai configurações > configurações de PDV > taxas de delivery.

No ERP (site da cplug) vai configurações > configurações de PDV > servidores CPrint.

No ERP (site da cplug) vai configurações > configurações de PDV > KDS - monitor de pedidos.

No ERP (site da cplug) vai configurações > configurações de PDV > painel de senha.

—

CONFIGURAÇÃO > configuração fiscal:

No ERP (site da cplug) vai configuração > configuração fiscal > grupo do ICMS.

No ERP (site da cplug) vai configuração > configuração fiscal > grupo do IPI.

No ERP (site da cplug) vai configuração > configuração fiscal > grupo do PIS/COFINS.

No ERP (site da cplug) vai configuração > configuração fiscal > info. adic. da NFE.

No ERP (site da cplug) vai configuração > configuração fiscal > série de nota fiscal.

No ERP (site da cplug) vai configuração > configuração fiscal > config. NFE.

No ERP (site da cplug) vai configuração > configuração fiscal > SAT.

No ERP (site da cplug) vai configuração > configuração fiscal > grupo do ISSQN.

No ERP (site da cplug) vai configuração > configuração fiscal > tipo de NF-e emitida no PDV.

No ERP (site da cplug) vai configuração > configuração fiscal > naturezas de operações.

—

no ERP (site da cplug) vai em configurações > certificado digital:

—

no ERP (site da cplug) vai em configurações > meu plano:  
No ERP (site da cplug) vai em configurações > meu plano > selecionar plano.

No ERP (site da cplug) vai em configurações > meu plano > plano.

No ERP (site da cplug) vai em configurações > meu plano > faturas.

No ERP (site da cplug) vai em configurações > meu plano > método de pagamento.

No ERP (site da cplug) vai em configurações > meu plano > contrato de fidelidade.

—

no ERP (site da cplug) vai em configurações > dados das filias

—

no ERP (site da cplug) vai em configurações > meus dados:

No ERP (site da cplug) vai em Configurações > Meus Dados

No ERP (site da cplug) vai em Configurações > Alterar Senha

No ERP (site da cplug) vai em Configurações > Sessões Ativas

No ERP (site da cplug) vai em Configurações > Sair

–

no ERP (site da cplug) vai em configurações > integrações:

No ERP (site da cplug) vai em Configurações > Integrações Delivery

No ERP (site da cplug) vai em Configurações > Integrações ERPs/Ecommerce

No ERP (site da cplug) vai em Configurações > Business Intelligence (B.I.)

No ERP (site da cplug) vai em Configurações > Integrações Gerais

No ERP (site da cplug) vai em Configurações > Integrações Tapp

No ERP (site da cplug) vai em Configurações > Integrações Excluídas

no ERP (site da cplug) vai em configurações > dados da empresa

## Agendamento de Treinamento

Para clientes que já encerraram a implementação, para a realização de treinamentos, é preciso que o mesmo adquira os pacotes de agendamentos

![](../../imagens/ERP-012/img-092.png)

![](../../imagens/ERP-012/img-093.png)

![](../../imagens/ERP-012/img-094.png)

![](../../imagens/ERP-012/img-095.png)

## Ativação BI (Business Intelligence)

para primeiro acesso, é preciso que seja criado o usuário pelo ERP, indo na engrenagem > integrações > Business intelligence

![](../../imagens/ERP-012/img-096.jpg)

Ao editar a integração, irá solicitar os dados para a criação do usuário, com estas credenciais que irá acessar o módulo.

*infos marcadas em vermelho são obrigatórias*

![](../../imagens/ERP-012/img-097.png)

para os demais usuarios. necessário envio de convite pelo BI

![](../../imagens/ERP-012/img-098.jpg)

## 📤 Exportando dados do sistema

Se você quer extrair informações valiosas do sistema, aqui estão os caminhos que transformam dados em planilhas úteis — seja para controle, análise ou auditoria. Vamos lá:

🧭 1. Relatórios > Logística > Estoque

- Use o filtro “por unificado” para consolidar os dados.

- Você terá acesso a:

- Código do item

- Nome

- Unidade de medida

- Categoria

- Quantidade em estoque

- Formatos disponíveis: CSV, Excel e PDF

Ideal para relatórios amplos e visão geral de produtos.

📦 2. Estoque > Estoque > Inventário

- Selecione o estoque desejado e clique em “Exportar produtos para planilha”.

- A planilha gerada em Excel trará:

- Código do produto

- Unidade de medida

Ótimo para conferência física e ajustes de inventário.

💰 3. Estoque > Cadastro > Produtos > Lista de Preço

- Acesse a Lista de Preço Padrão, clique em “Editar valores” e depois em “Gerar CSV”.

- Dados exportados:

- Código

- Nome

- Valor do produto

Perfeito para revisão de preços e atualização comercial.

🧠 4. Relatórios > Relatório Dinâmico (módulo contratado)

- Crie um novo relatório usando a tabela principal: Produtos.

- Personalize os campos e exporte dados como:

- Informações fiscais

- Dados específicos dos itens

- Outras colunas configuráveis

Ferramenta poderosa para relatórios sob medida.

## Gestão de Promoções CPlug - Guia Rápido

🗺️ CAMINHO PRINCIPAL: ERP>Vendas>Geral>Promoções

1. 📋 TELA DE LISTAGEM E AÇÕES

* Gerencie todas as promoções criadas na Listagem.

* Para criar novas promoções, clique em + Nova Promoção.

* Na coluna Ações [cite: 5] você poderá:

* ✏️ Visualizar e/ou Editar Promoções.

* ⬇️ Baixar a planilha com os códigos promocionais gerados (para CUPOM DE DESCONTO).

* 🗑️ Excluir Promoções.

2. 🆕 CRIAÇÃO E DADOS GERAIS

Caminho: ERP>Vendas>Geral>Nova Promoção

* Defina a modalidade da NOVA PROMOÇÃO e clique em PRÓXIMA ETAPA.

*⚠️ Atenção: O tipo de promoção não pode ser alterado após o cadastro da mesma.

*Insira o Nome e Descrição para identificação.

*É obrigatório definir uma data de início e fim para o Período de vigência.

*🌎 Campanha Global: No cenário MULTI-EMPRESA, define se a promoção será aplicada a todas as filiais do grupo.

*Campanha Opcional: O operador de caixa pode definir se a promoção será aplicada.

*👤 Configuração dos Clientes (Opcional): Para aplicar apenas a clientes cadastrados e/ou pertencentes ao PROGRAMA DE FIDELIDADE.

3. 🎯 REGRAS POR MODALIDADE

A. 🛒 MODALIDADE: LEVE + PAGUE -

*Defina uma CATEGORIA ou PRODUTO específico para aplicação.

*Defina a QUANTIDADE que deve ser adquirida.

*Especifique MANUALMENTE o valor total que será pago.

*A marcação "ACUMULATIVO NA MESMA VENDA" permite que a promoção seja aplicada em múltiplos da quantidade estipulada.

B. 🎫 MODALIDADE: CUPOM DE DESCONTO

*Quantidade de utilizações: define quantos cupons serão gerados.

*A opção "Adicionar Código sequencial" cria a sequência numérica nos cupons.

*Tipo de Desconto: PERCENTUAL ou MONETÁRIO.

*Onde aplicar: em um produto específico ou na venda na totalidade.

C. 💰 MODALIDADE: VALOR DOS PRODUTOS

*Valor mínimo da venda: define o valor mínimo para contemplar a promoção.

*Se "Ativar em qualquer produto do carrinho" estiver marcado, qualquer produto poderá ter a promoção aplicada.

*Tipo e valor de desconto: PERCENTUAL ou MONETÁRIO.

*Opções para aplicar o desconto: na venda na totalidade ou em um produto específico.

*🎁 Configuração do Brinde (se aplicável): defina o produto que será fornecido como BRINDE.

D. #️⃣ MODALIDADE: QUANTIDADE DE PRODUTOS

* Funciona de maneira similar à Valor dos Produtos, mas a regra é baseada na QUANTIDADE mínima.

*Tipo e valor de desconto: PERCENTUAL ou MONETÁRIO.

*🎁 Configuração do Brinde (se aplicável): defina o produto que será fornecido como BRINDE.

4. ✅ PÓS-CONFIGURAÇÃO

*1. 🔄 Sincronização: Sempre que criar e/ou atualizar uma promoção, é importante realizar a sincronização do PDV e/ou TOTEM DE AUTOATENDIMENTO.

*2. 📅 Datas: Atente-se sempre para as DATAS DE VIGÊNCIA, para evitar problemas na aplicação

## Mudança de servidor

  
***Importante validar se possui mesa/comanda ou pedido delivery em aberto, pois ao realizar a troca do servidor, os dados serão perdidos***

Caso seja preciso mudar somente o servidor, no terminal (PDV não precisa ser desinstalado)

Computador em que precisa remover o servidor

desistalar mongo db e cpserver  
renomear a pasta data no disco local c  
  

![](../../imagens/ERP-012/img-099.png)

-**caso precise ainda utilizar o sistema, reinstalar o cpserver** [**https://cplug.com.br/cps**](https://cplug.com.br/cps)  
**-apontar no terminal, o ip do novo servidor**

no novo servidor  
  
-em “ponto de venda > cadastro” remover o vinculo do servidor offline de todos os PDVs  
-excluir servidor existente e criar o novo  
-realizar o vinculo do cpserver no novo servidor

-no PDV do servidor, vincular ao localhost

## 💼 Fechamento de Caixa em Dinheiro

Imagine que o caixa é como uma balança: tudo que entra e sai precisa ser pesado com atenção para que o resultado final faça sentido. Para garantir que o valor apresentado no sistema esteja correto, é essencial considerar quatro pilares fundamentais:

🧱 Reforço de Caixa

Dinheiro adicionado ao caixa durante o dia para garantir troco ou cobrir operações.

- 📌 Exemplo: depósitos feitos por gerentes ou transferências internas

- 📈 Impacto: aumenta o saldo disponível

🧲 Sangrias

Retiradas de dinheiro feitas ao longo do dia, geralmente por segurança ou controle.

- 📌 Exemplo: retirada para cofre ou pagamento emergencial

- 📉 Impacto: reduz o saldo disponível

💰 Vendas do Dia

Valor total das vendas realizadas em dinheiro, menos os cancelamentos.

- 📌 Exemplo: somar todas as vendas confirmadas e subtrair as que foram canceladas

- 📈 Impacto: aumenta o saldo disponível

🪙 Saldo Inicial do Caixa

Valor em dinheiro presente no início do expediente, antes de qualquer movimentação.

🧮 Fórmula Geral do Fechamento

(Reforço - Sangria) + Saldo Inicial + Vendas Líquidas = Saldo Final Esperado

🎨 Visual Criativo: O Cofrinho Inteligente

- 🧱 Reforço → o dinheiro que você coloca no cofrinho

- 🧲 Sangria → o dinheiro que você tira dele

- 💰 Vendas → as moedas que entram ao longo do dia

- 🪙 Saldo Final → o que sobra quando você abre o cofrinho no fim do expediente

🔁 Dica de Ouro

Sempre que o valor do sistema parecer “estranho”, volte à fórmula e revise cada componente.

📉 Um cancelamento esquecido ou uma sangria não registrada pode virar um mistério contábil.

## 🚚 Como realizar uma venda Delivery no sistema

Passo a passo com pitadas de praticidade!

1️⃣ Clique em "Delivery"

É o primeiro passo para abrir as portas da entrega. Ao clicar, você inicia uma nova venda na modalidade Delivery.

2️⃣ Busque o cliente

Use o campo de busca para localizar o cliente pelo nome, CPF ou endereço. É como encontrar o destino certo no mapa!

3️⃣ Criando um novo cliente?

Sem problemas! Você pode cadastrar um novo cliente na hora. Só não esqueça: o endereço é obrigatório para seguir com a criação.

📌 Importante: Cada cliente pode ter apenas um endereço vinculado.

4️⃣ Editar dados do cliente?

Clique no ícone de lápis ✏️ para ajustar qualquer informação do cadastro do cliente selecionado.

5️⃣ Entrega ou retirada?

Defina se o pedido será entregue no endereço do cliente ou se ele virá buscar. É só escolher a opção desejada.

6️⃣ Editar endereço vinculado

Se precisar ajustar o endereço, você pode fazer isso aqui. Mas lembre-se: um cliente = um endereço.

7️⃣ Selecionar cliente e ir para o PDV

Depois de escolher o cliente, você será levado ao PDV para montar o pedido.

🛒 Aqui, o processo é igual ao que você já conhece no módulo Balcão — selecione os produtos que serão enviados via Delivery e finalize a venda com agilidade!

💡 Resumo:

O módulo Delivery é como montar uma viagem: você escolhe o passageiro (cliente), define o destino (endereço), prepara a bagagem (produtos) e envia tudo com eficiência. Tudo isso sem sair do sistema!

## 💳 Crediário

Quer oferecer aos clientes uma forma de pagamento parcelado sem depender do cartão de crédito? O crediário é a solução perfeita! Com ele, o cliente paga em parcelas gerenciadas diretamente pelo sistema — simples, flexível e eficiente.

🛍️ Como funciona:

- A venda precisa estar associada a um cliente para liberar a opção de faturamento via crediário.

- O operador de caixa escolhe o número de parcelas, respeitando os limites definidos no ERP.

- As parcelas e seus valores aparecem no painel direito, com a opção de ajustar a data de vencimento conforme necessário.

- Ao finalizar a venda, é possível gerar um PDF das parcelas — como um “carnê digital” — direto pelo PDV ou ERP.

📊 Gerenciando o crediário:

No PDV, ao acessar a função Crediário e selecionar o cliente, você terá acesso a:

- Limite disponível: quanto o cliente ainda pode gastar.

- Limite utilizado: quanto já foi comprometido em compras parceladas.

- Detalhamento das parcelas: veja cada parcela, os produtos vinculados e o status de pagamento.

💰 Recebimento de parcelas:

- Use o ícone do cifrão verde para receber uma parcela específica.

- Use o ícone da impressora para gerar o relatório gerencial da compra.

- ⚠️ Importante: Não é possível receber todas as parcelas de uma vez. O recebimento é feito individualmente, parcela por parcela.

📌 Resumo:

O crediário é como dar ao cliente um “passaporte de compras parceladas” — sem precisar de cartão, com controle total e aquele toque de confiança que fideliza!

## 💰 Como o sistema calcula o saldo em dinheiro no PDV

O valor que aparece no PDV é resultado de uma análise automática que considera os principais movimentos de entrada e saída de dinheiro no caixa. A fórmula é simples e funciona assim:

📊 Fórmula:

Saldo de abertura

➕ Reforços (dinheiro inserido no caixa)

➖ Sangrias (dinheiro retirado do caixa)

➕ Vendas pagas em dinheiro

= Valor atual disponível no PDV em dinheiro

🧠 Exemplo prático:

Se o caixa começou com R$100, recebeu R$50 de reforço, teve uma sangria de R$ 30 e fez R$ 200 em vendas em dinheiro, o cálculo seria:

100 + 50 - 30 + 200 = R$  320 disponíveis no PDV

🧾 Sobre configurações de saldo e sincronização dos PDVs

Quando você define ou altera uma configuração de saldo de abertura de caixa, o sistema utiliza essa informação como referência no momento do fechamento para ajustar o valor que ficará disponível no próximo início de operação.

💡 Importante:

Para que essa configuração tenha efeito em todos os pontos de venda (PDVs), é necessário realizar a sincronização dos PDVs após a alteração. Sem essa etapa, os dispositivos podem continuar operando com dados antigos.

🔄 Como funciona:

- Se o valor disponível em dinheiro no fechamento for menor que o saldo configurado, o sistema usará o valor mais próximo possível.

- Se houver excedente, o sistema ajusta automaticamente, mantendo o valor configurado e transferindo o restante.

📌 Resumo:

Configuração feita? Sincronize os PDVs para garantir que todos estejam alinhados com a nova regra. É como atualizar o mapa antes de seguir viagem — todos precisam da mesma rota!

## 🎁 Consignado

O modelo consignado é como emprestar seus produtos para um revendedor ou cliente final. Eles ficam com os itens em mãos para vender ou demonstrar, mas a propriedade continua com você até que a venda seja feita ou o produto seja devolvido. Ou seja: sem risco financeiro imediato para quem recebe.

📦 Como funciona no sistema?

Quando você ativa a funcionalidade de consignação:

- O sistema cria um estoque separado chamado CONSIGNADO.

- Todos os produtos enviados pelo PDV nessa modalidade vão para esse estoque especial.

- Eles ficam lá até que a venda seja confirmada ou a devolução aconteça.

- Quando a operação é finalizada, os produtos voltam para o estoque PADRÃO e a venda oficial é registrada.

🔐 Isso garante que os produtos consignados fiquem separados e organizados, sem bagunçar seu estoque principal.

🛠️ O que você precisa configurar:

- ✅ Ativar a função no ERP (retaguarda).

- 🖨️ Definir opções de impressão e configurar as impressoras.

- 📅 Informar o prazo de devolução dos produtos consignados.

🚀 Como habilitar o módulo consignado:

Vá em:

ERP > Engrenagem > Configurações do PDV > Configurações do PDV (novamente)

→ No final da tela, ative o módulo consignado

→ Depois, sincronize o PDV

💡 Resumo:O consignado é como deixar seus produtos em vitrine alheia — eles estão lá, mas ainda são seus. E com o sistema certo, tudo fica sob controle!

## Troca de Servidor

- Finalizar CPServer (Gerenciador de Tarefas > Detalhes > Finalizar Árvore de Tarefas).
- Desinstalar MongoDB.
- Renomear pasta data para data.old.
- Fechar mesas/comandas e caixa antes.
    - Se não conseguir, usar o console (F12) com a função showBtnPosForceClosure() para forçar o fechamento (veja "Forçar fechamento de caixa pelo ERP (Gerência)"), ou forçar pelo PDV (veja "Forçar fechamento de caixa pelo PDV").
- Desvincular o servidor offline dos PDVs em Ponto de Venda > Cadastro (console → editServerPos()).
- Criar novo servidor no Ponto de Venda > Aplicativos.
- Vincular novo servidor aos PDVs.
- **IMPORTANTE: Lembrando de antes sempre verificar o fechamento de mesas e comandas antes da troca.**

## Forçar fechamento de caixa pelo PDV

No computador servidor, clicar no ícone do cadeado no PDV.

![](../../imagens/ERP-012/img-100.png)

digitar as credenciais de acesso

![](../../imagens/ERP-012/img-101.png)

ir em caixas e clicar para forçar o fechamento

![](../../imagens/ERP-012/img-102.png)

Ponto importante: para forçar o fechamento do caixa pelo PDV, entre sempre com o acesso administrativo do próprio cliente.

## 🎯 Atendimento de Mesas e Comandas no PDV 2 (Windows)

🍽️ Atendimento de Mesas

📍 Caminho: PDV > Mesas

🚦 Status das Mesas por Cores:

- 🟩 Verde: Mesa disponível

- 🟥 Vermelho: Mesa em uso

- 🟨 Amarelo: Mesa aguardando liberação

🧭 Navegando pelo módulo:

- No canto superior esquerdo, você verá o nome ou número da mesa, seguido pelas comandas associadas

- Abaixo, o campo BUSCAR permite localizar produtos digitando o nome

- Ao lado, o campo CÓDIGO DE BARRAS permite buscar produtos bipando (desde que estejam cadastrados com código)

- À esquerda, as CATEGORIAS ajudam a filtrar os produtos por tipo

📋 Visualizando pedidos:

- Clique no botão PEDIDOS para ver tudo que foi lançado naquela comanda

💰 Fechamento da comanda:

Você tem duas opções:

- Fechar apenas a comanda (ela será encerrada, mas o caixa precisa acessar o botão Atendimentos para finalizar o recebimento)

- Fechar e seguir para o PDV para realizar o pagamento imediatamente

🧾 Atendimento de Comandas

📍 Caminho: PDV > Comandas

🆕 Abrindo uma comanda:

- Clique em Comandas

- Visualize comandas abertas que não estão vinculadas a mesas

- Para abrir uma nova, clique em ABRIR ATENDIMENTO

🔗 Personalizando o atendimento:

- Você pode vincular a comanda a uma mesa ou mantê-la individual

- Insira o número ou nome da comanda

- Pode adicionar o nome do cliente

- Relacionar um atendente ou garçom

- Informar o número de pessoas na comanda

💡 O sistema permite dividir o valor da comanda entre os participantes, e essa divisão aparece no resumo da conta e no relatório gerencial

## Habilitar Devolução/Troca

**1 -** Primeiro passo, é necessário habilitar a opção de Devolução/ Troca no ERP, na Engrenagem¹ > Configurações do PDV² > Configurações do PDV³

![](../../imagens/ERP-012/img-103.png)

Após habilitar a troca, é necessário sincronizar o PDV

**2 -** No PDV, com a opção de Devolução/Troca habilitada, vai ser gerado uma nova

## 📲 Como ativar o Add-On do TeamViewer no celular

Imagine que você está destravando uma porta para o suporte remoto funcionar perfeitamente. Aqui vai o passo a passo para liberar o Add-On com estilo:

🔧 1. Acesse as Configurações do seu celular

Abra o app de **Configurações** — é onde tudo começa.

🧭 2. Encontre a opção "Acessibilidade"

Ela pode estar dentro de:

- **Configurações adicionais**
- Ou **Sistema**  
 *(Depende da marca: Samsung, Motorola, Xiaomi, etc.)*
🔍 3. Vá até “Serviços instalados” ou “Apps baixados”

Procure por algo parecido com essas opções dentro da Acessibilidade.

🧩 4. Toque em **TeamViewer Universal Add-On**

Assim que encontrar, toque nele.

✅ 5. Ative a opção

Vai aparecer uma mensagem de aviso.  
 Confirme tocando em **“Permitir”** ou **“OK”**.

🚀 Pronto!

Agora o Add-On está liberado e o suporte remoto pode funcionar sem travas.

## Falha no Google Play Services

🧠 O que é o Google Play Services?

É um serviço essencial que atua nos bastidores do Android. Ele ajuda os aplicativos a se comunicarem com os serviços do Google, como:

Autenticação com sua conta Google

Sincronização de dados

Notificações push

Localização e mapas

Atualizações automáticas de apps

⚠️ O que acontece quando ele para?

Quando esse serviço falha, você pode notar:

Aplicativos travando ou fechando sozinhos

Erros ao tentar abrir a Play Store

Problemas de sincronização com sua conta Google

Notificações que não chegam

🛠️ Como resolver:

Aqui vão algumas soluções simples:

Reinicie o celular — às vezes, isso já resolve.

Atualize o Google Play Services pela Play Store.

Limpe o cache e os dados do Google Play Services nas configurações.

Verifique sua conexão de internet — uma conexão instável pode causar falhas.

Desinstale atualizações do Google Play Services se o erro começou após uma atualização.

## 🎯 Correção de falha de impressão – M10 Pro

(versão apk 1.4.83)

🧩 Etapas de solução:

1️⃣ Feche o caixa

Finalize todas as operações antes de iniciar o processo.

2️⃣ Baixe o instalador

Baixe o instalador do aplicativo na versão 1.4.83 (apk).

3️⃣ Envie para o cliente

Mande o arquivo por e-mail e confirme o recebimento com o cliente.

4️⃣ Desinstale a versão atual

No tablet, remova completamente a versão anterior do aplicativo.

5️⃣ Ative o modo desenvolvedor

Libere o tablet como desenvolvedor para permitir instalações externas.

6️⃣ Crie o aplicativo no PDV

No sistema de ponto de venda, registre o PDV Android como novo aplicativo.

7️⃣ Instale e vincule

Instale a nova versão e vincule corretamente ao sistema.

8️⃣ Verifique o ponto de impressão

Confirme se o endereço está configurado como:

127.0.0.1

🛠️ Dica final: Após concluir tudo, faça um teste de impressão para garantir que o fluxo está funcionando perfeitamente.

## 📱 Atendimento de mesa - aplicativo

📱🍽️ Guia Prático: Como transformar seu celular em um garçom digital com o Atendimento de Mesa Android

Se o restaurante fosse um palco, esse aplicativo seria o ator principal na hora de anotar pedidos com agilidade. Vamos ao passo a passo para colocar esse show em cena:

🔌 1. Conectando os bastidores

Antes de tudo, garanta que os celulares e o servidor estejam na mesma rede Wi-Fi. Sem isso, o espetáculo não começa!

🧑‍💼 2. Primeiro acesso: sincronizando os dados

Ao abrir o app, ele vai pedir:

- Código da empresa

- Usuário

- Senha

🎯 Use o usuário administrador master para essa primeira sincronização.

Você encontra esse usuário no site da CPLUG:

Engrenagem > Dados da Empresa > Usuários (é o primeiro da lista!)

Depois de sincronizar, pode trocar para o usuário que vai operar o app no dia a dia.

🌐 3. Endereço do palco: IP e porta

Agora é hora de informar o IP do servidor e a porta de comunicação.

Esses dados estão no CPServer — aquele ícone azul com três risquinhos que fica perto do relógio do computador.

🔗 4. Conectando ao sistema

Com tudo preenchido, clique em Conectar.

Se os dados estiverem corretos e todos na mesma rede, o app se conecta com sucesso.

📌 Se houver mais de uma empresa cadastrada, o app vai pedir para você escolher qual deseja acessar.

👤 5. Escolha o usuário operacional

Informe o usuário que vai utilizar o aplicativo para atendimento — pode ser o garçom, atendente, etc.

🪑 6. Seleção de mesas

Você verá as mesas disponíveis.

Clique na mesa desejada e informe:

- Número da comanda

- Quantidade de pessoas

- Outras observações, se necessário

📝 7. Hora de anotar o pedido

Com a mesa selecionada, o app mostra os itens disponíveis.

É só ir clicando nos produtos conforme o cliente for pedindo.

✅ 8. Finalizar e enviar

Depois de selecionar todos os itens, confirme o pedido.

Ele será enviado para o sistema e estará pronto para preparo.

💻 9. No PDV: controle total

No seu PDV, a mesa aparecerá como ocupada.

Ali você pode:

- Acompanhar o pedido

- Encaminhar para o balcão

- Realizar o recebimento e fechar a mesa
