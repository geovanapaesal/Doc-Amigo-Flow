---
description: >-
  O que fazer quando a mensagem aparece com o aviso "Elegibilidade da empresa –
  Problema com pagamento" no Amigo Flow.
icon: message-dollar
---

# Como resolver o erro "Problema com pagamento" da Meta

### O que significa este aviso

Quando uma mensagem aparece no Amigo Flow com o ícone vermelho de erro e o aviso **"Atenção: Elegibilidade da empresa – Problema com pagamento"**, quer dizer que **a Meta bloqueou o envio por um problema na forma de pagamento da conta do WhatsApp Business (WABA) da clínica**.

No código da Meta, esse é o erro **131042 – Business eligibility payment issue**.

{% hint style="info" %}
**Não é um problema do Amigo Flow.** A cobrança das mensagens do WhatsApp é feita pela Meta diretamente à clínica. Só quem administra o portfólio empresarial da clínica na Meta consegue resolver.
{% endhint %}

#### Por que isso aumentou agora

Desde **1º de outubro de 2026**, a Meta também cobra pelas **mensagens de serviço** (respostas enviadas dentro da janela de 24 horas). Cada número tem 1.000 mensagens de serviço gratuitas por mês. Depois disso, ou se a conta não tiver forma de pagamento, a Meta bloqueia os envios.

Muitas clínicas que nunca precisaram cadastrar cartão passaram a ver esse erro.

***

### Causas mais comuns

| Causa                                                               | Como reconhecer                                                                     |
| ------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Nenhuma forma de pagamento na conta do WhatsApp                     | A WABA não mostra cartão em "Como você pagará"                                      |
| Cartão cadastrado no lugar errado                                   | Cartão está na conta de **anúncios** ou no **Meta Pay**, e não na conta do WhatsApp |
| Portfólio empresarial errado                                        | A clínica tem mais de um portfólio e cadastrou o cartão em outro                    |
| Cobrança recusada / saldo em aberto                                 | Aviso de pagamento falho em Cobrança e pagamentos                                   |
| Cartão vencido, sem limite ou bloqueado para compras internacionais | Cobranças recusadas repetidamente                                                   |
| Moeda ou fuso horário não configurados na WABA                      | Mensagem de erro citando moeda                                                      |
| Conta do WhatsApp restrita ou desativada pela Meta                  | Status da WABA diferente de "Ativa"                                                 |

***

### Passo a passo para a clínica

{% hint style="warning" %}
Quem faz estes passos precisa ser **administrador** do portfólio empresarial da clínica na Meta (Business Manager). Se a pessoa não tiver acesso, ela precisa pedir para quem é administrador.
{% endhint %}

{% stepper %}
{% step %}
#### Entre no portfólio empresarial certo

1. Acesse [business.facebook.com](https://business.facebook.com) pelo **computador** (pelo celular algumas opções não aparecem).
2. No canto superior esquerdo, confira se o portfólio selecionado é o **da clínica que usa o Amigo Flow**. Se houver mais de um, troque para o correto.
{% endstep %}

{% step %}
#### Abra Cobrança e pagamentos

1. Vá em **Configurações** (ícone de engrenagem) → **Cobrança e pagamentos**.
   * Atalho: [business.facebook.com/latest/billing\_hub/payment\_methods](https://business.facebook.com/latest/billing_hub/payment_methods)
2. Veja se existe algum aviso de **pagamento com falha** ou **saldo pendente**. Se existir, pague o saldo ou troque o cartão antes de continuar.
{% endstep %}

{% step %}
#### Confira a conta do WhatsApp Business

1. Em **Cobrança e pagamentos**, clique em **Contas** → **Contas do WhatsApp Business**.
2. Localize a conta do WhatsApp da clínica, clique nos **três pontinhos (...)** → **Ver detalhes**.
3. Verifique:
   * O status está **Ativa**?
   * Existe um cartão em **"Como você pagará"**?

Se aparecer **Ativa** e com cartão, vá para o passo 5. Se não, siga para o passo 4.
{% endstep %}

{% step %}
#### Adicione ou troque a forma de pagamento

1. Clique em **Adicionar forma de pagamento**.
2. Escolha **país (Brasil)** e **moeda (BRL)**.
   * ⚠️ A moeda é difícil de trocar depois. Confira antes de salvar.
3. Escolha **cartão de crédito ou débito** e preencha os dados.
   * Recomendação: usar **cartão de crédito da empresa**, liberado para **compras internacionais** e **cobranças recorrentes**. Cartões de débito costumam ser recusados.
4. Salve. A Meta pode fazer uma **pré-autorização temporária** (um valor pequeno que é estornado em alguns dias úteis). Isso é normal.

{% hint style="danger" %}
**Atenção:** o cartão precisa estar vinculado à **conta do WhatsApp Business**. Cartão cadastrado só na conta de anúncios ou no Meta Pay **não resolve**. Adicionar o cartão no portfólio não vincula automaticamente à conta do WhatsApp.
{% endhint %}
{% endstep %}

{% step %}
#### Confira moeda e fuso horário

1. Ainda nos detalhes da conta do WhatsApp Business, confira se **moeda** e **fuso horário** estão preenchidos (BRL e o fuso da clínica).
2. Se estiverem vazios, preencha e salve.
{% endstep %}

{% step %}
#### (Se ainda falhar) Confira as informações fiscais

1. Vá em **Configurações** → **Informações da empresa**.
2. Confira se os dados fiscais da empresa (CNPJ/razão social) estão preenchidos.
{% endstep %}

{% step %}
#### Aguarde e teste

1. Depois de ajustar, aguarde **alguns minutos** até a conta aparecer como **Ativa** com o cartão vinculado.
2. Envie uma mensagem de teste pelo Amigo Flow.

Não é preciso reconectar o WhatsApp no Amigo Flow: assim que a Meta libera a cobrança, os envios voltam a funcionar.

{% hint style="info" %}
Mensagens que falharam **não são reenviadas automaticamente**. Se for importante, a clínica deve reenviar as mensagens que ficaram com erro.
{% endhint %}
{% endstep %}
{% endstepper %}

***

### Quando escalar

Se a clínica fez todos os passos, a conta aparece como **Ativa** com cartão vinculado e o erro continua depois de algumas horas, abra o chamado interno com:

* Nome da clínica e **ID da conta do WhatsApp Business (WABA)**
* Número de telefone afetado
* **Print da tela Cobrança e pagamentos → Contas do WhatsApp Business** (detalhes da conta)
* Print da mensagem com erro no Amigo Flow, com data e hora
* Quais passos a clínica já fez

{% hint style="warning" %}
Se o status da conta do WhatsApp estiver **Restrita**, **Desativada** ou **Suspensa**, não é problema de pagamento: a clínica precisa seguir a notificação de política da Meta (recurso/contestação). Nesse caso, escale direto.
{% endhint %}
