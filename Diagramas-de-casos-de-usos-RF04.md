<img width="773" height="426" alt="RF04" src="https://github.com/user-attachments/assets/1d7770b6-1535-46bc-84ed-a97abab00f95" />


# Descrição: Cadastro de Granja

O sistema deve permitir que o administrador registre o nome da granja vinculada à sua conta. Cada usuário administrador poderá possuir apenas uma granja cadastrada.

### Atores
* **Administrador:** usuário autenticado.

### Pré-condições
* O administrador deve estar autenticado no sistema.
* Não deve existir nenhuma granja já cadastrada para a conta do administrador.

### Fluxo Principal
1. O administrador acessa a funcionalidade “Cadastrar Granja”.
2. O sistema exibe um formulário solicitando o nome da granja.
3. O administrador informa o nome da granja.
4. O sistema valida o campo preenchido (não pode estar vazio).
5. O sistema registra a granja no banco de dados, vinculando-a ao administrador.
6. O sistema confirma a operação com a mensagem: “Granja cadastrada com sucesso”.

### Fluxos Alternativos
* **A1 – Campo em branco:**
    * Se o administrador não preencher o nome da granja, o sistema exibe a mensagem: “Informe o nome da granja” e retorna ao passo 2.