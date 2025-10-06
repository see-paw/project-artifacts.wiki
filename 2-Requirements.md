## 2.1 Quality Criteria and Approval

Before being included in the project backlog or RTM, all requirements must go through a **formal review and approval process** to ensure quality and alignment with project objectives.

#### 🔹 Review Criteria
Each requirement is reviewed according to the **Requirements Quality Criteria**, ensuring that it is:
- Clear, consistent, complete, testable, feasible, and traceable.

#### 🔹 Approval Workflow
1. **Drafting** – The requirement is written by the team and added to the “Pending Approval” list.  
2. **Quality Review** – The requirement is evaluated against the quality criteria by the **Configuration Management Team**.  
3. **Validation Meeting** – The requirement is presented and discussed with all stakeholders.  
4. **Approval** – The requirement is approved when both the **Product Owner (PO)** and **CM Leader** sign off.  
5. **Registration** – The approved requirement is recorded in the **RTM** and linked to its User Story in GitHub.

#### 🔹 Approval Roles
| Role | Responsibility |
|------|----------------|
| **Product Owner (PO)** | Confirms alignment with business needs and user value |
| **CM Leader (Scrum Master)** | Verifies compliance with configuration and quality standards |
| **CM Team** | Performs the quality review and ensures traceability |

#### 🔹 Requirements Quality Criteria

| Nº | Quality Criterion |
|----|--------------------|
| **1** | The requirement is written clearly and objectively, without ambiguities or vague terms. |
| **2** | The requirement is unique and atomic, not mixing multiple functionalities. |
| **3** | The requirement is consistent with the others, presenting no conflicts. |
| **4** | The requirement is complete, covering all relevant aspects. |
| **5** | The requirement is verifiable/testable, allowing the definition of acceptance criteria or objective tests. |
| **6** | The requirement is feasible/executable within the project context, considering available time, resources, and technology. |
| **7** | The requirement is traceable, being associated with its originating stakeholder and related project artifacts (use cases, tests, etc.). |
| **8** | The requirement is modifiable/adaptable, allowing updates without severely compromising the rest of the system. |
| **9** | The requirement is prioritizable, facilitating backlog management and delivery planning. |

#### 🔹 Requirement Template

| **Category**   | |
|-----------------|---------------------------|
| **ID**          | ⚠️  ``` <a id="rfap-03"></a>RFAP-03 ```    |
| **Name**        |  |
| **Description** |  |
| **Status**      |     |
| **Restrictions**  | |
| **Verification** | |

⚠️ The **ID** needs the HTML anchor to be properly referenced by a hyperlink across Github repositories/boards. "RFAP-03" is an example of a requirement ID.

## 2.2 Functional Requirements (Pending Approval)

## 2.3 Functional Requirements (Approved)

| **Category**   | Autenticação e Perfis  |
|-----------------|---------------------------|
| **ID**          | <a id="rfap-01"></a>RFAP-01 |
| **Name**        | Registo de Utilizador  |
| **Description** | O sistema deve permitir o registo de novos utilizadores através de email e palavra-passe.  |
| **Status**      | Aprovado  |
| **Restrictions**  | Apenas perfis “Utilizador” e “Admin CAA” podem registar-se; “Platform Admin” é criado manualmente.  |
| **Verification** | Verificar se é possível criar conta com email e palavra-passe válidos. Verificar se, após registo válido, a sessão inicia automaticamente. |

| **Category**   | Autenticação e Perfis  |
|-----------------|---------------------------|
| **ID**          | <a id="rfap-02"></a>RFAP-02 |
| **Name**        | Login  |
| **Description** | O sistema deve permitir que utilizadores façam login com email e palavra-passe.  |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas contas registadas podem fazer login; passwords devem cumprir política definida.  |
| **Verification** | Verificar se credenciais válidas concedem acesso. Verificar se credenciais inválidas apresentam mensagem de erro. |

| **Category**   | Autenticação e Perfis  |
|-----------------|---------------------------|
| **ID**          | <a id="rfap-03"></a>RFAP-03 |
| **Name**        | Perfis de Utilizador  |
| **Description** | O sistema deve suportar três papéis: Utilizador, Admin CAA e Platform Admin.  |
| **Status**      | Aprovado |
| **Restrictions**  | “Platform Admin” não pode ser criado via registo público.  |
| **Verification** | Verificar se uma conta criada recebe o papel “Utilizador”. Verificar se “Admin CAA” e “Platform Admin” têm permissões diferenciadas. Verificar impossibilidade de criar “Platform Admin” via registo. |

| **Category**   | Autenticação e Perfis  |
|-----------------|---------------------------|
| **ID**          | <a id="rfap-4"></a>RFAP-4 |
| **Name**        | Página de perfil do utilizador  |
| **Description** | O sistema deve ter uma página de perfil com informação detalhada sobre o utilizador/CAA.  |
| **Status**      | Aprovado |
| **Restrictions**  | Acesso restrito a utilizadores autenticados. |
| **Verification** | Verificar se a página de perfil só é acessível autenticado. Verificar se exibe corretamente os dados e aplica restrições de acesso/edição.  |

| **Category**   | Autenticação e Perfis  |
|-----------------|---------------------------|
| **ID**          | <a id="rfap-5"></a>RFAP-5 |
| **Name**        | Página de perfil do CAA  |
| **Description** | O sistema deve ter uma página de perfil com informação detalhada sobre o  Admin CAA.  |
| **Status**      | Aprovado |
| **Restrictions**  | Acesso restrito a utilizadores Admin Caa autenticados. |
| **Verification** | Verificar se a página de perfil só é acessível autenticado. Verificar se exibe corretamente os dados e aplica restrições de acesso/edição.  |

| **Category**   | CAA |
|-----------------|---------------------------|
| **ID**          | <a id="rfcaa-1"></a>RFCAA-1 |
| **Name**        | Adicionar Animal |
| **Description** | O sistema deverá permitir que o Admin CAA adicione um novo animal à plataforma, preenchendo os campos obrigatórios (nome, espécie, sexo, idade, porte, cor, estado, etc). |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas perfil Admin CAA; validação de obrigatórios e formatos; imagem opcional. |
| **Verification** | Verificar se o Admin CAA consegue criar um animal com dados válidos e se o novo registo aparece na listagem. |

| **Category**   | CAA |
|-----------------|---------------------------|
| **ID**          | <a id="rfcaa-2"></a>RFCAA-2 |
| **Name**        | Editar Animal |
| **Description** | O sistema deverá permitir que o Admin CAA edite os dados de um animal existente. |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas Admin CAA; |
| **Verification** | Verificar se o Admin CAA consegue alterar os dados e se os novos valores são refletidos corretamente |

| **Category**   | CAA |
|-----------------|---------------------------|
| **ID**          | <a id="rfcaa-3"></a>RFCAA-3 |
| **Name**        | Eliminar Animal |
| **Description** | O sistema deverá permitir que o Admin CAA elimine um animal da plataforma |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas Admin CAA pode eliminar; não é permitido eliminar se o animal tiver Ownership ou Fostering ativo. |
| **Verification** | Verificar se o sistema bloqueia a eliminação de animais com vínculos ativos e se remove corretamente os restantes. |

| **Category**   | CAA |
|-----------------|---------------------------|
| **ID**          | <a id="rfcaa-4"></a>RFCAA-4 |
| **Name**        | Listar/Consultar Animais |
| **Description** | O sistema deverá permitir que o Admin CAA liste e consulte os detalhes dos animais sob sua gestão, com filtros e pesquisa básica. |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas Admin CAA vê ações de gestão (editar/eliminar). |
| **Verification** | Verificar se o Admin CAA consegue visualizar a lista e abrir detalhes de cada animal. |

| **Category**   | CAA |
|-----------------|---------------------------|
| **ID**          | <a id="rfcaa-5"></a>RFCAA-5 |
| **Name**        | Notificação de Novo Agendamento |
| **Description** | O sistema deverá notificar o Admin CAA sempre que for submetido um novo agendamento de convivência para um dos animais do abrigo. |
| **Status**      | Aprovado |
| **Restrictions**  | Notificação mock in-app visível até ser lida, com nome do animal e datas/horas. |
| **Verification** | Verificar se, ao criar um agendamento, o Admin CAA recebe a notificação correspondente. |

| **Category**   | Catálogo de Animais  |
|-----------------|---------------------------|
| **ID**          | <a id="rfca-01"></a>RFCA-01 |
| **Name**        | Listagem de Animais  |
| **Description** | O sistema deve listar todos os animais disponíveis na plataforma.  |
| **Status**      | Aprovado |
| **Restrictions**  | Devem ser apresentadas fotografia(s) e informações genéricas de cada animal, como nome e raça e idade  |
| **Verification** | A página de catálogo exibe lista com todos os animais disponíveis.  |

| **Category**   | Catálogo de Animais  |
|-----------------|---------------------------|
| **ID**          | <a id="rfca-02"></a>RFCA-02 |
| **Name**        | Ficha do Animal  |
| **Description** | O sistema deverá listar os animais disponíveis na plataforma, apresentando fotografia e informações básicas. |
| **Status**      | Aprovado |
| **Restrictions**  | Estados: indisponivel, disponível, fostering, ownership.  |
| **Verification** | Verificar se a página de catálogo apresenta a lista de animais disponíveis com os campos obrigatórios. Ao selecionar um animal remete para a página com a informação detalhada sobre esse animal.   |

| **Category**   | Catálogo de Animais  |
|-----------------|---------------------------|
| **ID**          | <a id="rfca-03"></a>RFCA-03 |
| **Name**        | Filtros  |
| **Description** | O sistema deve permitir filtrar animais, por exemplo, por tipo de animal, idade, cor, raça e estado.  |
| **Status**      | Aprovado |
| **Restrictions**  | Filtros podem ser combinados; devem refletir imediatamente os resultados. |
| **Verification** | Verificar se, ao aplicar cada filtro, apenas surgem animais correspondentes. Verificar combinação de múltiplos filtros.  |

| **Category**   | Catálogo de Animais  |
|-----------------|---------------------------|
| **ID**          | <a id="rfca-04"></a>RFCA-04 |
| **Name**        | Ordenação  |
| **Description** | O sistema deve permitir ordenar os animais por nome e idade.  |
| **Status**      | Aprovado |
| **Restrictions**  | Critério de ordenação selecionado deve persistir durante a navegação. |
| **Verification** | Verificar se a seleção do critério ordena corretamente a lista. |

| **Category**   | Catálogo de Animais  |
|-----------------|---------------------------|
| **ID**          | <a id="rfca-05"></a>RFCA-05 |
| **Name**        | Pesquisa  |
| **Description** | O sistema deverá permitir pesquisa textual por nome do abrigo ou por nome do animal. |
| **Status**      | Aprovado |
| **Restrictions**  | A pesquisa deve aceitar correspondência parcial (prefixo/substring). |
| **Verification** | Verificar se, ao introduzir termos, os resultados incluem correspondências parciais no nome do abrigo/animal. |

| **Category**   | Fostering  |
|-----------------|---------------------------|
| **ID**          | <a id="rffos-01"></a>RFFOS-01 |
| **Name**        | Apadrinhar um animal  |
| **Description** | O sistema deverá permitir que o utilizador apadrinhe (fostering) um animal escolhido, definindo o valor mensal da sua contribuição. O valor definido no momento do apadrinhamento não poderá ser alterado posteriormente.  |
| **Status**      | Aprovado |
| **Restrictions**  | O apadrinhamento só será possível se o animal ainda não tiver atingido o valor máximo de apoios definidos para as suas despesas mensais. O valor mensal definido pelo utilizador permanece fixo até ao término do apadrinhamento. O animal não pode ter Owner. |
| **Verification** | Verificar se o sistema apresenta a opção de apadrinhar na ficha do animal disponível. Verificar se o sistema obriga o utilizador a introduzir um valor mensal ao apadrinhar. Verificar se o sistema impede a alteração desse valor após a criação do apadrinhamento. Verificar se o sistema impede o apadrinhamento caso o animal já esteja totalmente apoiado. Verificar se o animal pode ser apadrinhado se tivr Owner. |

| **Category**   | Fostering  |
|-----------------|---------------------------|
| **ID**          | <a id="rffos-02"></a>RFFOS-02 |
| **Name**        | Simulação de pagamento e recibo  |
| **Description** | O sistema deverá simular o pagamento do apadrinhamento realizado pelo utilizador e disponibilizar um recibo correspondente à contribuição mensal.  |
| **Status**      | Aprovado |
| **Restrictions**  | A simulação de pagamento não envolve qualquer transação financeira real, servindo apenas para efeitos de registo e confirmação.  |
| **Verification** | Verificar se, após o apadrinhamento, o sistema apresenta a simulação de pagamento. Verificar se é gerado e disponibilizado um recibo associado ao apadrinhamento.  |

| **Category**   | Fostering  |
|-----------------|---------------------------|
| **ID**          | <a id="rffos-03"></a>RFFOS-03 |
| **Name**        | Consultar lista de apadrinhamentos ativos  |
| **Description** | O sistema deverá permitir que o utilizador consulte a lista de todos os animais que apadrinha atualmente, apresentando informação essencial de cada apadrinhamento (nome do animal, fotografia, valor mensal definido e estado do apadrinhamento).  |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas os animais com apadrinhamentos ativos devem ser apresentados. Informação sobre apadrinhamentos concluídos ou cancelados não deve constar nesta lista.  |
| **Verification** | Verificar se o sistema apresenta corretamente a lista de animais apadrinhados pelo utilizador. Verificar se são exibidos os dados essenciais de cada apadrinhamento.  |

| **Category**   | Fostering  |
|-----------------|---------------------------|
| **ID**          | <a id="rffos-04"></a>RFFOS-04 |
| **Name**        | Cancelar apadrinhamento  |
| **Description** | O sistema deverá permitir que o utilizador cancele um apadrinhamento ativo, deixando de assumir a contribuição mensal associada ao mesmo.  |
| **Status**      | Aprovado |
| **Restrictions**  | O cancelamento só poderá ser realizado em apadrinhamentos ativos. Após o cancelamento, não será possível reativar o mesmo apadrinhamento; o utilizador deverá iniciar um novo processo de apadrinhamento caso queira voltar a apoiar o animal.  |
| **Verification** | Verificar se o sistema apresenta a opção de cancelar apadrinhamentos ativos. Verificar se, após o cancelamento, o apadrinhamento deixa de constar da lista de ativos e passa a constar no histórico.  |

| **Category**   | Fostering  |
|-----------------|---------------------------|
| **ID**          | <a id="rffos-05"></a>RFFOS-05 |
| **Name**        | Consultar disponibilidade de slots  |
| **Description** | O sistema deverá permitir que o utilizador consulte a disponibilidade de slots de visita ou passeio associados ao animal que apadrinha.  |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas os padrinhos de um animal poderão aceder à disponibilidade de slots desse animal. Os slots apresentados deverão refletir a agenda atualizada do centro de acolhimento.  |
| **Verification** | Verificar se o sistema apresenta corretamente a lista de slots disponíveis. Verificar se apenas padrinhos do animal conseguem visualizar a disponibilidade.  |

| **Category**   | Fostering  |
|-----------------|---------------------------|
| **ID**          | <a id="rffos-06"></a>RFFOS-06 |
| **Name**        | Agendar um slot de visita/passeio  |
| **Description** | O sistema deverá permitir que o utilizador agende um slot de visita ou passeio com o animal que apadrinha, escolhendo entre os períodos disponíveis.  |
| **Status**      | Aprovado |
| **Restrictions**  | O sistema deve garantir que os slots atribuídos a diferentes padrinhos não se sobrepõem. Cada padrinho terá acesso apenas ao seu slot específico e aprovado pelo centro de acolhimento.  |
| **Verification** | Verificar se o utilizador consegue selecionar e confirmar um slot disponível. Verificar se o sistema impede a marcação de mais de um padrinho no mesmo período para o mesmo animal. Verificar se o slot fica reservado apenas para o utilizador após a confirmação.  |

| **Category**   | Fostering  |
|-----------------|---------------------------|
| **ID**          | <a id="rffos-07"></a>RFFOS-07 |
| **Name**        | Cancelar slot agendado  |
| **Description** | O sistema deverá permitir que o utilizador cancele um slot de visita ou passeio previamente agendado com o animal que apadrinha.  |
| **Status**      | Aprovado |
| **Restrictions**  | O cancelamento apenas pode ser feito em slots futuros e deverá respeitar um prazo mínimo definido pelo centro de acolhimento (ex.: até X horas antes da visita). Após o cancelamento, o slot deverá voltar a ficar disponível para outros padrinhos do animal.  |
| **Verification** | Verificar se o utilizador consegue cancelar slots que ainda não ocorreram. Verificar se, após o cancelamento, o slot volta a constar na lista de disponibilidade.  |

| **Category**   | Fostering  |
|-----------------|---------------------------|
| **ID**          | <a id="rffos-08"></a>RFFOS-08 |
| **Name**        | Consultar histórico de apadrinhamentos  |
| **Description** | O sistema deverá permitir que o utilizador consulte os seus apadrinhamentos, distinguindo entre os que se encontram ativos e os que já foram cancelados.  |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas os apadrinhamentos do próprio utilizador deverão ser apresentados. A lista deverá separar claramente os apadrinhamentos ativos dos cancelados.  |
| **Verification** | Verificar se o sistema apresenta corretamente todos os apadrinhamentos do utilizador. Verificar se é feita a distinção entre ativos e cancelados.  Verificar apresentação adequada quando não existirem registos  |

| **Category**   | Fostering  |
|-----------------|---------------------------|
| **ID**          | <a id="rffos-09"></a>RFFOS-09 |
| **Name**        | Indicar animal totalmente apadrinhado  |
| **Description** | O sistema deverá tornar visível ao público quando um animal já atingiu o valor máximo de apadrinhamentos necessários para as suas despesas mensais.  |
| **Status**      | Aprovado |
| **Restrictions**  | Esta indicação deverá estar sempre associada ao perfil do animal. Animais totalmente apadrinhados não poderão receber novos apadrinhamentos.  |
| **Verification** | Verificar se, ao consultar o perfil de um animal, o sistema assinala corretamente quando o valor máximo de apadrinhamentos foi atingido. Verificar se, nestes casos, não existe a opção de iniciar novo apadrinhamento.  |

| **Category**   | Notificações  |
|-----------------|---------------------------|
| **ID**          | <a id="rfn-01"></a>RFN-01 |
| **Name**        | Notificações básicas (mock)  |
| **Description** | O sistema deve exibir notificações simuladas (mock) no front-end, no canto superior direito da página.  |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas in-app; não existe envio real por email/SMS; posição padrão no UI (ex.: canto superior direito). |
| **Verification** | Verificar se, perante um evento simulado, surge uma notificação visível. Verificar se a notificação pode ser marcada como lida/fechada. |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfow-01"></a>RFOW-01 |
| **Name**        | Pedido de Ownership |
| **Description** | O sistema deve permitir ao utilizador submeter um pedido de Ownership para um animal |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas perfis “Utilizador” autenticados podem submeter pedidos. O animal não pode estar apadrinhado nem ter outro owner ativo. |
| **Verification** | Verificar se o sistema apresenta a opção de iniciar um pedido de Ownership apenas para utilizadores autenticados. Verificar se animais com Ownership ou Fostering ativos não permitem novos pedidos. |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfow-02"></a>RFOW-02 |
| **Name**        | Visualizar Informação sobre o processo de Ownership |
| **Description** | O sistema deve permitir ao utilizador visualizar uma página informativa que explica o conceito de Ownership, as suas regras, responsabilidades e benefícios antes antes de submeter o pedido. |
| **Status**      | Aprovado |
| **Restrictions**  | A página deve estar acessível apenas a utilizadores autenticados e deve conter resumo do contrato e opção para aceitar os termos e condições. |
| **Verification** | Verificar se o sistema apresenta corretamente a página informativa e se só é possível avançar após aceitar os termos. |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfown-03"></a>RFOWN-03 |
| **Name**        | Formulário de Pedido de Ownership |
| **Description** | O sistema deverá disponibilizar um formulário para o utilizador preencher com as informações necessárias ao pedido, incluindo dados pessoais e bancários. |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas perfis “Utilizador” autenticados podem aceder ao formulário. Todos os campos obrigatórios devem ser validados. |
| **Verification** | Verificar se o sistema valida os campos obrigatórios e cria o pedido apenas quando o formulário é submetido corretamente. |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfown-04"></a>RFOWN-04 |
| **Name**        | Registo do Pedido e Estado Inicial |
| **Description** | O sistema deverá criar um registo do pedido de Ownership após submissão válida, atribuindo-lhe automaticamente o estado inicial “Pendente”. |
| **Status**      | Aprovado |
| **Restrictions**  | Cada pedido deve ser associado ao utilizador e ao animal. O estado só pode ser alterado por ação do Admin CAA. |
| **Verification** | Verificar se, após submissão do formulário, o pedido é criado com estado “Pendente” e aparece na lista de pedidos do utilizador. |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfown-05"></a>RFOWN-05 |
| **Name**        | Aprovação pelo CAA |
| **Description** | O sistema deverá permitir que o Admin CAA aprove ou recuse um pedido de Ownership após análise. |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas perfis “Admin CAA” podem alterar o estado. Os estados possíveis são: Pendente →Em análise → Aprovado / Recusado. O motivo é obrigatório em caso de recusa. |
| **Verification** | Verificar se o Admin CAA consegue aprovar ou recusar pedidos e se o estado é atualizado corretamente. Verificar se é exigido motivo para recusa. |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfown-06"></a>RFOWN-06 |
| **Name**        | Consulta do Estado do pedido de Ownership |
| **Description** | O sistema deverá permitir que o utilizador consulte o estado dos seus pedidos de Ownership. |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas o dono do pedido e os perfis Admin CAA podem visualizar o estado. |
| **Verification** | Verificar se o utilizador consegue aceder à secção dos seus patrocínios e visualizar o estado atualizado de cada pedido. |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfown-07"></a>RFOWN-07 |
| **Name**        | Atualização do estado do animal  |
| **Description** | O sistema deverá atualizar automaticamente o estado do animal para "owner" quando um pedido de Ownership for aprovado, impedindo novos pedidos ou apadrinhamentos. |
| **Status**      | Aprovado |
| **Restrictions**  | O animal deve existir na base de dados e não pode ter outro vínculo ativo. |
| **Verification** | Verificar se, ao aprovar um Ownership, o estado do animal é alterado e se deixa de ser possível criar novos vínculos. |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfown-08"></a>RFOWN-08 |
| **Name**        | Simulação de Pagamento Mensal |
| **Description** | O sistema deverá simular o pagamento mensal associado ao contrato de Ownership e gerar um recibo mock correspondente. |
| **Status**      | Aprovado |
| **Restrictions**  | Pagamentos reais estão fora do âmbito. Os recibos são apenas simulados. |
| **Verification** | Verificar se o sistema gera automaticamente o recibo mock e se este é visível na área do utilizador. |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfown-09"></a>RFOWN-09 |
| **Name**        | Propor Período de Convivência |
| **Description** | O sistema deverá permitir que o owner proponha um agendamento de convivência para levantar o animal por um ou mais dias, indicando a hora de levantamento e de entrega. |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas utilizadores com contrato ativo podem propor agendamentos. As datas e horas devem ser futuras e contínuas . O sistema deverá validar automaticamente que as horas de levantamento e entrega indicadas respeitam o horário de funcionamento do CAA. O sistema deverá impedir o agendamento de convivências com menos de 24 horas de antecedência. |
| **Verification** | Verificar se o sistema aceita propostas válidas e cria o agendamento com estado “Pendente”. Verificar se o sistema bloqueia agendamentos fora do horário e aceita os que estão dentro. Verificar se horários a menos de 24h não aparecem como disponíveis. Verificar se tentativas de agendamento nessas condições são bloqueadas. |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfown-10"></a>RFOWN-10 |
| **Name**        | Consultar lista de Ownerships ativos |
| **Description** | O sistema deverá permitir que o utilizador consulte a lista dos animais de que é owner atualmente, apresentando nome, fotografia e valor mensal. |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas os Ownerships ativos devem ser apresentados..  |
| **Verification** | Verificar se o sistema apresenta corretamente a lista de animais que o utlizador é owner . Verificar se são exibidos os dados essenciais de cada Ownership.  |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfown-11"></a>RFOWN-11 |
| **Name**        | Notificação ao CAA de Novo Pedido de Ownership |
| **Description** | O sistema deve exibir uma notificação ao Admin CAA sempre que for criado um novo pedido de Ownership. |
| **Status**      | Aprovado |
| **Restrictions**  | Notificações mock in-app penas para perfis com permissões de Admin CAA, visíveis até serem lidas. |
| **Verification** | Verificar se, ao criar um pedido, o Admin CAA recebe uma notificação de novo pedido de ownership. |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfown-12"></a>RFOWN-12 |
| **Name**        | Notificação ao Utilizador da Decisão do CAA |
| **Description** | O sistema deverá notificar o utilizador quando o seu pedido de Ownership for aprovado ou recusado. |
| **Status**      | Aprovado |
| **Restrictions**  | Notificação apenas para o utilizador correspondente; mensagem inclui estado final. |
| **Verification** | Verificar se o utilizador recebe a notificação correta ao ser tomada a decisão. |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfown-13"></a>RFOWN-13 |
| **Name**        | Lembrete de Levantamento/Entrega |
| **Description** | O sistema deverá emitir um lembrete in-app para o utilizador e o CAA algumas horas antes do horário agendado de levantamento e entrega. |
| **Status**      | Aprovado |
| **Restrictions**  | Mock notification (sem email); tempo configurável (ex: 2h antes). |
| **Verification** | Verificar se o lembrete é emitido automaticamente no tempo definido. |

| **Category**   | Ownership |
|-----------------|---------------------------|
| **ID**          | <a id="rfown-14"></a>RFOWN-14 |
| **Name**        | Consultar histórico de Ownerships |
| **Description** | O sistema deverá permitir que o utilizador consulte os seus Ownerships, distinguindo entre os que se encontram ativos e os que já foram terminados.  |
| **Status**      | Aprovado |
| **Restrictions**  | Apenas os Ownerships do próprio utilizador deverão ser apresentados. A lista deverá separar claramente os Ownerships ativos dos terminados. |
| **Verification** | Verificar se o sistema apresenta corretamente todos os ownerships do utilizador. Verificar se é feita a distinção entre ativos e terminados.  Verificar apresentação adequada quando não existirem registos  |

| **Category**   | Utilizadores  |
|-----------------|---------------------------|
| **ID**          | <a id="rfu-01"></a>RFU-01 |
| **Name**        | Favoritos  |
| **Description** | O sistema deverá permitir que o utilizador adicione e remova animais dos seus favoritos. |
| **Status**      | Aprovado |
| **Restrictions**  | Requer sessão iniciada; um animal não deve ser duplicado na lista de favoritos.  |
| **Verification** | Verificar se “Adicionar aos Favoritos” coloca o animal na lista. Verificar se a mesma ação volta a removê-lo. |

| **Category**   | Utilizadores  |
|-----------------|---------------------------|
| **ID**          | <a id="rfu-02"></a>RFU-02 |
| **Name**        | Ver Favoritos  |
| **Description** | O sistema deverá permitir que o utilizador visualize a lista dos seus animais favoritos.  |
| **Status**      | Aprovado |
| **Restrictions**  | Requer sessão iniciada e que apareçam apenas os animais favoritos.  |
| **Verification** | Verificar se a secção “Favoritos” apresenta a lista correta dos animais guardados para o utilizador autenticado..  |

## 2.4 Non-Functional Requirements (Pending Approval)

## 2.5 Non-Functional Requirements (Approved)

| **Category** | Segurança |
|---------------|-----------------------------|
| **ID** | <a id="rnfs-1"></a>RNFS-1 |
| **Name** | Passwords Fortes |
| **Description** | As passwords devem obedecer a regras de segurança (mínimo de caracteres, combinação de letras e números). |
| **Status** | Aprovado |
| **Restrictions** | Aplicável ao registo da password. |
| **Verification** | Testar password inválida → rejeição com mensagem clara |

| **Category** | Segurança |
|---------------|-----------------------------|
| **ID** | <a id="rnfs-2"></a>RNFS-2 |
| **Name** | Proteção de Dados |
| **Description** | Dados pessoais e sensíveis são armazenados e transmitidos com encriptação adequada. |
| **Status** | Aprovado |
| **Restrictions** | Passwords com hash seguro; comunicações via HTTPS. |
| **Verification** | Passwords com hash seguro; comunicações via HTTPS. |


| **Category** | Usabilidade |
|---------------|-----------------------------|
| **ID** | <a id="rnfu-1"></a>RNFU-1 |
| **Name** | Mensagens Claras |
| **Description** | Mensagens claras e feedback visual em ações como login, registo, pedidos de fostering/ownership, erros, etc. |
| **Status** | Aprovado |
| **Restrictions** | - |
| **Verification** | Mensagens curtas, indicam o campo com sucesso/problema e o que fazer. |


| **Category** | Usabilidade |
|---------------|-----------------------------|
| **ID** | <a id="rnfu-2"></a>RNFU-2 |
| **Name** | Responsividade |
| **Description** | A aplicação Web adapta-se a desktop, tablet e mobile mantendo usabilidade. |
| **Status** | Aprovado |
| **Restrictions** | - |
| **Verification** | Testar várias resoluções; verificar acessibilidade de botões e texto. |


| **Category** | Plataforma |
|---------------|-----------------------------|
| **ID** | <a id="rnfp-1"></a>RNFP-1 |
| **Name** | Funcionalidades de Admin apenas na Web |
| **Description** | As funcionalidades do Admin CAA (gestão do perfil do CAA, CRUD animais, gestão de pedidos de ownership, gestão agenda dos animais, etc.)  serão disponibilizadas apenas na aplicação Web. A aplicação Mobile destina-se ao utilizador final (consulta, filtros, favoritos, criação/consulta de pedidos de ownership e fostering,etc.). |
| **Status** | Aprovado |
| **Restrictions** | A versão Mobile não inclui navegação, ecrãs, nem componentes de UI das funcionalidades do Admin CAA. A API continua única e protegida por papéis; o acesso do Admin CAA faz-se via Web. |
| **Verification** | Na app mobile não existem rotas/menus/botões para as funcionalidades de Admin CAA. Na app web confirma que apenas papéis autorizados conseguem executar operações de Admin CAA. |


| **Category** | Performance |
|---------------|-----------------------------|
| **ID** | <a id="rnfd-1"></a>RNFD-1 |
| **Name** | Performance |
| **Description** | Páginas carregam em < 3 s em condições normais de rede. |
| **Status** | Aprovado |
| **Restrictions** | - |
| **Verification** | Medir tempo de carregamento com Lighthouse ou WebPageTest. |

| **Category** | Manutenção |
|---------------|-----------------------------|
| **ID** | <a id="rnfm-1"></a>RNFM-1 |
| **Name** | Facilidade de Manutenção |
| **Description** | Código modular por camadas (API, Application, Domain, Persistence), permitindo manutenção independente. |
| **Status** | Aprovado |
| **Restrictions** | - |
| **Verification** | Seguir Clean Architecture e boas práticas de versionamento;Revisão de código confirma modularidade e separação entre camadas. |

| **Category** | Disponibilidade do Sistema |
|---------------|-----------------------------|
| **ID** | <a id="rnfdi-1"></a>RNFDi-1 |
| **Name** | Disponibilidade do Sistema |
| **Description** | Sistema disponível 24h/dia com downtime < 5% mensal. |
| **Status** | Aprovado |
| **Restrictions** | - |
| **Verification** | Logs e relatórios de uptime. |

| **Category** | Redundância |
|---------------|-----------------------------|
| **ID** | <a id="rnfdr-1"></a>RNFDr-1 |
| **Name** | Backup da Base de Dados |
| **Description** | O sistema deve utilizar AWS RDS PostgreSQL ou Azure Database (ou equivalente) para PostgreSQL (ou equivalente) com backups automáticos diários, e capacidade de point-in-time recovery para garantir recuperação de dados em caso de falha.|
| **Status** | Aprovado |
| **Restrictions** | Aplicável apenas em ambiente de produção cloud (AWS/Azure); backups automáticos dependem do serviço gerido de base de dados. |
| **Verification** | Validar backups diários ativos. Testar procedimento de restore. |


## 2.6 Requirements Rastreability Matrix (RTM)

✅

| Requirement ID | Name | Backend | Web App | Android App |
|----------------|------|----------|----------|--------------|
| RFAP-01 | Registo de Utilizador | ✅ | ✅ | ✅ |
| RFAP-02 | Login | ✅ | ✅ | ✅ |
| RFAP-03 | Perfis de Utilizador | ✅ | ✅ | ✅ |
| RFAP-4  | Página de perfil do utilizador | ✅ | ✅ | ✅ |
| RFAP-5  | Página de perfil do CAA | ✅ | ✅ |  |
| RFCAA-1 | Adicionar Animal | ✅ | ✅ |  |
| RFCAA-2 | Editar Animal | ✅ | ✅ |  |
| RFCAA-3 | Eliminar Animal | ✅ | ✅ |  |
| RFCAA-4 | Listar/Consultar Animais | ✅ | ✅ | ✅ |
| RFCAA-5 | Notificação de Novo Agendamento | ✅ | ✅ |  |
| RFCA-01 | Listagem de Animais | ✅ | ✅ | ✅ |
| RFCA-02 | Ficha do Animal | ✅ | ✅ | ✅ |
| RFCA-03 | Filtros |  | ✅ | ✅ |
| RFCA-04 | Ordenação |  | ✅ | ✅ |
| RFCA-05 | Pesquisa | ✅ | ✅ | ✅ |
| RFFOS-01 | Apadrinhar um animal | ✅ | ✅ | ✅ |
| RFFOS-02 | Simulação de pagamento e recibo | ✅ | ✅ | ✅ |
| RFFOS-03 | Consultar lista de apadrinhamentos ativos | ✅ | ✅ | ✅ |
| RFFOS-04 | Cancelar apadrinhamento | ✅ | ✅ | ✅ |
| RFFOS-05 | Consultar disponibilidade de slots | ✅ | ✅ | ✅ |
| RFFOS-06 | Agendar um slot de visita/passeio | ✅ | ✅ | ✅ |
| RFFOS-07 | Cancelar slot agendado | ✅ | ✅ | ✅ |
| RFFOS-08 | Consultar histórico de apadrinhamentos | ✅ | ✅ | ✅ |
| RFFOS-09 | Indicar animal totalmente apadrinhado | ✅ | ✅ | ✅ |
| RFN-01 | Notificações básicas (mock) | ✅ | ✅ | ✅ |
| RFOW-01 | Pedido de Ownership | ✅ | ✅ | ✅ |
| RFOW-02 | Visualizar Informação sobre o processo de Ownership |  | ✅ | ✅ |
| RFOWN-03 | Formulário de Pedido de Ownership | ✅ | ✅ | ✅ |
| RFOWN-04 | Registo do Pedido e Estado Inicial | ✅ | ✅ | ✅ |
| RFOWN-05 | Aprovação pelo CAA | ✅ | ✅ |  |
| RFOWN-06 | Consulta do Estado do pedido de Ownership | ✅ | ✅ | ✅ |
| RFOWN-07 | Atualização do estado do animal | ✅ | ✅ |  |
| RFOWN-08 | Simulação de Pagamento Mensal | ✅ | ✅ | ✅ |
| RFOWN-09 | Propor Período de Convivência | ✅ | ✅ | ✅ |
| RFOWN-10 | Consultar lista de Ownerships ativos | ✅ | ✅ | ✅ |
| RFOWN-11 | Notificação ao CAA de Novo Pedido de Ownership | ✅ | ✅ |  |
| RFOWN-12 | Notificação ao Utilizador da Decisão do CAA | ✅ | ✅ | ✅ |
| RFOWN-13 | Lembrete de Levantamento/Entrega | ✅ | ✅ | ✅ |
| RFOWN-14 | Consultar histórico de Ownerships | ✅ | ✅ | ✅ |
| RFU-01  | Favoritos | ✅ | ✅ | ✅ |
| RFU-02  | Ver Favoritos | ✅ | ✅ | ✅ |
