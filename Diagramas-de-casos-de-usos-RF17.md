# RF17 - Geração de Relatório de Vendas de Ovos

**Descrição:** O sistema deve gerar um relatório em PDF com os dados das vendas de ovos, incluindo data da venda, quantidade e total arrecadado.

### Fluxo Principal
1. O usuário acessa a funcionalidade **Relatórios → Vendas de Ovos**.
2. O sistema exibe os filtros disponíveis (intervalo de datas, galpão/lote, etc.).
3. O usuário seleciona as opções desejadas e confirma a geração do relatório.
4. O sistema busca no banco de dados todas as vendas de ovos registradas dentro do período solicitado.
5. O sistema organiza as informações em formato tabular, incluindo:
    * Data da venda.
    * Quantidade de ovos vendidos.
    * Valor da venda.
6. O sistema calcula o **total arrecadado** até a data atual.
7. O sistema gera o relatório em **PDF** com cabeçalho contendo título e data de emissão.
8. O sistema disponibiliza o arquivo PDF para download ou visualização.

### Fluxo Alternativo
* **Sem registros de vendas:**
    * Se não houver registros de vendas no período selecionado, o sistema deve gerar o relatório em PDF com a mensagem: **“Não foram encontradas vendas de ovos no período informado.”**