---
title: Como desativar o firewall do Windows no servidor e nos caixas
description: Desative o firewall do Windows, com o suporte acompanhando, quando ele bloqueia a conexão dos caixas com o computador servidor da loja. Entenda o risco antes e saiba como ativar de novo.
codigo: "INFRA-003"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como desativar o firewall do Windows no servidor e nos caixas

<div class="cplug-meta" markdown>:material-clock-outline: 10 minutos · :material-format-list-numbered: 6 passos · :material-tag-outline: Windows 10 e 11 · ERP 2.0 e ERP Legado · :material-calendar-check: Atualizado em 04/12/2026</div>

Às vezes o servidor está ligado, a rede está certa e mesmo assim um caixa não conecta. Um motivo possível é o **firewall do Windows**, que pode bloquear conexões vindas de outros computadores. Desativar o firewall tira esse bloqueio, mas também tira uma proteção do computador. Por isso, faça com o suporte. Exemplo: o caixa instalado no próprio servidor funciona, e o **Caixa 2**, na mesma rede, não encontra o servidor.

## Entenda o conceito

O **firewall** é o porteiro do computador: ele decide quais conexões de fora podem entrar. Cada programa atende numa **porta**, que é como o número de um ramal. O PDV conversa com o computador servidor pela porta `12000`. Se o porteiro barra essa porta, os outros caixas não falam com o servidor.

**O que você perde ao desativar:** sem o firewall do Windows, o porteiro sai da portaria. Outros aparelhos ligados na mesma rede passam a ter mais caminhos para tentar acessar o computador. Isso inclui um notebook com vírus ou o celular de alguém que usa o Wi-Fi da loja. O servidor guarda dados da sua loja: se alguém ou um vírus entrar nele, pode copiar ou apagar esses dados e parar os caixas. O próprio Windows marca a opção como **não recomendado**.

O firewall não é o antivírus. Este manual mexe só no firewall: **deixe o antivírus ligado**.

**Quando usar:** quando um caixa não conecta no servidor, os itens do passo 1 estão certos e o suporte orientou a desativar o firewall.

**Quando não usar:**

- por precaução, se os caixas já conectam;
- em computador que usa redes de outros lugares, como um notebook que sai da loja;
- se os clientes usam o mesmo Wi-Fi dos caixas: separe as redes primeiro;
- para resolver internet lenta ou problema de impressora, sem o suporte pedir.

!!! danger "Antes de começar"
    - **Faça com o suporte acompanhando.** O computador fica menos protegido enquanto o firewall estiver desativado.
    - Pergunte ao suporte se dá para **liberar só a porta do servidor**, sem desativar o firewall inteiro.
    - O Wi-Fi dos clientes precisa ser **separado** da rede dos caixas. Se não souber se é, pergunte a quem cuida da internet da loja.
    - Use um usuário de administrador do Windows.

<div class="passos" markdown>

## Confira se o problema não é outro

Antes de mexer no firewall, confira:

- O computador servidor está ligado, e o serviço **CPServerService** está em execução nele. Veja como olhar em [Como ligar os PDVs ao servidor pela rede local](pdv-offline-rede-local.md).
- O servidor e o caixa estão no mesmo roteador, e os três primeiros números do IP dos dois são iguais. Exemplo: `192.168.1.100` e `192.168.1.101`.
- O IP do servidor não mudou. Veja [Como fixar o IP do computador no Windows](ip-fixo-no-windows.md).
- O caixa aponta para o IP do servidor, na porta `12000` (a tela **Status do servidor**, do PDV, mostra os dois).

Se algum item estiver errado, corrija e teste o caixa de novo. Pode ser que você nem precise mexer no firewall.

## Combine com o suporte

Fale com o suporte, conte o que você já conferiu e pergunte:

1. Dá para liberar só a porta do servidor (`12000`), em vez de desativar o firewall?
2. Se não der, em quais computadores o firewall precisa ser desativado? Normalmente se começa pelo servidor, porque é ele que recebe a conexão dos caixas.
3. Até quando o firewall fica desativado, e quem avisa a hora de ativar de novo?

Só siga para o próximo passo se o suporte orientar.

## Abra o firewall do Windows

No computador que o suporte indicou, pressione **Windows + R**, digite `firewall.cpl` e pressione **Enter**. Abre a janela do firewall. O nome muda conforme a versão do Windows: **Firewall do Windows Defender** ou **Windows Defender Firewall**.

Veja como está cada tipo de rede, privada e pública, e anote ou tire uma foto. Isso ajuda o suporte se for preciso voltar atrás.

**Se o firewall já estiver desativado nas duas, pare aqui:** não é ele que está bloqueando o caixa. Fale com o suporte.

## Abra a opção de ativar ou desativar

No lado esquerdo da janela, clique em **Ativar ou Desativar o Firewall do Windows Defender** (ou **Ativar ou Desativar o Windows Defender Firewall**). Se o Windows pedir autorização, confirme.

## Desative e confirme

A tela tem um bloco para cada tipo de rede: **privada** (redes de casa ou do trabalho) e **pública** (redes de lugares abertos, como um café). O Windows usa o bloco do tipo em que a rede da loja foi classificada.

1. Em **Configurações de rede privada**, marque **Desativar o Firewall do Windows Defender (não recomendado)**.
2. Em **Configurações de rede pública**, marque a mesma opção.
3. Clique em **OK**.

Os nomes podem aparecer um pouco diferentes, como **Configurações de redes privadas** e **Desativar o Windows Defender Firewall (não recomendado)**. Se aparecer também um bloco de **redes de domínio**, o computador faz parte de uma rede de empresa: não mude nada e fale com quem cuida dela.

Depois disso, o Windows pode mostrar avisos de que o firewall está desativado. É esperado.

## Teste o caixa

Volte ao caixa que não conectava e tente de novo.

- **Conectou:** avise o suporte, anote em quais computadores o firewall ficou desativado e a data, e confirme quando isso vai ser revisto.
- **Continua sem conectar:** o problema provavelmente é outro. **Ative o firewall de novo agora**, em todos os computadores em que você desativou: volte à tela do passo 5, marque **Ativar** nos dois blocos e clique em **OK**. Os detalhes estão em **Como ativo o firewall de novo?**, logo abaixo. Depois, siga com o suporte.

</div>

!!! tip "Boas práticas"
    - **Desative só onde o suporte pedir.** Quanto menos computadores sem firewall, melhor.
    - **Separe o Wi-Fi dos clientes** da rede dos caixas. Essa é a proteção mais importante para quem fica sem o firewall.
    - **Mantenha o antivírus ligado e o Windows atualizado.**
    - **Não use o servidor para navegar, abrir e-mails ou instalar programas** que não são do trabalho.
    - **Ative o firewall de novo** quando o suporte disser que ele não precisa mais ficar desativado.

## Deu algum problema?

??? question "Como ativo o firewall de novo?"
    Faça em cada computador em que ele foi desativado:

    1. Pressione **Windows + R**, digite `firewall.cpl` e pressione **Enter**.
    2. No lado esquerdo, clique na opção de ativar ou desativar o firewall (a mesma do passo 4).
    3. Nos dois blocos, marque **Ativar o Firewall do Windows Defender** (ou **Ativar o Windows Defender Firewall**). Não marque a opção de **bloquear todas as conexões de entrada**: ela pode parar os caixas.
    4. Clique em **OK** e confira se os caixas continuam conectando. Se algum parar, fale com o suporte.

??? question "As opções estão bloqueadas"
    O firewall pode ser controlado pelo antivírus instalado ou pelo administrador da rede. Nesse caso, a tela avisa que as configurações são gerenciadas por outro programa ou pelo administrador. Não desinstale o antivírus: fale com o suporte ou com quem cuida do computador.

??? question "Desativei o firewall e o caixa continua sem conectar"
    Ative o firewall de novo e confira outra vez os itens do passo 1. O antivírus também pode ter um firewall próprio. Fale com o suporte e conte o que já foi feito.

??? question "O Windows fica avisando que o firewall está desativado"
    É esperado enquanto ele estiver desativado. Cuidado para não clicar em **Ativar** no aviso sem querer: o firewall volta e pode bloquear os caixas de novo. Se isso acontecer, fale com o suporte.

??? question "Funcionava e voltou a dar erro"
    Abra o `firewall.cpl` e veja se o firewall está ativado de novo. Confira também se o IP do servidor mudou (veja [Como fixar o IP do computador no Windows](ip-fixo-no-windows.md)). Depois, fale com o suporte.

**Relacionados:** [Como ligar os PDVs ao servidor pela rede local](pdv-offline-rede-local.md) · [Como fixar o IP do computador no Windows](ip-fixo-no-windows.md) · [Como trocar o computador servidor da loja no ERP 2.0](../erp/trocar-servidor-erp2.md)

<span class="palavras-chave">firewall desativar firewall desligar firewall ativar firewall firewall do windows defender windows defender firewall firewall.cpl windows 10 windows 11 bloqueio bloqueando porta 12000 liberar porta conexão recusada timeout tempo esgotado caixa não conecta caixa 2 não encontra o servidor pdv secundário servidor rede local rede privada rede pública antivírus segurança</span>
