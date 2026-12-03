# Auditoria de Segurança — Fluxo de Trabalho

Este documento descreve o fluxo de trabalho padrão para auditorias de segurança usando a skill `security-audit-remediation`.

## 1. Preparação

### 1.1. Levantamento de requisitos
- Identificar o cliente ou solicitante da auditoria.
- Definir o objetivo da auditoria (conformidade, investigação de incidente, melhoria contínua, pré-lançamento).
- Definir o orçamento de tempo e recursos disponíveis.

### 1.2. Inventário de ativos
Listar todos os ativos a serem auditados:
- Repositórios de código.
- Aplicações web e móveis.
- APIs (REST, GraphQL, gRPC, WebSocket).
- Bancos de dados.
- Servidores (físicos, virtuais, cloud).
- Containers e orquestradores (Docker, Kubernetes).
- Pipelines CI/CD.
- Redes e dispositivos de rede.
- Serviços de terceiros integrados.

### 1.3. Classificação de sensibilidade
Classificar cada ativo conforme a sensibilidade dos dados que processa:
- Público.
- Interno.
- Confidencial.
- Restrito / Altamente sensível.

## 2. Execução da auditoria

### 2.1. Análise estática (SAST)
- Revisar código-fonte em busca de vulnerabilidades.
- Executar ferramentas de análise estática disponíveis (Semgrep, Bandit, CodeQL, etc.).
- Verificar dependências com ferramentas de SCA (npm audit, pip-audit, OSV-Scanner, etc.).
- Verificar secrets expostos (Gitleaks, etc.).

### 2.2. Análise de configuração
- Revisar Dockerfiles, docker-compose, manifiestos Kubernetes.
- Revisar configurações de servidores web, banco de dados, cache.
- Verificar variáveis de ambiente e arquivos de configuração.
- Verificar políticas de nuvem (IAM, security groups, buckets públicos).

### 2.3. Análise dinâmica (DAST) — somente com autorização
- Executar scanners de aplicação (OWASP ZAP, etc.) apenas em ambientes de homologação ou com autorização explícita.
- Testar endpoints de autenticação e autorização.
- Verificar rate limiting e proteção contra abuso.
- Testar validação de entrada e saída.

### 2.4. Testes manuais
- Revisar lógica de negócio crítica.
- Verificar controles de acesso em diferentes níveis de usuário.
- Testar cenários de injeção (SQL, comando, etc.) em ambiente isolado.
- Verificar tratamento de erros e exceções.

## 3. Documentação de achados

Para cada vulnerabilidade encontrada, preencher:

| Campo | Descrição |
|-------|-----------|
| ID | Identificador único (ex: AUD-001) |
| Título | Nome curto da vulnerabilidade |
| Componente | Arquivo, serviço, API ou sistema afetado |
| Localização | Caminho do arquivo, linha, endpoint, URL |
| Descrição | O que é a vulnerabilidade e como funciona |
| Evidência | Trecho de código, screenshot, saída de ferramenta, request/response |
| Impacto | O que um atacante poderia fazer |
| Probabilidade | Quão fácil é explorar |
| Gravidade | Crítica / Alta / Média / Baixa / Informativa |
| Certeza | Confirmada / Provável / Potencial / Não verificada |
| Recomendação | Como corrigir |
| Referência | CWE, OWASP, documento oficial |

## 4. Priorização

Ordenar os achados por:
1. Gravidade (CVSS 4.0 + contexto).
2. Exposição (acessível externamente? autenticado?).
3. Facilidade de exploração.
4. Impacto no negócio.

## 5. Relatório

Gerar relatório conforme o template em `templates/audit-report.md`.

Incluir:
- Resumo executivo.
- Metodologia e escopo.
- Lista de achados ordenados por gravidade.
- Correções recomendadas.
- Plano de ação.
- Riscos residuais.

---

## 6. Encerramento

- Entregar relatório ao solicitante.
- Explicar os achados mais críticos.
- Agendar reauditoria após as correções, se aplicável.
- Arquivar evidências de forma segura.
- Não reter credenciais, tokens ou dados sensíveis encontrados.

---