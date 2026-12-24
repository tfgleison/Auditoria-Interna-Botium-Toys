# Auditoria Interna - Botium Toys

[English version](README-en.md)

Imagine uma loja on-line em que todos os funcionários conseguem acessar dados de cartão dos clientes, e esses dados circulam e ficam guardados sem criptografia. Foi esse o cenário que encontrei nesta auditoria.

**O que eu fiz:** analisei as evidências de uma empresa fictícia, avaliei 14 controles de segurança e 12 práticas de conformidade, identifiquei os riscos mais graves e organizei um plano de ação por prioridade.

**O que encontrei:** apenas **7 de 14 controles** estavam implementados, só **4 de 12 práticas de conformidade** eram atendidas e o risco geral ficou em **8/10**. Os problemas mais críticos eram acesso irrestrito a dados sensíveis e dados de cartão sem criptografia.

**Por que isso importa:** uma falha assim pode expor clientes, gerar multas e interromper a operação. Para quem avalia meu trabalho, o projeto mostra que eu consigo transformar evidências técnicas em decisões claras: o que corrigir primeiro, por quê e em que prazo.

> Atividade do curso 2 do certificado Google de Cybersecurity (*Play It Safe: Manage Security Risks*), transformada em projeto de portfólio. Cenário fictício de curso, não é auditoria de uma empresa real.

## Por que transformei esta atividade em projeto

A auditoria começou como atividade do curso 2 do certificado Google Cybersecurity. Eu transformei o material em projeto de portfólio porque queria mostrar o processo completo, não só o resultado: escopo, evidências, controles, conformidade, priorização por risco, plano de ação e adaptação dos achados para a LGPD.

## O que aprendi

Auditoria não é entregar uma lista de problemas. A mesma falha pode reprovar a empresa em vários referenciais ao mesmo tempo, como acontece com acesso irrestrito a dados de cartão em PCI DSS, GDPR e SOC. Também aprendi a separar ausência de evidência de evidência de ausência e a priorizar a causa raiz antes dos sintomas.

## Contexto

A Botium Toys é uma pequena empresa dos EUA que desenvolve e vende brinquedos a partir de uma única unidade física (escritório, vitrine e depósito). Com a expansão das vendas on-line, a equipe de TI enfrenta maior pressão operacional.

A gerente de TI solicitou uma auditoria interna para apoiar o crescimento do negócio, reduzindo riscos e protegendo dados de clientes, pagamentos on-line e operações na União Europeia (UE).

## De onde vieram os resultados

Os resultados foram tirados do relatório de escopo, metas e avaliação de risco da Botium Toys, fornecido pelo Coursera para a atividade. A auditoria aplicou esse relatório às listas de verificação de controles (14) e de conformidade (12 práticas de PCI DSS, GDPR e SOC 1/2), usando o framework NIST CSF.

Cada resposta Sim/Não se baseia apenas em evidência presente no relatório. Quando não é afirmado algo, nada foi presumido. A auditoria é documental, fora do escopo ficaram testes técnicos e verificação in loco.

## Resultados

| Indicador | Resultado |
|---|---|
| Controles implementados | **7 de 14** (2 de forma deficiente) |
| Práticas de conformidade atendidas | **4 de 12** |
| Nota de risco | **8/10 (alto)** |

## Principais achados

1. **Acesso irrestrito a dados sensíveis (crítico):** todos os funcionários acessam dados de cartão e PII/SPII.
2. **Dados de cartão sem criptografia (crítico):** aceitos, processados, transmitidos e armazenados sem criptografia.
3. **Ausência de backups e de plano de recuperação (alto):** sem backups de dados críticos nem plano.
4. Ativos não inventariados nem classificados (alto).
5. Política de senhas fraca e sem gerenciamento centralizado (médio).
6. Ausência de IDS (médio).
7. Sistemas legados sem rotina formal (médio).

Os achados 8 a 12, no relatório completo, são lacunas de evidência, não deficiências confirmadas.

## LGPD

Se a Botium Toys atendesse titulares no Brasil, os mesmos achados valeriam para a LGPD: o art. 46 exige medidas de segurança técnicas e administrativas para proteger dados pessoais, e o art. 48 exige comunicação de incidentes à ANPD e aos titulares em 3 dias úteis. Na prática, criptografia, controle de acesso e inventário continuariam críticos, e a empresa precisaria de um plano de resposta com prazos e responsáveis definidos.

## Competências desenvolvidas

Este projeto foi minha primeira auditoria interna completa, do escopo ao plano de ação. O que eu desenvolvi:

- Avaliação de controles de segurança: classifiquei 14 controles por categoria (administrativo, técnico, físico) e tipo (preventivo, detectivo, corretivo, dissuasivo), avaliando cada um contra a evidência do relatório de escopo: 7 implementados, 2 deles de forma deficiente.
- Análise de conformidade (GRC): confrontei a empresa com 12 práticas de PCI DSS, GDPR e SOC 1/2 (4 atendidas), entendendo na prática como cada framework cobra a mesma falha por ângulos diferentes: o acesso irrestrito a dados de cartão reprova ao mesmo tempo no PCI DSS, no GDPR e no SOC.
- Trabalho com evidência, não com suposição: cada Sim/Não do checklist aponta para um trecho do relatório. Quando o relatório não afirmava algo, registrei como lacuna de evidência (achados 8 a 12), não como deficiência confirmada. Essa separação é o que torna um achado defensável.
- **Priorização por risco:** ordenei os achados por severidade (crítico/alto/médio) e montei um plano de ação com prazos (0-30, 30-90, 90-180 dias), em vez de entregar uma lista plana de problemas. A causa raiz: dados sensíveis sem criptografia e sem controle de acesso, orientou o que vem primeiro.
- Mapeamento entre referenciais: liguei cada lacuna ao NIST CSF (Identify/Protect/Detect/Recover), à ISO/IEC 27001:2022, aos CIS Controls v8 e à regulação aplicável, para a recomendação não ficar solta.
- Adaptação para o contexto brasileiro: traduzi os achados do GDPR para a LGPD (art. 46, medidas de segurança; art. 48, comunicação de incidentes à ANPD em 3 dias úteis), que é a regulação que eu vou encontrar trabalhando no Brasil.
- Comunicação de achados: escrever o relatório para a gerência entender o risco e o que fazer primeiro, incluindo reconhecer os pontos fortes a manter (segurança física, firewall, antivírus monitorado), não só os problemas.

A lição que fica: Ligar cada resposta a uma evidência, priorizar pelo risco e comunicar de um jeito que a decisão aconteça.

## O que está neste repositório

- `relatorio-auditoria-botium-toys.md`: relatório completo, com tabelas, achados detalhados, mapeamento NIST/ISO/CIS e plano de ação.
- `checklist-controles-conformidade.md`: tabelas de controles e conformidade preenchidas.
