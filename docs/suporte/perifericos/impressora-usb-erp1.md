---
title: Impressora USB no ERP Legado
description: Servidor CPrint e ponto de impressão no ERP Legado para impressora USB, via compartilhamento do Windows.
codigo: "PER-002"
modulo: Suporte técnico
atualizado: 2026-11-12
---

# Impressora USB no ERP Legado

<div class="cplug-meta" markdown>:material-cog-outline: Configuração · :material-tag-outline: ERP Legado · Periféricos · Impressão · :material-calendar-check: Atualizado em 12/11/2026</div>

**Objetivo:** criar o Servidor CPrint e configurar o ponto de impressão no ERP Legado, mapeando a impressora USB pelo compartilhamento do Windows.

!!! info "Antes de começar"
    A página de teste do Windows precisa sair normalmente. Veja [Como resolver a impressora que não imprime a página de teste do Windows](impressora-sem-pagina-de-teste.md).

## Parte 1: nome de compartilhamento no Windows

1. Pressione **Windows + R**, digite `control printers` e pressione **Enter**.
2. Clique com o botão direito na impressora térmica e selecione **Propriedades da Impressora**.
3. Abra a aba **Compartilhamento**.
4. Deixe marcada a caixa **Compartilhar esta impressora**.
5. Copie exatamente o texto do campo **Nome de compartilhamento** (ex.: `caixa`).

## Parte 2: Servidor CPrint no ERP Legado

1. No ERP Legado, clique na **engrenagem > Configurações do PDV > Servidores CPrint**.
2. Clique em **Novo Servidor CPrint** (ou no ícone de editar do servidor) e defina o **Endereço IP** conforme o cenário:
    - **Cenário A (impressão em um único PDV):** a impressora só imprime no computador onde está ligada. Use `127.0.0.1`.
    - **Cenário B (atendimento de mesas ou outro computador):** a impressora recebe do aplicativo de mesas ou de outro caixa. Use o IP de rede da máquina onde ela está ligada via USB (ex.: `192.168.18.200`).
3. Em **Porta**, informe `8081`.
4. Em **Versão**, marque **2.0** e clique em **Salvar**.

!!! tip "Aplicativo Servidor CPrint"
    A tela de edição do servidor tem o botão de download do aplicativo **Servidor CPrint**, que precisa estar instalado no computador onde a impressora está ligada.

## Parte 3: ponto de impressão no ERP Legado

1. Na mesma tela, abra a aba **Pontos de Impressão** e clique em **Novo Ponto de Impressão** (ou no ícone de editar da impressora).
2. Em **Nome/Descrição**, dê um nome ao ponto (ex.: Caixa) e, em **Impressora**, informe o nome da impressora no computador.
3. Em **Porta ou IP da Impressora**, monte o caminho com o IP local e o nome de compartilhamento da Parte 1: `\\127.0.0.1\<nome_do_compartilhamento>` (ex.: `\\127.0.0.1\caixa`).
4. Em **Porta da Impressora de Rede**, informe `9100`.
5. Em **Tipo de Comunicação**, selecione **Acesso Direto**.
6. Em **Servidor CPrint**, selecione o servidor criado na Parte 2.
7. Preencha **Fabricante** (ex.: ELGIN) e **Modelo** (ex.: I9) e clique em **Salvar**.

## Resultado esperado

- O CPrint faz a ponte entre o ERP e a fila do Windows. Ao enviar uma venda ou pedido, a impressão térmica sai na hora pelo caminho configurado.

**Relacionados:** [Como cadastrar uma impressora USB no ERP 2.0](impressora-usb-erp2.md) · [Impressora de rede no ERP Legado](impressora-rede-erp1.md)

<span class="palavras-chave">impressora usb erp 1 legado cprint servidor cprint ponto de impressão compartilhamento 127.0.0.1 9100 8081 acesso direto erp legado</span>
