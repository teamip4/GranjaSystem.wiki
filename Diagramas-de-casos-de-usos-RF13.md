# RF13 - Alerta de Rotatividade de Lotes

### Atores
* **Sistema:** processo automático de monitoramento.
* **Usuário:** Administrador (destinatário da notificação).

### Pré-condições
* O administrador deve estar autenticado no sistema (para receber as notificações).
* Deve existir ao menos um lote cadastrado com data de alojamento registrada.

### Fluxo Principal
1. O sistema monitora continuamente a idade de cada lote (diferença entre a data atual e a data de alojamento).
2. Ao identificar que um lote atingiu **26 semanas** de idade (ou múltiplos, ex.: 52, 78 semanas), o sistema interpreta como momento ideal de rotatividade.
3. O sistema gera automaticamente uma notificação ao administrador.
4. O administrador recebe a mensagem do tipo:
    > “Atenção: o lote X completou 26 semanas. É o momento ideal para planejar o alojamento de um novo lote.”

### Fluxos Alternativos
* **FA1 – Sem lotes cadastrados:**
    * Se não houver nenhum lote na granja, o sistema não realiza monitoramento.
* **FA2 – Notificações duplicadas:**
    * O sistema deve garantir que a notificação seja enviada apenas uma vez por marco de 26 semanas para cada lote, evitando repetição desnecessária.
* **FA3 – Configuração personalizada (opcional / extensão futura):**
    * Caso o administrador defina manualmente um período diferente (ex.: 24 ou 28 semanas), o sistema utiliza esse valor em vez do padrão de 26 semanas.