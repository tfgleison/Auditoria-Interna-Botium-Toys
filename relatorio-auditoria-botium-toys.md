# Relatório de Auditoria Interna de TI: Botium Toys

**Autor:** Gleison Trevisol Furini | **Data:** 18/11/2026 | **Versão:** 1.1 | **Classificação:** Uso em portfólio (cenário fictício)

> Este relatório foi elaborado como atividade prática do Google Cybersecurity Certificate. A Botium Toys é uma empresa fictícia. A análise baseia-se exclusivamente nas informações do cenário fornecido pelo curso.

## 1. Resumo executivo

A Botium Toys é uma pequena empresa dos EUA que fabrica e vende brinquedos. Sua presença on-line cresceu e atende clientes nos EUA e no exterior, inclusive na União Europeia. A gerente de TI solicitou uma auditoria interna para avaliar a postura de segurança e a conformidade regulatória.

**Conclusão geral:** a postura de segurança é **insuficiente** e o risco é **alto (8 em 10)**. A empresa tem boa proteção física e um perímetro básico (firewall e antivírus), mas não protege adequadamente os dados de cartão e as informações pessoais dos clientes.

| Indicador | Resultado |
|---|---|
| Controles implementados | 7 de 14 (2 deles de forma deficiente) |
| Práticas de conformidade atendidas | 4 de 12 |
| Nota de risco | 8/10 (alto) |
| Causa raiz predominante | Dados sensíveis sem criptografia e sem controle de acesso |

## 2. Escopo e objetivos

**Escopo:** todo o programa de segurança da Botium Toys, incluindo ativos, processos e procedimentos ligados à implementação de controles e às boas práticas de conformidade.

**Objetivos:** avaliar os ativos existentes; determinar quais controles e práticas de conformidade precisam ser implementados; fornecer à gerência uma visão dos riscos e das possíveis multas decorrentes da postura atual.

**Fora do escopo:** testes técnicos (varredura de vulnerabilidades e teste de intrusão) e verificação in loco das evidências.

## 3. Metodologia

1. Leitura do relatório de escopo, metas e avaliação de risco elaborado pelo gerente de TI (fornecido pelo Coursera).
2. Mapeamento de ativos e das condições descritas em "Comentários adicionais".
3. Classificação dos controles por categoria (administrativo, técnico, físico) e tipo (preventivo, detectivo, corretivo, dissuasivo).
4. Preenchimento das listas de verificação de controles e de conformidade (PCI DSS, GDPR e SOC 1/2).
5. Priorização das recomendações por risco e esforço.

**Critério de decisão:** cada resposta se baseia apenas em evidência presente no relatório. Quando o relatório não afirma algo, nada foi presumido. Controles que existem, mas são deficientes, foram marcados como "Sim" e identificados com asterisco (*) e observação.

## 4. Ativos avaliados

Equipamentos locais para as necessidades do escritório. Equipamentos de funcionários: desktops, notebooks, smartphones, estações remotas, periféricos e câmeras de vigilância. Produtos à venda na loja e on-line, armazenados no depósito anexo. Sistemas, software e serviços: contabilidade, telecomunicações, banco de dados, segurança, e-commerce e controle de estoque. Acesso à internet e rede interna. Retenção e armazenamento de dados. Sistemas legados (fim de vida) que exigem monitoramento humano.

## 5. Resultado: lista de verificação de controles

Ver o arquivo `checklist-controles-conformidade.md` para as tabelas completas. Resumo: 7 de 14 implementados, 2 parciais.

## 6. Resultado: lista de verificação de conformidade

Ver o arquivo `checklist-controles-conformidade.md`. Resumo: 4 de 12 práticas atendidas (PCI DSS 0/4, GDPR 2/4, SOC 2/4).

## 7. Achados detalhados

Cada achado segue o formato: condição, critério, risco e recomendação.

### Achado 1: Acesso irrestrito a dados sensíveis (crítico)
- **Condição:** todos os funcionários podem acessar dados de cartão e PII/SPII.
- **Critério:** menor privilégio e separação de funções (NIST CSF, PCI DSS Req. 7, ISO/IEC 27001:2022 A.5.15 e A.5.18).
- **Risco:** ameaça interna, uso indevido de credenciais comprometidas, vazamento de dados e multas.
- **Recomendação:** implantar controle de acesso por função (RBAC), revisar acessos periodicamente e formalizar a política de controle de acesso.

### Achado 2: Dados de cartão sem criptografia (crítico)
- **Condição:** dados de cartão são aceitos, processados, transmitidos e armazenados sem criptografia.
- **Critério:** PCI DSS Req. 3 e 4; GDPR; ISO/IEC 27001:2022 A.8.24.
- **Risco:** exposição direta dos dados em caso de invasão, perda de dispositivo ou interceptação.
- **Recomendação:** criptografar dados em repouso e em trânsito, com gestão segura de chaves.

### Achado 3: Ausência de backups e de plano de recuperação de desastres (alto)
- **Condição:** não há backups de dados críticos nem plano de recuperação.
- **Critério:** função *Recover* do NIST CSF; ISO/IEC 27001:2022 A.8.13 e A.5.30; CIS Controls v8, controle 11.
- **Risco:** perda permanente de dados e paralisação do negócio.
- **Recomendação:** implantar backups regulares com cópia isolada, testar a restauração e documentar o plano de recuperação.

### Achado 4: Ativos não inventariados nem classificados (alto)
- **Condição:** a gestão de ativos é inadequada e o TI não sabe quais ativos estariam em risco.
- **Critério:** função *Identify* do NIST CSF; ISO/IEC 27001:2022 A.5.9 e A.5.12; CIS Controls v8, controle 1.
- **Risco:** impossibilidade de priorizar a proteção e cumprir exigências de proteção de dados.
- **Recomendação:** criar inventário de ativos, classificar por sensibilidade e importância, e definir responsáveis.

### Achado 5: Política de senhas fraca e sem gerenciamento centralizado (médio)
- **Condição:** a política existe, mas é nominal e fora dos padrões atuais. Não há sistema centralizado.
- **Critério:** PCI DSS Req. 8; ISO/IEC 27001:2022 A.5.17.
- **Risco:** comprometimento de contas por força bruta ou ataque de dicionário.
- **Recomendação:** atualizar a política, adotar gerenciador centralizado e habilitar MFA onde possível.

### Achado 6: Ausência de IDS (médio)
- **Condição:** há firewall e antivírus, mas nenhuma capacidade de detecção de intrusão.
- **Critério:** função *Detect* do NIST CSF; ISO/IEC 27001:2022 A.8.16; CIS Controls v8, controle 13.
- **Risco:** invasões podem passar despercebidas por longos períodos.
- **Recomendação:** implantar IDS/IPS e centralizar logs para monitoramento.

### Achado 7: Sistemas legados sem rotina formal (médio)
- **Condição:** os sistemas são monitorados, mas sem cronograma e com métodos de intervenção indefinidos.
- **Critério:** ISO/IEC 27001:2022 A.8.8.
- **Risco:** sistemas fora de suporte tornam-se porta de entrada para ataques.
- **Recomendação:** definir cronograma, responsáveis e procedimentos, e avaliar substituição ou isolamento.

### Achados 8 a 12 — lacunas de evidência
Estes pontos não estão no relatório da Botium Toys e não foram classificados como deficiências confirmadas. São lacunas para as quais o auditor deve pedir evidência, com contexto de ameaças de 2026/2027 para justificar a priorização:
8. Gestão de vulnerabilidades e correções sem evidência.
9. Página de pagamento e scripts de terceiros.
10. Risco de terceiros.
11. Resposta a incidentes e prazos de notificação.
12. Governança de IA e engenharia social com IA.

## 8. Mapeamento para frameworks

| Lacuna | NIST CSF | ISO/IEC 27001:2022 | CIS Controls v8 | Regulação |
|---|---|---|---|---|
| Acesso irrestrito | Protect | A.5.3, A.5.15, A.5.18 | 5 e 6 | PCI DSS Req. 7; LGPD art. 46 |
| Sem criptografia | Protect | A.8.24 | 3 | PCI DSS Req. 3 e 4; LGPD art. 46 |
| Sem backup e DRP | Recover | A.8.13, A.5.30 | 11 | LGPD art. 6, VII |
| Sem inventário | Identify | A.5.9, A.5.12 | 1 | GDPR |
| Senhas | Protect | A.5.17 | 5 | PCI DSS Req. 8 |
| Sem IDS | Detect | A.8.16 | 13 | PCI DSS Req. 10 e 11 |

**LGPD:** se a Botium Toys atendesse titulares no Brasil, os mesmos achados seriam relevantes para a LGPD (art. 46, medidas de segurança; art. 48, comunicação de incidentes em 3 dias úteis).

## 9. Plano de ação priorizado

| Prioridade | Ação | Prazo sugerido |
|---|---|---|
| 1 (imediata) | Implantar menor privilégio e separação de funções | 0 a 30 dias |
| 1 (imediata) | Criptografar dados de cartão e PII/SPII | 0 a 60 dias |
| 1 (imediata) | Implantar backups e plano de recuperação de desastres | 0 a 60 dias |
| 1 (imediata) | Inventariar e classificar ativos | 0 a 60 dias |
| 2 (curto prazo) | Atualizar política de senhas, gerenciador e MFA | 30 a 90 dias |
| 2 (curto prazo) | Implantar IDS/IPS | 60 a 120 dias |
| 3 (médio prazo) | Cronograma formal para sistemas legados | 90 a 180 dias |
| 3 (médio prazo) | Formalizar políticas de controle de acesso para suporte a SOC 2 | 90 a 180 dias |

## 10. Pontos fortes a manter

Segurança física adequada, firewall com regras bem definidas, antivírus monitorado, plano de notificação de violação em 72 horas para clientes da UE, políticas de privacidade aplicadas e controles de integridade e disponibilidade.

## 11. Limitações

Auditoria documental, baseada somente no relatório fornecido. Não houve testes técnicos nem verificação direta das evidências. O cenário é fictício e simplificado. PCI DSS, GDPR e SOC foram avaliados no nível das práticas listadas no modelo, não como certificação formal. As estatísticas de 2026/2027 vêm de relatórios do setor lidos por meio de análises de terceiros — confirmar nos relatórios originais antes de citá-las profissionalmente.

## 12. Conclusão

A Botium Toys tem uma base física e de perímetro razoável, mas expõe dados de clientes e de cartão por falta de criptografia, controle de acesso e recuperação. Quatro ações (menor privilégio, criptografia, backups com plano de recuperação e inventário de ativos) tratam a maior parte do risco e das falhas de conformidade.
