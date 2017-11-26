Versão: 1.00

# Backlog - Sprint 03

## US#008 - User Story Pesquisar Medicamentos

>Eu, como Usuário, desejo pesquisar por medicamentos no sistema, para saber quais farmácias (ou unidades de saúde) disponibilizam os medicamentos que faço uso.

### Detalhamento técnico

**US#008.0001 - Pesquisar Medicamento - Atendente**

**Papel responsável:** Atendente

**Descrição:** O Atendente pesquisar por medicamentos na unidade na qual trabalha e visualiza no sistema os medicamentos do estoque da unidade, para isso deve inserir pelo menos uma das seguintes informações:

     Nome do medicamento (200 caracteres);
     Composição/fórmula (200 caracteres);
     Código do medicamento (inteiro grande - 20 caracteres).

**Critérios de Aceitação:**

    Para realizar a busca é necessário que o atendente insira pelo menos uma das informações.
    Após realizar a busca o sistema exibe uma lista com as seguintes informações sobre para cada medicamento encontrado:

    Nome do medicamento (200 caracteres);
    Código do medicamento (inteiro grande - 20 caracteres);
    Quantidade (20 caracteres).


Ao selecionar um dos itens da lista é exibida as seguintes informações sobre o medicamento:
>* Nome do medicamento (200 caracteres);
>* Código do medicamento (inteiro grande - 20 caracteres);
>* Quantidade (20 caracteres);
>* Composição (200 caracteres);
>* Dosagens (100 caracteres);
>* Informações ao paciente (200 caracteres);
>* Informações técnicas - Dados farmacológicos gerais sobre o medicamento (500 caracteres);
>* Quantidade (20 caracteres);
>* Informações adicionais (200 caracteres).

**US#008.0002 - Pesquisar Medicamentos - Usuário**

**Papel responsável: Usuário**

**Descrição:** O Usuário pesquisa por medicamentos e visualiza no sistema os medicamentos do estoque da unidade, para isso deve inserir pelo menos uma das seguintes informações:

        Nome do medicamento (200 caracteres);
        Composição/fórmula (200 caracteres).

**Critérios de Aceitação:**

    Para realizar a busca é necessário que o usuário insira pelo menos uma das informações.
    Após realizar a busca o sistema exibe uma lista com as seguintes informações sobre para cada medicamento encontrado:

    Nome do medicamento (100 caracteres);
    Nome da Unidade que disponibiliza este medicamento (50 caracteres);
    Quantidade (20 caracteres).


Ao selecionar um dos itens da lista é exibida as seguintes informações sobre o medicamento:
>* Nome do medicamento (200 caracteres);
>* Código do medicamento (inteiro grande - 20 caracteres);
>* Quantidade (20 caracteres);
>* Composição (300 caracteres);
>* Dosagens (200 caracteres);
>* Informações ao paciente (200 caracteres);
>* Nome da Unidade que disponibiliza este medicamento (200 caracteres);
>* Quantidade (20 caracteres);
>* Informações adicionais (200 caracteres).

---
## US#009 - User Story Pesquisar Unidades/farmácias
>Eu, como Usuário, desejo pesquisar por farmácias no sistema, para saber horário de atendimento, funcionamento, endereço e telefone das unidades.

### Detalhamento técnico

**US#009.0001 - Pesquisar Unidades/farmácias**
**Papel responsável: Usuário**

**Descrição:** O Usuário pesquisa por medicamentos e visualiza no sistema os medicamentos do estoque da unidade, para isso deve inserir pelo menos uma das seguintes informações:

    Nome da Unidade (200 caracteres);
    Nome do Setor/bairro (100 caracteres).

**Critérios de Aceitação:**

    Para realizar a busca é necessário que o usuário insira pelo menos uma das informações.
    Após realizar a busca o sistema exibe uma lista com as seguintes informações para cada unidade encontrada:
      Nome da Unidade (200 caracteres);
      Telefone da Unidade (11 caracteres);


Ao selecionar um dos itens da lista é exibida as seguintes informações sobre a unidade:

>* Nome da Unidade (200 caracteres);
>* Identificador da Unidade (inteiro grande - 20 caracteres);
>* Endereço da Unidade 
>>* Logradouro (100 caracteres);
>>* Bairro (100 caracteres);
>>* CEP (8 caracteres);
>>* Cidade (20 caracteres);
>>* Estado (20 caracteres); 
>>* Complemento (100 caracteres);
>* Telefone da Unidade (11 caracteres);
>* Horário de funcionamento da Unidade (tipo time/horário).

---

## US#017 - User Story Relatório gerencial/administrativo
>Eu, como Administrador desejo que o sistema apresente relatórios Administrativos.

### Detalhamento técnico

**US#017.0001 - Emitir Relatório**  
  
**Papel responsável: Funcionário**  
  
**Descrição:** O Funcionário deseja obter relatórios gerenciais e administrativos, para isso deve inserir as seguintes informações:

    Data inicial (10 caracteres);
    Data final (10 caracteres).

**Critérios de Aceitação:**

    Para realizar a busca é necessário que o usuário insira datas válidas.
    A data inicial deve ser cronologicamente menor que a data final.
    A data final não poderá ser cronologicamente maior que a data atual.
    O relatório emitido deverá possuir os seguintes campos:

>* Nome da Unidade (200 caracteres);
>* Identificador da Unidade (inteiro grande - 20 caracteres);
>* Data de emissão do relatório (10 caracteres); 
>* Período referente ao relatório (data inicial e data final) (tipo date/data);
>* Medicamentos fornecidos (10 caracteres);
>>* Nome do medicamento (200 caracteres);
>>* Código do medicamento (inteiro grande - 10 caracteres); 
>>* Quantidade (10 caracteres).