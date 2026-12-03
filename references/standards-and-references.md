# Padrões e Referências de Segurança

Este documento lista os padrões, frameworks e referências utilizadas pela skill.

## 1. Principais padrões

| Padrão | Descrição | URL |
|--------|-----------|-----|
| OWASP Top 10 2025 | As 10 vulnerabilidades críticas de aplicações web | https://owasp.org/www-project-top-ten/ |
| OWASP ASVS 5.0.0 | Application Security Verification Standard | https://owasp.org/www-project-application-security-verification-standard/ |
| OWASP API Security Top 10 2023 | As 10 vulnerabilidades críticas de APIs | https://owasp.org/www-project-api-security/ |
| OWASP MASVS | Mobile Application Security Verification Standard | https://owasp.org/www-project-mobile-app-security-verification-standard/ |
| NIST SSDF SP 800-218 | Secure Software Development Framework | https://csrc.nist.gov/publications/detail/sp/800-218/final |
| NIST Cybersecurity Framework | Framework de cibersegurança | https://www.nist.gov/cyberframework |
| CWE | Common Weakness Enumeration | https://cwe.mitre.org/ |
| CVSS 4.0 | Common Vulnerability Scoring System | https://www.first.org/cvss/ |
| CIS Benchmarks | Configurações seguras de sistemas | https://www.cisecurity.org/cis-benchmarks |
| MITRE ATT&CK | Conhecimento de táticas e técnicas de atacantes | https://attack.mitre.org/ |
| OpenSSF Scorecard | Avaliação de segurança de projetos de código aberto | https://github.com/ossf/scorecard |

## 2. Como usar esta skill com os padrões

Ao auditar um projeto:

1. Identificar quais padrões são relevantes para o contexto (ex: PCI DSS para dados de pagamento, LGPD para dados pessoais no Brasil, HIPAA para dados de saúde nos EUA).
2. Usar o OWASP Top 10 como base para auditoria de aplicações web.
3. Usar o OWASP ASVS para verificar controles de segurança em diferentes níveis (Nível 1, 2, 3).
4. Usar o CVSS 4.0 para classificar a severidade de vulnerabilidades.
5. Usar o CWE para categorizar tipos de fraquezas.

## 3. Versionamento dos padrões

Os padrões são atualizados periodicamente. A skill deve:

- Registrar a versão de cada padrão usado na auditoria.
- Recomendar atualização quando novas versões estiverem disponíveis.
- Não confiar em versões desatualizadas para decisões de segurança.

## 4. Isenção de responsabilidade

A skill não substitui avaliação jurídica especializada. Conformidade com LGPD, GDPR, HIPAA, PCI DSS e outras regulamentações deve ser avaliada por profissionais qualificados.

A auditoria técnica reduz riscos, mas não garante ausência de vulnerabilidades.

---