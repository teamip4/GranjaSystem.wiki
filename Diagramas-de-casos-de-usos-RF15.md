# Geração de Relatório de Vacinação

### Atores
* **Usuário:** Administrador.

### Pré-condições
* O administrador deve estar autenticado no sistema.
* Deve existir ao menos um lote cadastrado.
* Devem existir registros de vacina aplicados em algum lote.

### Fluxo Principal
1. O administrador acessa a funcionalidade “Relatório de Vacinação”.
2. O sistema solicita a seleção de um lote (ou a opção de gerar relatório para todos os lotes).
3. O administrador confirma a seleção.
4. O sistema processa os registros de vacinação do(s) lote(s), incluindo:
    * Data da aplicação.
    * Tipo da vacina.
    * Valor individual da aplicação.
    * Valor total gasto com vacinas até a data atual.
5. O sistema organiza os dados em formato de relatório.
6. O sistema gera um **PDF** com as informações listadas, estruturadas em tabela e resumo de custos.
7. O sistema disponibiliza o PDF para download ou visualização.

### Fluxos Alternativos
* **FA1 – Nenhum registro encontrado:**
    * Se o lote não possuir vacinas registradas, o sistema exibe mensagem: “Não há registros de vacinação disponíveis para este lote” e não gera relatório.
* **FA2 – Cancelamento:**
    * Se o administrador desistir antes de confirmar, o sistema não gera relatório.
* **FA3 – Erro na exportação:**
    * Caso ocorra falha na geração do PDF, o sistema exibe aviso e sugere tentar novamente.