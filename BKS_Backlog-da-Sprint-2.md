Versão: 1.01

# Backlog - Sprint 02

## US#005 - User Story Manter medicamentos

>Eu, como Atendente, desejo manter (cadastrar, atualizar e remover) os medicamentos na minha farmácia (Unidade de saúde que sou responsável) no sistema, para que eu possa organizar melhor o estoque da unidade de saúde e manter a quantidade de cada medicamento sempre atualizada com sua disponibilidade.

### Detalhamento técnico

**US#005.0001 - Cadastrar Medicamento**

**Papel responsável:** Atendente

**Descrição:** O Atendente realizar o cadastro de medicamentos no sistema, com os dados abaixo:

>* Nome do medicamento (200 caracteres);
>* Código de barras (número inteiro);
>* Composição (200 caracteres);
>* Tipo (30 caracteres);
>* Dosagens (100 caracteres);
>* Informações (200 caracteres);
>* Data de atualização (formato de data e hora).  

**Critérios de Aceitação:**

    Só o Adente pode cadastrar medicamentos no sistema.
    Não pode cadastrar um medicamento já existente.
    Não pode haver campos em brancos no cadastro.
    Os medicamentos devem ser cadastrado e apresentado na lista de disponíveis, ou retirados da lista caso seja removido.

### US#005.0002 - Atualizar Medicamentos

**Papel responsável: Atendente**

**Descrição:** O Atendente pode realizar a edição dos dados listados abaixo dos medicamento existentes no sistema.

>* Composição (200 caracteres);
>* Tipo (30 caracteres);
>* Dosagens (100 caracteres);
>* Informações (200 caracteres);

**Critérios de Aceitação:**

    Só o Adente pode cadastrar medicamentos no sistema.
    Não pode haver campos em brancos no cadastro.

### US#005.0003 - Remover Medicamentos da base de dados

**Papel responsável:** Atendente

**Descrição:** O atendente pode realizar a remoção de um medicamento sempre que se deseja.

**Critérios de Aceitação:**

    Só o Atendente pode remover um medicamento no sistema.
    Os medicamentos removidos da base de dados do sistema devem devem ser atualizados de forma imediata para os usuários.

---

## US#007 - User Story Manter usuário

>Eu, como Usuário, desejo manter inclui (cadastrar e atualizar) o meu cadastro no sistema, para fazer uso de todas as funcionalidades que o EIR oferece, podendo atualizar meus dados pessoais sempre que necessário.

### Detalhamento técnico

**US#007.0001 - Cadastrar Usuário**

**Papel responsável:** Usuário

Descrição: O usuário realizar o seu próprio cadastro no sistema, com os dados abaixo:

>* Nome (200 caracteres);
>* Cpf (número inteiro);
>* Matricula (número inteiro);
>* Endereço:
>>* Logradouro (100 caracteres);
>>* Bairro (100 caracteres);
>>* CEP (8 caracteres);
>>* Cidade (100 caracteres);
>>* UF (2 caracteres); 
>>* Complemento (150 caracteres);
>* Telefone (11 caracteres);
>* E-mail (50 caracteres);
>* Data de cadastro (formato de data e hora);

**Critérios de Aceitação:**

    O próprio usuário pode se cadastrar no sistema.
    Não pode cadastrar um usuário já existente.
    Não pode haver campos em brancos no cadastro.

**US#007.0002 - Atualizar dados de usuário**

**Papel responsável:** Usuário

Descrição: O usuário pode realizar a edição dos dados listados abaixo.

>* Nome (200 caracteres);
>* Cpf (número inteiro);
>* Matricula (número inteiro);
>* Endereço:
>>* Logradouro (100 caracteres);
>>* Bairro (100 caracteres);
>>* CEP (8 caracteres);
>>* Cidade (100 caracteres);
>>* UF (2 caracteres); 
>>* Complemento (150 caracteres);
>* Telefone (11 caracteres);
>* E-mail (50 caracteres);
>* Data de cadastro (formato de data e hora);

**Critérios de Aceitação:**

    O próprio usuário pode atualizar dados seus no sistema.
    Não pode haver campos em brancos.


## US#011 - User Story Reservar medicamentos

>Eu, como Usuário, desejo reservar medicamentos, que estiverem disponíveis nas unidades de saúde para poder receber minha medicação / retirar a medicação.  
  
### Detalhamento técnico

**US#011.0001 - Reservar medicamentos**

**Papel responsável:** Usuário

Descrição: O usuário realizará a reserva de seus medicamentos no sistema, para isso deverá informar os seguintes dados:

        Nome da Unidade (Farmácia) (100 caracteres);
        Nome do medicamento (100 caracteres);
        Quantidade (ml, gm) (8 caracteres);
        Unidades (quantidade de caixas) (10 caracteres);
        Informações adicionais (200 caracteres).

**Critérios de Aceitação:**

    O próprio usuário poderá reservar medicamentos no sistema.
    Para reservar os medicamentos é necessários que o usuário esteja cadastrado no sistema.
    Antes de confirmar a reserva o sistema solicita que os usuário confirme seus dados cadastrais.
    O único campos de preenchimento opcional é o "Informações adicionais", os demais são de preenchimento obrigatório.
    O sistema só permite que o usuário faça a reserva dento do limite de medicamentos destinados para cada usuário.
    O sistema registra a data que o usuário fez a reserva do medicamento.
    Haverá um tempo limite para a retirada dos medicamentos reservados (este tempo é estabelecido pelo Administrador do sistema, ex: 5 dias úteis), caso o usuário não retire o medicamento dentro desse prazo, a reserva é cancelada.


## US#013 - User Story Entregar medicamentos 

>Eu, como Atendente desejo realizar e registrar a Entregar dos medicamentos para os usuários do sistema.  

### Detalhamento técnico

**US#013.0001 - Entregar medicamento**

**Papel responsável:** Atendente

Descrição: Ao entregar o medicamento para o usuário, o Atendente informa os dados abaixo para o sistema:

        Nome do Usuário (100 caracteres);
        Nome do medicamento (100 caracteres);
        Quantidade (ml, gm) (8 caracteres);
        Unidades (quantidade de caixas) (10 caracteres);
        Data da entrega do medicamento (10 caracteres);
        Informações adicionais (200 caracteres).

**Critérios de Aceitação:**

    Ao confirmar a Entrega, o sistema dá baixa desse medicamento no estoque.
    Apenas um Atendente cadastrado e autorizado poderá confirmar a Entrega de um medicamento no sistema.
    O único campos de preenchimento opcional é o "Informações adicionais", os demais são de preenchimento obrigatório.
