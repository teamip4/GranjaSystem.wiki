<img width="831" height="533" alt="RF08" src="https://github.com/user-attachments/assets/ea9a9a1d-e08c-4281-a059-3723cf89b5e7" />


# Controle de Alimentação

**Pré-condições:**
* O usuário deve estar autenticado no sistema como administrador.
* Deve existir ao menos um lote cadastrado.
* O lote selecionado deve ter 16 semanas ou mais desde a data de alojamento.

### Fluxo Principal
1. O administrador acessa a funcionalidade “Controle de Alimentação”.
2. O sistema exibe os lotes cadastrados que possuem 16 semanas ou mais.
3. O administrador seleciona o lote desejado.
4. O sistema calcula a quantidade necessária de ração multiplicando:
    * número de galinhas do lote × consumo médio diário
5. O administrador informa a quantidade de ração realmente consumida no dia (com data: dia/mês/ano).
6. O administrador confirma o registro.
7. O sistema valida os dados e armazena o consumo de ração vinculado ao lote e à data.
8. O sistema confirma o sucesso da operação e exibe a quantidade registrada.

### Fluxos Alternativos
* **FA1 – Lote com menos de 16 semanas:**
    * O sistema impede o cadastro e exibe mensagem informando que o lote ainda não atingiu a idade mínima para controle de alimentação.
* **FA2 – Dados inválidos ou inconsistentes:**
    * Se a quantidade informada for negativa ou nula, o sistema rejeita o cadastro e solicita a correção.
* **FA3 – Registro duplicado para o mesmo dia:**
    * Caso já exista um registro de ração para a mesma data e lote, o sistema exibe aviso e permite ao administrador:
        * sobrescrever o valor anterior; ou
        * manter o valor já cadastrado.
* **FA4 – Cancelamento:**
    * Se o administrador desistir antes da confirmação, o sistema não grava nenhum dado.