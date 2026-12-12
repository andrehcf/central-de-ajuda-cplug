---
title: "Delivery Direto: como funcionam o Robô do WhatsApp e o Gateway de pagamento"
description: "O que o Robô do WhatsApp e o Gateway de pagamento do Delivery Direto fazem, como são ativados e os requisitos de cada um (número, domínio, Meta Business, adquirentes e tokens)."
codigo: "ERP-016"
modulo: Suporte técnico
atualizado: 2026-12-12
---

# Delivery Direto: como funcionam o Robô do WhatsApp e o Gateway de pagamento

<div class="cplug-meta" markdown>:material-book-open-variant: Guia · Consulta · :material-tag-outline: Delivery Direto · Módulos · :material-calendar-check: Atualizado em 12/12/2026</div>

O **Delivery Direto** tem dois módulos que o suporte costuma explicar: o **Robô do WhatsApp**, que atende e vende pelo WhatsApp, e o **Gateway de pagamento**, que recebe pagamentos online pela loja. Esta página resume o que cada um faz e o que a loja precisa ter antes de ativar. Exemplo: a loja quer receber pedidos pelo WhatsApp sem alguém digitando; o caminho é o Robô do WhatsApp.

## Robô do WhatsApp

O robô guia o cliente durante a compra, envia as informações da loja e as atualizações do pedido. Com ele, a loja ganha um canal de vendas, recupera clientes que não fecharam o carrinho, conversa com o cliente pelo painel (sem precisar de um celular) e evita erro de anotação. O Delivery Direto usa a integração oficial do WhatsApp.

**Como funciona:**

1. A loja ativa o módulo do Robô do WhatsApp.
2. A equipe de operações entra em contato para ajudar na configuração.
3. Depois de configurado, a loja divulga o número e começa a receber pedidos por ele.

**Requisitos:**

- Um número de celular ou fixo **sem cadastro** no WhatsApp ou no WhatsApp Business.
- Um **domínio próprio** ativo.
- Uma conta **verificada** no Meta Business Suite.

## Gateway de pagamento

O Gateway liga a loja online à operadora do cartão (adquirente). Quando o cliente compra online, a loja envia a cobrança, o Gateway se comunica com a adquirente, e ela analisa e processa o pagamento para a loja receber.

**Como funciona:** a loja ativa o Gateway e conecta o meio de pagamento (a adquirente) no painel de pagamento online do Delivery Direto, em **Adicionar novo meio de pagamento**.

**Requisitos:**

- Módulo ativo na loja e a adesão paga.
- Conta ativa em uma das adquirentes disponíveis.
- Os dados de integração da adquirente:

| Adquirente | Dados pedidos | Bandeiras no crédito |
| --- | --- | --- |
| **Cielo** | Número do estabelecimento, Merchant Key e Merchant ID | Visa, Mastercard, Diners e Elo |
| **Rede** | PV e Token | Visa, Mastercard, Amex, Diners, Elo e Hipercard |
| **Getnet** | Usuário, Senha, Número do estabelecimento e Número do terminal | Visa, Mastercard, Elo e Hipercard |
| **Stone** | Chave SAK | Visa, Mastercard, Elo e Hipercard |
| **Bin** | User, Password, PEM Password, Cert e Key | Visa, Mastercard e Elo |
| **Adyen** | Confirme com o suporte | Visa, Mastercard, Diners, Elo e Hipercard |

Esses dados dão acesso aos pagamentos da loja: trate como senha e não mande em grupo ou rede social.

**Relacionados:** [Como encontrar os dados das integrações de delivery](dados-das-integracoes.md) · [Como ativar integrações](../../configuracoes/integracoes.md)

<span class="palavras-chave">delivery direto robô do whatsapp robo whatsapp whatsapp oficial meta business suite domínio próprio número sem whatsapp gateway de pagamento pagamento online adicionar novo meio de pagamento adquirente cielo merchant key merchant id rede pv getnet stone chave sak bin adyen</span>
