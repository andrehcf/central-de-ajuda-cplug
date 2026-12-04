---
title: Como resetar o aplicativo do totem
description: Quando o totem de autoatendimento não sincroniza ou o TEF falha, sincronize pelo ERP 2.0 e, se não resolver, limpe os dados no Android, revogue a licença do totem e entre de novo, com o suporte acompanhando.
codigo: "TOTEM-001"
modulo: Suporte técnico
tela: /dashboard/apps
atualizado: 2026-11-30
---

# Como resetar o aplicativo do totem

<div class="cplug-meta" markdown>:material-clock-outline: 15 minutos · :material-format-list-numbered: 7 passos · :material-tag-outline: ERP 2.0 · Totem · TEF · :material-calendar-check: Atualizado em 30/11/2026</div>

Às vezes o totem de autoatendimento para de atualizar produtos, imagens e preços, ou o pagamento pelo TEF falha. Primeiro, tente sincronizar o totem pelo ERP. Se não resolver, o reset limpa o aplicativo no totem e refaz a ligação dele com o ERP, sempre com o suporte acompanhando. Exemplo: o totem da entrada continua mostrando um preço antigo, mesmo depois de a loja mudar o preço no ERP.

## Entenda o conceito

O totem é um aparelho Android com o aplicativo de autoatendimento da CPlug. No ERP, ele aparece em **Dispositivos > Terminais & Dispositivos**, com a categoria **Totem**.

Termos usados aqui:

- **TEF:** o pagamento com cartão integrado ao aparelho.
- **VPN:** a configuração do TEF de cada aparelho, feita no ERP com o suporte (veja [Como configurar o TEF no ERP 2.0 e instalar no PDV](../erp/tef-erp2.md)).
- **Licença:** a ligação entre o cadastro do totem no ERP e o aparelho. **Revogar licença** solta essa ligação.

O reset tem duas partes:

| Onde | O que se faz |
| --- | --- |
| **No totem** (Android) | Fechar o aplicativo e apagar o que ele guardou no aparelho |
| **No ERP** | **Revogar licença** do totem e, se ele usa TEF, conferir a VPN com o suporte |

Para mexer no aplicativo do totem, você precisa da **senha de administrador dos aplicativos**, que fica no ERP, em **Configurações > Dados do negócio** > aba **Definições de uso** > **Senha dos aplicativos**.

**Quando usar:** o totem não sincroniza produtos, imagens ou preços, ou o TEF do totem falha, e **Sincronizar aplicativo** (passo 1) não resolveu. **Quando não usar:** se só um produto está errado, confira primeiro o cadastro do produto.

!!! warning "Antes de começar"
    - Faça o reset com o suporte acompanhando, principalmente se o totem usa TEF.
    - Use o botão **Revogar licença** da página do totem (passo 5). **Não use** o **Revogar licença** de **Dados do negócio**: ele "cancela o acesso de todos os aplicativos de uma só vez".
    - Combine o reset para fora do horário de movimento.

Nos prints, o **quadrado vermelho** mostra onde você deve clicar ou digitar.

<div class="passos" markdown>

## Tente sincronizar o totem pelo ERP

No ERP, no menu do lado esquerdo, clique em **Dispositivos** e depois em **Terminais & Dispositivos**. Na linha do totem (categoria **Totem**), clique nos **três pontos**. Com o suporte acompanhando, clique em **Sincronizar aplicativo**. Depois, confira no totem o produto ou o preço que estava errado. Se continuar errado, siga para o passo 2.

![Três pontos do totem e a opção Sincronizar aplicativo destacados](../../imagens/TOTEM-001/01-sincronizar.png){ loading=lazy }

## Consulte a senha de administrador dos aplicativos

No ERP, clique em **Configurações** e depois em **Dados do negócio** (a tela abre com o título **Dados da empresa**). Abra a aba **Definições de uso**. Em **Senha dos aplicativos**, o campo **Senha do administrador** guarda a senha da área de manutenção dos aplicativos. Use o ícone de olho, no fim do campo, para ver a senha.

Só consulte a senha: não troque nem clique em **Salvar**. Mais abaixo, na mesma aba, há outro **Revogar licença**: não clique nele. Veja mais sobre essa tela em [Como configurar os dados do negócio](../../configuracoes/dados-do-negocio.md).

![Aba Definições de uso e o ícone de olho do campo Senha do administrador destacados](../../imagens/TOTEM-001/02-senha-dos-aplicativos.png){ loading=lazy }

## Feche o aplicativo no totem

Na tela de vendas do totem, toque no logotipo da CPlug, no rodapé, e informe a senha de administrador dos aplicativos. Na área administrativa, toque em **Fechar Aplicativo**.

## Limpe os dados do aplicativo no Android

No totem, abra as **Configurações** do Android e vá em **Aplicativos** (em alguns aparelhos, **Apps e notificações**). Escolha o aplicativo do totem e toque em **Armazenamento** (ou **Armazenamento e cache**). Toque em **Limpar dados** (ou **Limpar armazenamento**) e confirme.

Os nomes mudam de um aparelho Android para outro. Se não encontrar, fale com o suporte.

## Revogue a licença do totem no ERP

Faça este passo só com o suporte acompanhando. No ERP, em **Terminais & Dispositivos**, clique no nome do totem. Na página do totem, clique em **Revogar licença**, no canto de cima, à direita. Se aparecer uma mensagem de confirmação, leia e confirme.

![Botão Revogar licença destacado na página do totem](../../imagens/TOTEM-001/03-revogar-licenca.png){ loading=lazy }

## Confira a VPN do TEF, se o totem usa TEF

Se o pagamento do totem é pelo TEF, peça ao suporte para conferir a VPN do totem: nos **três pontos** do totem, **Gerenciar métodos de pagamento**, seção **Configurações TEF**, botão **Configurações de VPN**. Não salve a VPN sem o suporte pedir. Se o totem não usa TEF, pule este passo.

## Entre de novo no aplicativo do totem

No totem, abra o aplicativo e, com o suporte acompanhando, informe os dados que a tela de entrada pedir. Se ela pedir o **código da empresa**, ele fica em **Configurações > Dados do negócio**, aba **Cadastro**.

</div>

!!! note "No ERP Legado"
    O totem fica em **Ponto de Venda > Aplicativos**, e a VPN em **Configurações da SITEF**. O caminho é outro: faça o reset com o suporte acompanhando.

!!! tip "Boas práticas"
    - **Comece pelo Sincronizar aplicativo**, com o suporte, antes de partir para o reset.
    - **Guarde a senha de administrador dos aplicativos** num lugar seguro, conhecido só pelos responsáveis da loja.
    - **Faça o reset fora do horário de movimento**, com o suporte combinado antes.

## Deu algum problema?

??? question "Não sei a senha de administrador dos aplicativos"
    Veja o passo 2. Se o campo estiver vazio ou você não tiver acesso a **Dados do negócio**, fale com o responsável pela loja ou com o suporte.

??? question "Cliquei no Revogar licença de Dados do negócio por engano"
    Fale com o suporte imediatamente e conte o que foi feito.

??? question "Não encontro a opção de limpar os dados no Android"
    Os nomes mudam conforme o aparelho. Procure pelo aplicativo do totem em **Configurações > Aplicativos** e por **Armazenamento**. Se não encontrar, fale com o suporte.

??? question "Depois do reset, o TEF continua falhando"
    Peça ao suporte para conferir a VPN do totem (passo 6).

??? question "O totem não aceita os dados para entrar de novo"
    Confira o código da empresa em **Dados do negócio**, aba **Cadastro**, e se a licença foi revogada (passo 5). Se continuar, fale com o suporte e informe o nome do totem.

**Relacionados:** [Como configurar o totem de autoatendimento](../../dispositivos/totem.md) · [Como cadastrar um terminal ou dispositivo](../../dispositivos/cadastrar-terminal.md) · [Como configurar os dados do negócio](../../configuracoes/dados-do-negocio.md) · [Como configurar o TEF no ERP 2.0 e instalar no PDV](../erp/tef-erp2.md) · [Configuração e instalação da integração TEF (ERP Legado)](../erp/tef-erp1.md)

<span class="palavras-chave">totem autoatendimento reset resetar totem totem travado totem não sincroniza totem não atualiza preço preço antigo imagens produtos sincronizar aplicativo limpar dados android armazenamento fechar aplicativo senha de administrador dos aplicativos senha dos aplicativos definições de uso revogar licença vpn tef sitef maquininha do totem código da empresa</span>
