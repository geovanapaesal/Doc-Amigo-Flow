---
icon: messages
---

# Central de Atendimento

### Visão geral

Reformulamos a central de atendimento do Amigo Flow. Nela, a equipe da clínica conversa com pacientes e leads de diferentes canais em um só lugar. Hoje são WhatsApp e Instagram.

Sem sair da central, você pode:

* organizar as conversas por fila e na ordem que faz sentido para a sua rotina;
* acompanhar quem está conduzindo cada atendimento: o agente de IA ou uma pessoa da equipe;
* saber de onde veio cada conversa: um envio automático, uma campanha, um anúncio ou uma resposta ao seu story;
* agir em várias conversas de uma vez;
* encontrar qualquer trecho de uma conversa em segundos;
* consultar o perfil do contato;
* resolver demandas como agendar, criar tarefa ou enviar um orçamento.

Veja aqui o tour guiado:

{% embed url="https://drive.google.com/file/d/1qZ4PsDwL21guKpsznr7aVmdtjaUFue59/view?usp=drive_link" %}



### Conceitos importantes

* **Conversa:** troca de mensagens com um contato em um canal.
* **Contato:** quem está do outro lado. Pode ser Paciente, quando já tem cadastro no Amigo Clinic, Lead, quando ainda não tem, ou um Contato, quando é alguém sem vínculo com o sistema.
* **Etiqueta:** marcação do contato criada pela clínica, como "orçamento aberto" ou "black friday".
* **Tema:** classificação do assunto da conversa, escolhida de uma lista definida pela clínica, como Agendamento, Orçamento ou Financeiro.
* **Origem:** como o atendimento começou. Por exemplo, o contato respondeu a um envio automático, a uma campanha, a um anúncio ou ao story da clínica.

### 1. Filas de atendimento

As conversas ficam separadas em filas. Assim, você vê primeiro o que precisa da sua ação.

| Fila                | O que mostra                                                      |
| ------------------- | ----------------------------------------------------------------- |
| Minhas conversas    | Atendimentos atribuídos a você                                    |
| Com o agente        | Atendimentos conduzidos pelo agente de IA                         |
| Em aguardo          | Conversas que ainda não têm atendente responsável                 |
| Todos               | Todos os atendimentos ativos da clínica, com seleção por setor    |
| Histórico           | Conversas encerradas                                              |
| Envios sem resposta | Mensagens enviadas pela clínica que o contato ainda não respondeu |

Cada fila mostra um contador com o número de conversas, e a fila aberta fica destacada em azul. Quando uma fila está vazia, uma mensagem explica o motivo. Em Minhas conversas, por exemplo, você vê "Nenhum atendimento em andamento" até assumir a primeira conversa.

Sem nenhuma conversa aberta, o painel central mostra atalhos com o número de conversas em aguardo, com o agente e em envios sem resposta, além do botão **Nova conversa**. É um resumo rápido do que pede a sua atenção.

<figure><img src="../../.gitbook/assets/image (84).png" alt=""><figcaption></figcaption></figure>

##### Envios sem resposta (novo)

Nesta fila você acompanha as mensagens que a clínica enviou e que o contato ainda não respondeu. Assim, a recepção decide quando insistir ou mudar a abordagem, sem misturar esses envios aos atendimentos em andamento.

Ela fica logo abaixo das filas de atendimento, separada por um divisor, com ícone de avião de papel e contador cinza com o total de conversas.

##### Quais conversas aparecem

* Toda conversa em que a última mensagem foi enviada pela clínica por **campanha**, **envio em massa** (planilha), **envio automático** (confirmação, orçamento em aberto, aniversariantes, pós-atendimento etc.) ou **envio manual**.
* Assim que o contato responde, a conversa sai da fila na hora e passa para as filas de atendimento.
* Conversas em que o contato já respondeu não entram, mesmo que a última mensagem seja da clínica.
* Cada envio fica na fila por até 7 dias. Finalizar o atendimento não tira a conversa da fila.
* A fila mostra os envios de toda a clínica, não só os seus. Como o envio manual abre um atendimento com você, essa conversa também aparece em **Minhas conversas**.
* O link de telemedicina enviado automaticamente pelo agendamento não entra. Se alguém da equipe enviar o link, ele entra como envio manual.

##### O que cada item mostra

* o contato;
* a mensagem enviada ("Você: …");
* quando ela foi enviada;
* o ícone de origem. Passe o mouse para ver o nome da campanha, do envio automático ou de quem enviou manualmente;
* o status do envio, conforme o retorno do WhatsApp: **Lido**, **Entregue**, **Enviado** ou **Não entregue** (em vermelho).

##### Filtros da fila

* No topo da lista, os filtros rápidos **Todos · Campanhas · Automáticos · Manuais** separam os envios pela origem, cada um com seu contador.
* Combine os filtros rápidos com a busca e com os filtros de etiquetas, contas e origem. Nesta fila, o filtro de origem considera a origem do envio: dá para escolher uma campanha específica ou um tipo de envio automático.
* Os filtros de tema, atendente e situação não aparecem aqui, porque descrevem o atendimento, não o envio.
* A lista fica sempre em **Mais recentes**, pela data do último envio sem resposta.

##### Ao abrir a conversa

Uma mensagem de sistema mostra a origem e a mensagem enviada, como "Enviado manualmente por…" ou "Conversa iniciada por automação · Orçamento". Se a janela de 24 horas estiver fechada, o rodapé só oferece o envio de um novo modelo aprovado. Veja mais em **7. Janela de atendimento do WhatsApp**.

### 2. Lista de conversas

Cada conversa aparece em três linhas, sempre alinhadas, para você bater o olho e entender o atendimento:

1. **Quem é:** foto do contato (ou o avatar padrão, quando não há foto), nome do contato ou telefone, ícone do canal (WhatsApp ou Instagram) e ícone de origem. À direita, o selo com a quantidade de etiquetas.
2. **O que foi dito:** trecho da última mensagem. À direita, o indicador de mensagens não lidas.
3. **Quem conduz:** o responsável pelo atendimento (o agente Flow ou uma pessoa da equipe) e o horário da última mensagem.

Conversas não lidas ficam em destaque: nome em negrito, mensagem mais escura e horário em azul. Na fila Em aguardo, o horário aparece em vermelho, para você ver na hora quem espera há mais tempo.

#### Ícone de origem

O quadradinho colorido ao lado do nome conta como o atendimento começou. Passe o mouse sobre ele para ver a origem e chegue à conversa já sabendo o contexto.

| Origem                 | Quando aparece                                                                                |
| ---------------------- | --------------------------------------------------------------------------------------------- |
| Envio automático       | O contato respondeu a uma mensagem automática da clínica, como uma confirmação ou um lembrete |
| Campanha               | O contato respondeu a uma campanha                                                            |
| Anúncio                | O contato chegou por um anúncio                                                               |
| Respondeu ao seu story | O contato respondeu a um story do Instagram da clínica                                        |
| Manual                 | A equipe iniciou a conversa                                                                   |
| Paciente iniciou       | O contato mandou a primeira mensagem                                                          |

#### Etiquetas na lista

O selo roxo mostra quantas etiquetas o contato tem. Clique nele para ver quais são, sem abrir a conversa.

A lista se atualiza sozinha quando chegam novas mensagens, sem precisar recarregar a página. Um destaque visual indica atendimentos que passaram do prazo de resposta configurado pela clínica.

### 3. Ordene a lista do seu jeito (novo)

Cada recepção tem a sua rotina. Por isso, agora você escolhe a ordem das conversas, e a ordenação ativa fica sempre visível. Você sabe exatamente por que cada conversa está onde está.

| Ordenação                | Ideal para                               | Como funciona                                                                           |
| ------------------------ | ---------------------------------------- | --------------------------------------------------------------------------------------- |
| Momento da transferência | Seguir a ordem de chegada ao atendimento | Pelo momento em que a conversa foi transferida para o atendimento                       |
| Mais recentes            | Acompanhar o que acabou de acontecer     | A última interação, do contato ou da clínica, vem no topo                               |
| Aguardando há mais tempo | Zerar a fila de quem espera resposta     | Quem espera resposta há mais tempo vem no topo. Conversas já respondidas vão para o fim |
| Não lidas primeiro       | Não deixar nenhuma mensagem para trás    | Conversas com mensagens não lidas no topo, das mais recentes para as mais antigas       |
| Por status               | Ver a fila por situação                  | Conversas em aguardo primeiro, depois as em atendimento                                 |

Para escolher:

1. Clique no menu **…** no topo da lista e escolha **Ordenar por**.
2. Escolha uma opção. A lista se reorganiza na hora.
3. Quer manter sempre assim? Marque **Usar sempre esta ordenação**. A preferência fica salva para você, em cada fila, mesmo em outro dia ou em outro dispositivo.

E para a lista nunca "fugir" de você:

* enquanto o cursor estiver sobre a lista, as conversas não mudam de lugar. Um aviso de novas atualizações deixa você atualizar quando quiser;
* a conversa aberta continua aberta, mesmo que mude de posição;
* a ordenação salva funciona junto com o filtro padrão: a lista já abre filtrada e ordenada do seu jeito.

<figure><img src="../../.gitbook/assets/image (85).png" alt="" width="285"><figcaption></figcaption></figure>

### 4. Busca e filtros

Você pode buscar pelo nome ou pelo telefone do contato, ou por uma palavra da mensagem, dentro da fila selecionada. Também pode filtrar por:

* canal;
* etiquetas;
* tema;
* origem;
* responsável.

Ao combinar filtros, aparecem apenas as conversas que atendem a todos eles. O botão de filtros fica azul e mostra quantos estão ativos, e cada filtro vira um chip acima da lista. Clique no "x" de um chip para remover só aquele filtro, ou em **Limpar** para remover todos. A busca e os filtros continuam aplicados quando você troca de fila.

#### Filtro padrão (novo)

Trabalha sempre com o mesmo recorte, como só o Instagram ou só uma etiqueta? Salve esse recorte como o seu padrão. Ao aplicar os filtros, marque **Manter estes filtros sempre aplicados**. A partir daí, eles já vêm ligados sempre que você abrir a central.

Para mudar o padrão, ajuste os filtros e aplique de novo com a opção marcada. Para deixar de usar, desmarque a opção e aplique.

<figure><img src="../../.gitbook/assets/image (86).png" alt="" width="563"><figcaption></figcaption></figure>

### 5. Seleção de conversas em massa (novo)

Finalizar, transferir ou classificar várias conversas de uma vez ficou mais rápido. Escolha a ação e o fluxo dela abre na hora, sem passo extra. As conversas marcadas ficam destacadas em azul claro, para você conferir tudo antes de agir.

1. No menu **…** do topo da lista, escolha **Selecionar conversas**.
2. Marque as conversas, ou use **selecionar todas**. A barra de seleção mostra quantas estão marcadas.
3. Em **Escolher ação**, escolha o que fazer:
   * **Finalizar conversas:** encerra os atendimentos selecionados;
   * **Transferir:** passa as conversas para outro setor ou atendente;
   * **Adicionar tema:** classifica o motivo do atendimento.
4. Para sair do modo de seleção, clique no **X** da barra.

<figure><img src="../../.gitbook/assets/image (87).png" alt="" width="281"><figcaption></figcaption></figure>

### 6. Iniciar uma conversa

Use **Nova conversa** para falar com um contato que ainda não escreveu para a clínica:

1. Busque o contato.
2. Escolha o canal no painel lateral.

No Instagram, só é possível iniciar uma conversa quando a janela de 72 horas está aberta, ou seja, quando o contato enviou mensagem há menos de 72 horas. Essa é uma regra da Meta.

Uma conversa só entra em Minhas conversas quando você inicia o atendimento de fato:

* **Janela do WhatsApp aberta:** aceitar a conversa já inicia o atendimento.
* **Janela do WhatsApp encerrada:** escolha um modelo de mensagem aprovado para retomar o contato.

Se a clínica ainda não tem WhatsApp conectado, a central mostra o passo a passo para conectar a conta.

### 7. Janela de atendimento do WhatsApp

A Meta define uma janela de 24 horas, contadas a partir da última mensagem do contato. Na conversa, você vê se essa janela está aberta e quanto tempo falta para ela encerrar.

* **Janela aberta:** você pode enviar mensagens livres, áudios e anexos.
* **Janela encerrada:** o campo de mensagem dá lugar à seleção de modelos aprovados. Você vê uma prévia do modelo já preenchida com os dados do contato.

Para enviar com segurança:

* só aparecem para seleção os modelos aprovados pela Meta;
* se o contato pediu para não receber mensagens, o envio fica bloqueado e você vê um aviso;
* se um envio falhar, você vê o motivo, como janela encerrada ou número inválido.

Para criar novos modelos e enviá-los para aprovação da Meta, use o fluxo de Campanhas.

### 8. Agente de IA e equipe na mesma conversa

Na lista e na conversa, você sempre vê quem está conduzindo o atendimento: o agente Flow ou uma pessoa da equipe.

#### Contexto antes de assumir (novo)

Quando uma conversa está com o agente ou foi transferida e espera alguém, o rodapé mostra um card com o botão **Assumir conversa** e duas abas:

* **Resumo:** quem transferiu e o motivo, ou um resumo do que o agente Flow já conversou com o contato;
* **Nota interna:** a última nota deixada pela equipe.

Assim, você entra no atendimento sabendo exatamente onde ele parou, sem ler o histórico inteiro.

#### Quem conduz

* **Assumir:** com um clique, o atendimento passa para você e o agente é pausado. Assim, o contato não recebe respostas duplicadas.
* **Pausa automática:** o agente também passa a conversa para a equipe quando o contato pede atendimento humano, quando o assunto sai do que ele foi configurado para atender ou quando ele atinge o limite de tentativas.

#### Transferências

Você pode transferir uma conversa para outro atendente ou para um setor e, se quiser, registrar o motivo. A conversa vai para a fila de quem recebeu a transferência. Se o responsável ficar indisponível, a conversa volta para Em aguardo depois do tempo configurado pela clínica.

#### Notas internas

As notas internas têm visual diferente das mensagens e nunca são enviadas ao contato. Mencione uma pessoa da equipe para notificá-la, com acesso direto à conversa.

O histórico da conversa registra, com data e horário, quem assumiu, transferiu, pausou o agente ou encerrou o atendimento.

### 9. Etiquetas e temas

#### Etiquetas: organizam o contato

* Ficam vinculadas ao contato e permanecem até alguém removê-las.
* Servem para filtrar a base e montar públicos em Campanhas.
* Cada contato pode ter até 10 etiquetas. Assim, a classificação continua objetiva e fácil de usar em filtros e campanhas.
* Administradores criam, renomeiam, mesclam e arquivam etiquetas. Atendentes podem sugerir novas etiquetas para aprovação.
* Antes de criar uma etiqueta, o sistema sugere etiquetas parecidas, para evitar duplicidade.
* Etiquetas aplicadas por automações têm identificação própria e indicam a regra que as aplicou.

#### Temas: classificam o assunto da conversa

* Uma conversa pode ter mais de um tema, adicionado inclusive durante o atendimento.
* A lista de temas é definida pelos administradores da clínica.
* Ao encerrar uma conversa, o agente de IA pode sugerir um tema. A sugestão só é aplicada depois que alguém da equipe confirma.
* A clínica pode exigir pelo menos um tema para encerrar o atendimento. Essa opção vem desligada por padrão.
* Precisa classificar várias conversas de uma vez? Use a seleção em massa e escolha **Adicionar tema**.

### 10. Busca dentro da conversa&#x20;

Encontre mensagens e atendimentos sem percorrer toda a conversa. Você localiza palavras e trechos no histórico do paciente e vai direto a um atendimento por data, para retomar valores, orçamentos e combinados sem sair do atendimento.

A busca da lista, no item 4, ajuda a encontrar uma conversa. Já a busca dentro da conversa localiza o conteúdo do atendimento aberto.

<figure><img src="../../.gitbook/assets/image (97).png" alt="" width="375"><figcaption></figcaption></figure>

#### Buscar na conversa

Em Meus chats, abra a conversa do paciente e clique na lupa **Buscar na conversa**, no cabeçalho, ao lado das ações de atendimento. A barra aparece acima das mensagens.

* Digite uma palavra ou um trecho com pelo menos dois caracteres.
* A busca considera o histórico inteiro, inclusive mensagens antigas que ainda não aparecem na tela.
* Encontra mensagens do paciente, da equipe e do Agente Flow, além de notas internas e legendas de imagens, vídeos e documentos.
* Não diferencia maiúsculas nem acentos. Por exemplo, “orcamento” encontra “orçamento”.

#### Navegue pelos resultados

* Os trechos encontrados ficam destacados em amarelo claro, e o resultado selecionado recebe um destaque mais forte. A conversa rola até ele.
* O contador **X de Y** mostra sua posição entre os resultados. A busca começa pelo mais recente.
* Use **Anterior (▲)** para ir aos resultados mais antigos e **Próximo (▼)** para voltar aos mais recentes. A navegação para no primeiro e no último resultado.
* No teclado, **Enter** vai para o próximo resultado mais antigo, **Shift + Enter** volta para o mais recente e **Esc** fecha a busca.
* Se o conteúdo não for encontrado, a barra mostra **Nenhum resultado**.
* Ao fechar a busca ou trocar de conversa, o termo e os destaques são limpos.

#### Ir para uma data

Na barra de busca, clique no calendário para abrir **Ir para uma data** e consultar o histórico sem rolar a conversa inteira.

* Use as setas para navegar entre o mês da primeira conversa com o paciente e o mês atual.
* Os dias com atendimento aparecem em negrito e podem ser selecionados. Dias sem atendimento ficam desabilitados.
* Selecione um dia e clique em **Ir para a data** para ir ao início do atendimento daquela data, mesmo que seja preciso carregar mensagens antigas. Para sair sem navegar, clique em **Cancelar**.
* O cartão **Atendimento iniciado** ajuda a identificar o atendimento, com o tema e quem o finalizou, quando essas informações estiverem disponíveis.

#### Últimas conversas

Abaixo do calendário, **Últimas conversas** reúne até três atendimentos mais recentes do paciente, com data e tema. Clique em um deles para ir direto ao início daquele atendimento.

#### Volte às mensagens mais recentes

Enquanto você consulta um trecho antigo do histórico, novas mensagens não entram naquele trecho. O botão **Ir para as mais recentes** sinaliza a chegada de uma nova mensagem. Clique nele para voltar às mensagens atuais e continuar o atendimento.

### 11. Ações a partir da conversa

Resolva a demanda sem sair do atendimento:

* **Criar tarefa:** defina prazo e responsável. A tarefa aparece em Meu dia de quem for o responsável.
* **Criar oportunidade:** o formulário já abre com o contato preenchido, e o sistema avisa se existir uma oportunidade parecida.
* **Agendar consulta:** use o botão Agendar no perfil do contato para marcar o atendimento no painel ao lado da conversa, com a disponibilidade real da agenda. Se o contato for um lead, o cadastro vem antes. Veja o passo a passo abaixo.
* **Enviar documento ou orçamento:** envie e acompanhe a situação pela conversa.
* **Criar anotação no prontuário:** disponível apenas para pacientes.

Cada ação fica registrada na conversa, com acesso direto ao item criado. Quando uma ação não está disponível para leads, o botão aparece desabilitado com uma explicação.

##### Agendar pelo perfil do contato (novo)

Marque o atendimento sem sair da conversa. O botão **Agendar**, no perfil do contato, abre o agendamento no próprio painel lateral, com a disponibilidade real da agenda do Amigo Clinic. Ao terminar, o paciente já pode receber a confirmação na mesma conversa.

<figure><img src="../../.gitbook/assets/image (102).png" alt=""><figcaption></figcaption></figure>

**1. Cadastro (somente para leads)**

Se o contato ainda é um lead, o agendamento começa pelo cadastro do paciente. Paciente já cadastrado vai direto para o agendamento.

* Os dados que o lead já tem vêm preenchidos e marcados com **Do lead**.
* Nome completo e celular são obrigatórios. Os demais campos seguem as regras de cadastro de pacientes da clínica.
* A origem do lead passa para o cadastro do paciente. Assim, a conversão continua atribuída nos relatórios.
* Clique em **Cadastrar e continuar**. A conversa registra que o lead foi cadastrado como paciente.
* Precisa corrigir algo? Clique em **Cadastro**, no topo do painel. Os dados continuam preenchidos, e avançar de novo não cria um cadastro duplicado.

**2. Agendamento**

<figure><img src="../../.gitbook/assets/image (103).png" alt=""><figcaption></figcaption></figure>

1. **Tipo de atendimento:** escolha o tipo, como consulta, avaliação ou retorno. O calendário e os horários aparecem depois dessa escolha.
2. **Unidade (opcional):** deixe em Todas as unidades ou escolha uma unidade para filtrar as vagas.
3. **Pagamento:** se o paciente tem convênio no cadastro, o painel já abre em **Convênio**, com esse convênio selecionado. Sem convênio, abre em **Particular**.
4. **Profissional:** vem em **Qualquer profissional**. Escolha um profissional para ver só as vagas dele.
5. **Data:** o calendário já vem aberto. Ponto verde indica dia com vagas, e ponto amarelo, dia com poucas vagas. Dias sem vaga ficam desabilitados.
6. **Horário:** filtre por **Manhã** ou **Tarde**. Os horários aparecem agrupados por profissional e unidade, e a duração segue a configuração da agenda.
7. **Observação (opcional):** clique em **Adicionar observação** para deixar um recado no agendamento.

O resumo no rodapé mostra data, horário, profissional, unidade e pagamento. Confira e clique em **Confirmar agendamento**.

Ao confirmar:

* o agendamento entra na agenda do Amigo Clinic e aparece no perfil do contato, em Atendimentos;
* a conversa registra uma mensagem de sistema com o agendamento e quem o fez;
* com **Enviar confirmação nesta conversa** ligado, o paciente recebe na conversa o tipo, a data, o horário, o profissional e a unidade do agendamento.

A opção de confirmação vem desligada quando a clínica já tem a mensagem automática de pós-agendamento ativa. Assim, o paciente não recebe duas confirmações. Você pode mudar a opção antes de confirmar. Se a janela de 24 horas do WhatsApp estiver encerrada, a confirmação não é enviada.

**3. Procedimentos e pagamento**

Depois de confirmar, o painel mostra o resumo do agendamento e os procedimentos do tipo de atendimento.

* Adicione ou remova procedimentos e ajuste o valor de cada um. O total é somado automaticamente.
* Em atendimento particular, use **Enviar link de pagamento** para gerar a cobrança no Amigo Pay e enviá-la na conversa. O botão fica disponível quando o total é maior que zero. Em convênio, o botão não aparece.
* Para mudar data, horário ou profissional, clique em **Editar**. A mensagem ao paciente avisa que o agendamento foi alterado. Se o atendimento foi alterado no Amigo Clinic enquanto o painel estava aberto, a edição não é salva e o painel avisa.
* Clique em **Concluir** para voltar ao perfil do contato.

Encaixes continuam sendo feitos pela agenda do Amigo Clinic.

### 12. Perfil do contato

O painel ao lado da conversa reúne nome, foto, telefone, e-mail, cidade e responsável atual. O contato aparece identificado como Paciente ou Lead. Para leads, você encontra o botão **Criar cadastro**. Para pacientes, o botão **Abrir no Amigo Clinic**. Alertas clínicos, como alergias, aparecem em destaque no topo do painel.

O painel tem os seguintes blocos:

* **Etiquetas:** consulte, adicione e remova etiquetas.
* **Atendimentos:** próximo agendamento em destaque e atendimentos recentes.
* **Oportunidades:** oportunidades abertas, com valor e etapa.
* **Tarefas:** tarefas abertas e seus responsáveis.
* **Documentos:** documentos assinados ou pendentes, com opção de reenviar.
* **Anotações:** anotações registradas sobre o contato.

Você pode fechar o painel para ganhar espaço na conversa.

### 13. Campo de mensagem

Quando a janela do canal permite, você pode:

* digitar mensagens;
* enviar áudios e emojis;
* anexar arquivos, como PDFs, imagens e documentos;
* usar respostas rápidas;
* enviar modelos aprovados no WhatsApp.

Use a aba **Nota interna**, ao lado de Responder, para deixar um recado para a equipe. O campo fica amarelo, para você saber que a nota não vai para o contato.



### Perguntas frequentes

**Respondi um contato e a conversa desceu na lista. É um erro?** Não. Na ordenação Por status, as conversas em aguardo ficam no topo. Quando você responde, o atendimento começa e a conversa desce para o grupo de baixo. Prefere ver primeiro o que aconteceu por último? Escolha **Mais recentes** em Ordenar por.

**A ordenação que eu escolho muda a lista dos meus colegas?** Não. Cada atendente tem a sua preferência, salva por fila. Uma ordenação única para toda a equipe está em avaliação, com base no retorno das clínicas.

**Como faço a lista já abrir do meu jeito?** Salve os dois: marque "Manter estes filtros sempre aplicados" nos filtros e "Usar sempre esta ordenação" em Ordenar por.

**A busca dentro da conversa encontra mensagens antigas?** Sim. Ela percorre todo o histórico com o contato, mesmo o que ainda não apareceu na tela. Por enquanto, ela considera o texto das mensagens e das notas internas, e a palavra deve ser digitada com acento, do jeito que aparece na conversa.

**Por que algumas conversas não mostram o campo de mensagem?** Conversas em aguardo ou conduzidas pelo agente mostram o card **Assumir conversa** no lugar do campo. Assim, você lê o contexto antes e o contato nunca recebe duas respostas ao mesmo tempo.
