# Checklist — Controles e Conformidade: Botium Toys

Fonte: relatório de escopo, metas e avaliação de risco da Botium Toys, fornecido pelo Coursera. Cada resposta se baseia apenas em evidência presente naquele relatório.

## Controles (14)

| Controle | Categoria | Tipo | Existe? | Evidência |
|---|---|---|---|---|
| Menor privilégio | Administrativo | Preventivo | Não | Todos acessam dados internos, inclusive cartão e PII/SPII |
| Plano de recuperação de desastres | Administrativo | Corretivo | Não | Nenhum plano em vigor |
| Política de senhas | Administrativo | Preventivo | Sim* | Existe, mas é mínima e fora dos padrões atuais |
| Separação de funções | Administrativo | Preventivo | Não | Não implementada |
| Firewall | Técnico | Preventivo | Sim | Bloqueia tráfego conforme regras bem definidas |
| IDS | Técnico | Detectivo | Não | Não instalado |
| Backups | Técnico | Corretivo | Não | Sem backups de dados críticos |
| Antivírus | Técnico | Corretivo | Sim | Instalado e monitorado regularmente |
| Monitoramento manual de sistemas legados | Técnico | Preventivo | Sim* | Monitorados, mas sem cronograma e com intervenção indefinida |
| Criptografia | Técnico | Dissuasivo | Não | Dados de cartão sem criptografia |
| Gerenciamento centralizado de senhas | Técnico | Preventivo | Não | Inexistente; gera chamados de reset ao TI |
| Fechaduras | Físico | Dissuasivo/Preventivo | Sim | Suficientes no escritório, loja e depósito |
| CCTV | Físico | Preventivo/Detectivo | Sim | Atualizado e funcional |
| Detecção/prevenção de incêndio | Físico | Detectivo/Preventivo | Sim | Sistemas funcionais |

\* Controle existente, porém deficiente. **Total: 7 de 14 implementados, 2 parciais.**

## Conformidade (12)

### PCI DSS

| Prática | Atende? | Justificativa |
|---|---|---|
| Somente usuários autorizados acessam dados de cartão | Não | Todos os funcionários podem acessá-los |
| Dados de cartão tratados em ambiente seguro | Não | Armazenados e transmitidos sem criptografia |
| Criptografia nos pontos de contato de transações | Não | Não há criptografia |
| Gestão segura de senhas | Não | Política fraca e sem gerenciador centralizado |

### GDPR

| Prática | Atende? | Justificativa |
|---|---|---|
| Dados de clientes da UE privados e protegidos | Não | Sem criptografia e com acesso irrestrito |
| Plano de notificação de violação em 72 horas | Sim | Plano estabelecido |
| Dados classificados e inventariados | Não | Gestão inadequada de ativos |
| Políticas de privacidade aplicadas | Sim | Políticas e processos desenvolvidos e aplicados |

### SOC tipo 1 e tipo 2

| Prática | Atende? | Justificativa |
|---|---|---|
| Políticas de acesso de usuários estabelecidas | Não | Sem menor privilégio nem separação de funções |
| PII/SPII confidenciais | Não | Acessíveis a todos e sem criptografia |
| Integridade dos dados | Sim | Controles de integridade integrados |
| Dados disponíveis a quem está autorizado | Sim* | Disponibilidade garantida, mas o acesso excessivo enfraquece o conceito de "autorizado" |

**Total: 4 de 12 práticas atendidas.**
