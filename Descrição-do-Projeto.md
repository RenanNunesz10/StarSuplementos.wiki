***
# Participantes do Grupo

Renan Silva Nunes - 10416905  /  Victor Santos - 10418871  /  Igor Shirata - 10418106  /  Vinícius Melo - 10416945  /  Lucas Lucinio - 10409498
***

# TG1

Empresa StarSuplementos

**Problema ou oportunidade percebida:**

- Os clientes enfrentam dificuldades ao buscar produtos específicos em uma loja física de suplementação devido ao tamanho do estoque e à organização deficiente. Eles expressam o desejo de uma maneira mais eficiente de verificar a disponibilidade de produtos, seus preços e as promoções em vigor antes de visitar a loja.

**Razão ou justificativa para esta demanda:**

- A demanda surge da necessidade de melhorar a experiência do cliente, facilitando sua busca por produtos específicos, preços e promoções, reduzindo o tempo gasto na loja e aumentando a satisfação do cliente. Além disso, a implementação de uma solução digital como um aplicativo pode diferenciar a loja no mercado, oferecendo uma experiência moderna e conveniente aos clientes.

**Descrição sucinta do produto de software:**

- O produto de software será um aplicativo móvel chamado "Bilufinder". O aplicativo permitirá aos usuários visualizar os produtos disponíveis em estoque na loja de suplementação. Eles poderão procurar por produtos específicos, localizá-los nos corredores e prateleiras em tempo real, verificar os preços atualizados e acompanhar as promoções em andamento.

**Identificação dos clientes, usuários e demais envolvidos/impactados:**

1. Clientes da loja de suplementação: São os principais beneficiários da solução, pois terão uma experiência de compra mais eficiente e conveniente.
2. Usuários do aplicativo Bilufinder: Qualquer pessoa que utilize o aplicativo para pesquisar produtos, preços e promoções na loja.
3. Equipe da loja: Serão os responsáveis por organizar a loja e o estoque, será impactada pela necessidade de integração do aplicativo com o sistema de gerenciamento de estoque e pela adaptação às novas dinâmicas de atendimento ao cliente.

**Principais critérios de qualidade para o produto:**

- Usabilidade: O aplicativo deve ser intuitivo e fácil de usar, mesmo para usuários não familiarizados com tecnologia.
- Confiabilidade: Deve fornecer informações precisas e atualizadas sobre disponibilidade de produtos, preços e promoções.
- Desempenho: O aplicativo deve ser responsivo e rápido, mesmo em condições de alto tráfego.
- Segurança: Deve garantir a segurança dos dados dos usuários, especialmente em transações financeiras, se houver.
- Integração: Deve ser integrado ao sistema de gerenciamento de estoque da loja para garantir a precisão das informações.
- Suporte: Deve fornecer suporte técnico eficaz para lidar com possíveis problemas e dúvidas dos usuários.

**Casos de Uso de Negócio por Ator:**

Cliente da Loja:
- Navegar pelo catálogo
- Adicionar Produto ao Carrinho
- Realizar Compra

**Descrição Resumida dos Casos de Uso:**

- Ator (Cliente): Inicia a busca por produtos no catálogo.

- Sistema: Realiza a busca no catálogo e retorna os resultados.

- Ator (Cliente): Visualiza os produtos listados e seleciona um específico.

- Ator (Cliente): Adiciona o produto selecionado ao carrinho de compras.

- Ator (Cliente): Acessa o carrinho de compras para revisar os itens selecionados.

- Sistema: Atualiza o carrinho de compras para refletir os itens selecionados.

- Ator (Cliente): Inicia o processo de checkout para finalizar a compra.

- Sistema: Solicita informações necessárias para a conclusão da compra, como detalhes de entrega e pagamento.

- Ator (Cliente): Fornece as informações solicitadas durante o processo de checkout.

- Sistema: Processa o pagamento e confirma a compra.

- Sistema: Apresenta uma confirmação da compra ao cliente, fornecendo detalhes do pedido e informações sobre a entrega.

**Fluxo Básico:**

- O cliente navega até o carrinho de compras.
- O cliente revisa os itens adicionados ao carrinho e faz ajustes, se necessário.
- O cliente inicia o processo de checkout.
- O sistema solicita as informações de entrega ao cliente.
- O cliente insere o endereço de entrega.
- O sistema solicita as informações de pagamento.
- O cliente insere os detalhes do cartão de crédito ou seleciona outro método de pagamento.
- O sistema processa o pagamento e confirma a compra.
- O sistema exibe uma confirmação da compra ao cliente.

Pós-condições: A compra é concluída e os produtos são preparados para entrega ao cliente.

**Diagrama de Caso de Uso:**


![Caso de Uso 3](https://github.com/RenanNunesz10/StarSuplementos/assets/142848799/7c3f88ae-538e-423b-8cfc-f0cea1f4c6a8)

# TG2

**Diagrama de Domínio:**

![Caso de Domínio 1](https://github.com/RenanNunesz10/StarSuplementos/assets/142848799/7c1b5385-d38b-497f-8924-773e0c948b12)


**Link de Acesso ao Wireframe no Figma:**

[BiluFinder - Figma](https://www.figma.com/file/aBgKsPUay8jGFWIhJ60GKj/Bilufinder?type=design&node-id=0%3A1&mode=design&t=YIItJEMq4ccJ74Qy-1)

_Em anexo estão prints do Wireframe._

![BiluFinder1](https://github.com/RenanNunesz10/StarSuplementos/assets/142848799/8cba4b0d-fdcd-4859-a358-f94412bec028)
![BiluFinder2](https://github.com/RenanNunesz10/StarSuplementos/assets/142848799/9446fdf4-f247-42a5-80f8-8abac682c03f)

# TG4

**Diagrama de Sequência:**

![Captura de tela 2024-05-07 204455](https://github.com/RenanNunesz10/StarSuplementos/assets/142848799/7b4ed1ac-4f83-4899-bb2b-dd4eee2ce716)

**DESCRIÇÃO DOS PADRÕES GRASP UTILIZADOS:**

**- Alta Coesão (High Cohesion):**
Isso significa que cada classe tem um conjunto de responsabilidades relacionadas e bem definidas, como se cada uma tivesse uma "missão" específica. É como se cada classe soubesse exatamente o que deve fazer e se concentrasse nisso, sem se dispersar em diferentes tarefas.

**- Baixo Acoplamento (Low Coupling):**
Isso se refere à forma como as classes interagem entre si. É como se elas trabalhassem juntas de forma cooperativa, mas cada uma mantendo sua independência. Elas se comunicam e colaboram, mas não estão fortemente ligadas umas às outras, o que facilita mudanças e manutenção.

**- Controlador (Controller):**
Imagine o controlador como o maestro de uma orquestra. Ele coordena e dirige todas as partes para garantir que a música saia corretamente. Da mesma forma, o padrão Controlador faz com que uma classe, como o Cliente, assuma a responsabilidade de coordenar as interações entre outras classes, como iniciar a busca por produtos e conduzir o processo de checkout.

**- Criador (Creator):**
Esse padrão está relacionado à responsabilidade de criar novas instâncias de objetos. É como se houvesse uma "fábrica" dentro de uma classe, responsável por produzir objetos quando necessário. No nosso caso, não há uma criação explícita de objetos no diagrama, mas se houvesse, o Cliente poderia assumir essa responsabilidade.

**- Controlador de Eventos (Event Controller):**
Aqui, o Cliente é como o organizador de um evento, coordenando todas as atividades. Ele controla e responde a eventos, como iniciar uma busca por produtos ou iniciar o processo de checkout. É como se o Cliente estivesse no comando, tomando decisões com base nas ações do usuário.

# TG5

**Diagrama de Componentes:**

![Captura de tela 2024-05-20 201436](https://github.com/RenanNunesz10/StarSuplementos/assets/142848799/80ebf08d-31d9-47fa-b093-9fdc4aa2f2fa)

**DESCRIÇÃO DAS CONEXÕES ENTRE OS COMPONENTES:**

**- BiluFinder <-> GerenciadorEstoque:**

O BiluFinder precisa consultar e exibir informações sobre a disponibilidade de produtos em tempo real para os usuários. Isso inclui detalhes como quantidade em estoque, localização no corredor e prateleira, e atualizações de inventário.

**- BiluFinder <-> GerenciadorPromoções:**

Os usuários frequentemente procuram promoções e descontos antes de realizar compras. O BiluFinder precisa acessar e exibir as promoções atuais para os produtos disponíveis.

**- BiluFinder <-> AutenticadorClientes:**

A segurança e a personalização da experiência do usuário são essenciais. O BiluFinder precisa autenticar os clientes para acessar informações personalizadas, realizar compras e visualizar o histórico de pedidos.

**- BiluFinder <-> GerenciamentoVenda:**

Todo o processo de compra, desde a seleção de produtos até a finalização da venda, precisa ser gerenciado eficientemente. O BiluFinder deve iniciar e concluir vendas, integrando o carrinho de compras do usuário.

**- GerenciamentoVenda <-> GerenciamentoPagamentos:**

Após a finalização da compra, é necessário processar o pagamento do cliente. O GerenciamentoVenda depende do GerenciamentoPagamentos para validar e completar transações financeiras.