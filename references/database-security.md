# Auditoria de Bancos de Dados e Armazenamento

Este documento orienta a auditoria de segurança em bancos de dados e sistemas de armazenamento.

## 1. Bancos de dados suportados

- PostgreSQL
- MySQL / MariaDB
- SQLite
- MongoDB
- Redis
- Outros identificados no projeto

## 2. Contas e permissões

- Verificar se o aplicativo se conecta ao banco com um usuário dedicado e com privilégios mínimos.
- Verificar se não há uso de contas de administrador (root/sa) para operações da aplicação.
- Verificar se não há usuários órfãos ou com senhas fracas/vazias.
- Verificar se privilégios excessivos (GRANT ALL, etc.) estão concedidos a usuários da aplicação.
- Verificar se privilégios de sistema (FILE, SHUTDOWN, SUPER, etc.) não estão concedidos a usuários comuns.

## 3. Credenciais

- Verificar se senhas de banco de dados não estão hardcoded no código-fonte.
- Verificar se credenciais não estão em arquivos de configuração versionados.
- Verificar se credenciais são armazenadas em gerenciador de secrets (AWS Secrets Manager, Azure Key Vault, HashiCorp Vault, variáveis de ambiente protegidas).
- Verificar se senhas de banco são fortes e únicas.

## 4. Conexões e criptografia

- Verificar se conexões ao banco usam TLS/SSL quando o banco está em rede separada ou nuvem.
- Verificar se não há conexões em texto plano para dados sensíveis.
- Verificar se certificados do banco são válidos e confiáveis.

## 5. SQL Injection e consultas inseguras

- Verificar se todas as consultas usam parâmetros preparados (prepared statements) ou ORM com proteção automática.
- Verificar se não há concatenação de strings para montar consultas SQL com entrada do usuário.
- Verificar se não há uso de `exec()` ou funções similares com entrada do usuário em procedures armazenadas.
- Verificar se LIMIT é usado em consultas que retornam listas, evitando exfiltração em massa.

## 6. Dados sensíveis

- Identificar campos que contêm dados pessoais, financeiros, de autenticação ou confidenciais.
- Verificar se dados sensíveis são armazenados criptografados em repouso quando apropriado.
- Verificar se não há dados sensíveis em logs, arquivos de backup ou ambientes de teste.
- Verificar se dados sensíveis são mascarados ou ofuscados em ambientes não produtivos.

## 7. Backups e recuperação

- Verificar se backups são feitos regularmente.
- Verificar se backups são armazenados de forma segura e criptografados.
- Verificar se procedimentos de restauração são testados periodicamente.
- Verificar se backups não contêm dados sensíveis em locais inseguros.

## 8. Exposição de portas e rede

- Verificar se o banco de dados não está exposto diretamente na internet pública.
- Verificar se apenas servidores da aplicação podem acessar a porta do banco.
- Verificar se firewalls ou security groups restringem acesso ao banco.
- Verificar se não há portas de banco expostas em redes Wi-Fi públicas ou não seguras.

## 9. Configurações inseguras

- Verificar se o banco de dados está em versão suportada e com patches de segurança aplicados.
- Verificar se funcionalidades desnecessárias estão desativadas (ex: `xp_cmdshell` no SQL Server, funções de sistema no PostgreSQL).
- Verificar se logs de auditoria do banco estão habilitados.
- Verificar se consultas lentas ou erros não expõem informações sensíveis.

## 10. Checklist rápido

- [ ] Nenhuma senha de banco hardcoded no código.
- [ ] Aplicação se conecta com usuário de privilégios mínimos.
- [ ] Conexões ao banco usam TLS quando em rede externa.
- [ ] Banco não está exposto diretamente na internet.
- [ ] Consultas usam parâmetros preparados (não concatenação de strings).
- [ ] Dados sensíveis são criptografados em repouso.
- [ ] Backups são criptografados e testados.
- [ ] Logs de auditoria do banco estão habilitados.
- [ ] Não há privilégios excessivos concedidos ao usuário da aplicação.

---