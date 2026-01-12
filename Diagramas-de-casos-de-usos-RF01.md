
<img width="618" height="444" alt="RF01" src="https://github.com/user-attachments/assets/cf113695-30ea-4b25-a5a5-b58a219caa77" />


# Descrição: Cadastro de Usuário
O sistema deve permitir o cadastro de novos usuários por meio do preenchimento de informações pessoais e de acesso.

### Atores
* **Usuário:** visitante não autenticado.

### Pré-condições
* O usuário não deve estar autenticado no sistema.
* O usuário deve fornecer um e-mail válido.
* O CPF informado não pode já estar cadastrado no sistema.

### Fluxo Principal
1. O usuário acessa a opção “Cadastrar usuário”.
2. O sistema exibe um formulário de cadastro solicitando os seguintes dados:
    * Nome
    * E-mail
    * Senha
    * Confirmar senha
    * CPF
    * Estado
    * Cidade
    * Telefone
3. O usuário preenche todos os campos obrigatórios.
4. O sistema valida os dados informados (formato de e-mail, senhas iguais, CPF válido, etc.).
5. O sistema armazena os dados no banco de dados.
6. O sistema confirma o cadastro exibindo uma mensagem de sucesso.

### Fluxos Alternativos
* **A1 – E-mail inválido:**
    * Se o e-mail informado não tiver formato válido, o sistema exibe a mensagem “E-mail inválido” e retorna ao passo 2.
* **A2 – Senhas não conferem:**
    * Se a senha e a confirmação de senha não coincidirem, o sistema exibe a mensagem “As senhas não correspondem” e retorna ao passo 2.
* **A3 – CPF inválido:**
    * Se o CPF informado não for válido, o sistema exibe a mensagem “CPF inválido” e retorna ao passo 2.
* **A4 – CPF já cadastrado:**
    * Se o CPF informado já existir no sistema, o sistema exibe a mensagem “Usuário já cadastrado” e encerra o fluxo.
* **A5 – Campos obrigatórios em branco:**
    * Se algum campo obrigatório não for preenchido, o sistema exibe a mensagem “Preencha todos os campos obrigatórios” e retorna ao passo 2.