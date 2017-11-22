Versão: 1.01

# Backlog - Sprint 04

## US#003 - User Story Pesquisar Usuário

>Eu, como Administrador, desejo pesquisar por usuários cadastrados no sistema, para confirmar dados e a entrega de medicamentos.

### Detalhamento técnico

**US#003.0001 - Pesquisar Usuários - Atendente**

**Papel responsável:** Atendente

**Descrição:** O Atendente pesquisar pelos dados dos usuários cadastrados na unidade na qual trabalha e visualiza no sistema os nomes correspondente aos dados fornecidos. 

     Nome do usuário (100 caracteres);
     CPF do usuário (15 caracteres).

**Critérios de Aceitação:**
<pre>
Para realizar a busca é necessário que o atendente insira pelo menos uma das informações.
Após realizar a busca o sistema exibe uma lista com as seguintes informações para cada 
usuário encontrado:

     Nome do usuário (100 caracteres);
     CPF do usuário (15 caracteres);
     Telefone: (12 caracteres).

Ao selecionar um dos itens da lista é exibida as seguintes informações sobre o usuário:

     Nome (100 caracteres);
     cpf (15 caracteres);
     Senha (8 caracteres);
     Endereço:
          Logradouro (50 caracteres);
          Bairro (100 caracteres);
          CEP (15 caracteres);
          Cidade (20 caracteres);
          Estado (20 caracteres);
          Complemento (150 caracteres);
     Telefone (12 caracteres);
     E-mail (50 caracteres);
     Nome da mãe (40 caracteres);
     Data de nascimento (10 caracteres);
     Informações adicionais (200 caracteres).
</pre>
  
## US#012 - User Story Perguntas e Respostas

>Eu, como Usuário, desejo que o sistema ofereça uma área onde eu possa tirar minhas duvidas sobre como proceder para obter minha medicação.

### Detalhamento técnico

**US#012.0001 - Lista com Perguntas e Respostas**

**Papel responsável:** Usuários

**Descrição:** O Usuários acessa a área "Perguntas e Respostas" nesta área há uma Lista com as principais duvidas dos usuários à respeito da utilização dos Eir e como ele pode auxilia-ló na busca por seus medicamentos.

**Critérios de Aceitação:**
<pre>
O sistema exibirá a seguinte lista com as dúvidas mais frequentes:

O que é o Eir?
O Eir é um projeto de um website para os cidadão da cidade de Goiânia - Goiás. O 
projeto tem como finalidade facilitar o acesso à informação de disponibilidade de 
medicamentos em Unidades Básicas de Saúde, Hospitais e Farmácias de Alto Custo da 
Prefeitura Municipal de Goiânia -­ GO.

Quais as Informações que o Eir me fornece?
O Eir disponibiliza informações referentes às unidades, como endereço, telefone, 
horário de funcionamento e quais os medicamentos que esta unidade oferece aos usuários.
As unidades, o Eir disponibilizar recurso para controle e atualização de seu estoque.

Como faço para visualizar os medicamentos disponíveis em uma unidade?
Basta fazer seu cadastro no Eir e depois localizar a unidade desejada na página 
de “Busca / Pesquisa”.

Sendo gestor de uma unidade que fornece medicamentos, como faço para usufruir dos 
recursos do Eir?
Basta que faça o cadastro da unidade de saúde no sistema, após isso, será possível: 
cadastrar Funcionários, cadastrar usuários, cadastrar medicamentos, pesquisar dados 
cadastrais de usuários, pesquisar por medicamentos, ter total controle do estoque de 
sua unidade e receber relatórios administrativos.

</pre>