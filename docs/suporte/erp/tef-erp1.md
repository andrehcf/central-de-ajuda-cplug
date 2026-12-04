---
title: Como configurar o TEF e instalar no PDV no ERP Legado
description: Confira o ID da SITEF, cadastre o terminal na VPN e instale o TEF no PDV, no ERP Legado, para o caixa passar o cartão pelo Pinpad, com o suporte acompanhando.
codigo: "ERP-010"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como configurar o TEF e instalar no PDV no ERP Legado

<div class="cplug-meta" markdown>:material-clock-outline: 20 minutos · :material-format-list-numbered: 9 passos · :material-tag-outline: ERP Legado · TEF · PDV · :material-calendar-check: Atualizado em 04/12/2026</div>

Com o **TEF**, o PDV (o caixa no computador) trabalha junto com o **Pinpad**, o aparelho do cartão ligado ao computador. A configuração tem uma parte no ERP e outra no computador do caixa, e é feita com o suporte acompanhando. Exemplo: a loja contratou o TEF para o caixa 1; com o suporte, você confere o ID e cadastra o terminal no ERP e depois faz a instalação do TEF no PDV.

## Entenda o conceito

| Parte | Onde fica | O que tem |
| --- | --- | --- |
| **SITEF** | **Ponto de Venda > Aplicativos** > o terminal do caixa > **Configurações da SITEF (Opcional)** | O **ID**, o número que identifica a loja no TEF. No PDV, ele aparece como **ID da Empresa**. |
| **VPN** | Na mesma parte do cadastro, em **Configurações da VPN** | O terminal do TEF. A VPN é a ligação protegida entre o caixa e a rede do TEF. |
| **Contrato de cartões** | **Financeiro**, no menu de cima | A operadora e as taxas de cada bandeira. |
| **Instalação do TEF** | No PDV: **Área administrativa > Operações TEF > Instalação** | O gateway (**SITEF** ou **SMARTTEF**), os dados do TEF (como **OTP** e **ID da Empresa**) e o botão **INSTALAR**. |

O **gateway** é o sistema que leva o pagamento do caixa até a operadora do cartão. A **OTP** é um código do TEF, que aparece na tela de instalação do PDV.

O campo **ID** aceita até 8 números, mas pode vir preenchido com 9. Com um número a mais, o TEF pode falhar. Por isso a conferência do ID vem antes da instalação.

**Quando usar:** na primeira configuração do TEF de um terminal, com o suporte acompanhando. **Quando não usar:** se o TEF do terminal já funciona, não mude o ID nem a VPN sem orientação do suporte.

!!! warning "Antes de começar"
    - O TEF precisa estar contratado e liberado para a loja, com uma licença para cada caixa que vai usar. Se ainda não está, fale com o suporte antes de começar.
    - Tenha em mãos o ID que a loja recebeu no credenciamento do TEF. Se não souber qual é, peça ao suporte ou à operadora.
    - Deixe o **Pinpad** ligado no computador do caixa por um cabo USB, com o driver do fabricante instalado. O driver é o programa que faz o Windows reconhecer o aparelho.
    - Tenha um usuário de gerente ou administrador do PDV, para entrar na **Área administrativa**.
    - O TEF é configurado em cada terminal: um dado trocado pode fazer o cartão parar nesse caixa. Faça num horário sem movimento e combine outra forma de receber até terminar.

<div class="passos" markdown>

## Abra o cadastro do terminal

No ERP Legado, no menu de cima, clique em **Ponto de Venda** e depois em **Aplicativos**. Encontre o terminal do caixa pelo nome e abra para editar. Se houver nomes parecidos, confirme com o suporte qual é o do caixa.

## Confira o ID da SITEF

Desça a página até **Configurações da SITEF (Opcional)** e clique para abrir. Conte os números do campo **ID**:

- com **8 números**, compare com o ID do credenciamento. Se for igual, vá para o passo 4. Se for diferente, pare e fale com o suporte;
- com **9 números**, faça o passo 3 com o suporte;
- **vazio ou com outra quantidade**, fale com o suporte antes de seguir.

## Corrija o ID com 9 números

Faça este passo **só com o suporte acompanhando**. A correção usa uma janela técnica do navegador, e mudar outro trecho pode gravar um dado errado no cadastro.

1. Clique com o botão direito **em cima do campo ID** e em **Inspecionar**. A janela técnica abre na linha desse campo.
2. Nessa linha, encontre `value="..."`: é o número que está no campo.
3. Dê dois cliques no número.
4. Apague o **zero que está sobrando**, para ficar com 8 números. O suporte diz qual é o zero: o resultado precisa ser igual ao ID do credenciamento.
5. Pressione **Enter** e confira o número no campo **ID** da página.
6. Pressione **F12**, para fechar a janela técnica.

Se mudou algo por engano, não clique em **Salvar**: recarregue a página com a tecla **F5** e comece de novo.

## Cadastre o terminal na VPN e salve

Um pouco abaixo, em **Configurações da VPN**, veja o que a tela mostra:

- **O botão Cadastrar Terminal:** há licença de TEF livre. Se este caixa já tem um terminal no campo **Terminal (VPN)**, não cadastre outro: fale com o suporte. Se não tem, clique no botão uma vez só, porque cada terminal usa uma licença. Na janela **CRIAR NOVO TERMINAL (GSURF)**, confira se o CNPJ é o da loja. Em **Descrição**, digite um nome que identifique o caixa, como "PDV 1" ou "Caixa Comanda", e clique em **Confirmar**.
- **O aviso "Você atingiu o limite de TEF utilizadas":** não há licença livre, e a tela mostra só o campo **Terminal (VPN)**, para escolher um terminal já cadastrado. Pare e fale com o suporte: o terminal da lista pode ser o de outro caixa.

Antes de salvar, olhe de novo o campo **ID**: ele precisa estar com os 8 números certos. Se voltou a ter 9, refaça o passo 3 com o suporte. Depois, clique em **Salvar**, no fim da página, do lado esquerdo. Sem salvar, a correção do ID se perde. Se aparecer alguma mensagem de erro, anote o texto e fale com o suporte.

## Confira o contrato de cartões

No menu de cima, clique em **Financeiro** e depois em **Contratos de Cartões e Outros**.

![Menu Financeiro aberto, com a opção Contratos de Cartões e Outros marcada em azul](../../imagens/ERP-012/img-081.png){ loading=lazy }

Veja se existe um contrato com o **Provedor** certo para o TEF da loja. Se não existir, crie um. Se o provedor estiver errado, fale com o suporte antes de mudar: o contrato pode estar em uso por outra maquininha. Se não souber qual é o provedor, pergunte também. O passo a passo está em [Como cadastrar o contrato de cartões no ERP Legado](contrato-de-cartoes-legado.md).

## Sincronize o servidor e o PDV

Sincronizar é trazer para o caixa o que mudou no ERP. A ordem importa: primeiro o servidor, depois o PDV.

1. Com o suporte, sincronize o **CPServer**, o aplicativo **Servidor** da CPlug. O ícone dele é azul e fica perto do relógio do Windows. Em loja com vários caixas, ele pode estar em outro computador.
2. No computador do caixa, com o PDV aberto, clique no menu de três barras, no canto de cima, à esquerda, e em **Sincronizar** (atalho **Ctrl + S**). Espere terminar.

## Abra a instalação do TEF

No mesmo menu de três barras, clique em **Área administrativa** (atalho **F11**) e entre com o usuário de gerente ou administrador. No menu da esquerda, abra **Operações TEF** e depois **Instalação**.

## Confira os dados e instale

Confira na tela:

- **Selecione o gateway:** **SITEF** marcado. A tela também oferece **SMARTTEF**, que é outro tipo de TEF e não é o desta página.
- **ID da Empresa:** os mesmos 8 números do passo 2 ou 3.
- **Servidor:** `127.0.0.1`, que quer dizer "este computador".
- **CPF/CNPJ**, **OTP** e **Ponto de Captura:** preenchidos. O **CPF/CNPJ** precisa ser o da loja.
- **Porta** e **Porta USB (opcional):** deixe como estão, a não ser que o suporte peça para mudar.

Se algum dado estiver vazio ou diferente, não digite por conta própria: fale com o suporte.

Se estiver tudo certo e não houver venda em andamento nesse caixa, clique no botão azul **INSTALAR**, no rodapé, e aguarde a mensagem de que a instalação terminou. Não feche o PDV nem desligue o computador enquanto isso. Se aparecer uma mensagem de erro, anote o texto e fale com o suporte.

## Faça a primeira venda no cartão

Com o suporte ainda acompanhando, faça uma venda com a forma de pagamento do cartão integrado. O PDV deve abrir a tela do TEF e pedir para inserir ou aproximar o cartão no Pinpad.

Este pagamento é de verdade: o valor pode ser cobrado no cartão, e a venda pode gerar nota fiscal. Combine antes com o suporte o valor, qual cartão usar e como cancelar depois, se for só para conferir.

</div>

!!! note "No ERP 2.0"
    A VPN fica em outro lugar, em **Dispositivos > Terminais & Dispositivos**. Veja [Como configurar o TEF no ERP 2.0 e instalar no PDV](tef-erp2.md).

!!! tip "Boas práticas"
    - **Use uma descrição que diga qual é o caixa** (ex.: "PDV 1", "Caixa Comanda"), para o suporte achar o terminal certo.
    - **Configure um caixa de cada vez** e só passe para o próximo depois da primeira venda no cartão.
    - **Não clique em Reinstalar OTP nem em Cancelar Terminal**, se aparecerem nas Configurações da VPN, sem o suporte pedir: o TEF do caixa pode parar.

## Deu algum problema?

??? question "O botão Cadastrar Terminal não aparece"
    Ele só aparece quando há licença de TEF livre no plano. Se a tela mostra "Você atingiu o limite de TEF utilizadas", fale com o suporte: pode ser preciso contratar mais uma licença ou liberar o terminal de um caixa que não usa mais o TEF.

??? question "O ID da Empresa continua com 9 números no PDV"
    Abra de novo o terminal no ERP e veja o campo **ID**. Se ele ainda tem 9 números, a correção não foi salva: refaça os passos 3 e 4 com o suporte. Se tem 8, sincronize o servidor e o PDV de novo (passo 6).

??? question "O PDV não pede o cartão no Pinpad"
    Confira se o cabo do Pinpad está bem encaixado no computador. Se só a aproximação falha, veja [Como resolver a falha na aproximação de cartão no PINPAD (SiTef)](../pdv/falha-aproximacao-pinpad.md). Se continuar, fale com o suporte e informe o nome do terminal.

??? question "O PDV mostra erro de comunicação com o Sitef"
    Anote a mensagem e fale com o suporte. Ele confere o ID, o serviço da VPN (GSurf) e o servidor. Não desinstale o TEF por conta própria: isso fica para o último caso, com o suporte.

??? question "Não encontro Operações TEF no PDV"
    Confira se entrou na **Área administrativa** com um usuário de gerente ou administrador. Se a opção não aparecer, fale com o suporte.

??? question "O CNPJ da loja mudou"
    Os dados do TEF precisam ser atualizados e o TEF instalado de novo, com o suporte. Não tente mudar o CNPJ no cadastro do terminal por conta própria.

**Relacionados:** [Como cadastrar o contrato de cartões no ERP Legado](contrato-de-cartoes-legado.md) · [Como configurar o TEF no ERP 2.0 e instalar no PDV](tef-erp2.md) · [Como resolver a falha na aproximação de cartão no PINPAD (SiTef)](../pdv/falha-aproximacao-pinpad.md) · [Como trocar o computador servidor da loja no ERP Legado](trocar-servidor-erp1.md) · [Guia geral de suporte do ERP Legado](suporte-geral-erp1.md)

<span class="palavras-chave">tef erp legado erp 1 versão anterior sitef smarttef gsurf vpn cadastrar terminal criar novo terminal limite de tef utilizadas licença de tef id da empresa id sitef 8 dígitos 9 dígitos zero a mais inspecionar devtools pinpad cartão integrado contrato de cartões otp operações tef instalação instalar área administrativa f11 sincronizar ctrl s cpserver caixa não pede cartão</span>
