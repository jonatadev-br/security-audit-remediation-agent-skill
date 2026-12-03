# Relatório de Auditoria de Segurança

Este é um modelo de relatório para auditorias de segurança realizadas com a skill `security-audit-remediation`.

## 1. Sumário Executivo

[Descrever resumidamente os achados mais críticos, número de vulnerabilidades por severidade, e estado geral de segurança do sistema.]

## 2. Escopo

- **Ativos auditados:** [Listar repositórios, aplicações, APIs, servidores, etc.]
- **Ambiente:** [Desenvolvimento / Homologação / Produção]
- **Período da auditoria:** [Data início] a [Data fim]
- **Responsável pela auditoria:** [Nome ou agente]
- **Autorização:** [Quem autorizou e em que data]

## 3. Arquitetura Identificada

[Descrever brevemente a arquitetura do sistema: linguagens, frameworks, bancos de dados, servidores, cloud, containers, pipelines.]

## 4. Metodologia

[Descrever a metodologia seguida: fases de entendimento, investigação, análise estática, análise dinâmica, revisão manual.]

## 5. Ferramentas Utilizadas

[Listar ferramentas usadas: Semgrep, OWASP ZAP, Trivy, Gitleaks, etc.]

## 6. Limitações

[Listar limitações da auditoria: ambientes não acessíveis, componentes sem código-fonte, restrições de tempo, etc.]

## 7. Vulnerabilidades Encontradas

Total de achados: [Número]

| ID | Título | Severidade | Certeza | Componente | Status |
|----|--------|------------|---------|------------|--------|
| AUD-001 | [Título] | Crítica/Alta/Média/Baixa | Confirmada/Provável/Potencial | [Arquivo/Serviço] | Não corrigida/Corrigida |

### Detalhes dos Achados

#### AUD-001 - [Título]

**Severidade:** [Crítica/Alta/Média/Baixa]  
**Certeza:** [Confirmada/Provável/Potencial]  
**Componente:** [Arquivo/serviço]  
**Localização:** [Caminho e linha]  
**Descrição:** [Descrição técnica da vulnerabilidade]  
**Evidência:** [Trecho de código, saída de ferramenta, screenshot]  
**Impacto:** [O que um atacante poderia fazer]  
**Recomendação:** [Como corrigir]  
**Referência:** [CWE, OWASP, documento oficial]

## 8. Correções Recomendadas

[Lista de correções recomendadas com prioridade]

## 9. Correções Implementadas

[Lista de correções que já foram implementadas, com data e responsável]

## 10. Testes de Validação

[Descrever testes realizados para verificar correções]

## 11. Riscos Residuais

[Descrever riscos que permanecem após as correções]

## 12. Próximas Ações

[Lista de ações recomendadas para o futuro]

---

**Nota:** Este relatório não garante ausência absoluta de vulnerabilidades. Nenhuma auditoria pode garantir segurança total.

---