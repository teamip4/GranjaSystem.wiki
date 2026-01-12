<img width="883" height="561" alt="RF10" src="https://github.com/user-attachments/assets/fc5ad6ef-4ecf-4000-a70a-0736db3c0f32" />


# Registro de Produção de Ovos

**Objetivo:** Registrar diariamente a quantidade de ovos coletados, informando data (dia, mês e ano) e salvando os dados no sistema para controle da produção e identificação de possíveis picos de postura.

### Atores
* **Usuário:** Administrador.

### Pré-condições
* O sistema deve estar funcionando.
* Deve existir ao menos um lote cadastrado para vincular a produção.

### Fluxo Principal
1. O usuário acessa a funcionalidade de "Registro de Produção".
2. O sistema exibe o formulário de coleta.
3. O usuário seleciona o lote desejado.
4. O usuário informa a data da coleta (dia, mês e ano).
5. O sistema valida a data.
6. O sistema solicita a quantidade de ovos coletados.
7. O usuário informa a quantidade.
8. O usuário confirma o registro dos dados.
9. O sistema valida a quantidade e tenta salvar o registro.
10. O sistema exibe a mensagem de sucesso.

### Fluxos Alternativos
* **Data informada inválida:**
    1. O sistema detecta uma data inválida (ex.: 31/02, ano negativo, etc.).
    2. O sistema exibe erro: “Data inválida. Favor preencher corretamente.”
    3. O sistema retorna ao passo referente ao campo incorreto (passo 4).
* **Quantidade inválida:**
    1. O usuário informa quantidade negativa, zero ou texto inválido.
    2. O sistema alerta: “Quantidade inválida. Informe apenas números positivos.”
    3. O fluxo retorna ao passo 7 (preenchimento da quantidade).
* **Falha ao salvar os dados:**
    1. O sistema tenta salvar e ocorre erro.
    2. O sistema informa: “Erro ao salvar. Tente novamente.”
    3. O fluxo volta ao passo 8 (confirmação).