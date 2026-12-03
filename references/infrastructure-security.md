# Auditoria de Servidores, Redes e Infraestrutura

Este documento orienta a auditoria de segurança em servidores, sistemas operacionais e infraestrutura de rede.

## 1. Servidores (Linux e Windows)

### Linux
- Verificar se o sistema operacional está com patches de segurança atualizados.
- Verificar se serviços desnecessários estão desativados.
- Verificar se serviços rodam com privilégios mínimos (não como root quando possível).
- Verificar configuração do SSH (desabilitar login de root, usar chaves SSH, não senhas).
- Verificar permissões de arquivos e diretórios sensíveis.
- Verificar se não há arquivos com permissões excessivas (777).
- Verificar se cron jobs e tarefas agendadas não executam comandos inseguros.

### Windows Server
- Verificar se o Windows está com atualizações de segurança aplicadas.
- Verificar se serviços desnecessários estão desativados.
- Verificar se o RDP está protegido (não exposto diretamente na internet, usar VPN ou gateway).
- Verificar políticas de senha e bloqueio de conta.
- Verificar se o UAC está habilitado.
- Verificar permissões de arquivos e pastas (ACLs).

## 2. Portas e serviços expostos

- Listar todas as portas abertas em cada servidor.
- Verificar se portas desnecessárias estão fechadas.
- Verificar se serviços sensíveis (SSH, RDP, banco de dados) não estão expostos diretamente na internet pública.
- Verificar se serviços de administração usam redes privadas ou VPN.

## 3. Firewall e segmentação de rede

- Verificar se há firewall configurado entre zonas de rede.
- Verificar se regras de firewall seguem o princípio do mínimo privilégio.
- Verificar se não há regras "permitir tudo" (0.0.0.0/0) para portas sensíveis.
- Verificar segmentação entre redes de produção, desenvolvimento e teste.

## 4. SSH e acesso remoto

- Verificar se login de root via SSH está desabilitado (`PermitRootLogin no`).
- Verificar se autenticação por senha está desabilitada em favor de chaves SSH.
- Verificar se chaves SSH privadas estão protegidas (permissões 600).
- Verificar se não há chaves SSH públicas não autorizadas em `authorized_keys`.
- Verificar se sessões SSH têm timeout de inatividade.

## 5. Proxy reverso e balanceadores de carga

- Verificar se proxy reverso (Nginx, Apache, HAProxy) está configurado corretamente.
- Verificar se não há cabeçalhos expostos que revelem versões internas.
- Verificar se balanceadores de carga têm health checks adequados.
- Verificar se terminação de TLS é feita corretamente.

## 6. Certificados e TLS

- Verificar se certificados TLS são válidos e não expirados.
- Verificar se não há suporte a protocolos obsoletos (SSLv3, TLS 1.0, TLS 1.1).
- Verificar se cifras fracas estão desabilitadas.
- Verificar se certificados são de autoridades confiáveis.

## 7. Atualizações e patches

- Verificar se o sistema operacional está com patches de segurança aplicados.
- Verificar se bibliotecas do sistema estão atualizadas.
- Verificar se há processo de gerenciamento de patches.

## 8. Checklist rápido

- [ ] Nenhuma porta sensível exposta diretamente na internet pública.
- [ ] SSH não permite login de root nem autenticação por senha.
- [ ] Servidores estão com patches de segurança aplicados.
- [ ] Serviços desnecessários estão desativados.
- [ ] Firewall restringe acesso a portas sensíveis.
- [ ] Certificados TLS são válidos e usam versões modernas.
- [ ] Não há chaves SSH públicas não autorizadas.
- [ ] Servidores de produção não têm acesso direto à internet sem proxy/firewall.

---