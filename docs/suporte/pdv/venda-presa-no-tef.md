---
title: Como destravar uma venda presa no TEF que impede a sincronização do PDV
description: "Quando o PDV não sincroniza porque diz que há uma venda em andamento no balcão, o suporte apaga a venda presa pelo console do PDV e sincroniza de novo."
codigo: "PDV-007"
modulo: Suporte técnico
atualizado: 2026-12-12
---

# Como destravar uma venda presa no TEF que impede a sincronização do PDV

<div class="cplug-meta" markdown>:material-clock-outline: 15 minutos · :material-format-list-numbered: 5 passos · :material-tag-outline: PDV desktop · TEF · Console · :material-calendar-check: Atualizado em 12/12/2026</div>

Às vezes uma venda com cartão (TEF) fica presa no balcão: o caixa não consegue terminar nem cancelar, e o PDV não sincroniza, avisando que **existe uma venda em andamento no balcão**. Nesse caso, o suporte apaga essa venda presa da memória do PDV, pelo **console**, e sincroniza de novo. Exemplo: depois de uma queda de internet no meio do pagamento, o caixa 1 não sincroniza mais e repete o aviso de venda em andamento.

## Entenda o conceito

| Termo | O que é |
| --- | --- |
| **Venda presa** | A venda que ficou registrada como "em andamento" no PDV, sem ter sido finalizada nem cancelada. |
| **Console** | A ferramenta técnica do PDV, que mostra o que o programa guarda na memória. Abre com uma **senha técnica**. |
| **Local Storage** | A área da memória do PDV onde fica a venda em andamento, na chave **SALE**. |

Apagar a chave **SALE** tira a venda presa do caixa.

**Quando usar:** o PDV não sincroniza e mostra que existe uma venda em andamento no balcão. **Quando não usar:** se a venda ainda pode ser finalizada ou cancelada pela tela do PDV, faça pela tela. Se o problema é uma transação que passou no cartão mas não foi confirmada no SiTef, veja [Como confirmar uma transação pendente no Portal do Cliente SiTef](transacao-pendente-sitef.md).

!!! danger "Só o suporte da CPlug"
    A **senha técnica** do console é só do suporte da CPlug e não é passada a clientes nem a parceiros. Os outros passos podem ser acompanhados pelo cliente. No console, apague **só** a chave indicada: mexer em outras chaves pode deixar o PDV sem funcionar.

!!! warning "Antes de começar"
    - Confira com o cliente qual venda está presa (valor, forma de pagamento, horário) e se o cartão chegou a ser cobrado. A venda apagada não volta. Se o cliente já pagou no cartão, **não cobre o cartão de novo**: acerte com o suporte como registrar essa venda (veja também [Como confirmar uma transação pendente no Portal do Cliente SiTef](transacao-pendente-sitef.md)).
    - Faça num momento sem movimento nesse caixa.

<div class="passos" markdown>

## Confirme o aviso de venda em andamento

No PDV, clique no menu de **três barras**, no canto de cima, à esquerda, e em **Sincronizar** (atalho **Ctrl + S**). Se aparecer a mensagem de que **existe uma venda em andamento no balcão**, siga os próximos passos. Se a sincronização terminar normalmente, a venda não está presa: pare aqui.

## Instale a versão do PDV indicada pelo suporte

Nas versões mais novas, o console pode não abrir. Por isso, o suporte envia o instalador de uma versão anterior do PDV. Instale por cima da atual e abra o PDV.

## Abra o console

Com o PDV aberto, pressione **Ctrl + Shift + C**. Se a tela para digitar a senha técnica não aparecer, abra os atalhos do sistema e procure a opção **Abrir/Fechar Console**. O suporte digita a senha técnica.

## Apague a venda presa

No console:

1. Clique na aba **Application**.
2. No menu do lado esquerdo, expanda **Local Storage** (clique na seta ao lado) e clique em **File**.
3. Na lista à direita, clique na chave **SALE**.
4. Pressione **Delete** no teclado.
5. Pressione **Ctrl + R** para recarregar o PDV.

## Sincronize de novo

Clique no menu de **três barras** e em **Sincronizar** (**Ctrl + S**). Se a sincronização terminar normalmente, a venda presa saiu e o caixa volta a vender. Depois, confirme com o suporte se o PDV deve voltar para a versão recomendada: não deixe o caixa na versão anterior sem orientação.

</div>

!!! tip "Boas práticas"
    - **Anote os dados da venda presa** antes de apagar, para refazer a venda ou acertar o pagamento depois.
    - **Se acontece sempre**, peça ao suporte para procurar a causa.

## Deu algum problema?

??? question "Ctrl + Shift + C não abre nada"
    Confira se o PDV está na versão indicada pelo suporte (passo 2) e procure a opção **Abrir/Fechar Console** nos atalhos do sistema.

??? question "Não encontro a chave SALE"
    Confira se abriu **Local Storage > File**. Se a chave não estiver na lista, não apague outra: fale com o suporte.

??? question "Mesmo depois de apagar, o aviso de venda em andamento continua"
    Recarregue o PDV com **Ctrl + R**, feche e abra o programa, e sincronize de novo. Se continuar, fale com o suporte.

**Relacionados:** [Como confirmar uma transação pendente no Portal do Cliente SiTef](transacao-pendente-sitef.md) · [Como reinstalar a OTP do TEF quando o PDV mostra "Sem comunicação com SiTef"](reinstalar-otp.md) · [Como resolver a falha na aproximação de cartão no PINPAD (SiTef)](falha-aproximacao-pinpad.md)

<span class="palavras-chave">venda presa venda travada venda em andamento no balcão existe uma venda em andamento pdv não sincroniza tef travado console do pdv ctrl shift c abrir fechar console senha técnica application local storage file chave sale apagar venda downgrade versão anterior ctrl r</span>
