---
title: "Como resolver o erro 3001 (driver em uso) ao instalar a impressora"
description: "Quando a instalação do driver da impressora para no erro 3001, limpe a fila de impressão, remova a impressora e o driver preso no Windows, reinicie e instale de novo como administrador."
codigo: "PER-009"
modulo: Suporte técnico
atualizado: 2026-12-12
---

# Como resolver o erro 3001 (driver em uso) ao instalar a impressora

<div class="cplug-meta" markdown>:material-clock-outline: 15 minutos · :material-format-list-numbered: 4 passos · :material-tag-outline: Windows · Impressora · :material-calendar-check: Atualizado em 12/12/2026</div>

Às vezes, ao instalar ou reinstalar o driver de uma impressora, o Windows para no **erro 3001**: o driver antigo ainda está em uso e não deixa o novo entrar. A solução é limpar a fila de impressão, tirar a impressora e o driver preso do Windows, reiniciar e instalar de novo. Exemplo: ao reinstalar o driver da impressora do caixa, o instalador mostra o erro 3001 e não termina.

## Entenda o conceito

| Termo | O que é |
| --- | --- |
| **Spooler de Impressão** | O serviço do Windows que guarda a fila de impressão e entrega os trabalhos à impressora. |
| **Driver** | O programa do fabricante que ensina o Windows a falar com a impressora. |
| **Pacote de drivers** | Os arquivos do driver que o Windows guarda. Se ficam presos, o instalador novo não consegue substituir. |

**Quando usar:** a instalação do driver da impressora mostra o erro 3001 (driver em uso). **Quando não usar:** se a impressora instala, mas não imprime a página de teste, veja [Como resolver a impressora que não imprime a página de teste do Windows](impressora-sem-pagina-de-teste.md).

!!! warning "Antes de começar"
    - Tenha um usuário de administrador no Windows.
    - Tenha o instalador do driver da impressora (site do fabricante).
    - O passo 4 reinicia o computador: salve o que estiver aberto e não deixe venda em andamento.

<div class="passos" markdown>

## Limpe a fila e reinicie o Spooler

1. Pressione **Windows + R**, digite `services.msc` e pressione **Enter**.
2. Clique com o botão direito em **Spooler de Impressão** e em **Parar**.
3. Abra a pasta `C:\Windows\System32\spool\PRINTERS` e apague os arquivos que estiverem nela (só os arquivos de dentro, não a pasta).
4. Volte em **Serviços**, clique com o botão direito em **Spooler de Impressão** e em **Iniciar**.

## Remova a impressora

Abra as **Configurações** do Windows, em **Impressoras e scanners** (no Windows 11, em **Bluetooth e dispositivos**; no Windows 10, em **Dispositivos**). Clique na impressora e em **Remover** (no Windows 10, **Remover dispositivo**). Também dá para remover pelo **Painel de Controle**, em **Dispositivos e Impressoras**.

## Remova o driver preso

1. Pressione **Windows + R**, digite `printui /s /t2` e pressione **Enter**. Abre a janela **Propriedades do Servidor de Impressão**, na aba **Drivers**.
2. Clique no driver da impressora e em **Remover**.
3. Escolha **Remover driver e pacote de drivers** e clique em **OK**. Confirme as próximas janelas do Windows (**Sim** e, na janela do pacote, **Excluir**).

## Reinicie e instale o driver de novo

Reinicie o Windows, para liberar o que ainda estava preso. Depois, clique com o botão direito no instalador do driver e em **Executar como administrador**. Ao terminar, imprima a página de teste do Windows.

</div>

!!! tip "Boas práticas"
    - **Use sempre o driver do site do fabricante**, na versão do seu Windows.
    - **Instale como administrador**, para evitar travas de permissão.

## Deu algum problema?

??? question "O Windows não deixa apagar os arquivos da pasta PRINTERS"
    Confira se o **Spooler de Impressão** está parado (passo 1). Se continuar, reinicie o computador, pare o Spooler de novo e tente apagar.

??? question "O driver não sai da lista em printui"
    Remova antes a impressora (passo 2) e reinicie o Spooler. Depois, tente remover o driver de novo.

??? question "Depois de instalar, a página de teste não sai"
    Veja [Como resolver a impressora que não imprime a página de teste do Windows](impressora-sem-pagina-de-teste.md).

**Relacionados:** [Como resolver a impressora que não imprime a página de teste do Windows](impressora-sem-pagina-de-teste.md) · [Como cadastrar uma impressora USB no ERP 2.0](impressora-usb-erp2.md) · [Como cadastrar uma impressora de rede com driver do Windows no ERP 2.0](impressora-spooler-erp2.md)

<span class="palavras-chave">erro 3001 driver em uso driver preso não instala driver impressora spooler de impressão services.msc spool printers fila de impressão printui /s /t2 propriedades do servidor de impressão remover driver e pacote de drivers remover dispositivo executar como administrador</span>
