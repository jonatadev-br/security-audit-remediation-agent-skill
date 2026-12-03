# security-audit-remediation-agent-skill

Skill profissional para agentes de IA: auditoria de segurança, detecção de vulnerabilidades e correção remediada para aplicações, APIs, bancos de dados, infraestrutura, cloud, containers, pipelines CI/CD, apps móveis, frontend, privacidade e agentes de IA.

## O que é esta skill

A `security-audit-remediation` é uma skill para agentes de programação e autônomos que permite:

- Auditar projetos de software em busca de vulnerabilidades de segurança
- Classificar riscos usando CVSS 4.0 e critérios de negócio
- Propor correções com planos detalhados
- Implementar correções autorizadas
- Validar que correções resolveram os problemas
- Gerar relatórios profissionais em Markdown

## Domínios cobertos

- Aplicações e código-fonte
- Autenticação e autorização
- APIs e serviços (REST, GraphQL, WebSockets, gRPC)
- Bancos de dados (PostgreSQL, MySQL, SQLite, MongoDB, Redis, etc.)
- Servidores, redes e infraestrutura
- Cloud (AWS, GCP, Azure)
- Containers e Kubernetes (Docker, Docker Compose, K8s)
- CI/CD e cadeia de suprimentos
- Aplicações móveis (Android, iOS)
- Frontend e navegadores
- Privacidade e proteção de dados (LGPD, GDPR)
- Segurança de IA e agentes autônomos

## Modos de operação

1. **Auditoria Somente Leitura** (padrão): analisa e reporta sem modificar nada
2. **Planejamento de Correções**: gera plano técnico com arquivos afetados
3. **Correção Autorizada**: implementa apenas correções aprovadas pelo usuário
4. **Reauditoria**: verifica correções e detecta regressões

## Como usar

Como usuário, basta pedir ao agente algo como:

> "Audite a segurança deste repositório."
> "Encontre e corrija vulnerabilidades neste código."
> "Faça uma auditoria completa de segurança desta API."
> "Revise este Dockerfile em busca de problemas de segurança."

O agente ativará a skill automaticamente e seguirá o fluxo documentado em `SKILL.md`.

## Regras de segurança

A skill nunca:

- Acessa sistemas sem autorização
- Executa testes destrutivos ou invasivos sem permissão
- Exfiltra dados
- Instala backdoors
- Modifica ambientes de produção sem autorização explícita
- Publica credenciais ou segredos encontrados

## Instalação

Clone este repositório para a pasta de skills do seu agente:

```bash
git clone https://github.com/SEU-USUARIO/security-audit-remediation-agent-skill.git
```

Ou copie a pasta para o diretório de skills do seu agente.

## Licença

MIT License. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## Contribuição

Consulte o arquivo [CONTRIBUTING.md](CONTRIBUTING.md) para saber como contribuir.

## Relatório de vulnerabilências na skill

Consulte o arquivo [SECURITY.md](SECURITY.md) para relatar problemas de segurança nesta própria skill.

---

⚠️ **Aviso:** Nenhuma auditoria automatizada garante ausência absoluta de vulnerabilidades. Esta skill reduz riscos e melhora a qualidade das auditorias, mas não substitui revisão humana de especialistas em segurança.