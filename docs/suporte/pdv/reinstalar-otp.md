---
title: "Como reinstalar a OTP do TEF quando o PDV mostra \"Sem comunicação com SiTef\""
description: "Quando o PDV mostra Sem comunicação com SiTef e as conferências básicas não resolveram, desinstale o TEF no PDV, reinstale a OTP no ERP 2.0, instale o TEF de novo e reinicie o serviço GSurf, com o suporte acompanhando."
codigo: "PDV-006"
modulo: Suporte técnico
tela: /dashboard/apps
atualizado: 2026-12-12
---

# Como reinstalar a OTP do TEF quando o PDV mostra "Sem comunicação com SiTef"

<div class="cplug-meta" markdown>:material-clock-outline: 20 minutos · :material-format-list-numbered: 5 passos · :material-tag-outline: PDV desktop · TEF · ERP 2.0 · Windows · :material-calendar-check: Atualizado em 12/12/2026</div>

Às vezes o caixa tenta passar um cartão e o PDV mostra **"SEM COMUNICAÇÃO COM SITEF"**. Se as conferências básicas (serviço GSurf, carga de tabelas, versões e dados do TEF) não resolveram, o suporte pode orientar a **reinstalar a OTP**: o TEF sai do caixa, a OTP é refeita no ERP e o TEF é instalado de novo. Exemplo: no caixa 1, todo pagamento com cartão para em "Sem comunicação com SiTef".

## Entenda o conceito

| Termo | O que é |
| --- | --- |
| **PINPAD** | O aparelho do cartão, ligado ao computador do caixa. |
| **TEF** | O pagamento com cartão integrado ao PDV: o valor da venda vai direto para o PINPAD. |
| **SiTef** | Um dos sistemas de TEF usados com o PDV. |
| **OTP** | A chave de segurança do terminal no TEF. É com ela que o caixa abre a ligação protegida (o túnel) com o SiTef. |
| **GSurf** | O serviço do Windows que mantém esse túnel entre o caixa e o SiTef. |
| **CPServer** | O aplicativo **Servidor** da CPlug, que conversa com os caixas da loja. O ícone dele é azul e fica perto do relógio do Windows. |
| **Carga de tabelas** | A atualização que o PINPAD recebe do TEF antes de aceitar os cartões. |

A mensagem "Sem comunicação com SiTef" costuma indicar que o túnel entre o caixa e o SiTef não está funcionando. Reinstalar a OTP gera de novo a chave que o caixa usa nesse túnel. A ordem dos passos importa, e depois de cada um é preciso sincronizar o servidor e o PDV: assim o ERP e o caixa não ficam com situações diferentes do TEF.

**Sincronizar** é trazer para o caixa o que mudou no ERP. A ordem é sempre esta:

1. **O CPServer:** com o suporte, sincronize o aplicativo **Servidor** da CPlug. Em loja com vários caixas, ele pode estar em outro computador.
2. **O PDV:** no computador do caixa, com o PDV aberto, clique no menu de **três barras**, no canto de cima, à esquerda, e em **Sincronizar** (atalho **Ctrl + S**). Espere terminar.

**Quando usar:** o PDV mostra "Sem comunicação com SiTef" e as conferências de "Antes de começar" não resolveram. **Quando não usar:** se o TEF nunca foi instalado nesse caixa, veja [Como configurar o TEF no ERP 2.0 e instalar no PDV](../erp/tef-erp2.md). Se o problema é só o cartão por aproximação, veja [Como resolver a falha na aproximação de cartão no PINPAD (SiTef)](falha-aproximacao-pinpad.md).

!!! warning "Antes de começar"
    - Faça este procedimento com o suporte acompanhando. O próprio ERP avisa que reinstalar ou cancelar a OTP "fará o TEF do seu terminal parar de funcionar".
    - Enquanto o procedimento não termina, o cartão não passa nesse caixa. Escolha um horário sem movimento, não deixe venda em andamento e combine outra forma de receber.
    - Tenha um usuário de gerente ou administrador do PDV, para entrar na **Área administrativa**, e um usuário de administrador no Windows.
    - Descarte primeiro as causas mais simples:
        - **Serviço GSurf:** veja se ele está **Em execução** no Windows (o passo 5 mostra onde). Se estiver parado, inicie o serviço e tente o cartão de novo antes de reinstalar a OTP.
        - **Carga de tabelas:** peça ao suporte para forçar uma carga de tabelas no PDV, para ver se o servidor do TEF responde.
        - **Versões:** confira se o PDV e o CPServer estão nas versões recomendadas pelo suporte.
        - **Dados do TEF:** veja com o suporte se não mudou nada no cadastro da loja, como número lógico, CNPJ, código de loja ou de terminal, ou a operadora do cartão (adquirente).

Nos prints, o **quadrado vermelho** mostra onde você deve clicar ou digitar.

<div class="passos" markdown>

## Desinstale o TEF no PDV

No PDV, clique no menu de **três barras** e em **Área administrativa** (atalho **F11**). Entre com o usuário de gerente ou administrador. No menu da esquerda, abra **Operações TEF** e depois **Instalação**.

A tela mostra os dados do TEF instalado. No fim dela, clique no botão vermelho **DESINSTALAR** e aguarde terminar, sem fechar o PDV. Se aparecer alguma mensagem de erro, anote o texto e fale com o suporte antes de seguir.

Depois, [sincronize](#entenda-o-conceito) o CPServer e o PDV.

## Abra as Configurações de VPN do terminal no ERP

No ERP, no menu do lado esquerdo, clique em **Dispositivos** e depois em **Terminais & Dispositivos**. Encontre o terminal do caixa pelo nome (a coluna **Categoria** mostra **PDV Desktop**), clique nos **três pontos** no fim da linha e em **Gerenciar métodos de pagamento**.

![Três pontos do terminal e a opção Gerenciar métodos de pagamento destacados](../../imagens/ERP-011/01-gerenciar-metodos.png){ loading=lazy }

Role até o fim, até **Configurações TEF**. Num terminal que já tem TEF, a seção mostra os dados dele: **Terminal**, **ID**, **CNPJ de automação**, **CNPJ do cliente**, **IP do servidor** e **OTP**. Clique em **Configurações de VPN**.

## Reinstale a OTP no ERP

Abre a janela **Configurações de VPN**, com o aviso: "Reinstalar ou cancelar a OTP fará o TEF do seu terminal parar de funcionar. Utilize somente se recomendado pelo suporte especializado."

- **Nome da VPN:** preencha como o suporte indicar. Não invente um nome novo por conta própria.
- **Tipo de ação:** o campo já vem com **Reinstalar**. Confira se continua assim.

Clique em **Salvar**. Se aparecer alguma mensagem de erro, anote o texto e fale com o suporte antes de seguir.

**Nunca escolha Cancelar terminal** neste procedimento: essa opção cancela o terminal do TEF e não serve para refazer a OTP. Se abriu a janela por engano, clique em **Cancelar**: nada é gravado.

Depois, [sincronize](#entenda-o-conceito) o CPServer e o PDV.

## Instale o TEF no PDV de novo

No PDV, abra de novo **Área administrativa > Operações TEF > Instalação**. Em **Selecione o gateway**, confira se **SITEF** está marcado, e se o **Servidor** é `127.0.0.1`. Confira também se **CPF/CNPJ**, **OTP**, **Ponto de Captura** e **ID da Empresa** estão preenchidos: se algum estiver vazio, fale com o suporte antes de seguir. Não altere esses campos por conta própria. Clique em **INSTALAR**.

Depois, [sincronize](#entenda-o-conceito) o CPServer e o PDV.

## Reinicie o serviço GSurf e confira o cartão

No computador do caixa, pressione **Ctrl + Shift + Esc** para abrir o Gerenciador de Tarefas e vá na aba **Serviços**. Encontre o serviço do GSurf (procure por **GSurf** no nome), clique nele com o botão direito e em **Reiniciar**. Espere a coluna **Status** voltar para **Em execução**.

Só depois disso faça um pagamento no cartão para conferir. Esse pagamento é de verdade: combine com o suporte o valor, qual cartão usar e, se for só para conferir, como cancelar depois. Se o PINPAD mostrar uma mensagem de atualização ou de carga de tabelas, aguarde terminar.

</div>

!!! note "No ERP Legado"
    As Configurações da VPN ficam no cadastro do PDV, em **Ponto de Venda > Aplicativos**, e podem mostrar o botão **Reinstalar OTP**. Use só com o suporte. Veja [Como configurar o TEF e instalar no PDV no ERP Legado](../erp/tef-erp1.md).

!!! tip "Boas práticas"
    - **Siga a ordem dos passos** e sincronize depois de cada um. Pular a sincronização pode deixar o ERP e o caixa com situações diferentes do TEF.
    - **Anote a mensagem de erro** do PDV antes de começar: ela ajuda o suporte a achar a causa.
    - **A OTP é uma chave de segurança:** não mande print dela para fora do atendimento.
    - **Se o erro volta com frequência**, não reinstale toda vez: peça ao suporte para procurar a causa.

## Deu algum problema?

??? question "Não aparece o botão DESINSTALAR"
    Se a tela mostra **INSTALAR** em vez de **DESINSTALAR**, provavelmente o TEF não está instalado nesse caixa. Fale com o suporte antes de seguir: pode ser o caso de uma instalação nova, como em [Como configurar o TEF no ERP 2.0 e instalar no PDV](../erp/tef-erp2.md).

??? question "Apareceu erro ao desinstalar, ao salvar a VPN ou ao instalar"
    Não siga para o próximo passo. Anote o texto da mensagem e fale com o suporte, informando em qual passo parou.

??? question "Escolhi Cancelar terminal e salvei"
    Fale com o suporte na hora e conte o que foi salvo. Não tente cadastrar outro terminal por conta própria.

??? question "Na instalação, algum campo está vazio"
    Não preencha por conta própria. Sincronize o CPServer e o PDV e abra a tela de novo. Se continuar vazio, fale com o suporte e diga quais campos faltam.

??? question "Não encontro o serviço GSurf"
    Confira se você está no computador do caixa que tem o TEF. Se o serviço não estiver na lista, fale com o suporte: o TEF desse caixa pode precisar ser instalado de novo.

??? question "Continua \"Sem comunicação com SiTef\""
    Confira se o serviço GSurf está **Em execução**. Para não perder a venda, receba de outra forma. Depois, fale com o suporte e informe o nome do caixa e a mensagem do PDV.

**Relacionados:** [Como configurar o TEF no ERP 2.0 e instalar no PDV](../erp/tef-erp2.md) · [Como configurar o TEF e instalar no PDV no ERP Legado](../erp/tef-erp1.md) · [Como resolver a falha na aproximação de cartão no PINPAD (SiTef)](falha-aproximacao-pinpad.md) · [Como vincular a maquininha Smart TEF ao PDV](vincular-smart-tef.md)

<span class="palavras-chave">otp reinstalar otp reinstalação de otp desinstalar otp instalar otp sem comunicação com sitef sitef não comunica tef parou tef não funciona cartão não passa gsurf serviço gsurf vpn configurações de vpn tipo de ação reinstalar cancelar terminal operações tef instalação desinstalar área administrativa f11 sincronizar cpserver carga de tabelas terminais e dispositivos gerenciar métodos de pagamento configurações tef</span>
