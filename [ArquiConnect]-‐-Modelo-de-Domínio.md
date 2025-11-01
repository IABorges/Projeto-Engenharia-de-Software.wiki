## 1. Modelos de Domínio — ArquiConnect

![Diagrama sem nome drawio](https://github.com/user-attachments/assets/5bb70b69-0de4-4a1a-9cc0-0cd63b13c2b3)

## 2. Rastreabilidade das Classes Conceituais

| Classe | Atributos | Requisitos Funcionais | Casos de Uso |
|---------|------------|------------------------|----------------|
| **Contratado** | nome: String <br> email: String (UNIQUE) <br> senha: String <br> endereco: String <br> telefone: String <br> biografia: String <br> valorHora: Double <br> portfolio: String <br> cpfCnpj: String (UNIQUE) <br> especialidade: String <br> dataCadastro: Date <br> ativo: Boolean | RF01 | UC2 - Cadastrar (Modelo de Domínio) |
| **Contratante** | nome: String <br> email: String (UNIQUE) <br> senha: String <br> endereco: String <br> telefone: String <br> cpfCnpj: String (UNIQUE) <br> dataCadastro: Date <br> ativo: Boolean | RF02 | UC1 - Cadastrar |
| **Assinatura** | tipo: String (basic, premium, enterprise) <br> dataInicio: Date <br> dataFim: Date <br> valorMensal: Double <br> ativa: Boolean <br> dataRenovacao: Date | RF10 | UC14 - Realizar Assinatura |
| **Solicitação de Serviço** | titulo: String <br> descricao: String <br> cidade: String <br> estado: String <br> valorOrcamento: Double <br> urgencia: String (baixa, média, alta) <br> especialidadeRequerida: String <br> dataLimite: Date <br> dataCriacao: Date <br> status: String (aberta, em_analise, fechada, cancelada) | RF03 | UC4 - Solicitar Serviço |
| **Proposta** | descricao: String <br> valorProposto: Double <br> prazoEntrega: String <br> dataEnvio: Date <br> status: String (enviada, aceita, rejeitada, expirada) <br> observacoes: String <br> valorContraProposta: Double (NULL = sem contra-proposta) <br> prazoContraProposta: String (NULL = sem contra-proposta) <br> observacoesContratante: String | RF08 | UC7 - Enviar Proposta de Projeto <br> UC12 - Contra-Proposta (Modelo de Domínio) |
| **Projeto** | titulo: String <br> descricao: String <br> valorAcordado: Double <br> prazoAcordado: String <br> dataInicio: Date <br> dataFimPrevista: Date <br> dataFimReal: Date <br> status: String (iniciado, em_andamento, entregue, finalizado, cancelado) <br> observacoes: String | RF03 | UC7 - Enviar Proposta <br> UC12 - Contra-Proposta |
| **Pagamento** | valor: Double <br> dataPagamento: Date <br> metodoPagamento: String (cartao, pix, boleto) <br> status: String (pendente, processando, aprovado, rejeitado) <br> tipo: String (assinatura, projeto) <br> descricao: String | RF11 | UC13 - Realizar Pagamentos |
| **Avaliacao** | nota: Integer (1–5) <br> descricao: String (mínimo 300 caracteres) <br> dataAvaliacao: Date <br> recomendaria: Boolean | RF09 | UC11 - Avaliar Projeto/Profissional |

---

## 3. Relacionamento entre Classes e Regras de Negócio

| Relacionamento | Multiplicidade | Regra de Negócio |
|----------------|----------------|------------------|
| **Contratado — Assinatura** | 1 : 1..* (um contratado deve ter pelo menos uma assinatura e pode ter várias ao longo do tempo) | RN07 |
| **Contratante — Solicitação de Serviço** | 1 : 0..* (um contratante pode criar várias solicitações de serviço) | RN04 |
| **Solicitação de Serviço — Proposta** | 1 : 0..* (uma solicitação pode receber várias propostas) | RN09 |
| **Contratado — Proposta** | 1 : 0..* (um contratado pode enviar várias propostas) | RN03 |
| **Solicitação de Serviço — Projeto** | 1 : 0..1 (uma solicitação pode gerar no máximo um projeto) | RN09 |
| **Proposta — Projeto** | 1 : 0..1 (uma proposta aceita resulta em um projeto) | RN09 |
| **Assinatura — Pagamento** | 1 : 0..* (uma assinatura pode gerar vários pagamentos mensais) | RN08 |
| **Projeto — Pagamento** | 1 : 0..* (um projeto pode gerar vários pagamentos em parcelas) | RN10 |
| **Projeto — Avaliação** | 1 : 0..1 (um projeto pode receber uma avaliação) | RN05 |
