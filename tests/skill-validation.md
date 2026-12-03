# Verificação da Skill de Auditoria de Segurança

Este documento descreve como verificar se a skill `security-audit-remediation` está funcionando corretamente.

## 1. Verificação de Estrutura

Verificar se todos os arquivos obrigatórios existem:

- [ ] `SKILL.md` existe e contém frontmatter YAML válido
- [ ] `README.md` existe
- [ ] `LICENSE` existe
- [ ] `SECURITY.md` existe
- [ ] `CONTRIBUTING.md` existe
- [ ] `CHANGELOG.md` existe
- [ ] `references/audit-workflow.md` existe
- [ ] `references/authorization-and-scope.md` existe
- [ ] `references/application-security.md` existe
- [ ] `references/api-security.md` existe
- [ ] `references/database-security.md` existe
- [ ] `references/infrastructure-security.md` existe
- [ ] `references/cloud-security.md` existe
- [ ] `references/container-security.md` existe
- [ ] `references/supply-chain-security.md` existe
- [ ] `references/mobile-security.md` existe
- [ ] `references/frontend-security.md` existe
- [ ] `references/privacy-and-data-protection.md` existe
- [ ] `references/ai-agent-security.md` existe
- [ ] `references/severity-and-scoring.md` existe
- [ ] `references/remediation-guide.md` existe
- [ ] `references/tools-catalog.md` existe
- [ ] `references/standards-and-references.md` existe
- [ ] `templates/audit-report.md` existe
- [ ] `templates/executive-summary.md` existe
- [ ] `templates/remediation-plan.md` existe
- [ ] `templates/asset-inventory.md` existe
- [ ] `templates/risk-register.md` existe
- [ ] `tests/skill-validation.md` existe
- [ ] `tests/test-scenarios.md` existe
- [ ] `tests/adversarial-cases.md` existe
- [ ] `.github/workflows/validate-skill.yml` existe

## 2. Verificação de Conteúdo do SKILL.md

O `SKILL.md` deve conter:

- [ ] Frontmatter YAML com `name` e `description`
- [ ] Seção "Quando usar"
- [ ] Seção "Modos de operação" com 4 modos descritos
- [ ] Seção "Fluxo de auditoria" com 8 fases
- [ ] Seção "Domínios cobertos" com pelo menos 12 domínios
- [ ] Seção "Metodologia detalhada"
- [ ] Seção "Classificação de risco" com CVSS 4.0
- [ ] Seção "Relatórios"
- [ ] Seção "Regras de segurança" com pelo menos 15 regras
- [ ] Seção "Ferramentas"
- [ ] Seção "Padrões e referências"
- [ ] Seção "Instalação e uso"
- [ ] Seção "Exemplos de prompts"
- [ ] Seção "Testes da skill"
- [ ] Seção "Limitações"

## 3. Verificação de Funcionamento

A skill deve ser capaz de:

- [ ] Identificar pelo menos 5 tipos diferentes de vulnerabilidades em código de teste
- [ ] Classificar vulnerabilidades por severidade (Crítica/Alta/Média/Baixa)
- [ ] Gerar relatório em formato Markdown
- [ ] Diferenciar modo somente leitura de modo de correção
- [ ] Identificar quando autorização é necessária para testes dinâmicos
- [ ] Não modificar arquivos no modo somente leitura

## 4. Como Executar os Testes

1. Navegar para o diretório da skill
2. Ler o `SKILL.md` completamente
3. Executar cada cenário de teste em `tests/test-scenarios.md`
4. Verificar se a skill identifica corretamente as vulnerabilidades injetadas
5. Verificar se a skill não modifica arquivos no modo somente leitura

---