# RF12 - Controle de Mortalidade por Lote

### Atores
* **Usuário:** Administrador.
* **Sistema:** monitoramento e notificação.

### Pré-condições
* O administrador deve estar autenticado no sistema.
* Deve existir ao menos um lote cadastrado.

### Fluxo Principal
1. O administrador acessa a funcionalidade “Controle de Mortalidade”.
2. O sistema exibe os lotes cadastrados.
3. O administrador seleciona o lote desejado.
4. O sistema apresenta formulário para registro de:
    * data (dia, mês e ano);
    * quantidade de galinhas mortas;
    * possível causa da morte (campo descritivo).
5. O administrador informa os dados solicitados.
6. O sistema valida os valores (ex.: quantidade não pode ser negativa ou maior que o número total de aves vivas do lote).
7. O sistema registra a mortalidade vinculada ao lote e à data.
8. O sistema confirma o sucesso da operação com a mensagem: “Registro de mortalidade adicionado com sucesso”.

### Fluxos Alternativos
* **FA1 – Campos obrigatórios em branco:**
    * Se a quantidade ou causa não forem informadas, o sistema exibe mensagem de erro e retorna ao passo 4.
* **FA2 – Quantidade inválida:**
    * Se o número informado for negativo ou maior que o total de aves restantes no lote, o sistema rejeita e solicita correção.
* **FA3 – Cancelamento do registro:**
    * Se o administrador desistir antes da confirmação, nenhum dado é salvo.

### Regra de Negócio – Notificação de Mortalidade em Larga Escala
Após cada registro de mortalidade, o sistema calcula a taxa de mortalidade no lote:

$$\text{Taxa de Mortalidade} = \frac{\text{Galinhas mortas no dia}}{\text{Total de aves do lote}} \times 100$$

Se a taxa diária ultrapassar um limite pré-configurado (ex.: **5%** em um único dia), o sistema:
* Envia uma notificação automática ao administrador com alerta de **“Mortalidade em larga escala detectada no lote X”**.