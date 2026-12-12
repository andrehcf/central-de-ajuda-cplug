---
title: Como excluir pedidos de delivery e limpar o KDS no banco do servidor (MongoDB)
description: "Quando pedidos de delivery ou da tela da cozinha (KDS) ficam presos no servidor da loja, o suporte remove esses pedidos pelo MongoDB, no computador servidor."
codigo: "PDV-009"
modulo: Suporte técnico
atualizado: 2026-12-12
---

# Como excluir pedidos de delivery e limpar o KDS no banco do servidor (MongoDB)

<div class="cplug-meta" markdown>:material-clock-outline: 10 minutos · :material-format-list-numbered: 3 passos · :material-tag-outline: PDV desktop · MongoDB · Windows · :material-calendar-check: Atualizado em 12/12/2026</div>

Às vezes um pedido de delivery fica preso na lista do PDV, ou a tela da cozinha (KDS) continua mostrando pedidos que já saíram, e eles não somem pela tela. Esses pedidos ficam guardados no banco de dados do **computador servidor** da loja. Nesse caso, o suporte remove os pedidos direto no banco, pelo **MongoDB**. Exemplo: o pedido de delivery 3350 foi entregue, mas continua aberto em todos os caixas.

## Entenda o conceito

| Termo | O que é |
| --- | --- |
| **MongoDB** | O banco de dados local do servidor da CPlug. Roda no computador servidor, junto com o CPServer. |
| **cplug_offline** | O banco onde o servidor guarda os pedidos e vendas locais. |
| **sales** | A lista (coleção) dos pedidos, entre eles os de delivery. Cada pedido tem um **number**, o número do pedido. |
| **kds** | A lista dos pedidos que aparecem na tela da cozinha. |

Os comandos abaixo apagam pedidos do banco local. **O que é apagado não volta.**

**Quando usar:** um pedido de delivery ou do KDS ficou preso e não sai pela tela do PDV. **Quando não usar:** para apagar **todos** os pedidos do PDV, o caminho é a troca de servidor (veja [Como trocar o computador servidor da loja no ERP 2.0](../erp/trocar-servidor-erp2.md) ou, no ERP Legado, [a troca de servidor no ERP Legado](../erp/trocar-servidor-erp1.md)).

!!! danger "Só com o suporte"
    Faça só com o suporte acompanhando. Um comando digitado errado pode apagar o pedido errado, ou todos os pedidos. Confira cada comando antes de pressionar **Enter**.

!!! warning "Antes de começar"
    - Os comandos são no **computador servidor** da loja (onde está o CPServer), não em qualquer caixa.
    - Anote o **número** de cada pedido de delivery que vai ser removido.
    - Tenha um usuário de administrador no Windows.

<div class="passos" markdown>

## Abra o MongoDB

No computador servidor:

1. Pressione **Windows + R**, digite `cmd` e pressione **Enter**.
2. Digite o comando abaixo e pressione **Enter**. Ele abre a pasta do MongoDB. Se a pasta da versão for outra, troque `3.2` pelo número que aparece em `C:\Program Files\MongoDB\Server`:

    ```
    cd "C:\Program Files\MongoDB\Server\3.2\bin"
    ```

3. Digite `mongo` e pressione **Enter**.
4. Digite `use cplug_offline` e pressione **Enter**.

## Remova os pedidos de delivery

A lista **sales** guarda todos os pedidos, não só os de delivery, e o mesmo número pode aparecer mais de uma vez. Antes de remover, o suporte pode conferir o que tem esse número (troque `3350` pelo número do pedido):

```
db.sales.find({number:3350})
```

Para remover **um** pedido, troque `3350` pelo número do pedido e pressione **Enter**:

```
db.sales.remove({number:3350})
```

Para remover **vários** pedidos de uma vez, coloque os números entre os colchetes, separados por vírgula:

```
db.sales.deleteMany({ number: { $in: [10, 15, 20] } })
```

## Limpe os pedidos do KDS

Para limpar **todos** os pedidos da tela da cozinha, digite e pressione **Enter**:

```
db.kds.remove({})
```

Esse comando apaga todos os pedidos do KDS, não só um.

</div>

Para sair do MongoDB, digite `exit` e pressione **Enter**. Depois, confira no PDV e no KDS se os pedidos saíram. Se ainda aparecerem, sincronize o PDV: no menu de **três barras**, clique em **Sincronizar** (atalho **Ctrl + S**).

!!! tip "Boas práticas"
    - **Confira o número do pedido duas vezes** antes de remover.
    - **Limpe o KDS só com a cozinha avisada:** todos os pedidos da tela somem.
    - **Se acontece sempre**, peça ao suporte para procurar a causa.

## Deu algum problema?

??? question "O cmd diz que o caminho não existe"
    A versão do MongoDB pode ser outra. Abra `C:\Program Files\MongoDB\Server` no Explorador de Arquivos, veja o nome da pasta da versão e use esse nome no comando.

??? question "O comando mongo não é reconhecido"
    Confira se você está no computador servidor e dentro da pasta `bin` do MongoDB (passo 1). Se o MongoDB não estiver instalado nesse computador, o servidor está em outra máquina.

??? question "O pedido continua aparecendo"
    Confira o número digitado e sincronize o PDV. Se continuar, fale com o suporte.

**Relacionados:** [Como trocar o computador servidor da loja no ERP 2.0](../erp/trocar-servidor-erp2.md) · [Como configurar a tela da cozinha (KDS)](../../dispositivos/kds.md) · [Como encontrar os dados das integrações de delivery](../erp/dados-das-integracoes.md)

<span class="palavras-chave">mongodb mongo cplug_offline excluir pedido delivery pedido preso pedido travado apagar pedido limpar kds pedidos presos na cozinha db.sales.remove deletemany db.kds.remove cmd servidor cpserver banco local</span>
