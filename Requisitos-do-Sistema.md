# Requisitos do Sistema

## Requisitos Funcionais (RF)

### Gestão de Acesso e Propriedade
* **RF01 - Cadastro de Usuário:** Registro com dados pessoais (CPF, Endereço, Contato).
* **RF02 - Login:** Autenticação via e-mail e senha.
* **RF03 - Recuperar Senha:** Redefinição de acesso via e-mail.
* **RF04 - Cadastro de Granja:** Vínculo de uma única granja por usuário administrador.

### Gestão de Lotes (Produção)
* **RF05 - Cadastro de Lotes:** Registro de linhagem, quantidade de aves e data de alojamento.
* **RF06 - Consulta de Lotes:** Visualização do status dos lotes cadastrados.
* **RF07 - Edição de Lotes:** Ajuste de quantidade de aves (correção de estoque).
* **RF14 - Alerta de Rotatividade:** Notificação automática para alojamento de novos lotes (ciclos de 26 semanas).

### Manejo Diário e Monitoramento
* **RF08 - Controle de Alimentação:** Registro diário de ração consumida (liberado a partir da 16ª semana).
* **RF10 - Registro de Produção:** Coleta diária de ovos por lote.
* **RF11 - Monitoramento de Postura:** Notificação automática de Início de Postura e Pico de Postura.
* **RF12 - Controle de Mortalidade:** Registro de óbitos e causas; alerta de mortalidade em massa.
* **RF13 - Vacinação:** Registro de aplicações de vacinas no lote.

### Gestão Financeira e Relatórios
* **RF09 - Gastos com Ração:** Registro de compra de sacos de ração e valores.
* **RF15 - Histórico de Produção:** Relatório PDF com médias diárias, semanais e mensais por galpão.
* **RF16 - Relatórios de Custos:**
    * Vacinação: Relatório de vacinas aplicadas e custos.
    * Alimentação: Relatório de compras de ração e consumo.
* **RF17 - Relatório de Vendas:** Consolidação de vendas de ovos e total arrecadado.


## Requisitos Não Funcionais (RNF)

| ID | Categoria | Descrição |
| :--- | :--- | :--- |
| **RNF01** | Segurança | Bloqueio de conta por 15 minutos após 3 tentativas falhas de login. |
| **RNF02** | Segurança | Criptografia de senhas utilizando BCrypt (cost factor ≥ 10). |
| **RNF03** | Segurança | Controle de sessão stateless via JSON Web Token (JWT). |
| **RNF04** | Desempenho | Geração de relatórios de produtividade em no máximo 5 segundos. |
| **RNF05** | Usabilidade | Interface mobile-first acessível em menos de 3 cliques para registros diários. |
| **RNF06** | Confiabilidade | Integridade dos dados por 5 anos e backups com recuperação em até 4h. |