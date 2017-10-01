Versão: 1.01

# Processo - Sprint 01

## US#001 - User Story Manter unidade de saúde

>Eu, como Administrador desejo manter incluir (cadastrar, atualizar e remover) o cadastro de Unidades de Saúde no sistema.

### Detalhamento técnico

**US#001.0001 - Cadastrar Unidade**

**Papel responsável:** _Administrador_  
 
**Descrição:** _O administrador realizar o cadastro das unidades no sistema, com os dados abaixo:_
>* Nome da Unidade;
>* Endereço da Unidade;
>* Telefone da Unidade;
>* Horário de funcionamento da Unidade.   

**Critérios de Aceitação:**

* Só o administrador pode cadastrar unidades no sistema.
* Não pode cadastrar uma Unidade mais de uma vez.
* Não pode haver campos em brancos em uma Unidade.
* As Unidades cadastradas devem ficar disponível para a visualização do Usuário.

---    

**US#001.0002 - Atualizar Unidade**

**Papel responsável:** _Administrador_  
 
**Descrição:** _O administrador pode realizar a edição dos dados listados abaixo nas unidades existentes no sistema._
>* Nome da Unidade;
>* Endereço da Unidade;
>* Telefone da Unidade;
>* Horário de funcionamento da Unidade.   

**Critérios de Aceitação:**

* Só o administrador pode atualizar unidades de saúde no sistema.
* Não pode haver duplicação nos dados de uma Unidade de Saúde incluir (verificar se os dados já constam no banco de dados).
* Não pode haver campos em brancos em uma Unidade.
* Os dados devem ser atualizados de imediatos nos banco de exibição para usuário.

---

**US#001.0003 - Remover Unidade**

**Papel responsável:** _Administrador_  
 
**Descrição:** _O administrador pode realizar a remoção de uma unidade sempre que se deseja._

**Critérios de Aceitação:**

* Só o administrador pode remover unidades de saúde no sistema.
* As unidades removidas devem ser atualizados de imediatos nos banco de exibição para usuário.

---

## US#002 - User Story Manter Funcionário

>Eu, como Administrador desejo manter incluir (cadastrar, atualizar e remover) o cadastro de funcionários Unidades de Saúde no sistema, para que o quadro de funcionários da unidade estejam sempre atualizados no sistema.

### Detalhamento técnico

**US#002.0001 - Cadastrar Funcionário**

**Papel responsável:** _Administrador_  
 
**Descrição:** _O administrador realizar o cadastro de funcionários no sistema, com os dados abaixo:_
>* Nome;
>* cpf;
>* matricula;
>* Endereço;
>* Telefone
>* E-mail;
>* função;
>* data de admissão;
>* Informações adicionais.  

**Critérios de Aceitação:**

* Só o administrador pode cadastrar funcionários no sistema.
* Não pode cadastrar um funcionário já existente.
* Não pode haver campos em brancos no cadastro.

---    

**US#002.0002 - Atualizar dados de funcionários**

**Papel responsável:** _Administrador_  
 
**Descrição:** _O administrador pode realizar a edição dos dados listados abaixo dos funcionários existentes no sistema._
>* Nome;
>* Endereço;
>* Telefone
>* E-mail;
>* função;
>* Informações adicionais.   

**Critérios de Aceitação:**

* Só o administrador pode atualizar dados de funcionários no sistema.
* Não pode haver campos em brancos em no cadastro de um funcionário.

---

**US#002.0003 - Remover funcionário da base de dados**

**Papel responsável:** _Administrador_  
 
**Descrição:** _O administrador pode realizar a remoção de um funcionário sempre que se deseja._

**Critérios de Aceitação:**

* Só o administrador pode remover um funcionário no sistema.
* Os funcionários removidos da base de dados do sistema devem perde acesso ao mesmo imediatamente.

---

## US#005 - User Story Manter medicamentos

>Eu, como Atendente, desejo manter (cadastrar, atualizar e remover) os medicamentos na minha farmácia (Unidade de saúde que sou responsável) no sistema, para que eu possa organizar melhor o estoque da unidade de saúde e manter a quantidade de cada medicamento sempre atualizada com sua disponibilidade.

### Detalhamento técnico

**US#005.0001 - Cadastrar Medicamento**

**Papel responsável:** _Atendente_  
 
**Descrição:** _O Atendente realizar o cadastro de medicamentos no sistema, com os dados abaixo:_
>* Nome do medicamento;
>* Composição - Ingredientes e suas dosagens;
>* Informações ao paciente;
>* Informações técnicas - Dados farmacológicos gerais sobre o medicamento;
>* Quantidade;
>* Informações adicionais.  

**Critérios de Aceitação:**

* Só o Adente pode cadastrar medicamentos no sistema.
* Não pode cadastrar um medicamento já existente.
* Não pode haver campos em brancos no cadastro.
* Os medicamentos devem ser cadastrado e apresentado na lista de disponíveis, ou retirados da lista caso seja removido.

---    

**US#005.0002 - Atualizar Medicamentos**

**Papel responsável:** _Atendente_  
 
**Descrição:** _O Atendente pode realizar a edição dos dados listados abaixo dos medicamento existentes no sistema._
>* Informações ao paciente;
>* Informações técnicas - Dados farmacológicos gerais sobre o medicamento;
>* Quantidade;
>* Informações adicionais.    

**Critérios de Aceitação:**

* Só o Adente pode cadastrar medicamentos no sistema.
* Não pode haver campos em brancos no cadastro.

---

**US#005.0003 - Remover funcionário da base de dados**

**Papel responsável:** _Atendente_  
 
**Descrição:** _O atendente pode realizar a remoção de um medicamento sempre que se deseja._

**Critérios de Aceitação:**

* Só o atendente pode remover um medicamento no sistema.
* Os medicamentos removidos da base de dados do sistema devem devem ser atualizados de forma imediata para os usuários.