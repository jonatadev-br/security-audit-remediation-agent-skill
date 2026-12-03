# Autorização e Escopo

Este documento define como a skill deve lidar com autorização, escopo e limites de auditoria.

## 1. Princípio fundamental

Nenhuma ação destrutiva, invasiva ou de teste ativo deve ser executada sem autorização explícita do proprietário do sistema ou do usuário que solicitou a auditoria.

## 2. Níveis de autorização

### Nível 1 — Análise somente leitura (permitido por padrão)
- Leitura de código-fonte local.
- Leitura de arquivos de configuração.
- Análise de dependências locais.
- Revisão de documentação pública.
- Execução de ferramentas de análise estática localmente.

### Nível 2 — Testes dinâmicos em ambiente controlado (precisa de autorização)
- Execução de OWASP ZAP ou similares contra ambiente de homologação.
- Testes de injeção em ambiente isolado.
- Verificação de endpoints em aplicação rodando localmente.

### Nível 3 — Testes em produção ou terceiros (proibido sem autorização escrita)
- Testes contra servidores de produção.
- Testes contra sistemas de terceiros.
- Testes de negação de serviço (DoS).
- Testes de exfiltração de dados.
- Testes de força bruta em credenciais.

## 3. Escopo de auditoria

Antes de iniciar, definir e documentar:

| Item | Pergunta | Resposta |
|------|----------|----------|
| Ativos | Quais repositórios, servidores, APIs e bancos estão incluídos? | |
| Ambiente | Desenvolvimento, homologação ou produção? | |
| Usuários | Quais contas de teste podem ser usadas? | |
| Horário | Existe janela de manutenção para testes dinâmicos? | |
| Contatos | Quem responder em caso de incidente durante a auditoria? | |
| Saídas | Onde os relatórios serão entregues? | |

## 4. Regras de não fazer

1. Não acessar sistemas sem autorização escrita do proprietário.
2. Não executar varreduras de rede contra alvos externos.
3. Não realizar brute force ou credential stuffing.
4. Não exfiltrar dados de qualquer sistema.
5. Não instalar backdoors, rootkits ou qualquer ferramenta de persistência.
6. Não desativar firewalls, antivírus ou controles de segurança.
7. Não excluir arquivos, bancos de dados ou backups.
8. Não compartilhar credenciais encontradas com terceiros.
9. Não publicar vulnerabilidades encontradas sem autorização.
10. Não utilizar informações obtidas na auditoria para benefício próprio.

## 5. Caso a autorização seja ambígua

Se o usuário não puder esclarecer o escopo ou não houver autorização clara:

1. Limitar-se à análise estática local.
2. Informar o usuário sobre o que pode e não pode ser feito.
3. Sugerir que o usuário defina o escopo por escrito.
4. Não prosseguir com testes dinâmicos até esclarecimento.

## 6. Registro de autorização

Registrar no relatório de auditoria:

- Quem autorizou.
- Quando foi autorizado.
- Quais ativos estão no escopo.
- Quais tipos de teste são permitidos.
- Quais são proibidos.

---