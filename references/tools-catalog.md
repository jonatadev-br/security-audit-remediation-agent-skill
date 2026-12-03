# Catálogo de Ferramentas de Auditoria

Este documento lista ferramentas que podem ser usadas durante auditorias de segurança. Nem todas são obrigatórias; escolher conforme a tecnologia e o escopo.

## 1. Análise estática de código (SAST)

| Ferramenta | Linguagens | Finalidade | Licença |
|------------|------------|------------|---------|
| Semgrep | Múltiplas | Busca de padrões em código | LGPL |
| Bandit | Python | Vulnerabilidades em código Python | MIT |
| ESLint + eslint-plugin-security | JavaScript/TypeScript | Problemas de segurança em JS | MIT |
| CodeQL | Múltiplas | Análise semântica profunda | Gratuito (uso livre) |
| SpotBugs | Java | Vulnerabilidades em Java | LGPL |
| Brakeman | Ruby on Rails | Vulnerabilidades em Rails | MIT |

## 2. Análise de dependências (SCA)

| Ferramenta | Ecossistema | Finalidade |
|------------|-------------|------------|
| npm audit | JavaScript/Node | Vulnerabilidades em pacotes npm |
| pip-audit | Python | Vulnerabilidades em pacotes Python |
| OSV-Scanner | Múltiplas | Vulnerabilidades em dependências (OpenSSF) |
| Trivy | Múltiplas | Vulnerabilidades em imagens e dependências |
| Grype | Múltiplas | Vulnerabilidades em imagens e sistemas de arquivos |
| Dependabot | Múltiplas | Alertas automáticos no GitHub |

## 3. Análise de segredos

| Ferramenta | Finalidade |
|------------|------------|
| Gitleaks | Detecção de segredos em repositórios Git |
| git-secrets | Detecção de segredos em repositórios Git |
| trufflehog | Detecção de segredos em repositórios e histórico Git |

## 4. Análise de infraestrutura como código

| Ferramenta | Finalidade |
|------------|------------|
| Checkov | Varredura de IaC (Terraform, CloudFormation, Kubernetes, etc.) |
| KICS | Varredura de IaC e arquivos de configuração |
| Terrascan | Varredura de código de infraestrutura (Terraform, etc.) |

## 5. Análise de aplicações (DAST)

| Ferramenta | Finalidade |
|------------|------------|
| OWASP ZAP | Teste de segurança de aplicações web |
| Burp Suite Community | Teste de segurança de aplicações web |

## 6. Análise de contêineres e Kubernetes

| Ferramenta | Finalidade |
|------------|------------|
| Trivy | Vulnerabilidades em imagens de contêiner e sistemas de arquivos |
| Grype | Vulnerabilidades em imagens de contêiner |
| kube-bench | Verificação de conformidade com CIS Kubernetes Benchmark |
| kubeaudit | Auditoria de clusters Kubernetes |

## 7. Análise de cloud

| Provedor | Ferramenta nativa |
|----------|-----------------|
| AWS | AWS Config, AWS Security Hub, Amazon Inspector |
| GCP | Google Cloud Security Command Center |
| Azure | Microsoft Defender for Cloud |

## 8. Como escolher ferramentas

- Priorizar ferramentas gratuitas e de código aberto quando atenderem à necessidade.
- Verificar se a ferramenta é mantida ativamente.
- Verificar se a ferramenta suporta as tecnologias usadas no projeto.
- Não instalar ferramentas no ambiente sem autorização.
- Verificar se a execução da ferramenta não impacta negativamente o ambiente de produção.

## 9. Uso seguro de ferramentas

- Nunca executar scanners ativos contra alvos externos sem autorização explícita.
- Não expor resultados de varredura contendo credenciais ou dados sensíveis.
- Verificar se ferramentas não enviam dados para serviços externos sem consentimento.
- Manter ferramentas atualizadas para evitar vulnerabilidades nas próprias ferramentas.

---