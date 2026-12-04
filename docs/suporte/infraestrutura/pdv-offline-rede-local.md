---
title: Como ligar os PDVs ao servidor pela rede local
description: Para os caixas da loja trabalharem sem internet, ligue cada PDV secundário ao IP fixo do computador servidor, pela tela Status do servidor do PDV desktop, porta 12000.
codigo: "INFRA-001"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como ligar os PDVs ao servidor pela rede local

<div class="cplug-meta" markdown>:material-clock-outline: 40 minutos · :material-format-list-numbered: 8 passos · :material-tag-outline: PDV desktop · Rede local · Uso sem internet · :material-calendar-check: Atualizado em 04/12/2026</div>

Os PDVs da loja podem conversar com o computador servidor pela rede de dentro da loja, sem depender da internet. Para isso, cada PDV precisa saber o endereço do servidor. Exemplo: a loja tem o servidor no Caixa 1 e quer que o Caixa 2 continue trabalhando com ele quando a internet cair.

## Entenda o conceito

Termos usados aqui:

| Termo | O que é |
| --- | --- |
| **Rede local** | A ligação entre os computadores da loja, feita pelo roteador (ou modem), por cabo ou Wi-Fi. Ela pode funcionar mesmo quando a internet está fora. |
| **Computador servidor** | O computador que guarda os dados locais da loja e atende os caixas. Nele roda o **CPServer**, o aplicativo Servidor da CPlug. |
| **PDV secundário** | Um caixa instalado em outro computador, que usa o servidor pela rede. |
| **IP** | O endereço de cada computador na rede. Exemplo: `192.168.1.100`. |
| **IP fixo** | Um IP que não muda. Sem ele, o roteador pode trocar o endereço do servidor, e os caixas deixam de encontrá-lo. |
| **Porta** | O número da "entrada" que o servidor usa para atender os caixas. A porta padrão é `12000`. |
| **localhost** | Quer dizer "este mesmo computador". Só serve para o PDV instalado no próprio servidor. |
| **Firewall** | A proteção do Windows, que pode bloquear a conversa entre os computadores. |

**O que muda sem internet.** O PDV não troca dados com o ERP, que fica na nuvem: a sincronização espera a internet voltar. As notas (NFC-e) dependem da emissão em **contingência**, que é o modo de emitir sem conexão com a SEFAZ. Ela precisa estar configurada **antes** de a internet cair. Pagamentos que dependem da internet, como o PIX, também podem parar. Pergunte ao suporte o que continua funcionando na sua loja e combine um plano com a equipe.

**Quando usar:** ao instalar um segundo caixa, ao preparar a loja para quedas de internet ou quando o IP do servidor mudou. **Quando não usar:** se a loja tem um PDV só, instalado no próprio servidor. Ele já usa `localhost`, e não há nada para trocar.

!!! warning "Antes de começar"
    - Deixe o **roteador ligado**, mesmo sem internet: é ele que liga os computadores da loja.
    - O servidor e os PDVs precisam estar **na mesma rede**. Cuidado com a rede Wi-Fi de visitantes, que costuma ser separada.
    - Tenha um usuário de administrador no Windows do servidor e dos PDVs.
    - Faça fora do horário de movimento. Mudanças no IP e no firewall podem derrubar a conexão dos caixas: se não tem prática, faça com o suporte.

<div class="passos" markdown>

## Deixe o IP fixo no servidor e nos PDVs

Configure um IP fixo no servidor e em cada PDV, todos na mesma faixa. Na prática, com a configuração mais comum, os três primeiros números são iguais e só o último muda. Exemplo: servidor `192.168.1.100`, Caixa 2 `192.168.1.101`. Dois computadores não podem ter o mesmo IP.

Se os caixas já funcionam, não troque o IP do servidor sem combinar com o suporte: cada caixa vai precisar do número novo.

O passo a passo está em [Como fixar o IP do computador no Windows](ip-fixo-no-windows.md).

## Anote o IP do servidor

No computador servidor, pressione **Windows + R**, digite `cmd` e pressione **Enter**. Na janela que abrir, digite `ipconfig` e pressione **Enter**. Anote o número da linha **Endereço IPv4**. Se houver mais de um, use o do bloco que tem o **Gateway Padrão** preenchido.

## Confira se o CPServer está funcionando

Ainda no servidor, pressione **Windows + R**, digite `services.msc` e pressione **Enter**. Na lista, procure **CPServerService** e veja, na coluna **Status**, se ele está em execução. Só olhe: não pare nem reinicie o serviço com os caixas em uso. Se ele não estiver em execução, ou não aparecer na lista, fale com o suporte antes de continuar.

## Veja o firewall com o suporte

O firewall do Windows pode bloquear a conversa dos caixas com o servidor, que usa a porta `12000`. Não mude nada nele por conta própria. Fale com o suporte e pergunte:

1. O firewall precisa ser ajustado na minha loja? Em quais computadores?
2. Dá para liberar só a porta `12000`, ou é preciso desativar o firewall?

Desativar deixa o computador menos protegido. Só faça isso se o suporte orientar (veja [Como desativar o firewall do Windows no servidor e nos caixas](desativar-firewall.md)).

## Confira o PDV instalado no servidor

Se o servidor também é um caixa, abra o PDV nele. Na barra de cima, clique no ícone **Status do servidor**, ao lado do sino. Abre a tela de conexão. Confira:

- **IP do servidor:** `localhost`;
- **Porta:** `12000`;
- a mensagem **Você está conectado ao servidor**.

Não mude nada. Com o PDV conectado, os campos ficam desativados mesmo. Clique em **VOLTAR AO INÍCIO**.

## Coloque o IP do servidor no PDV secundário

No outro caixa, abra o PDV e clique no ícone **Status do servidor**. Antes de trocar, anote o que está em **IP do servidor**. Se este caixa já está em uso e conectado a outro endereço, mesmo que seja `localhost`, não troque sozinho: feche as mesas, comandas e entregas abertas e fale com o suporte.

No campo **IP do servidor**, troque `localhost` pelo IP que você anotou no passo 2 (no exemplo, `192.168.1.100`). Deixe a **Porta** em `12000`.

Se os campos não deixarem digitar, veja **Deu algum problema?**, mais abaixo.

## Confira a conexão

Na mesma tela, confira duas coisas:

- o **IP do servidor** é o que você anotou no passo 2 (e não `localhost`);
- aparece a mensagem **Você está conectado ao servidor**.

Se a mensagem não aparecer, veja **Deu algum problema?**, mais abaixo. Se estiver tudo certo, clique em **VOLTAR AO INÍCIO**. Repita os passos 6 e 7 em cada PDV secundário.

## Prepare a emissão de notas sem internet

Peça ao suporte para conferir se a emissão de NFC-e em **contingência** está configurada para a sua loja. Faça isso antes de precisar. Combine também com o contador o que fazer com as notas emitidas nesse modo.

</div>

!!! tip "Boas práticas"
    - **Deixe o IP do servidor anotado** perto dos caixas, junto com a porta `12000`.
    - **Se puder, ligue o servidor e os PDVs por cabo.** O Wi-Fi é mais sujeito a falhas de sinal.
    - **Coloque o roteador e o servidor num nobreak:** se um dos dois desligar, os caixas secundários perdem o servidor.
    - **Quando a internet voltar, confira no ERP** se as vendas e as notas do período estão lá.

## Deu algum problema?

??? question "O PDV secundário não conecta"
    Confira nesta ordem:

    1. O roteador e o servidor estão ligados?
    2. O PDV e o servidor estão na mesma rede?
    3. O IP do servidor ainda é o mesmo que você anotou (passo 2)?
    4. O **CPServerService** está em execução no servidor (passo 3)?
    5. O suporte já conferiu o firewall (passo 4)?

    Se continuar, fale com o suporte e conte o que você já conferiu.

??? question "Os campos IP do servidor e Porta não deixam digitar"
    Com o PDV conectado, os dois campos ficam desativados. Se o IP que aparece já é o do servidor certo, não precisa mudar nada. Se precisa trocar o IP e os campos continuam bloqueados, fale com o suporte.

??? question "Funcionava e parou depois que o roteador foi trocado ou reiniciado"
    O IP do servidor pode ter mudado, ou o roteador novo usa outra faixa de números. Veja o IP atual (passo 2) e compare com o que está no PDV. Se for diferente, refaça o IP fixo (passo 1) e atualize os PDVs secundários (passo 6).

??? question "Posso usar localhost no PDV secundário?"
    Não. `localhost` quer dizer "este mesmo computador", e o servidor está em outro. No PDV secundário, use o IP fixo do servidor.

??? question "A internet caiu. O que eu faço agora?"
    Não desligue o roteador nem o servidor. Clique em **Status do servidor** e veja se o PDV continua conectado. Se a loja já tem a contingência configurada, siga o que foi combinado com o suporte. Se não tem, ou se a nota não sair, fale com o suporte.

??? question "Vendi sem internet e a venda não aparece no ERP"
    A sincronização com o ERP só acontece quando a internet volta. Confira se a internet voltou no servidor e no caixa e espere um pouco. Se a venda continuar sem aparecer, fale com o suporte. Não lance a venda de novo e não desinstale nada.

**Relacionados:** [Como fixar o IP do computador no Windows](ip-fixo-no-windows.md) · [Como desativar o firewall do Windows no servidor e nos caixas](desativar-firewall.md) · [Como centralizar o fechamento de caixa com vários PDVs](../pdv/fechamento-com-varios-pdvs.md) · [Como trocar o computador servidor da loja no ERP 2.0](../erp/trocar-servidor-erp2.md)

<span class="palavras-chave">pdv offline sem internet internet caiu rede local ip fixo ip do servidor status do servidor localhost porta 12000 pdv secundário segundo caixa conectar caixa no servidor cpserver cpserverservice firewall roteador modem contingência nfc-e você está conectado ao servidor não conecta no servidor voltar ao início</span>
