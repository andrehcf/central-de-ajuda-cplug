---
title: Como confirmar uma transação pendente no Portal do Cliente SiTef
description: "Quando a venda foi concluída no PDV, mas o pagamento com cartão não foi confirmado no SiTef, a loja confirma a transação pendente no Portal do Cliente SiTef."
codigo: "PDV-008"
modulo: Suporte técnico
atualizado: 2026-12-12
---

# Como confirmar uma transação pendente no Portal do Cliente SiTef

<div class="cplug-meta" markdown>:material-clock-outline: 5 minutos · :material-format-list-numbered: 4 passos · :material-tag-outline: PDV desktop · TEF · SiTef · :material-calendar-check: Atualizado em 12/12/2026</div>

Às vezes a venda é concluída normalmente no PDV, até com o cupom fiscal emitido, mas o pagamento com cartão fica **pendente** no SiTef: por segurança ou por um motivo técnico, ele não é confirmado sozinho. Nesse caso, a loja precisa confirmar a transação à mão, no **Portal do Cliente SiTef**. Exemplo: a venda das 14h saiu com cupom, mas não aparece como confirmada no relatório do TEF.

## Entenda o conceito

| Termo | O que é |
| --- | --- |
| **SiTef** | Um dos sistemas de TEF usados com o PDV. Leva o pagamento do caixa até a operadora do cartão. |
| **Transação pendente** | O pagamento que passou no cartão, mas não recebeu a confirmação final no SiTef. |
| **Portal do Cliente SiTef** | O site do SiTef onde a loja consulta e confirma as transações. |

Confirmar a transação faz o TEF reconhecer a venda. Assim o valor registrado no PDV e o valor processado pela operadora do cartão ficam iguais.

**Quando usar:** a venda foi concluída no PDV e a transação aparece como pendente no SiTef. **Quando não usar:** se a venda ficou presa no PDV e impede a sincronização, veja [Como destravar uma venda presa no TEF que impede a sincronização do PDV](venda-presa-no-tef.md).

!!! warning "Antes de começar"
    - **Só a loja consegue confirmar:** o acesso ao Portal do Cliente SiTef é da loja. O acesso do suporte da CPlug não tem essa permissão. O suporte orienta, e a loja faz.
    - Tenha o login da loja no Portal do Cliente SiTef.
    - Anote os dados da venda (data, hora, valor e forma de pagamento) para achar a transação certa.

<div class="passos" markdown>

## Entre no Portal do Cliente SiTef

Acesse o Portal do Cliente SiTef com o login da loja.

## Abra o relatório de transações pendentes

No portal, abra o relatório de **transações pendentes**.

## Encontre a venda

Localize a transação pela data, hora e valor da venda.

## Confirme a transação

Confirme manualmente a transação. Depois, confira se ela saiu da lista de pendentes. Os nomes dos menus e as imagens de cada tela estão no artigo do SiTef indicado abaixo.

</div>

O passo a passo com imagens está no artigo do SiTef: [Como confirmar uma transação pendente no Portal SiTef?](https://atendimento.swfast.com.br/hc/pt-br/articles/25625493295771-Como-confirmar-uma-transa%C3%A7%C3%A3o-pendente-no-Portal-SiTef)

!!! tip "Boas práticas"
    - **Confira as transações pendentes no fim do dia**, para não acumular diferença entre o PDV e a operadora.
    - **Confirme só a transação da venda certa:** confira valor e horário antes.

## Deu algum problema?

??? question "A loja não tem o login do Portal do Cliente SiTef"
    Fale com quem contratou o TEF da loja. O suporte da CPlug não tem esse login.

??? question "Não encontro a venda no relatório"
    Confira a data e o valor. Se a transação não estiver pendente, ela já pode ter sido confirmada ou desfeita. Na dúvida, fale com o suporte com os dados da venda.

**Relacionados:** [Como destravar uma venda presa no TEF que impede a sincronização do PDV](venda-presa-no-tef.md) · [Como reinstalar a OTP do TEF quando o PDV mostra "Sem comunicação com SiTef"](reinstalar-otp.md) · [Como configurar o TEF no ERP 2.0 e instalar no PDV](../erp/tef-erp2.md)

<span class="palavras-chave">transação pendente sitef portal do cliente sitef confirmar transação venda não confirmada tef pendente divergência valor adquirente cupom emitido cartão relatório de transações pendentes swfast</span>
