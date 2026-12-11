# Auditoria Interna - Botium Toys

[English version](README-en.md)

Estudo de caso de auditoria interna documental de segurança da informação e conformidade (GRC).

> Atividade do curso 2 do certificado Google de Cybersecurity (*Play It Safe: Manage Security Risks*), transformada em projeto de portfólio — Gleison Trevisol Furini, estudante de ADS (Unip, Ribeirão Preto).
> **Cenário fictício de curso, não é auditoria de uma empresa real. Atividade já entregue no Coursera.**

## Contexto

A Botium Toys é uma pequena empresa dos EUA que desenvolve e vende brinquedos a partir de uma única unidade física (escritório, vitrine e depósito). Com a expansão das vendas on-line, a equipe de TI enfrenta maior pressão operacional.

A gerente de TI solicitou uma auditoria interna para apoiar o crescimento do negócio, reduzindo riscos e protegendo dados de clientes, pagamentos on-line e operações na União Europeia (UE).

## De onde vieram os resultados

Os resultados foram tirados do relatório de **escopo, metas e avaliação de risco da Botium Toys**, fornecido pelo Coursera para a atividade. A auditoria aplicou esse relatório às listas de verificação de controles (14) e de conformidade (12 práticas de PCI DSS, GDPR e SOC 1/2), usando o framework NIST CSF.

Cada resposta Sim/Não se baseia apenas em evidência presente naquele relatório. Quando ele não afirma algo, nada foi presumido. A auditoria é documental — fora do escopo ficaram testes técnicos e verificação in loco.

Os achados 8 a 12, no relatório completo, são lacunas de evidência — não deficiências confirmadas no relatório da Botium Toys.

## Resultados

| Indicador | Resultado |
|---|---|
| Controles implementados | **7 de 14** (2 de forma deficiente) |
| Práticas de conformidade atendidas | **4 de 12** |
| Nota de risco | **8/10 (alto)** |

## Principais achados

1. **Acesso irrestrito a dados sensíveis (crítico)** — todos os funcionários acessam dados de cartão e PII/SPII.
2. **Dados de cartão sem criptografia (crítico)** — aceitos, processados, transmitidos e armazenados sem criptografia.
3. **Ausência de backups e de plano de recuperação (alto)** — sem backups de dados críticos nem plano.
4. **Ativos não inventariados nem classificados (alto)**.
5. **Política de senhas fraca e sem gerenciamento centralizado (médio)**.
6. **Ausência de IDS (médio)**.
7. **Sistemas legados sem rotina formal (médio)**.

Os achados 8 a 12, no relatório completo, são lacunas de evidência — não deficiências confirmadas.

## LGPD

Se a Botium Toys atendesse titulares no Brasil, os mesmos achados valeriam para a LGPD: o art. 46 exige medidas de segurança técnicas e administrativas para proteger dados pessoais, e o art. 48 exige comunicação de incidentes à ANPD e aos titulares em 3 dias úteis. Na prática, criptografia, controle de acesso e inventário continuariam críticos, e a empresa precisaria de um plano de resposta com prazos e responsáveis definidos.

## O que está neste repositório

- `relatorio-auditoria-botium-toys.md` — relatório completo, com tabelas, achados detalhados, mapeamento NIST/ISO/CIS e plano de ação.
- `checklist-controles-conformidade.md` — tabelas de controles e conformidade preenchidas.
- Este README é só o resumo. O trabalho está no relatório e no checklist.
