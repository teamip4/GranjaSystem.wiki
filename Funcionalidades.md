# Funcionalidades e Casos de Uso

O sistema é dividido por níveis de acesso, com as seguintes responsabilidades:

## Ator: Usuário (Visitante)
* **Fazer Cadastro:** Criação de nova conta.
* **Fazer Login:** Acesso ao sistema.
* **Recuperar Senha:** Redefinição de credenciais.

## Ator: Administrador (Produtor)
* **Gerenciar Granja e Lotes:** Cadastro da propriedade e dos lotes de aves.
* **Lançamentos Diários:**
    * Registro de Ovos coletados.
    * Registro de Ração consumida.
    * Registro de Mortalidade diária.
* **Visualizar Alertas:**
    * Notificação de Pico de Postura.
    * Notificação de Rotatividade de Lotes (Ciclo de 26 semanas).
* **Gerar Relatórios (PDF):**
    * Histórico de Produção.
    * Relatórios de Vacinação, Alimentação e Vendas.

---

## Tecnologias Utilizadas
* **Backend:** C# (.NET MAUI)
* **Banco de Dados:** SQLite (EF Core)
* **Frontend:** React.js