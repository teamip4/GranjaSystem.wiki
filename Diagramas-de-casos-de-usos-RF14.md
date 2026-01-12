# Histórico de Produção por Galpão

### Atores
* **Usuário:** Administrador.

### Pré-condições
* O administrador deve estar autenticado no sistema.
* Deve existir ao menos um galpão com lotes cadastrados.
* Deve haver registros de produção de ovos (**RF10**).

### Fluxo Principal
1. O administrador acessa a funcionalidade “Histórico de Produção por Galpão”.
2. O sistema solicita a seleção de um galpão.
3. O administrador seleciona o galpão desejado.
4. O sistema processa todos os registros de produção de ovos vinculados a esse galpão desde a primeira coleta até a data atual.
5. O sistema calcula automaticamente:
    * Média diária de produção de ovos.
    * Média semanal de produção de ovos.
    * Média mensal de produção de ovos.
6. O sistema gera um relatório em formato **PDF** com as informações calculadas e organiza os dados em tabelas e/ou gráficos simples.
7. O sistema disponibiliza o PDF para download ou visualização direta.

### Fluxos Alternativos
* **FA1 – Nenhum dado disponível:**
    * Se o galpão não possuir registros de produção, o sistema exibe mensagem: “Não há dados de produção disponíveis para este galpão” e não gera o relatório.
* **FA2 – Cancelamento:**
    * Se o administrador desistir antes da confirmação, o sistema não gera o relatório.
* **FA3 – Exportação falha:**
    * Caso ocorra erro na geração do PDF, o sistema exibe mensagem de falha e sugere tentar novamente.