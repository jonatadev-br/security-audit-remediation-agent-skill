# Auditoria de CI/CD e Cadeia de Suprimentos

Este documento orienta a auditoria de segurança em pipelines de CI/CD e cadeia de suprimentos de software.

## 1. Pipelines de CI/CD (GitHub Actions, GitLab CI, Jenkins, etc.)

### Permissões de workflows
- Verificar se workflows têm permissões mínimas (`permissions: contents: read` etc.).
- Verificar se não há permissões excessivas (escrita em repositórios, implantação em ambientes críticos).
- Verificar se tokens `GITHUB_TOKEN` ou equivalentes não têm escopo excessivo.

### Secrets e credenciais
- Verificar se segredos estão armazenados nas configurações seguras do provedor (GitHub Secrets, GitLab CI Variables, Jenkins Credentials).
- Verificar se não há segredos hardcoded em arquivos de workflow (`.yml`, `.yaml`, `Jenkinsfile`).
- Verificar se segredos não são impressos em logs de execução.
- Verificar se segredos não são passados entre jobs de forma insegura.

### Execução de jobs
- Verificar se jobs rodam em ambientes isolados (runners próprios ou containers efêmeros).
- Verificar se não há execução de código não confiável (pull requests de forks com acesso a segredos).
- Verificar se actions de terceiros são de fontes confiáveis e versões fixas (não usar `@master` ou `@main`).

### Ambientes e implantação
- Verificar se ambientes de produção exigem aprovação manual para implantação.
- Verificar se não há deploy automático para produção sem revisão.
- Verificar se chaves de implantação (deploy keys) têm privilégios mínimos.

## 2. Dependências e cadeia de suprimentos

- Verificar se dependências diretas e indiretas são verificadas quanto a vulnerabilidades (npm audit, pip-audit, OSV-Scanner, etc.).
- Verificar se lockfiles (`package-lock.json`, `poetry.lock`, `Gemfile.lock`, etc.) estão versionados e são revisados.
- Verificar se não há uso de pacotes com nomes semelhantes a pacotes populares (typosquatting).
- Verificar se dependências são de fontes oficiais.
- Verificar se há Software Bill of Materials (SBOM) para artefatos críticos.

## 3. Assinatura e procedência de artefatos

- Verificar se artefatos de build são assinados (cosign, signify, etc.).
- Verificar se procedência de artefatos é rastreável (provenance).
- Verificar se imagens de contêiner são assinadas antes do push.
- Verificar se binários são assinados antes de distribuição.

## 4. Proteção de branches e códigos

- Verificar se branches principais (`main`, `master`) têm proteção contra push direto.
- Verificar se pull requests exigem revisão antes de merge.
- Verificar se verificações de status (CI) são obrigatórias antes de merge.
- Verificar se não há bypass de revisão para usuários específicos.

## 5. Ambientes de build

- Verificar se ambientes de build são efêmeros e descartados após uso.
- Verificar se não há credenciais persistentes em ambientes de build.
- Verificar se ambientes de build não têm acesso desnecessário a outros recursos da nuvem.

## 6. Checklist rápido

- [ ] Nenhum segredo hardcoded em arquivos de workflow.
- [ ] Workflows têm permissões mínimas (`contents: read`, etc.).
- [ ] Dependências são verificadas quanto a vulnerabilidades.
- [ ] Lockfiles estão versionados.
- [ ] Branchs principais têm proteção contra push direto.
- [ ] Pull requests exigem revisão antes de merge.
- [ ] Artefatos críticos são assinados.
- [ ] Ambientes de build são efêmeros.
- [ ] Não há uso de actions de terceiros com referências mutáveis (`@master`, `@main`).
- [ ] Secrets não são impressos em logs de execução.

---