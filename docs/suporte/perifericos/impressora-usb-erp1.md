---
title: Como cadastrar uma impressora USB no ERP Legado
description: Compartilhe no Windows a impressora térmica ligada na USB e cadastre no ERP Legado o Servidor CPrint e o ponto de impressão com o caminho do compartilhamento.
codigo: "PER-002"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como cadastrar uma impressora USB no ERP Legado

<div class="cplug-meta" markdown>:material-clock-outline: 15 minutos · :material-format-list-numbered: 7 passos · :material-tag-outline: ERP Legado · :material-calendar-check: Atualizado em 04/12/2026</div>

A impressora do caixa costuma ficar ligada no cabo USB do próprio computador. Para o ERP Legado imprimir nela, você dá um nome de compartilhamento para a impressora no Windows e cadastra esse caminho no ERP. Exemplo: a impressora **Caixa**, uma Elgin I9 ligada na USB, compartilhada no Windows com o nome `caixa`.

## Entenda o conceito

No ERP Legado, a impressora usa dois cadastros:

| Cadastro | O que é | O que ele guarda |
| --- | --- | --- |
| **Servidor CPrint** | O cadastro que faz a comunicação entre o sistema e a impressora. Ele trabalha junto com um aplicativo de mesmo nome, instalado no computador. | O endereço (IP) de um computador |
| **Ponto de impressão** | A impressora em si. | O nome, o caminho da impressora e qual Servidor CPrint ela usa |

O endereço do Servidor CPrint não é, necessariamente, o do computador servidor da loja. Na impressora USB, é o do computador onde ela está ligada.

**O caminho da impressora** tem o formato `\\127.0.0.1\nome_do_compartilhamento`:

- `127.0.0.1` é o endereço do próprio computador.
- O **nome de compartilhamento** é o nome que o Windows dá à impressora compartilhada. Exemplo: `caixa`, que forma o caminho `\\127.0.0.1\caixa`.

**O IP do Servidor CPrint** depende de quem vai imprimir nela:

| Quem imprime nesta impressora | Endereço IP do Servidor CPrint |
| --- | --- |
| **Cenário A:** só o computador onde ela está ligada | `127.0.0.1` |
| **Cenário B:** também o aplicativo de mesas ou outro caixa | O IP de rede do computador onde ela está ligada. Exemplo: `192.168.18.200` |

**Quando usar:** a impressora térmica está ligada na USB de um computador com Windows, e a loja usa o ERP Legado.

**Quando não usar:** se a impressora está ligada no cabo de rede, com IP próprio (veja [Como cadastrar uma impressora de rede direta no ERP Legado](impressora-rede-erp1.md)), ou se é de rede e foi instalada com driver no Windows (veja [Como cadastrar uma impressora de rede com driver do Windows no ERP Legado](impressora-spooler-erp1.md)).

!!! info "Antes de começar"
    - A impressora está instalada no Windows, e a página de teste do Windows sai normalmente. Se não sair, veja [Como resolver a impressora que não imprime a página de teste do Windows](impressora-sem-pagina-de-teste.md).
    - Se o Windows pedir permissão, use um usuário de administrador ou peça a quem cuida do computador.
    - No **cenário B**, o computador da impressora precisa ter IP fixo, para o endereço não mudar. Veja [Como fixar o IP do computador no Windows](../infraestrutura/ip-fixo-no-windows.md).

!!! warning "A loja já imprime pelo ERP Legado? Não mude o que funciona"
    - Várias impressoras podem usar o mesmo Servidor CPrint. Mudar o IP, a porta ou a versão dele pode fazer essas impressoras pararem de imprimir. Antes, abra cada impressora na aba **Pontos de Impressão** e veja qual servidor ela usa. Na dúvida, fale com o suporte.
    - Antes de alterar qualquer cadastro que já existe, tire uma foto da tela, para poder voltar como estava.
    - Faça as mudanças fora do horário de movimento.

Nos prints, a **seta** ou o **quadrado vermelho** mostra onde você deve clicar ou digitar.

<div class="passos" markdown>

## Compartilhe a impressora no Windows

No computador onde a impressora está ligada:

1. Pressione **Windows + R**, digite `control printers` e pressione **Enter**.
2. Clique com o botão direito na impressora térmica e em **Propriedades da impressora**. Se abrir a tela **Impressoras e scanners**, clique na impressora e depois em **Propriedades da impressora**.
3. Na aba **Geral**, anote o nome da impressora. Exemplo: `ELGIN i9`. Você vai usar esse nome no passo 6.
4. Na aba **Compartilhamento**, marque **Compartilhar esta impressora**.
5. No campo do nome de compartilhamento, use um nome curto, sem espaços nem acentos. Exemplo: `caixa`. Se a impressora já estava compartilhada, mantenha o nome: outro cadastro pode estar usando. Anote exatamente como ficou, porque uma letra diferente faz a impressão não sair.
6. Clique em **OK**.

## Abra os Servidores CPrint

No ERP Legado, clique na **engrenagem**, no alto da tela, e em **Configurações do PDV**. Depois, abra a aba **Servidores CPrint**.

![Seta vermelha apontando para a aba Servidores CPrint, nas Configurações do PDV do ERP Legado](../../imagens/ERP-012/img-005.png){ loading=lazy }

Veja se já existe um servidor com o endereço que você precisa:

- **Não existe:** clique em **Novo Servidor CPrint**.
- **Já existe:** não crie outro. Clique no ícone de editar dele e, nos próximos dois passos, só confira os dados, sem mudar nada.

## Confira o aplicativo Servidor CPrint

O Servidor CPrint precisa de um aplicativo com o mesmo nome instalado no computador. O botão para baixar fica na faixa azul, no alto do formulário (veja o print do próximo passo).

O aplicativo precisa estar instalado **no computador onde a impressora está ligada**:

- **Já está instalado:** não instale de novo.
- **Não está:** abra esta tela nesse computador, clique no botão, baixe e instale.
- **Não sabe se está, ou tem dúvida no instalador:** fale com o suporte.

## Preencha o Servidor CPrint e salve

- **Nome:** um nome que ajude a reconhecer o servidor. Exemplo: **Local**, no cenário A, ou **Computador do caixa 1**, no cenário B.
- **Endereço IP:** `127.0.0.1` no cenário A, ou o IP de rede do computador da impressora no cenário B (ex.: `192.168.18.200`).
- **Porta:** `8081`.
- **Versão:** **2.0**.

Se o servidor é novo, clique em **Salvar**. Se o servidor já existia e algum dado está diferente, não mude: fale com o suporte. Se está tudo igual, saia da tela sem salvar.

![Formulário Novo Servidor CPrint com uma seta no campo Nome e um quadrado vermelho no Endereço IP 127.0.0.1, porta 8081 e versão 2.0](../../imagens/ERP-012/img-006.png){ loading=lazy }

O print mostra o cenário A.

## Abra os Pontos de Impressão

Ainda nas **Configurações do PDV**, abra a aba **Pontos de Impressão** e clique em **Novo Ponto de Impressão**. Se a impressora já estiver na lista, não crie outra: clique no ícone de editar dela e tire uma foto da tela antes de mudar.

## Preencha o ponto de impressão e salve

Alguns campos podem aparecer como opcionais na tela. Para a impressora USB, preencha todos estes:

- **Nome/Descrição:** como a equipe chama a impressora. Exemplo: **Caixa**. Se a sua tela mostrar **Nome** e **Descrição** separados, preencha os dois.
- **Impressora:** o nome da impressora no Windows, exatamente como você anotou no passo 1. Exemplo: `ELGIN i9`.
- **Servidor CPrint:** o servidor do passo 4. Exemplo: **Local**.
- **Porta ou IP da Impressora:** o caminho do compartilhamento. Exemplo: `\\127.0.0.1\caixa`. Ele começa com `\\127.0.0.1\` também no cenário B.
- **Porta da Impressora de Rede:** `9100`, mesmo sendo uma impressora USB.
- **Tipo de Comunicação:** **Acesso Direto**.
- **Fabricante** e **Modelo:** os da impressora. Exemplo: **ELGIN** e **I9**. Se o seu modelo não estiver na lista, fale com o suporte.

Clique em **Salvar**.

## Sincronize o PDV e confira a impressão

1. Se a impressora é nova na loja, escolha primeiro o que sai nela: cupom, pedido ou conta da mesa. Veja como na primeira pergunta de **Deu algum problema?**.
2. Em cada caixa, abra o menu de três barras do PDV, no canto de cima, à esquerda, e clique em **Sincronizar** (atalho **Ctrl + S**), para ele receber o cadastro novo.
3. Na próxima venda ou no próximo pedido, confira se a impressão saiu na impressora certa. Se não saiu, veja **Salvei, mas a impressão não sai**, mais abaixo.

</div>

!!! note "No ERP 2.0"
    O cadastro fica em outra tela. Veja [Como cadastrar uma impressora USB no ERP 2.0](impressora-usb-erp2.md).

!!! tip "Boas práticas"
    - **Dê nome pelo lugar**, não pela marca: "Caixa", "Caixa 2". Fica fácil para a equipe saber qual impressora é qual.
    - **Use o mesmo nome no compartilhamento e no ponto de impressão** quando der (ex.: `caixa` e **Caixa**): ajuda a conferir o caminho depois.
    - **No cenário B, deixe o computador da impressora ligado** enquanto a loja funciona: é ele que recebe a impressão.

## Deu algum problema?

??? question "Cadastrei a impressora. Como escolho o que sai nela?"
    Depende do que você quer imprimir:

    | O que sai | Onde escolher a impressora |
    | --- | --- |
    | Notas, relatório gerencial, cupom de troca, sangrias, reforços e fichas de consumo | **Ponto de Venda > Cadastro**, no cadastro do caixa, campo **Ponto de Impressão** |
    | Conta parcial da mesa ou da comanda | **Engrenagem > Configurações do PDV**, grupo **ATENDIMENTO**, campo **Ponto de Impressão**. É uma escolha só, a mesma para todos os caixas |
    | Pedidos de produção (cozinha, bar) | No cadastro de cada produto, em **Estoque > Produtos**, na parte dos pontos de impressão |

    Depois de mudar, salve e sincronize o PDV. Nos pedidos, a mudança só vale para os que forem feitos depois de sincronizar. Se não encontrar o campo, fale com o suporte.

??? question "Salvei, mas a impressão não sai"
    Confira, nesta ordem:

    1. A impressora está ligada, com papel e com o cabo USB firme, e a página de teste do Windows sai.
    2. O caminho em **Porta ou IP da Impressora** tem o nome de compartilhamento exatamente como está no Windows, e o campo **Impressora** tem o nome que aparece na aba **Geral**.
    3. O ponto de impressão usa o Servidor CPrint certo.
    4. O aplicativo **Servidor CPrint** está instalado no computador da impressora.
    5. O PDV foi sincronizado.

    Se tudo estiver certo, fale com o suporte.

??? question "Sai pelo caixa, mas não sai pelo aplicativo de mesas ou pelo outro caixa"
    Veja o **Endereço IP** do Servidor CPrint desta impressora. O `127.0.0.1` é para quando só o computador dela imprime. Para os outros aparelhos imprimirem, o servidor precisa ter o IP de rede desse computador (cenário B). Para trocar:

    1. Na aba **Pontos de Impressão**, abra cada impressora e veja qual Servidor CPrint ela usa.
    2. **Se só esta impressora usa o servidor:** anote o IP atual, abra o servidor no ícone de editar, troque o IP e salve.
    3. **Se outras impressoras usam o mesmo servidor:** não mude o IP dele. Crie outro Servidor CPrint com o IP de rede e escolha esse servidor só nesta impressora. Na dúvida, fale com o suporte.
    4. Sincronize o PDV em todos os caixas.

    Confira também se o computador está ligado e na mesma rede. Se continuar, fale com o suporte: o firewall do Windows pode estar bloqueando.

??? question "O outro caixa imprimia e parou depois que o roteador reiniciou"
    O IP do computador da impressora pode ter mudado. Compare o IP atual dele com o do Servidor CPrint. Se o servidor tiver o IP antigo desse computador, corrija no Servidor CPrint, salve e sincronize o PDV nos caixas. Para ver o IP atual e para não acontecer de novo, veja [Como fixar o IP do computador no Windows](../infraestrutura/ip-fixo-no-windows.md).

??? question "O cadastro antigo tem localhost no caminho. Está errado?"
    Não. No começo do caminho (`\\localhost\caixa`), `localhost` é o próprio computador, igual a `127.0.0.1`. No fim (`\\127.0.0.1\localhost`), é o nome de compartilhamento da impressora, um nome que o suporte costuma usar. Se está funcionando, deixe como está.

??? question "Não aparece a aba Compartilhamento"
    Confira se abriu **Propriedades da impressora** (e não **Preferências de impressão**). Se o Windows pedir permissão, use um usuário de administrador. Se aparecer um erro ao compartilhar, tire uma foto da mensagem e fale com o suporte.

??? question "A impressora está ligada no totem, e não no caixa"
    O cadastro é diferente: em **Porta ou IP da Impressora** vai só a palavra `USB`. Faça com o suporte acompanhando.

**Relacionados:** [Como cadastrar uma impressora de rede direta no ERP Legado](impressora-rede-erp1.md) · [Como cadastrar uma impressora de rede com driver do Windows no ERP Legado](impressora-spooler-erp1.md) · [Como cadastrar uma impressora USB no ERP 2.0](impressora-usb-erp2.md) · [Como resolver a impressora que não imprime a página de teste do Windows](impressora-sem-pagina-de-teste.md) · [Guia geral de suporte do ERP Legado](../erp/suporte-geral-erp1.md)

<span class="palavras-chave">impressora usb cabo usb impressora do caixa impressora térmica impressora não imprime cupom não sai erp 1 erp legado engrenagem configurações do pdv servidor cprint servidores cprint novo servidor cprint instalar cprint baixar cprint ponto de impressão pontos de impressão novo ponto de impressão compartilhamento compartilhar impressora nome de compartilhamento control printers 127.0.0.1 localhost 9100 8081 acesso direto aplicativo de mesas outro caixa impressora compartilhada entre caixas sincronizar elgin i9</span>
