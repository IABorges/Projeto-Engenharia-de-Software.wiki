### StakeHolders
Os stakeHolders se dividem em 3 grupos:

- Profissionais que desejam ser contratados: incluem, por exemplo, arquitetos e engenheiros. Esses usuários têm interesse em encontrar projetos alinhados à sua área de especialização, apresentar seu portfólio e ampliar sua visibilidade profissional.

- Empresas interessadas em contratar: como construtoras e imobiliárias. Esses usuários buscam acesso a uma rede de profissionais especializados que possam atuar em diferentes etapas de uma obra.

- Pessoas interessadas em reformas: englobam pessoas comuns e microempresas. Esse caso é particular, pois, embora se assemelhe ao de construtoras e imobiliárias, apresenta necessidades distintas. Esses usuários buscam profissionais mais acessíveis, com especializações voltadas a demandas cotidianas ou de menor escala.

### Requisitos Funcionais
- RF01 – O sistema deve permitir cadastro de profissionais com os dados pessoais (nome, email, senha, endereço, telefone, biografia, valor/hora, portifólio, CPF/CNPJ )

- RF02 – O sistema deve permitir cadastro de clientes (nome, e-mail, senha, endereço,telefone, CPF/CNPJ)

- RF03 – O sistema deve permitir que o cliente crie solicitações de serviços, com o objetivo de encontrar arquitetos ou engenheiros disponíveis para atender ao seu projeto.

- RF04 – O sistema deve permitir que o cliente edite solicitações de serviços, com o objetivo de alterar as especificações de seu projeto.

- RF05 – O sistema deve permitir que o cliente visualize suas solicitações de serviços, com o objetivo de organizar seus pedidos de projeto.

- RF06 – O sistema deve permitir que o cliente exclua solicitações de serviços, com o objetivo de cancelar projetos errados ou mal formulados.

- RF07 – O sistema deve permitir que arquitetos e engenheiros pesquisem solicitações de projetos utilizando filtros avançados (cidade, estado, valor, urgência, especialidade

- RF08 – O sistema deve permitir que arquitetos e engenheiros enviem propostas técnicas para as solicitações dos clientes.

- RF09 – O sistema deve permitir que os clientes avaliem arquitetos e engenheiros após a conclusão de um projeto.

- RF10 - O sistema deve permitir que arquitetos e engenheiros adquiram e mantenham uma assinatura ativa.

- RF11 - O sistema deve ter uma área destinada aos pagamentos (para assinaturas e pagamentos de projetos)


### Requisitos Não Funcionais

- RNF01 – O sistema deve apresentar mensagens claras de erro sempre que alguma operação não puder ser concluída (ex.:formulário de avaliação de projeto incompleto; falha em renovar assinatura).

- RNF02 – As páginas do sistema devem carregar em menos de 3 segundos em conexões de banda larga padrão (10 Mbps).

- RNF03 – O sistema deve ser compatível com os principais navegadores modernos (Chrome, Firefox, Edge, Safari) em suas duas últimas versões.

- RNF04 – O sistema deve ser responsivo para mobile, desktop e tablet.

- RNF05 – A interface do sistema deve ser intuitiva, permitindo que novos usuários realizem o primeiro cadastro de solicitação em até 3 minutos, sem necessidade de treinamento.

- RNF06 - O sistema deve garantir disponibilidade mínima de 99% no período de 1 ano.

- RNF07 – Ao ser apontado um erro ele deve indicar exatamente onde e qual erro se refere

- RNF08 – O sistema deve manter um padrão de design consistente em mobile, tablet e desktop, garantindo que cores, fontes, ícones e fluxos de navegação não sofram variações significativas entre as diferentes plataformas.


### Restrições técnicas

- RT01 – O sistema deve ser desenvolvido utilizando React + TypeScript.

- RT02 - O sistema deve utilizer Supabase (PostgreSQL) como banco de dados.

- RT03 – O sistema deve armazenar imagens e PDFs dentro do Supabase.

- RT04 - O sistema deve rodar em ambiente cloud AWS.

### Regras de negócio

- RN01 – O cadastro de profissionais deve validar CPF ou CNPJ, impedindo duplicidade e
garantindo unicidade. (RF01)

- RN02 – O cadastro de clientes deve validar CPF ou CNPJ, impedindo duplicidade e
garantindo unicidade. (RF02)

- RN03 – O sistema só deve permitir propostas que contenham descrição e todos os campos
preenchidos obrigatoriamente. (RF03)

- RN04 – Os filtros de pesquisa de solicitações devem retornar apenas projetos ativos e ainda
não finalizados. (RF04)

- RN05 – A avaliação deverá incluir uma descrição complete com no minimo 300 caracteres
sobre o arquiteto e engenheiro e só poderá ser feita após a conclusão final do projeto.
(RF06)

- RN07 – Apenas arquitetos e engenheiros com assinatura ativa poderão enviar propostas.
(RF07)

- RN08 – O sistema deve validar pagamento e período de assinatura antes de permitir o envio
de propostas. (RF11)

- RN09 - Clientes só podem contratar após aceitar formalmente uma proposta técnica. (RF05)

- RN10 - O projeto só pode ser considerado como entregue após ambas as partes entrarem
em um acordo diante a entrega final. (RF06)

- RN11 - O sistema deve permitir que usuários recuperem ou redefinam sua senha com validação por e-mail. (RNF01)

### Diagrama de casos de uso

<img width="665" height="972" alt="EngSoft drawio (3)" src="https://github.com/user-attachments/assets/f5026c6b-ece6-4930-8b03-713fdb5c5055" />
