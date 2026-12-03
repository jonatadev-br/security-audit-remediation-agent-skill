# Guia de Remediação

Este documento orienta a correção de vulnerabilidades encontradas durante a auditoria.

## 1. Princípios de correção

- Corrigir a causa raiz, não apenas o sintoma.
- Não substituir correções reais por ocultação de sintomas.
- Não silenciar ferramentas de análise sem corrigir o problema subjacente.
- Manter alterações pequenas e focadas.
- Não introduzir mudanças funcionais não relacionadas na mesma alteração.
- Testar todas as correções antes de considerar concluído.
- Verificar se a correção não introduziu novas vulnerabilidades.

## 2. Correções comuns por categoria

### SQL Injection
- Usar consultas parametrizadas (prepared statements) ou ORM com proteção automática.
- Nunca concatenar entrada do usuário em consultas SQL.
- Validar e sanitizar entrada antes de usar em consultas.

### XSS
- Escapar saída conforme o contexto (HTML, JavaScript, CSS, URL).
- Usar bibliotecas de sanitização (DOMPurify) quando HTML do usuário for necessário.
- Implementar CSP restritivo.

### CSRF
- Adicionar tokens CSRF em formulários e ações mutantes.
- Verificar token no servidor para cada requisição mutante.
- Usar cookies com flag `SameSite`.

### SSRF
- Validar e permitir apenas destinos conhecidos (allowlist) para requisições do servidor.
- Bloquear acesso a metadados de cloud (169.254.169.254, etc.).
- Desabilitar protocolos não necessários (file://, ftp://, etc.).

### IDOR / BOLA / BFLA
- Verificar propriedade do objeto em cada acesso.
- Verificar papel do usuário em endpoints administrativos.
- Implementar controle de acesso no nível do objeto, não apenas na API.

### Path Traversal
- Validar caminhos de arquivo e impedir sequência `../`.
- Usar mapeamento de nomes de arquivo internos em vez de nomes fornecidos pelo usuário.
- Restringir acesso a diretórios específicos.

### Command Injection
- Evitar execução de comandos do sistema com entrada do usuário.
- Se inevitável, usar listas de permissão estritas e escapar entrada.
- Usar APIs de linguagem em vez de chamadas ao shell quando possível.

### Insecure Deserialization
- Não desserializar dados não confiáveis.
- Usar formatos seguros (JSON, protobuf) em vez de serialização nativa.
- Assinar e validar dados serializados.

## 3. Correção de autenticação e autorização

- Implementar hash de senhas com bcrypt, Argon2 ou scrypt.
- Implementar MFA para contas privilegiadas.
- Implementar expiração e renovação de tokens JWT.
- Verificar autorização em cada endpoint sensível, não apenas na interface.
- Implementar revogação de sessões.

## 4. Correção de infraestrutura

- Desabilitar serviços desnecessários.
- Aplicar patches de segurança no sistema operacional.
- Configurar firewall para permitir apenas portas necessárias.
- Configurar TLS com certificados válidos e versões modernas.
- Remover privilégios excessivos de usuários e contas de serviço.

## 5. Correção de containers e Kubernetes

- Imagens em imagens base confiáveis e atualizadas.
- Rodar contêineres como usuário não-root.
- Remover capabilities desnecessárias.
- Montar volumes sensíveis apenas quando necessário.
- Implementar Network Policies.
- Usar secrets do Kubernetes em vez de variáveis de ambiente para dados sensíveis.

## 6. Correção de CI/CD

- Remover segredos hardcoded de arquivos de workflow.
- Usar secrets do provedor (GitHub Secrets, GitLab CI Variables).
- Limitar permissões de workflows.
- Fixar versões de actions de terceiros (não usar `@master`).
- Implementar assinatura de artefatos.

## 7. Checklist de implementação

- [ ] Correção endereça a causa raiz, não apenas o sintoma.
- [ ] Alterações estão em branch própria.
- [ ] Testes de regressão foram adicionados ou atualizados.
- [ ] Testes existentes continuam passando.
- [ ] Não há alterações funcionais não relacionadas.
- [ ] Documentação foi atualizada quando necessário.
- [ ] Correção foi testada em ambiente de homologação.
- [ ] Correção foi revisada por outra pessoa quando possível.

---