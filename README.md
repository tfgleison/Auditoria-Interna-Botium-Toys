# Auditoria Interna - Botium Toys
Estudo de caso de auditoria interna documental de segurança da informação e conformidade (GRC).
Cenário fictício de curso, não é auditoria de uma empresa real. Atividade do curso: Play It Safe - Manage Security Risks, do certificado Google de Cybersecurity, transformada em projeto de portfólio (Gleison Trevisol Furini).

## Contexto da empresa
A **Botium Toys** é uma empresa dos EUA que desenvolve e vende brinquedos a partir de uma única unidade física (escritório principal, vitrine e depósito). Com a expansão das vendas on-line, a equipe de TI enfrenta maior pressão operacional.

## Objetivo da auditoria
A gerente de TI solicitou uma auditoria interna para apoiar o crescimento do negócio, reduzindo riscos, ameaças e vulnerabilidades, avaliando a conformidade regulatória, especialmente em **pagamentos on-line** e **operações na União Europeia (UE)**.

## Escopo e abordagem
- Aplicação do framework **NIST CSF**, com definição de escopo, metas, inventário de ativos e avaliação de riscos.
- Análise do escopo, das metas e do relatório de avaliação de riscos.
- Preenchimento de *checklist* de controles e conformidade para mapear potenciais riscos e multas.

## De onde vieram os resultados
Os resultados foram tirados do relatório de escopo, metas e avaliação de risco da Botium Toys. A auditoria aplicou esse relatório às listas de verificação de controles (14) e de conformidade (12 práticas de PCI DSS, GDPR e SOC 1/2), usando o framework NIST CSF.
Cada resposta (Sim/Não) se baseia apenas em evidências presentes no relatório. 

## Resultados
- Controles implementados: 7 de 14 (2 de forma deficiente)
- Práticas de conformidade atendidas: 4 de 12
- Nota de risco: 8/10 (alto)

## Principais achados
- Acesso irrestrito a dados sensíveis (crítico) — todos os funcionários acessam dados de cartão e PII/SPII.
- Dados de cartão sem criptografia (crítico) — aceitos, processados, transmitidos e armazenados sem criptografia.
- Ausência de backups e de plano de recuperação (alto) — sem backups de dados críticos nem plano.
- Ativos não inventariados nem classificados (alto).
- Política de senhas fraca e sem gerenciamento centralizado (médio).
- Ausência de IDS (médio).
- Sistemas legados sem rotina formal (médio).
Os achados 8 a 12, no relatório completo, são apenas lacunas de evidência, não deficiências confirmadas.

## LGPD
Se a Botium Toys atendesse titulares no Brasil, os mesmos achados valeriam para a LGPD (art. 46, medidas de segurança; art. 48, comunicação de incidentes em 3 dias úteis). O detalhamento está no relatório completo.

## O que está neste repositório
relatorio-auditoria-botium-toys.md — relatório completo, com tabelas, achados detalhados, mapeamento NIST/ISO/CIS e plano de ação.
checklist-controles-conformidade.md — tabelas de controles e conformidade preenchidas.
