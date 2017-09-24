Versão: 1.00

# Introdução

Este documento apresenta uma visão geral do sistema e utiliza uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.

# Representação da Arquitetura

O referido sistema fará uso do modelo arquitetural MVC. Nele a arquitetura é dividida entre três camadas. A primeira camada, Model, fica responsável pela modelagem de dados e por todas as interações relacionados aos dados. Já a segunda camada, a View, tem por objetivo tornar possível a interface do usuário com o sistema. Por último, a Controller é responsável por tratar as requisições do usuário e passar para as outras camadas.

![Imagem](https://github.com/matheuspiment/eir/blob/master/docs/Arquitetura.png)

# Metas e Restrições

**Suportabilidade**
* O software inicialmente será suportado pelos navegadores web, Mozilla Firefox, Google Chromenas suas versões devidamente atualizadas para o sistema operacional Windows. 

**Usabilidade**
* A usabilidade simples e intuitiva do software será garantida por meio da aceitação do patrocinador.

**Confiabilidade**
* A confiabilidade é assegurada pela cobertura de teste, mínima, de 50%.

# Visão Lógica

O padrão arquitetural MVC separa a aplicação em três camadas: Model, View e Controller. Dentro da arquitetura essas camadas são implementadas por meio de três pacotes principais, de mesmo nome. Além destes se encontram pacotes de configurações. Nesta arquitetura, tanto a modelagem de dados, a interação do usuário e o processamento de requisições é designada a cada uma das camadas MVC respectivamente. A justificativa em separar a aplicação entre estes pacotes reside na fácil manutenibilidade, de forma que alterações feitas no layout da aplicação não alteram a modelagem de dados, e vice-versa. A camada Model fica responsável por realizar a modelagem das entidades às quais o sistema deseja guardar dados. Apesar dela possuir todos os recursos relativos à manipulação dos dados, ela não tem autonomia para executá-los. A View é a camada de interação com o usuário, responsável pela representação visual da Model. O acesso a Model é realizado através da Controller. A Controller deve fazer a ligação entre a View e a Model, de maneira que receba as requisições do usuário e relacione a uma Model, retornando os dados à uma View. Ela deve tomar decisões de qual Model usar e que pedidos foram solicitados a ela.

# Visão de Usuários e Sistema

![Imagem](https://github.com/matheuspiment/eir/blob/master/docs/UsuarioXsistema.png)

* **Usuário**
   - O usuário utiliza o sistema para visualizar informações e realizar solicitações, exemplo: o usuário utiliza o sistema para consultar relatórios, solicitação de medicamentos.
   - O usuário depende do atendente para realizar a retirada do sistema em uma Unidade de Saúde. 

* **Atendente** 
   - O atendente utilizar o sistema para realizar mantem medicamentos, e para entrega de medicamentos para os usuários entre outras.

* **Administrador**
   - O administrador utilizar o sistema para realizar consultas de relatórios, mantem categorias de medicamentos, mantem unidade, entre outras.
   - O administrador mantem atendente. 

# Casos Críticos

![Imagem](https://github.com/matheuspiment/eir/blob/master/docs/CasosCriticos.png)