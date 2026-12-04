---
title: Como cadastrar uma impressora de rede direta no ERP Legado
description: Cadastre no ERP Legado a impressora térmica ligada no cabo de rede, informando o IP fixo dela no ponto de impressão, sem driver nem compartilhamento do Windows.
codigo: "PER-003"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como cadastrar uma impressora de rede direta no ERP Legado

<div class="cplug-meta" markdown>:material-clock-outline: 15 minutos · :material-format-list-numbered: 6 passos · :material-tag-outline: ERP Legado · :material-calendar-check: Atualizado em 04/12/2026</div>

A impressora da cozinha ou do bar costuma ficar longe do caixa, ligada só no cabo de rede. Nesse caso, o cadastro aponta direto para o **IP da impressora**, sem driver nem compartilhamento do Windows. Exemplo: a impressora **Cozinha**, no IP `192.168.0.100`.

## Entenda o conceito

No ERP Legado, a impressora usa dois cadastros:

| Cadastro | O que é | Na impressora de rede direta |
| --- | --- | --- |
| **Servidor CPrint** | O cadastro que faz a comunicação entre o sistema e a impressora. Ele trabalha junto com um aplicativo de mesmo nome, instalado no computador. | Um só, o **Local**, com o IP `127.0.0.1` |
| **Ponto de impressão** | A impressora em si. | Um para cada impressora, com o IP dela |

**Um Servidor CPrint basta.** Mesmo com várias impressoras de rede, todas usam o mesmo servidor **Local**. O endereço dele é `127.0.0.1` também quando outros aparelhos usam a impressora. Se a loja já tem esse servidor, não crie outro.

O que vai no campo **Porta ou IP da Impressora** depende de como ela está ligada:

| Como a impressora está ligada | O que vai no campo | Exemplo | Manual |
| --- | --- | --- | --- |
| No cabo de rede, com IP próprio | O IP fixo da impressora | `192.168.0.100` | Este manual |
| Na USB do computador | O caminho do compartilhamento do Windows | `\\127.0.0.1\caixa` | [Como cadastrar uma impressora USB no ERP Legado](impressora-usb-erp1.md) |
| Na rede, mas instalada com driver no Windows | O caminho do compartilhamento do Windows | `\\127.0.0.1\cozinha` | [Como cadastrar uma impressora de rede com driver do Windows no ERP Legado](impressora-spooler-erp1.md) |

Outros termos:

- **127.0.0.1:** o endereço do próprio computador.
- **IP fixo:** um endereço que não muda. Se o roteador trocar o IP da impressora, o cadastro aponta para o endereço errado, e a impressão pode parar de sair.
- **Mesma faixa:** os três primeiros números do IP iguais. Exemplo: computador `192.168.0.50` e impressora `192.168.0.100`.

**Quando usar:** a impressora térmica tem entrada para cabo de rede e IP próprio, e a loja usa o ERP Legado. **Quando não usar:** se a impressora está na USB ou foi instalada com driver no Windows. Nesses casos, use os manuais da tabela acima.

!!! info "Antes de começar"
    - A impressora está ligada pelo cabo de rede no **mesmo roteador** (ou switch, o aparelho que distribui os cabos de rede) do computador do caixa.
    - Você sabe o **IP fixo da impressora**, na **mesma faixa** do computador. Se não souber o IP, veja **Deu algum problema?**.
    - O IP da impressora é fixado na própria impressora ou no roteador. Se não souber fazer, fale com o suporte ou com quem cuida da rede da loja.

!!! warning "A loja já imprime pelo ERP Legado? Não mude o que funciona"
    - Várias impressoras podem usar o mesmo Servidor CPrint. Mudar o IP, a porta ou a versão dele pode fazer essas impressoras pararem de imprimir. Antes, abra cada impressora na aba **Pontos de Impressão** e veja qual servidor ela usa. Na dúvida, fale com o suporte.
    - Antes de alterar qualquer cadastro que já existe, tire uma foto da tela, para poder voltar como estava.
    - Faça as mudanças fora do horário de movimento.

Nos prints, a **seta** ou o **quadrado vermelho** mostra onde você deve clicar ou digitar.

<div class="passos" markdown>

## Abra os Servidores CPrint

No ERP Legado, clique na **engrenagem**, no alto da tela, e em **Configurações do PDV**. Depois, abra a aba **Servidores CPrint**.

![Seta vermelha apontando para a aba Servidores CPrint, nas Configurações do PDV do ERP Legado](../../imagens/ERP-012/img-005.png){ loading=lazy }

Procure na lista um servidor com o IP `127.0.0.1`, normalmente chamado **Local**:

- **Não existe:** clique em **Novo Servidor CPrint**.
- **Já existe:** não crie outro. Clique no ícone de editar dele e, nos próximos dois passos, só confira os dados, sem mudar nada.
- **Existe um chamado Local, mas com outro IP:** não mude o IP dele, porque outras impressoras podem usar esse servidor. Fale com o suporte.

## Confira o aplicativo Servidor CPrint

O Servidor CPrint precisa de um aplicativo com o mesmo nome instalado no computador. O botão para baixar fica na faixa azul, no alto do formulário (veja o print do próximo passo).

- **Já está instalado, e a loja já imprime:** não instale de novo.
- **Não está, ou você não sabe:** antes de baixar, confirme com o suporte em quais computadores ele precisa ficar. Diga quantos caixas vão usar a impressora e se a loja usa o aplicativo de mesas. Depois, abra esta tela em cada computador indicado, clique no botão, baixe e instale.

## Preencha o Servidor CPrint e salve

- **Nome:** **Local**.
- **Endereço IP:** `127.0.0.1`. Não é o IP da impressora: esse vai no passo 5.
- **Porta:** `8081`.
- **Versão:** **2.0**.

Se o servidor é novo, clique em **Salvar**. Se o servidor já existia e algum dado está diferente, não mude: fale com o suporte. Se está tudo igual, saia da tela sem salvar.

![Formulário Novo Servidor CPrint com uma seta no campo Nome e um quadrado vermelho no Endereço IP 127.0.0.1, porta 8081 e versão 2.0](../../imagens/ERP-012/img-006.png){ loading=lazy }

## Abra os Pontos de Impressão

Ainda nas **Configurações do PDV**, abra a aba **Pontos de Impressão** e clique em **Novo Ponto de Impressão**. Se a impressora já estiver na lista, não crie outra: clique no ícone de editar dela e tire uma foto da tela antes de mudar.

## Preencha o ponto de impressão e salve

Alguns campos podem aparecer como opcionais na tela. Para a impressora de rede, preencha todos estes:

- **Nome/Descrição:** como a equipe chama a impressora. Exemplo: **Cozinha**. Se a sua tela mostrar **Nome** e **Descrição** separados, preencha os dois.
- **Impressora:** confirme com o suporte o que colocar aqui, antes de salvar. O campo é para o nome da impressora no computador, e a impressora de rede direta não é instalada no Windows. Se a loja já tem outra impressora de rede direta funcionando, abra o cadastro dela para ver como esse campo foi preenchido, sem mudar nada.
- **Servidor CPrint:** **Local**.
- **Porta ou IP da Impressora:** só o IP fixo da impressora, **sem** as barras invertidas usadas na impressora USB. Exemplo: `192.168.0.100`.
- **Porta da Impressora de Rede:** `9100`.
- **Tipo de Comunicação:** **Acesso Direto**.
- **Fabricante** e **Modelo:** os da impressora. Se o seu modelo não estiver na lista, fale com o suporte.

Clique em **Salvar**.

![Campo Porta ou IP da Impressora destacado no formulário Cadastrar Ponto de Impressão, com o IP 192.168.0.100](../../imagens/ERP-012/img-012.png){ loading=lazy }

O print destaca só o campo do IP. Preencha também os outros campos da lista acima, mesmo os que estão vazios no print.

## Sincronize o PDV e confira a impressão

1. Se a impressora é nova na loja, escolha primeiro o que sai nela: cupom, pedido ou conta da mesa. Veja como na primeira pergunta de **Deu algum problema?**.
2. Em cada caixa, abra o menu de três barras do PDV, no canto de cima, à esquerda, e clique em **Sincronizar** (atalho **Ctrl + S**), para ele receber o cadastro novo.
3. Na próxima venda ou no próximo pedido, confira se a impressão saiu na impressora certa. Se não saiu, veja **Salvei, mas a impressão não sai**, mais abaixo.

</div>

!!! note "No ERP 2.0"
    O cadastro fica em outra tela. Veja [Como cadastrar uma impressora de rede direta no ERP 2.0](impressora-rede-erp2.md).

!!! tip "Boas práticas"
    - **Dê nome pelo lugar**, não pela marca: "Cozinha", "Bar". Fica fácil para a equipe saber qual impressora é qual.
    - **Anote o IP de cada impressora** numa etiqueta colada nela. Ajuda muito quando o roteador é trocado.
    - **Peça a quem cuida da rede** para reservar o IP da impressora no roteador, para nenhum outro aparelho usar o mesmo endereço.

## Deu algum problema?

??? question "Cadastrei a impressora. Como escolho o que sai nela?"
    Depende do que você quer imprimir:

    | O que sai | Onde escolher a impressora |
    | --- | --- |
    | Pedidos de produção (cozinha, bar) | No cadastro de cada produto, em **Estoque > Produtos**, na parte dos pontos de impressão |
    | Conta parcial da mesa ou da comanda | **Engrenagem > Configurações do PDV**, grupo **ATENDIMENTO**, campo **Ponto de Impressão**. É uma escolha só, a mesma para todos os caixas |
    | Notas, relatório gerencial, cupom de troca, sangrias, reforços e fichas de consumo | **Ponto de Venda > Cadastro**, no cadastro do caixa, campo **Ponto de Impressão** |

    Depois de mudar, salve e sincronize o PDV. Nos pedidos, a mudança só vale para os que forem feitos depois de sincronizar. Se não encontrar o campo, fale com o suporte.

??? question "Não sei o IP da impressora"
    Em muitas impressoras de rede, a própria impressora mostra o IP num papel:

    1. Desligue a impressora.
    2. Segure o botão de avanço do papel (geralmente **FEED**).
    3. Com o botão apertado, ligue a impressora e espere o papel sair.

    Procure no papel a linha com o IP. Se não sair nada, veja o manual da impressora ou fale com o suporte.

??? question "Salvei, mas a impressão não sai"
    Confira, nesta ordem:

    1. A impressora está ligada, com papel e com o cabo de rede conectado.
    2. O IP em **Porta ou IP da Impressora** é o mesmo da impressora, sem barras, e a porta é `9100`.
    3. O computador e a impressora estão na mesma faixa de IP.
    4. O ponto de impressão usa o Servidor CPrint **Local**.
    5. O aplicativo **Servidor CPrint** está instalado nos computadores que o suporte indicou.
    6. O PDV foi sincronizado.

    Se tudo estiver certo, fale com o suporte.

??? question "Coloquei o IP da impressora no Servidor CPrint"
    O IP da impressora vai só no ponto de impressão, em **Porta ou IP da Impressora**. Para corrigir o servidor:

    - **Você criou o servidor agora, para esta impressora:** troque o **Endereço IP** para `127.0.0.1`, salve e sincronize o PDV.
    - **O servidor já existia:** volte o IP que estava antes, salve e sincronize o PDV. Se não lembrar qual era, fale com o suporte: outras impressoras podem usar esse servidor.

??? question "Sai por um caixa, mas não sai por outro ou pelo aplicativo de mesas"
    Não mude o IP do servidor **Local**: na impressora de rede direta, ele continua `127.0.0.1`. Sincronize o PDV no caixa que não imprime e confira se ele está na mesma rede da impressora. Se continuar, fale com o suporte para conferir em quais computadores o aplicativo **Servidor CPrint** precisa estar.

??? question "Funcionava e parou depois que o roteador foi trocado ou reiniciado"
    O IP da impressora pode ter mudado. Confira o IP atual e, se for diferente, corrija em **Porta ou IP da Impressora** e sincronize o PDV. Se continuar, fale com o suporte.

??? question "Preciso de um Servidor CPrint para cada impressora de rede?"
    Não. O mesmo servidor **Local** serve para todas. O que muda é o ponto de impressão: um para cada impressora, com o IP dela.

**Relacionados:** [Como cadastrar uma impressora de rede com driver do Windows no ERP Legado](impressora-spooler-erp1.md) · [Como cadastrar uma impressora USB no ERP Legado](impressora-usb-erp1.md) · [Como cadastrar uma impressora de rede direta no ERP 2.0](impressora-rede-erp2.md) · [Como fixar o IP do computador no Windows](../infraestrutura/ip-fixo-no-windows.md) · [Guia geral de suporte do ERP Legado](../erp/suporte-geral-erp1.md)

<span class="palavras-chave">impressora de rede ethernet cabo de rede ip fixo ip da impressora descobrir ip da impressora feed impressora cozinha impressora bar pedido não sai impressora não imprime erp 1 erp legado engrenagem configurações do pdv servidor cprint servidores cprint cprint local novo servidor cprint instalar cprint baixar cprint ponto de impressão pontos de impressão novo ponto de impressão 127.0.0.1 9100 8081 acesso direto sem driver mesma faixa sub-rede roteador trocado sincronizar</span>
