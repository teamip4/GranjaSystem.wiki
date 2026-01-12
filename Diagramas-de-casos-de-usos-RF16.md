# RF16 - Geração de Relatório de Alimentação

### Atores
* **Usuário:** Administrador.

### Pré-condições
* O administrador deve estar autenticado no sistema.
* Deve existir ao menos um registro de gasto com ração (**RF09**).

### Fluxo Principal
1. O administrador acessa a funcionalidade “Relatório de Alimentação”.
2. O sistema solicita a seleção do período desejado (ex.: mês, ano ou todos os registros).
3. O administrador confirma a seleção.
4. O sistema processa os registros de alimentação, incluindo:
    * Data da compra dos sacos de ração.
    * Quantidade de sacos comprados.
    * Valor unitário de cada saco.
    * Valor total gasto até a data atual.
5. O sistema organiza as informações em formato de tabela e resumo de custos.
6. O sistema gera um relatório em **PDF** com os dados processados.
7. O sistema disponibiliza o relatório para download ou visualização.

### Fluxos Alternativos
* **FA1 – Nenhum registro encontrado:**
    * Se não houver dados de compra de ração para o período selecionado, o sistema exibe mensagem: “Não há registros de alimentação disponíveis para o período selecionado” e não gera relatório.
* **FA2 – Cancelamento:**
    * Se o administrador desistir antes da confirmação, o sistema não gera o relatório.
* **FA3 – Erro na exportação:**
    * Se ocorrer falha na geração do PDF, o sistema exibe mensagem de erro e sugere tentar novamente.