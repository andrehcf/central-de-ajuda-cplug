---
title: Como fixar o IP do computador no Windows
description: Fixe o IP do computador servidor e dos caixas no Windows, para o endereço não mudar quando o roteador reinicia e os PDVs não perderem a conexão.
codigo: "INFRA-002"
modulo: Suporte técnico
atualizado: 2026-12-04
---

# Como fixar o IP do computador no Windows

<div class="cplug-meta" markdown>:material-clock-outline: 15 minutos · :material-format-list-numbered: 7 passos · :material-tag-outline: Windows 10 e 11 · ERP 2.0 e ERP Legado · :material-calendar-check: Atualizado em 04/12/2026</div>

Os caixas da loja encontram o computador servidor pelo endereço dele na rede, o **IP**. Se esse endereço muda, os caixas procuram o servidor no lugar errado e perdem a conexão. Com o IP fixo, o endereço fica sempre o mesmo. Exemplo: o roteador reiniciou depois de uma queda de energia, o servidor passou de `192.168.1.50` para `192.168.1.53` e o **Caixa 2** parou de conectar.

## Entenda o conceito

Pense no IP como o número de uma casa na rua: cada aparelho da rede tem o seu, e dois aparelhos não podem usar o mesmo. Normalmente, quem distribui os números é o roteador, e ele pode dar outro número ao computador com o tempo. Fixar o IP é gravar o número no Windows, para ele não mudar mais. Na maioria das vezes, dá para fixar o número que o computador já usa.

| Termo | O que é | Exemplo |
| --- | --- | --- |
| **Endereço IPv4** | O IP do computador na rede da loja. | `192.168.1.50` |
| **Máscara de sub-rede** | Diz quais endereços fazem parte da mesma rede. | `255.255.255.0` |
| **Gateway padrão** | O endereço do roteador, por onde o computador chega à internet. | `192.168.1.1` |
| **DNS** | O serviço que encontra o endereço dos sites pelo nome. Sem ele, os sites não abrem. | `8.8.8.8` (Google) |
| **DHCP** | A distribuição automática de IPs feita pelo roteador. | |

**Quando usar:** no computador servidor da loja, sempre que houver mais de um caixa, e nos caixas secundários (os que se conectam ao servidor).

**Quando não usar:**

- em notebook que sai da loja: com o IP fixo, ele pode ficar sem internet em outra rede;
- em computador de empresa com rede própria, cuidada por um técnico: peça a ele;
- para fixar o IP de uma impressora: isso é feito na própria impressora ou no roteador.

!!! warning "Antes de começar"
    - Um número errado pode deixar o computador **sem internet e sem conexão com os caixas**. Faça fora do horário de movimento. Se tiver dúvida em algum número, fale com o suporte antes.
    - Se os caixas já funcionam, **mantenha o IP que o servidor já usa** (passo 2). Só troque o número combinando com o suporte: o IP novo precisa ser informado também nos caixas.
    - Use um usuário de administrador do Windows.
    - Tenha à mão o contato de quem cuida da rede da loja: o número de cada computador precisa ser **reservado no roteador** (passo 2). Se ninguém cuida, fale com o suporte.

<div class="passos" markdown>

## Anote como a rede está hoje

1. Pressione **Windows + R**, digite `cmd` e pressione **Enter**. Abre uma janela de texto, o Prompt de Comando.
2. Digite `ipconfig` e pressione **Enter**.
3. Podem aparecer vários blocos, um para cada conexão. Procure o que tem o **Gateway Padrão** preenchido: é a conexão em uso. Use o número separado por pontos, como `192.168.1.1`. Se aparecer também um com letras e dois-pontos, ignore. O título do bloco diz se ela é **Ethernet** (cabo) ou **Rede sem Fio** (Wi-Fi).
4. Anote, ou tire uma foto, do **Endereço IPv4**, da **Máscara de Sub-rede** e do **Gateway Padrão**.

## Escolha o IP fixo

**Mantenha o número que o computador já usa:** fixe o mesmo **Endereço IPv4** que você anotou no passo 1. No servidor isso é ainda mais importante: se os caixas já conectam, não é preciso mudar nada neles.

Exemplo, numa rede com gateway `192.168.1.1`:

| Computador | IP de hoje (passo 1) | IP fixo |
| --- | --- | --- |
| Servidor | `192.168.1.50` | `192.168.1.50` |
| Caixa 2 | `192.168.1.51` | `192.168.1.51` |

**Antes de continuar, peça a quem cuida da rede para reservar esses números no roteador.** Sem a reserva, o roteador pode entregar o mesmo número a outro aparelho, e a conexão cai. Se ninguém cuida da rede, fale com o suporte.

Se o IP do servidor já mudou e os caixas pararam, fixe o número que ele usa agora e depois informe esse número nos caixas (veja [Como ligar os PDVs ao servidor pela rede local](pdv-offline-rede-local.md)).

Se precisar mesmo de um número novo, siga estas regras:

- os **três primeiros números** são iguais aos do Gateway Padrão;
- o **último número** fica entre 2 e 254 e não pode ser o do roteador;
- nenhum outro aparelho pode usar esse número, nem um que esteja desligado agora.

Essas regras valem para a máscara `255.255.255.0`. Se a que você anotou for diferente, fale com o suporte antes de escolher um número novo.

## Abra as conexões de rede

Pressione **Windows + R**, digite `ncpa.cpl` e pressione **Enter**. Abre a janela **Conexões de Rede**, com um ícone para cada conexão.

## Abra as propriedades do IPv4

1. Clique com o botão direito na conexão em uso, a mesma do passo 1 (normalmente **Ethernet** ou **Wi-Fi**), e clique em **Propriedades**. Se o Windows pedir autorização, confirme.
2. Na lista, dê dois cliques em **Protocolo IP Versão 4 (TCP/IPv4)**. Clique no nome, sem desmarcar a caixinha ao lado.

Veja qual opção está marcada. Se for **Obter um endereço IP automaticamente**, siga para o próximo passo. Se for **Usar o seguinte endereço IP**, o computador já tem IP fixo: anote os números e fale com o suporte antes de mudar.

## Preencha o IP, a máscara e o gateway

Marque **Usar o seguinte endereço IP** e preencha:

- **Endereço IP:** o IP definido no passo 2. Exemplo: `192.168.1.50`.
- **Máscara de sub-rede:** a mesma que você anotou, normalmente `255.255.255.0`. O Windows costuma preencher sozinho quando você clica no campo. Confira se ficou igual.
- **Gateway padrão:** o mesmo que você anotou. Exemplo: `192.168.1.1`. Se ficar errado, o computador fica sem internet.

## Preencha o DNS e confirme

1. Em **Usar os seguintes endereços de servidor DNS**, preencha com os endereços do Google. Eles são os mesmos em todos os computadores:
    - **Servidor DNS preferencial:** `8.8.8.8`
    - **Servidor DNS alternativo:** `8.8.4.4`
2. Marque **Validar as configurações, se essas tiverem sido alteradas, na saída**. É um pedido para o Windows conferir a conexão.
3. Confira todos os números mais uma vez e clique em **OK**.
4. Na janela de propriedades da conexão, clique em **OK** (ou **Fechar**).

Se o Windows avisar que **o gateway padrão não está no mesmo segmento de rede** e perguntar se deseja salvar, clique em **Não**: algum número foi digitado errado. Confira o IP, a máscara e o gateway. Se aparecer outro aviso que você não entenda, não confirme: tire uma foto e fale com o suporte.

## Confira se ficou certo

1. Abra o `cmd` de novo, digite `ipconfig` e pressione **Enter**. O **Endereço IPv4** deve ser o que você preencheu no passo 5.
2. Abra um site no navegador, para conferir a internet.
3. Se este é o servidor, confira se os caixas conectam. Cada caixa secundário precisa apontar para o IP fixo do servidor (veja [Como ligar os PDVs ao servidor pela rede local](pdv-offline-rede-local.md)).

Se a internet ou os caixas não voltarem, não fique tentando outros números: veja **Como volto ao que era antes?**, logo abaixo.

</div>

!!! tip "Boas práticas"
    - **Comece pelo servidor.** É o endereço dele que os caixas procuram.
    - **Anote o IP de cada computador** numa lista ou numa etiqueta colada na máquina. Ajuda muito quando o roteador é trocado.
    - **Não repita o IP.** Um número para cada computador, caixa e impressora.
    - **Prefira o cabo de rede no servidor.** O IP fixo vale só para a conexão em que foi configurado: se o servidor passar do cabo para o Wi-Fi, o endereço será outro.

## Deu algum problema?

??? question "Como volto ao que era antes?"
    1. Repita os passos 3 e 4 para abrir o **Protocolo IP Versão 4 (TCP/IPv4)**. É normal encontrar **Usar o seguinte endereço IP** marcado: foi você que marcou.
    2. Marque **Obter um endereço IP automaticamente** e **Obter o endereço dos servidores DNS automaticamente**.
    3. Clique em **OK** e, na janela da conexão, em **OK** (ou **Fechar**).
    4. Digite `ipconfig` no `cmd` e compare o **Endereço IPv4** com o que você anotou no passo 1.

    Se este é o servidor e o número ficou diferente do anotado, os caixas podem não encontrá-lo: fale com o suporte.

??? question "Fiquei sem internet depois de fixar o IP"
    Confira, nesta ordem, se o **Gateway padrão**, a **Máscara de sub-rede** e os dois endereços de DNS estão certos. Se não achar o erro, volte ao que era antes (veja a pergunta acima) e fale com o suporte.

??? question "O Windows avisa que o IP já está em uso, ou o ipconfig mostra um número que começa com 169.254"
    Outro aparelho pode estar com esse número. **Se este é o servidor, fale com o suporte antes de trocar:** o número novo precisa ser informado também nos caixas. Nos outros computadores, escolha outro IP, seguindo as regras do passo 2, e repita os passos 3 a 6. É normal encontrar **Usar o seguinte endereço IP** já marcado.

??? question "O ipconfig mostra vários endereços. Qual eu uso?"
    Use o bloco que tem o **Gateway Padrão** preenchido com números separados por ponto, como `192.168.1.1`. Se mais de um bloco tiver, o computador pode estar no cabo e no Wi-Fi ao mesmo tempo: fale com o suporte.

??? question "O Caixa 2 não conecta no servidor depois da mudança"
    Confira se o caixa aponta para o IP fixo do servidor (veja [Como ligar os PDVs ao servidor pela rede local](pdv-offline-rede-local.md)) e se os dois computadores têm os três primeiros números do IP iguais. Se estiver tudo certo, o firewall do Windows pode estar bloqueando a conexão: fale com o suporte e veja [Como desativar o firewall do Windows no servidor e nos caixas](desativar-firewall.md).

??? question "Troquei o roteador da loja e parou de funcionar"
    O roteador novo pode usar outro endereço. Para descobrir qual é, volte o computador para **Obter um endereço IP automaticamente** e para o DNS automático. Depois, faça de novo o passo 1. Se os três primeiros números do **Gateway Padrão** mudaram, refaça o IP fixo do servidor e dos caixas com o suporte.

??? question "Os campos estão bloqueados ou o Windows não deixa salvar"
    Entre com um usuário de administrador do Windows ou peça a quem cuida do computador.

**Relacionados:** [Como ligar os PDVs ao servidor pela rede local](pdv-offline-rede-local.md) · [Como desativar o firewall do Windows no servidor e nos caixas](desativar-firewall.md) · [Como trocar o computador servidor da loja no ERP 2.0](../erp/trocar-servidor-erp2.md) · [Como cadastrar uma impressora de rede direta no ERP 2.0](../perifericos/impressora-rede-erp2.md)

<span class="palavras-chave">ip fixo ip estático fixar ip configurar ip ip mudou ip do servidor servidor pdv caixa secundário caixa não conecta perdeu conexão roteador reiniciou trocou o roteador modem windows 10 windows 11 cmd ipconfig ncpa.cpl conexões de rede ethernet wi-fi protocolo ip versão 4 tcp/ipv4 endereço ipv4 máscara de sub-rede gateway padrão dns google 8.8.8.8 8.8.4.4 dhcp ip em uso conflito de ip 169.254 reservar ip no roteador voltar ip automático rede local sem internet</span>
