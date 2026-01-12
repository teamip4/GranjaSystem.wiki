<img width="876" height="502" alt="RF09" src="https://github.com/user-attachments/assets/3108a74a-bb8b-4c1e-9a29-f9f3c5b2f323" />


# Registrar Gasto com Ração

### Atores
* **Usuário:** Administrador.

### Pré-condições
* O usuário deve estar autenticado no sistema.
* Deve existir uma granja cadastrada (já que o gasto é vinculado a ela).

### Fluxo Principal
1. O administrador acessa a funcionalidade “Registrar Gasto com Ração”.
2. O sistema exibe um formulário solicitando:
    * data da compra (dia, mês e ano);
    * quantidade de sacos comprados;
    * valor unitário de cada saco;
    * valor total da compra.
3. O administrador preenche os dados solicitados.
4. O sistema valida os valores (não podem ser negativos ou nulos).
5. O sistema registra o gasto vinculado à granja.
6. O sistema confirma a operação com a mensagem: “Gasto com ração cadastrado com sucesso”.

### Fluxos Alternativos
* **FA1 – Campos obrigatórios em branco:**
    * Se algum campo não for preenchido, o sistema exibe mensagem de erro e retorna ao passo 2.
* **FA2 – Valor total inconsistente:**
    * Caso o valor total informado não corresponda à multiplicação (quantidade de sacos × valor unitário), o sistema alerta o usuário e solicita correção.
* **FA3 – Cancelamento do registro:**
    * Se o administrador desistir antes da confirmação, nenhum gasto será gravado.