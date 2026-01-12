<img width="598" height="540" alt="RF05" src="https://github.com/user-attachments/assets/fcdd5d8a-2cb4-4286-97a8-701731f7abb3" />


# Gestão de Lotes (Produção)

## RF05 - Cadastrar Lote

**Pré-condições:**
* O usuário deve estar autenticado no sistema como administrador.
* Deve existir uma granja cadastrada vinculada ao administrador.

### Fluxo Principal
1. O administrador acessa a funcionalidade “Cadastrar Lote”.
2. O sistema exibe formulário para preenchimento dos dados do lote.
3. O administrador informa:
    * Data do alojamento (dia, mês, ano).
    * Linhagem das galinhas (nome da raça).
    * Quantidade de aves.
4. O administrador confirma o cadastro.
5. O sistema valida os dados informados.
6. O sistema registra o novo lote e vincula à granja do administrador.
7. O sistema confirma o sucesso da operação.

### Fluxos Alternativos
* **FA1 – Dados inválidos:**
    * Se algum dado for inválido ou faltar, o sistema exibe mensagem de erro e solicita correção.
* **FA2 – Granja não cadastrada:**
    * Se o administrador não possuir uma granja cadastrada, o sistema impede o cadastro do lote e orienta o usuário a cadastrar primeiro a granja.

---

## RF06 - Consultar Lotes

**Pré-condições:**
* O usuário deve estar autenticado no sistema como administrador.
* Deve existir ao menos um lote cadastrado.

### Fluxo Principal
1. O administrador acessa a funcionalidade “Lotes XX”.
2. O sistema exibe a lista de lotes cadastrados, com informações básicas (ex.: código, data de alojamento, linhagem, quantidade).
3. O administrador pode selecionar um lote específico para visualizar detalhes.
4. O sistema exibe informações completas do lote selecionado.

### Fluxos Alternativos
* **FA1 – Nenhum lote cadastrado:**
    * O sistema informa que não existem lotes cadastrados e sugere o cadastro de um novo lote.
* **FA2 – Erro na consulta:**
    * Se ocorrer falha de conexão ou erro no banco de dados, o sistema exibe mensagem de erro genérica e orienta tentar novamente.

---

## RF07 - Editar Lote

**Pré-condições:**
* O usuário deve estar autenticado no sistema como administrador.
* Deve existir ao menos um lote cadastrado.

### Fluxo Principal
1. O administrador acessa a funcionalidade “Editar Lote”.
2. O sistema exibe a lista de lotes disponíveis para edição.
3. O administrador seleciona o lote desejado.
4. O sistema exibe os dados atuais do lote.
5. O administrador altera as informações necessárias (ex.: quantidade de aves).
6. O administrador confirma a edição.
7. O sistema valida as alterações.
8. O sistema atualiza os dados do lote e confirma o sucesso da operação.

### Fluxos Alternativos
* **FA1 – Nenhum lote disponível:**
    * Se não houver lotes cadastrados, o sistema informa que não é possível editar e sugere cadastrar um novo lote.
* **FA2 – Dados inválidos:**
    * Se os dados editados forem inconsistentes (ex.: quantidade negativa), o sistema rejeita a operação e solicita correção.
* **FA3 – Cancelamento da edição:**
    * Se o administrador desistir antes de confirmar, o sistema mantém os dados originais do lote sem alterações.