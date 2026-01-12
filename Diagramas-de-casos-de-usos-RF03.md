<img width="823" height="468" alt="RF03" src="https://github.com/user-attachments/assets/239122d4-e1bf-422f-adfd-d1e500d340de" />

# Descrição: Recuperação de Senha

O sistema deve permitir que usuários recuperem suas senhas através do e-mail cadastrado, enviando instruções para redefinição.

### Atores
* **Usuário:** não autenticado.

### Pré-condições
* O usuário deve possuir um cadastro válido no sistema.
* O usuário deve ter acesso ao e-mail cadastrado.

### Fluxo Principal
1. O usuário acessa a funcionalidade “Esqueci minha senha” na tela de login.
2. O sistema solicita que o usuário informe o e-mail cadastrado.
3. O usuário informa o e-mail.
4. O sistema valida o formato do e-mail.
5. O sistema verifica se o e-mail informado está cadastrado.
6. O sistema gera um token temporário ou link seguro para redefinição de senha.
7. O sistema envia um e-mail ao usuário com as instruções para redefinição da senha.
8. O usuário acessa o link recebido e define uma nova senha.
9. O sistema atualiza a senha no banco de dados.
10. O sistema confirma a redefinição com a mensagem: “Senha redefinida com sucesso”.

### Fluxos Alternativos
* **A1 – E-mail em branco:**
    * Se o usuário não informar o e-mail, o sistema exibe a mensagem: “Informe um e-mail válido” e retorna ao passo 2.
* **A2 – E-mail inválido:**
    * Se o e-mail informado não estiver em formato válido, o sistema exibe a mensagem: “Formato de e-mail inválido” e retorna ao passo 2.
* **A3 – E-mail não cadastrado:**
    * Se o e-mail informado não existir no banco de dados, o sistema exibe a mensagem: “E-mail não encontrado” e retorna ao passo 2.
* **A4 – Token expirado ou inválido:**
    * Se o usuário tentar usar um link/token vencido, o sistema exibe: “Link de redefinição expirado. Solicite novamente” e retorna ao passo 1.