# Casos de Uso — ArquiConnect


---

## 1. Diagrama de Casos de Uso

<img width="665" height="972" alt="EngSoft drawio (3)" src="https://github.com/user-attachments/assets/f5026c6b-ece6-4930-8b03-713fdb5c5055" />


## 2. Tabela de Rastreabilidade: Requisitos vs Casos de Uso

| Requisito | Caso de Uso |
|---|---|
| RF01 | UC2 |
| RF02 | UC1 |
| RF03 | UC4 |
| RF04 | UC6 |
| RF05 | UC5 |
| RF06 | UC9 |
| RF07 | UC3 |
| RF08 | UC12 |
| RF09 | UC11 |
| RF010 | UC14 |
| RF011 | UC9, UC14, UC13 |

---

## 3. Descrição dos Casos de Uso
---

### UC1 - Cadastro

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC1 - Cadastro |
| **Função** | Permite que um Contratante (pessoa física) crie uma conta na plataforma para solicitar serviços e acompanhar projetos. |
| **Atores** | Contratante (pessoa física) |
| **Pré-condição** | • O Contratante possui acesso à internet. <br> • O e-mail/CPF a ser usado não está previamente cadastrado na plataforma. |
| **Pós-condição** | • Conta do Contratante criada no sistema com status 'pendente' ou 'ativo'. <br> • E-mail de confirmação enviado. |
| **Fluxo principal** | 1. Contratante acessa a página "Criar Conta". <br> 2. Sistema exibe formulário com campos obrigatórios: Nome, E-mail, Senha, Telefone, CPF/CNPJ, Endereço. <br> 3. Contratante preenche os campos e anexa documentos. <br> 4. Contratante confirma o envio do formulário. <br> 5. Sistema valida os dados. <br> 6. Sistema verifica se e-mail/CPF já existem. <br> 7. Sistema cria a conta e envia e-mail de confirmação. <br> 8. Contratante confirma o e-mail e passa a ter acesso ao perfil. |
| **Fluxo Alternativo** | **A1.** Cadastro via OAuth (Google/Facebook). <br> **A2.** Upload de documentos opcional. |
| **Fluxo Exceção** | **E1.** E-mail já cadastrado. <br> **E2.** Validação falha. <br> **E3.** Serviço de e-mail indisponível. <br> **E4.** Erro no upload de arquivo. |


### UC2 - Cadastro (Contratado)

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC2 - Cadastro |
| **Função** | Permite que um Contratado crie um perfil profissional na plataforma para oferecer serviços. |
| **Atores** | Contratado |
| **Pré-condição** | • Contratado possui registro profissional (CAU/CREA). <br> • E-mail/CNPJ/CPF não está cadastrado previamente. |
| **Pós-condição** | • Conta do Contratado criada com status 'pendente de verificação' ou 'ativo'. <br> • Perfil com dados preenchidos. |
| **Fluxo principal** | 1. Contratado acessa "Cadastro Profissional". <br> 2. Sistema exibe formulário. <br> 3. Contratado preenche e anexa documentos. <br> 4. Confirma envio. <br> 5. Sistema valida. <br> 6. Sistema grava cadastro. <br> 7. Admin valida documentos. <br> 8. Conta ativada ou rejeitada. |
| **Fluxo Alternativo** | **A1.** Cadastro por convite. <br> **A2.** Validação automática. <br> **A3.** Cadastro PJ. |
| **Fluxo Exceção** | **E1.** Documento inválido. <br> **E2.** Registro CAU/CREA inválido. <br> **E3.** Erro de upload. |


### UC3 - Procurar Serviço

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC3 - Procurar Serviço |
| **Função** | Permite que um Contratado pesquise serviços compatíveis. |
| **Atores** | Contratado |
| **Pré-condição** | • Base de serviços disponível. <br> • Contratado autenticado para salvar/favoritar. |
| **Pós-condição** | • Lista de projetos exibida conforme filtros. |
| **Fluxo principal** | 1. Contratado acessa "Procurar Serviços". <br> 2. Sistema exibe barra de busca/filtros. <br> 3. Contratado aplica filtros. <br> 4. Sistema retorna lista. <br> 5. Contratado visualiza detalhes. |
| **Fluxo Alternativo** | **A1.** Sem assinatura: restrição em favoritar. <br> **A2.** Sem resultados: sugestões automáticas. |
| **Fluxo Exceção** | **E1.** Erro na busca. <br> **E2.** Filtros inválidos. |


### UC4 - Solicitar Serviço

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC4 - Solicitar Serviço |
| **Função** | Permite que o Contratante formalize uma solicitação de serviço. |
| **Atores** | Contratante |
| **Pré-condição** | • Perfil mínimo preenchido. <br> • Projeto alvo identificado. |
| **Pós-condição** | • Solicitação registrada com protocolo. <br> • Contratado notificado. |
| **Fluxo principal** | 1. Contratante clica "Solicitar Serviço". <br> 2. Sistema exibe formulário. <br> 3. Contratante preenche e envia. <br> 4. Sistema valida e registra. |
| **Fluxo Alternativo** | **A1.** Solicitação pública. <br> **A2.** Solicitação para um contratado. <br> **A3.** Salvar rascunho. |
| **Fluxo Exceção** | **E1.** Campos ausentes. <br> **E2.** Anexo muito grande. <br> **E3.** Serviço indisponível. |


### UC5 - Ver Projetos

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC5 - Ver Projetos |
| **Função** | Permite que usuários visualizem projetos vinculados. |
| **Atores** | Contratante / Contratado |
| **Pré-condição** | • Usuário autenticado. <br> • Projetos vinculados existem. |
| **Pós-condição** | • Lista exibida com filtros. |
| **Fluxo principal** | 1. Usuário acessa "Meus Projetos". <br> 2. Sistema lista projetos. <br> 3. Usuário seleciona. <br> 4. Sistema exibe detalhes. |
| **Fluxo Alternativo** | **A1.** Visualização pública. <br> **A2.** Filtro por tags. |
| **Fluxo Exceção** | **E1.** Sem permissão. <br> **E2.** Arquivos corrompidos. <br> **E3.** Erro ao recuperar lista. |


### UC6 - Editar Projetos

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC6 - Editar Projetos |
| **Função** | Permite que o Contratante edite detalhes de um projeto. |
| **Atores** | Contratante |
| **Pré-condição** | • Contratante autenticado. <br> • Projeto em estado editável. |
| **Pós-condição** | • Projeto atualizado com histórico. |
| **Fluxo principal** | 1. Contratante abre projeto. <br> 2. Sistema mostra formulário. <br> 3. Contratante altera dados. <br> 4. Submete alterações. <br> 5. Sistema salva e notifica. |
| **Fluxo Alternativo** | **A1.** Salvar como rascunho. |
| **Fluxo Exceção** | **E1.** Projeto não editável. <br> **E2.** Falha ao salvar. |


### UC7 - Enviar Proposta de Projeto

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC7 - Enviar Proposta de Projeto |
| **Função** | Permite que o Contratante envie uma proposta formal para uma solicitação de serviço ou projeto. |
| **Atores** | Contratante |
| **Pré-condição** | • Projeto/serviço aberto que aceite propostas. <br> • Contratante autenticado. |
| **Pós-condição** | • Proposta registrada com status. <br> • Contratados notificados. |
| **Fluxo principal** | 1. Contratante acessa solicitação/projeto. <br> 2. Sistema exibe formulário. <br> 3. Contratante preenche e anexa documentos. <br> 4. Confirma envio. <br> 5. Sistema grava e notifica. |
| **Fluxo Alternativo** | **A1.** Uso de template. <br> **A2.** Proposta para múltiplos contratados. <br> **A3.** Salvar rascunho. |
| **Fluxo Exceção** | **E1.** Valores inválidos. <br> **E2.** Limite de propostas. <br> **E3.** Notificação falhou. |


### UC8 - Aceitar Proposta

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC8 - Aceitar Proposta |
| **Função** | Permite que o Contratado aceite formalmente uma proposta. |
| **Atores** | Contratado |
| **Pré-condição** | • Proposta com status 'Pendente'. <br> • Contratado autenticado. |
| **Pós-condição** | • Proposta marcada como 'Aceita'. <br> • Contrato/ordem de serviço gerado. |
| **Fluxo principal** | 1. Contratado acessa a proposta. <br> 2. Visualiza detalhes. <br> 3. Clica em "Aceitar". <br> 4. Confirma e informa pagamento inicial (se houver). <br> 5. Sistema atualiza status e gera contrato. |
| **Fluxo Alternativo** | **A1.** Aceitar com condições. <br> **A2.** Aceitar e pagar depois. <br> **A3.** Aceitar parcialmente. |
| **Fluxo Exceção** | **E1.** Proposta expirada. <br> **E2.** Pagamento falhou. <br> **E3.** Documento obrigatório ausente. |


### UC9 - Solicitar Cancelamento

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC9 - Solicitar Cancelamento |
| **Função** | Permite que Contratante ou Contratado solicite cancelamento de um projeto/proposta. |
| **Atores** | Contratante / Contratado |
| **Pré-condição** | • Projeto/contrato em estado cancelável. <br> • Usuário autenticado e vinculado. |
| **Pós-condição** | • Solicitação registrada. <br> • Sistema aplica regras financeiras. |
| **Fluxo principal** | 1. Usuário clica em "Solicitar Cancelamento". <br> 2. Preenche motivo e confirma. <br> 3. Sistema grava e notifica a outra parte. <br> 4. Se aceito, aplica cancelamento. |
| **Fluxo Alternativo** | **A1.** Cancelamento antes da aceitação da proposta. <br> **A2.** Cancelamento com disputa. <br> **A3.** Cancelamento parcial. |
| **Fluxo Exceção** | **E1.** Cancelamento não permitido. <br> **E2.** Falha em reembolso. <br> **E3.** Motivo ausente. |


### UC10 - Conversar Sobre Projeto (Chat / Mensagens)

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC10 - Conversar Sobre Projeto |
| **Função** | Permite a comunicação direta entre Contratante e Contratado. |
| **Atores** | Contratante / Contratado |
| **Pré-condição** | • Projeto criado com usuários vinculados. |
| **Pós-condição** | • Mensagens registradas no histórico. |
| **Fluxo principal** | 1. Usuário acessa aba "Mensagens". <br> 2. Sistema carrega histórico. <br> 3. Usuário envia mensagem/arquivo. <br> 4. Sistema grava e notifica. |
| **Fluxo Alternativo** | **A1.** Conversa em grupo. <br> **A2.** Agendar reunião. <br> **A3.** Mensagem destacada. |
| **Fluxo Exceção** | **E1.** Anexo inválido. <br> **E2.** Conteúdo bloqueado. <br> **E3.** Notificação falhou. |


### UC11 - Avaliar Projeto/Profissional

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC11 - Avaliar Projeto/Profissional |
| **Função** | Permite que o Contratante avalie o profissional e o projeto. |
| **Atores** | Contratante |
| **Pré-condição** | • Projeto concluído. <br> • Contratante autenticado e vinculado. |
| **Pós-condição** | • Avaliação registrada e associada ao perfil. |
| **Fluxo principal** | 1. Sistema solicita avaliação ao Contratante. <br> 2. Contratante preenche nota/comentário. <br> 3. Confirma envio. <br> 4. Sistema valida e publica. |
| **Fluxo Alternativo** | **A1.** Avaliação anônima. <br> **A2.** Avaliação adiada. <br> **A3.** Avaliação parcial. |
| **Fluxo Exceção** | **E1.** Avaliação ofensiva. <br> **E2.** Projeto não vinculado. <br> **E3.** Erro ao publicar. |


### UC12 - Contra-proposta (Negociação)

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC12 - Contra-proposta |
| **Função** | Permite que uma parte envie contraproposta em negociação. |
| **Atores** | Contratante / Contratado |
| **Pré-condição** | • Proposta inicial em aberto. <br> • Partes autenticadas. |
| **Pós-condição** | • Contra-proposta registrada. |
| **Fluxo principal** | 1. Parte abre proposta. <br> 2. Preenche novos termos. <br> 3. Outra parte recebe notificação. <br> 4. Aceita, recusa ou envia nova. |
| **Fluxo Alternativo** | **A1.** Múltiplas rodadas. <br> **A2.** Ajuste parcial. <br> **A3.** Mediação automática. |
| **Fluxo Exceção** | **E1.** Fora dos limites. <br> **E2.** Proposta expirada. <br> **E3.** Erro ao gravar versão. |


### UC13 - Realizar Pagamentos

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC13 - Realizar Pagamentos |
| **Função** | Permite realizar pagamentos de assinatura ou projetos. |
| **Atores** | API Pagamento, Contratante, Contratado |
| **Pré-condição** | • Pedido ou assinatura criada. <br> • Método de pagamento válido. |
| **Pós-condição** | • Transação registrada com status. <br> • Atualização de assinatura ou projeto. |
| **Fluxo principal** | 1. Sistema solicita cobrança à API. <br> 2. API valida dados. <br> 3. Sistema envia transação. <br> 4. API retorna status. <br> 5. Sistema registra e atualiza. <br> 6. Emite comprovante. |
| **Fluxo Alternativo** | **A1.** Escolher outro método. <br> **A2.** Pagamento antecipado via outro canal. |
| **Fluxo Exceção** | **E1.** Dados inválidos. <br> **E2.** API indisponível. <br> **E3.** Pagamento recusado. |


### UC14 - Realizar Assinatura

| Campo | Descrição |
|-------|-----------|
| **Identificação** | UC14 - Realizar Assinatura |
| **Função** | Permite que o Contratado realize assinatura de um plano. |
| **Atores** | Contratado |
| **Pré-condição** | • Contratado logado. <br> • Pelo menos um plano disponível. |
| **Pós-condição** | • Assinatura registrada e ativa. |
| **Fluxo principal** | 1. Contratado acessa assinaturas. <br> 2. Sistema lista planos. <br> 3. Contratado escolhe plano. <br> 4. Confirma assinatura. <br> 5. Sistema aciona UC13. <br> 6. Após pagamento, assinatura é ativada. |
| **Fluxo Alternativo** | Contratado troca de plano ou desiste antes de confirmar. |
| **Fluxo Exceção** | Pagamento recusado ou API indisponível. |



---
