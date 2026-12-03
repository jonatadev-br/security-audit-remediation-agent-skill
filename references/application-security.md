# Auditoria de Aplicações e Código-Fonte

Este documento orienta a auditoria de segurança em código-fonte e aplicações web, desktop e linha de comando.

## 1. Vulnerabilidades principais a verificar

| Vulnerabilidade | O que verificar | Exemplo de risco |
|-----------------|-----------------|------------------|
| SQL Injection | Concatenação de strings em consultas SQL, uso de `execute()` com entrada do usuário sem parametrização | Acesso não autorizado a dados, exclusão de tabelas |
| Cross-Site Scripting (XSS) | Renderização de entrada do usuário sem escape, uso de `innerHTML`, `dangerouslySetInnerHTML` | Roubo de cookies, sessão, defacement |
| Cross-Site Request Forgery (CSRF) | Ausência de tokens CSRF em formulários e ações mutantes | Ações executadas em nome do usuário sem consentimento |
| Server-Side Request Forgery (SSRF) | Requisições HTTP feitas pelo servidor com entrada do usuário controlada | Acesso a metadados de cloud, varredura de rede interna |
| IDOR | Acesso direto a objetos por ID sem verificação de propriedade | Usuário A acessa dados do usuário B |
| BOLA | Endpoints que não verificam se o usuário autenticado possui permissão sobre o objeto solicitado | Leitura/escrita de dados alheios |
| BFLA | Endpoints administrativos sem verificação de papel de usuário | Usuário comum acessa funções de admin |
| Path Traversal | Uso de entrada do usuário em caminhos de arquivo (`../`) | Leitura de arquivos sensíveis do sistema |
| Command Injection | Uso de `system()`, `exec()`, `shell_exec()` com entrada do usuário | Execução de comandos arbitrários no servidor |
| RCE | Execução de código dinâmico (`eval()`) com entrada do usuário | Controle total do servidor |
| Insecure Deserialization | Desserialização de dados não confiáveis (`pickle`, `ObjectInputStream`, etc.) | Execução remota de código |
| Race Conditions | Operações não atômicas em recursos compartilhados | Condições de corrida em uploads, pagamentos, etc. |
| Insecure Deserialization | Desserialização de dados não confiáveis | Execução remota de código |

## 2. Validação de entrada e saída

- Toda entrada do usuário deve ser tratada como não confiável.
- Validar tipo, tamanho, formato e intervalo de dados de entrada.
- Usar listas de permissão (allowlist) em vez de negação (denylist).
- Sanitizar saída de acordo com o contexto (HTML, JavaScript, CSS, URL, SQL).
- Usar funções de escape apropriadas para cada contexto.

## 3. Autenticação e autorização no código

- Verificar se senhas são armazenadas com hash forte (bcrypt, Argon2, scrypt) e salt.
- Nunca armazenar senhas em texto plano.
- Verificar uso de tokens JWT com expiração e assinatura válida.
- Verificar renovação de tokens de forma segura.
- Verificar cookies com flags `HttpOnly`, `Secure`, `SameSite`.
- Verificar controle de acesso em cada endpoint, não apenas na interface.

## 4. Erros e exceções

- Não expor stack traces completos ao usuário final.
- Não expor caminhos internos, versões de software ou detalhes de banco de dados em mensagens de erro.
- Tratar exceções de forma controlada.
- Registrar erros internamente para auditoria, sem dados sensíveis.

## 5. Arquivos e uploads

- Validar tipo MIME real do arquivo, não apenas extensão.
- Armazenar arquivos enviados fora da raiz pública do servidor.
- Renomear arquivos enviados para nomes aleatórios.
- Desabilitar execução de scripts em diretórios de upload.
- Limitar tamanho de arquivos enviados.

## 6. Criptografia

- Usar algoritmos modernos e bem avaliados (AES-256, RSA-2048+, ECC).
- Não usar algoritmos quebrados (MD5, SHA1 para segurança, DES, RC4).
- Não implementar criptografia própria.
- Usar geradores de números aleatórios criptograficamente seguros.
- Proteger chaves privadas e segredos (não hardcodear).

## 7. Logs e monitoramento

- Registrar eventos de autenticação (sucesso e falha).
- Registrar alterações de dados sensíveis.
- Não registrar senhas, tokens, cartões de crédito ou dados pessoais sensíveis em logs.
- Proteger arquivos de log contra leitura não autorizada.
- Reter logs por período adequado.

## 8. Atualizações e dependências

- Manter dependências atualizadas.
- Usar ferramentas de análise de dependências (npm audit, pip-audit, OSV-Scanner).
- Verificar se não há pacotes abandonados ou com vulnerabilidades conhecidas.
- Verificar se não há uso de pacotes com nomes semelhantes (typosquatting).

## 9. Checklist rápido

- [ ] Nenhuma senha ou token hardcoded no código.
- [ ] Todas as consultas ao banco usam parâmetros preparados.
- [ ] Toda entrada do usuário é validada e sanitizada.
- [ ] Toda saída é escapada conforme o contexto.
- [ ] Cookies sensíveis usam flags `HttpOnly`, `Secure`, `SameSite`.
- [ ] Endpoints mutantes possuem proteção contra CSRF.
- [ ] Endpoints administrativos verificam papel do usuário.
- [ ] Arquivos enviados não são executáveis e ficam fora da raiz pública.
- [ ] Logs não contêm dados sensíveis.
- [ ] Dependências não possuem vulnerabilidades conhecidas críticas.

---