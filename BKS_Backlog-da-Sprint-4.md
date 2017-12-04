Versão: 1.09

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
     CPF do usuário (11 caracteres);
     Telefone: (11 caracteres).

Ao selecionar um dos itens da lista é exibida as seguintes informações sobre o usuário:

     Nome (100 caracteres);
     cpf (11 caracteres);
     Senha (8 caracteres);
     Endereço:
          Logradouro (100 caracteres);
          Bairro (100 caracteres);
          CEP (8 caracteres);
          Cidade 100 caracteres);
          Estado (2 caracteres);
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
>O sistema exibirá a seguinte lista com as dúvidas mais frequentes:

>**O que é o Eir?**   
>O Eir é um projeto de um website para os cidadão da cidade de Goiânia - Goiás. O projeto tem como finalidade facilitar o acesso à informação de disponibilidade de medicamentos em Unidades Básicas de Saúde, Hospitais e Farmácias de Alto Custo da Prefeitura Municipal de Goiânia -­ GO.
---
>**Quais as Informações que o Eir me fornece?**   
>O Eir disponibiliza informações referentes às unidades, como endereço, telefone, horário de funcionamento e quais os medicamentos que esta unidade oferece.
---
>**Com o Eir é possível realizar a compra de medicamentos?**   
>O Eir é uma solução de alunos de graduação em Engenharia de Software da UFG/INF, com o intuito de facilitar o acesso a informação dos cidadão de Goiânia, o seu objetivo é garantir ao cidadão o acesso aos medicamentos disponibilizados pela rede publica. Desda maneira o Eir não caracteriza ou divulga informações sobre venda de medicamentos.
---
>**Como faço para usufruir das funcionalidades do Eir?**   
>Para ter acesso a todas as funcionalidades disponibilizadas pelo Eir basta fazer o seu cadastrado.
---
>**É necessário o pagamento de taxas para ter acesso ao Eir?**   
>Não, o Eir é totalmente gratuito.
--- 
>**O Eir divulga minhas informações?**   
>Não, o Eir não funciona como uma rede social, o seu papel é exclusivamente facilitar o acesso as informações de forma rápida e segura, para o Eir toda e qualquer informação de seus usuários é pessoal e de domínio não publico e apenas pessoas com perfil restrito a profissionais da área da saúde tem acesso ao mesmo.
--- 
>**O Eir funciona em quais sistemas operacionais?**   
>O Eir é um WebSite e funciona através do browser então em qualquer sistemas operacional (Linux, Windows, Mac, entre outros) com um browser instalado e com acesso a internet já é possível usufruir de todas as funcionalidades do Eir.
---
>**Posso acessar o Eir pelo celular?**    
>Sim, basta ter um navegador instalado e acesso a internet em seu aparelho.
---
>**Para acessar o Eir eu preciso de acesso a internet?**   
>Sim, o Eir é um WebSite online que necessita de acesso a internet para dar informações em tempo real sobre a disponibilidade de medicamentos bem como informações referente as unidades cadastradas.

## US#016 - User Story Relatório para usuário

>Eu, como Usuário desejo que o sistema apresente um relatórios contendo as informações publicas referente a distribuição dos medicamentos.

### Detalhamento técnico

**US#016.0001 - Relatório para usuário**

**Papel responsável:** usuário

**Descrição:** O usuário visualizar um relatório com as informações abaixo:
* Nome da unidade;
* Quantidade de medicamentos recebidos;
* Quantidade de medicamentos distribuído.

**Critérios de Aceitação:**
* Não deve apresentar informações confidencias nem pessoais.
* Deve ser uma ferramenta de fiscalização.