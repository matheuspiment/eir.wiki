Versão: 3.00

# Propósito

O propósito do processo é estabelecer e manter planos que definem as atividades, recursos e responsabilidades do projeto, bem como prover informações sobre o andamento do projeto que permitam a realização de correções quando houver desvios significativos no desempenho do projeto.

# Definições

* **Aderência ao cronograma:** _Acompanhar o que foi planejado, detectar problemas e corrigí-los._
* **Não conformidade:** _Desvio em relação ao planejado._
* **Stakeholder:** _Pessoa ou grupo que tem interesse em uma empresa, negócio ou indústria._

# Políticas

* Durante a execução do projeto deverá ser seguido o Plano de Configuração para nomear os artefatos.
* O processo de construção pode sofrer alteração durante a execução do projeto. Caso seja identificado oportunidades de melhorias, as alterações devem ser documentadas (deverá apresentar justificativa) e aprovadas por pelo menos 75% da equipe.
* Ajustar o processo de execução do projeto pode afetar o Plano Geral do Projeto, o Termo de Abertura, o Escopo do Sistema e o Cronograma.
* Sempre que ocorrer ajuste nos documentos citados acima os mesmos deverão ser atualizados.
* Atividades que são realizadas de forma informal não serão documentadas (são consideradas atividades informais quando houver esta orientação no processo ou quando o processo informa que a mesma deve ser realizada, porém não orienta a documentação da mesma. Exemplo: Reunião de Validação do Sprint, entre outras).
* Tarefas que não estiverem descritas no processo podem ser executadas desde que sejam documentadas e aprovadas por pelo menos 51% da equipe.
* A sprint começa com a "Sprint 0" para detalhamento/refinamento das histórias selecionadas para execução da "Sprint 1".

# Ciclo de Vida do Projeto
A engenharia de software utiliza-se de metodologias, métodos e ferramentas visando agregar valor ao produto desenvolvido e produzir uma solução dos problemas inerentes tanto ao processo de desenvolvimento como ao produto de software. Com isso a engenharia de software não trata apenas de código e sim de todos os artefatos produzidos para gerir e promover uma qualidade aceitável ao produto, a Engenharia de Software passou a adotar metodologias de desenvolvimento para projetos.  

Hoje em dia as duas metodologias mais utilizadas são as tradicionais e as metodologias ágeis, cada uma com seus prós e contras,e em um projeto de software, a escolha da metodologia leva em conta vários fatores importantes como o tamanho do projeto e da equipe.

## Tradicionais

### Cascata

Uma das primeiras metodologias criadas para minimizar os problemas de desenvolvimento de software foi a metodologia Cascata. Ela representava um grande avanço no desenvolvimento de software. Principalmente se levar em conta que antes do surgimento das primeiras metodologias existia o que ficou vulgarmente conhecido como “codifica arrebenta”. Onde o mal ou nenhum levantamento de requisitos levava a sucessivas correções, debugs e muitas vezes ao fracasso do projeto.

Neste projeto será abordado a metodologia **cascata** nas fases iniciais do projeto, apartir da fase de desenvolvimento aborda-se o conceito de ágil.

## Ágil  

Os métodos ágeis surgiram para sanar problemas existentes nas metodologias tradicionais.Em meados de 2001 vários especialistas em processos de desenvolvimento de software se reuniram nos EUA, para tentar melhorar o desempenho de seus processos.
  
Assim surgiu o manifesto ágil, que valorizar:  

 **Indivíduos e interação** mais que **processos e ferramentas**;  
 **Software em funcionamento** mais que **documentação abrangente**;  
 **Colaboração com o cliente** mais que **negociação de contratos**.  

As metodologias ágeis utilizam-se de Users Stories ao invés de casos de uso. As duas metodologias ágeis serão abordadas no projeto são: O Scrum e o XP.  
  
### Scrum  
  
Scrum é uma metodologia ágil de desenvolvimento de software. A principal características do mesmo é a divisão do projeto em ciclos chamados de Sprints, que são curtas, ao invés de Iterações, que são bem mais longas. A Sprint representa uma box no qual um conjunto de atividades devem ser executadas.  
  
### Extreme Programming – XP  
  
A metodologia Extreme Programming (XP) é uma metodologia ágil focada no desenvolvimento rápido do projeto e visa garantir a satisfação do cliente, tendo como principais valores: Comunicação pessoal com o cliente, simplicidade, feedback e coragem. Sua principal característica é a programação em pares onde dois programadores juntam-se para implementar as users stories.  
  
Neste projeto serão utilizadas as duas metodologias ágeis de forma conjunta, onde serão utilizadas as melhores práticas do Scrum e algumas do XP. **SCRUM** mais como um framework gerencial e o **XP** para desenvolve menos esses aspectos e foca mais em boas práticas de engenharia de software.
  
* As reuniões diárias do scrum não irão acontecer, pois será implementada a programação em pares do XP onde a dúvida ou impedimento será resolvida com seu par.  
* Serão acrescentados mais papeis que o definido pelo scrum para atender a necessidade de coleta de requisitos e projeto detalhado do sistema, assim atender as boas praticas de Engenharia de Software propostas pelo XP.  
* Será adotado a pratica de teste definida no XP.  

# Papéis e Responsabilidades

**Papel:** _Scrum Master_  
**Responsabilidades:** _Assegura que a equipe não se comprometa excessivamente com relação aquilo que é capaz de realizar durante um Sprint. Mitiga e resolve quaisquer obstáculos que sejam levantados pela equipe. Administra e acompanha a execução do projeto. Controla o ambiente de desenvolvimento. Assegura que os demais integrantes da equipe não se desviem das políticas e dos procedimentos do processo._   

**Papel:** _Analista de Requisito_  
**Responsabilidades:** _Analisa o problema dos usuários e stakeholders. Define as necessidades dos mesmos. Define as características funcionais e não funcionais do sistema. Documenta e gerencia mudanças nos requisitos._  

**Papel:**_Analista de Projeto_    
**Responsabilidades:** _Cria  a estrutura do software a ser desenvolvido. Define o framework a ser usado na aplicação. Define a proposta de solução. Define a arquitetura. Identifica os casos críticos no sistema. Documenta a estratégia para situações críticas. Define visão geral do sistema._    

**Papel:** _Time/Equipe do Projeto_  
**Responsabilidades:** _Desenvolve novas soluções para o projeto. Auxilia na definição do backlog do projeto. Executa as atividades definitas no Sprint. Corrige erros/defeitos no sistema. Gerencia as atividades realizadas no Sprint. Participa das reuniões referentes ao Sprint. Propõe melhorias no processo de desenvolvimento._  

**Papel:** _Patrocinador_  
**Responsabilidades:** _Fornece requisitos. Valida o sprint/produto. Define o Sprint através da priorização de requisito/historias de usuário._  

# Métricas

Para cada métrica será dada uma descrição do que é a métrica, seus respectivos indicadores interpretativos, os resultados esperados para o projeto e as melhorias propostas para reverter quadros desfavoráveis, isto é, possíveis medidas que a equipe deve tomar para obter índices positivos quando estes estiverem comprometidos.  

| Métrica | Cobertura de teste |
|---------|--------------------|
| **Objetivo da Medição** | Garantir que o software não contenha erros de lógica ou digitação, assim tendo uma garantia de qualidade. |
| **Descrição** | A cobertura de código é importante para acompanhar o andamento dos desenvolvimento dos testes. Testes estes que garantem a qualidade e quantidades mínimas de erros de desenvolvimento. |
| **Fórmula** | O resultado será gerado automaticamente através de automação. |
| **Escala da Medição** | Racional |
| **Coleta** | Scrum Master |
| **Ferramenta:**| Sonar |
| **Procedimentos** |Será feito o uso da ferramenta no último commit para obter os dados. Será mantido junto com as outras métricas em uma tabela para acompanhar o software.|
| **Análise** |“Dentro do esperado” dado por CoberturaTeste > 50%; “Fora do planejado” dado por CoberturaTeste < 50%|
| **Providências** | Caso a métrica esteja abaixo do esperado, na primeira semana a equipe de desenvolvimento deve ser alertada apontada para possíveis materiais de ajuda. Se continuar por uma segunda semana, a equipe de gerência deve interferir, participando do desenvolvimento de testes. |

---

| Métrica | Duplicações de Código |
|---------|--------------------|
| **Objetivo da Medição** | Garantir o reaproveitamento de código, reduzindo duplicação de código idêntico ou semelhante. |
| **Descrição** | A análise estática também pode identificar código idêntico e semelhante. |
| **Fórmula** | Quantidade de sintaxes idênticas ou semelhantes presentes no código. |
| **Escala da Medição** | Racional |
| **Coleta** | Srum Master |
| **Ferramentas** | Rubycritic ou sonar |
| **Procedimentos** | Será feito o uso da ferramenta no último commit para obter os dados. Será mantido junto com as outras métricas em uma tabela para acompanhar o software. |
| **Análise** | Os resultados devem apresentar índices abaixo de 30, o que indica um código com pouca duplicação de código e potencialmente manutenível. |
| **Providências** | Caso a métrica esteja acima do esperado, na primeira semana a equipe de desenvolvimento deve ser alertada e apontada para possíveis materiais de ajuda. Se continuar por uma segunda semana, a equipe de gerência de interferir, participando da manutenção do código. |

# Comunicações

* As comunicações podem ocorre a qualquer momento e de forma informal, ou seja, não há necessidade de registro para comprovarem que as mesmas ocorreram, subentende-se que as comunicações ocorrem a todo momento em um processo de desenvolvimento ágil e que a efetividade das mesmas são mais relevantes que o seu registro.   
* As comunicações ocorreram nas ferramentas descritas abaixo.  
  
![Imagens](https://github.com/matheuspiment/eir/blob/master/docs/Comunicações.PNG)

# Macro Fluxo

![Imagens](https://github.com/matheuspiment/eir/blob/master/docs/Processo%20Eir%20Versão%202.0.png)

# Atividades

**Atividade:** _Planejar Projeto_  
**Responsabilidades**
* **Realização:** _Scrum Master_
* **Colaboração:** _Equipe do Projeto_
* **Informação:** _Não se aplica_  

**Tarefas:**  
1. Planejar o alcance do projeto  
2. Estimar esforços, custos e tempo (Alto Nível)  
3. Definir riscos do projeto (Alto Nível)  
5. Definir Plano de Configuração  
6. Definir Termo de Abertura 

**Pré-Condição:** _Receber uma solicitação_  
**Entradas:** _Não se aplica_  
**Critério de saída:** _Não se aplica_  
**Produtos:**  
1. Termo de Abertura
2. Plano de Configuração  

**Ferramentas:**
1. Pacote Office  
2. Google docs  
3. Draw.io  
4. GitHub  
5. Wiki  
6. Bizagi  

---

**Atividade:** _Definir Product Backlog_  
**Responsabilidades**
* **Realização:** _Analista de requisitos_
* **Colaboração:** _Equipe do Projeto_
* **Informação:** _Scrum Master_  

**Tarefas:**  
1. Elaborar e aplicar entrevistas   
2. Analisar e compreender as entrevistas  
3. Documentar requisitos em forma de **Histórias de Usuários**  

**Pré-Condição:** _Conclusão do Termo de Abertura_  
**Entradas:** _Não se aplica_  
**Critério de saída:** _Documentação concluída_  
**Produtos:**  
1. Product Backlog definido (Documento de Histórias de Usuários)

**Ferramentas:**
1. Pacote Office  
2. Google docs  
3. GitHub  
5. Wiki    

---

**Atividade:** _Definir Projeto Detalhado_  
**Responsabilidades**
* **Realização:** _Analista de Projeto_
* **Colaboração:** _Equipe do Projeto_
* **Informação:** _Não se aplica_  

**Tarefas:**  
1. Compreender visão geral projeto  
2. Documentar a visão geral do projeto  
3. Detalhar casos críticos  

**Pré-Condição:** _Finalização da etapa de definição do product backlog_  
**Entradas:** _Documento de Histórias de Usuários_  
**Critério de saída:** _Não se aplica_  
**Produtos:**  
1. Documento de Visão do Sistema  

**Ferramentas:**
1. Pacote Office  
2. Google docs  
3. Draw.io  
4. GitHub  
5. Wiki  
6. Bizagi  
7. Astah   

---

**Atividade:** _Definir Sprint Backlog_  
**Responsabilidades**
* **Realização:** _Scrum Master_
* **Colaboração:** _Equipe do Projeto e Patrocinador_
* **Informação:** _Não se aplica_  

**Tarefas:**  
1. Realizar estimativas para as atividades do Product Backlog  
2. Definir backlog para a sprint seguinte (dá prioridades as tarefas do backlog)  
3. Compreender as Histórias de usuários selecionadas para a sprint  
4. Atualizar Product Backlog

**Pré-Condição:** _Não se aplica_  
**Entradas:** _Product Backlog_  
**Critério de saída:** _Sprint Backlog definido e Sprint Backlog atualizado_  
**Produtos:**  
1. DPS - Documento de Planejamento da Sprint da Sprint (seguinte).

**Ferramentas:**
1. Pacote Office  
2. Google docs  
3. Draw.io  
4. GitHub  
5. Wiki  
6. Bizagi  

---

**Atividade:** _Desenvolver atividades do Sprint Backlog_  
**Responsabilidades**
* **Realização:** _Time (Equipe do Projeto)_
* **Colaboração:** _Scrum Master_
* **Informação:** _Não se aplica_  

**Tarefas:**  
1 [a]. Cada desenvolvedor escolhe a tarefa no KanBan para desenvolver   
1 [b]. Desenvolver tarefa escolhida incluir construir os teste unitários e o código fonte referente a tarefa selecionada/escolhida   
1 [c]. Atualiza KanBan  
1 [d]. Gerenciar a equipe de desenvolvimento  
2. Realizar as atividades 1 em um loop até que o KanBan esteja vazio   

**Pré-Condição:** _Ter o sprint backlog definido_  
**Entradas:** _Quadro KanBan_  
**Critério de saída:** _Término do período da sprint_  
**Produtos:**  
1. Tarefas do sprint backlog desenvolvidas 
2. DRS - Documento de Resultado da Sprint (Não finalizado). 

**Ferramentas:**
1. Pacote Office  
2. Google docs  
3. Draw.io  
4. GitHub  
5. Wiki  
6. Bizagi  
7. Astah 
8. IDE's
9. Rubycritic ou Sonar

---

**Atividade:** _Verificar/Avaliar a Execução da Sprint_  
**Responsabilidades**
* **Realização:** _Scrum Master_
* **Colaboração:** _Equipe do Projeto_
* **Informação:** _Não se aplica_  

**Tarefas:**  
1. Avaliar a execução da sprint  
2. Identificar e propor oportunidades de melhorias  
3. Documentar os resultados da execução da sprint  

**Pré-Condição:** _Não se aplica_  
**Entradas:** _Artefatos gerados na execução da sprint_  
**Critério de saída:** _Não se aplica_  
**Produtos:**  
1. DRS - Documento de Resultado da Sprint (finalizado)  

**Ferramentas:**
1. Pacote Office  
2. Google docs  
3. Draw.io  
4. GitHub  
5. Wiki  
6. Bizagi  
7. Astah 
8. Rubycritic ou sonar

---

**Atividade:** _Validar Sprint_  
**Responsabilidades**
* **Realização:** _Scrum Master_
* **Colaboração:** _Equipe do Projeto e Patrocinador_
* **Informação:** _Não se aplica_  

**Tarefas:**  
1. Validar a sprint  
2 [a]. As tarefas validadas são marcadas como concluídas  
2 [b]. As tarefas que não forem validadas retornarão no próximo sprint backlog  

**Pré-Condição:** _Não se aplica_  
**Entradas:** _Sprint terminada_  
**Critério de saída:** _Não se aplica_  
**Produtos:**  
1. Não se aplica  

**Ferramentas:**
1. Pacote Office  
2. Google docs  
3. Draw.io  
4. GitHub  
5. Wiki  
6. Bizagi  
7. Astah 
8. IDE's

---

**Atividade:** _Planejar Backlog da Sprint_  
**Responsabilidades**
* **Realização:** _Scrum Master_
* **Colaboração:** _Equipe do Projeto e Patrocinador_
* **Informação:** _Não se aplica_  

**Tarefas:**  
1. Refinar as atividades selecionadas do backlog  
2. Documentar as atividades  
3. Compreender as Histórias de usuários selecionadas para a sprint  
4. Gerar kanban

**Pré-Condição:** _Não se aplica_  
**Entradas:** _Product Backlog_  
**Critério de saída:** _Sprint Backlog definido e Sprint Backlog atualizado_  
**Produtos:**  
1. BKS - Backlog da Sprint
2. Kanban

**Ferramentas:**
1. Pacote Office  
2. Google docs  
3. Draw.io  
4. GitHub  
5. Wiki  
6. Bizagi  