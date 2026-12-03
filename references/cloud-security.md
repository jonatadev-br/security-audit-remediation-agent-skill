# Auditoria de Cloud Security

Este documento orienta a auditoria de segurança em provedores de nuvem (AWS, Google Cloud, Microsoft Azure e outros).

## 1. Identidade e gerenciamento de acesso (IAM)

- Verificar se não há usuários raíz (root) sendo usados para operações diárias.
- Verificar se não há chaves de acesso de longa duração (access keys) armazenadas em código ou configurações.
- Verificar se funções (roles) e políticas seguem o princípio do mínimo privilégio.
- Verificar se não há políticas que concedam `*` (todos os serviços e ações).
- Verificar se autenticação multifator (MFA) está habilitada para usuários com privilégios administrativos.
- Verificar se contas órfãs ou inativas foram removidas.

## 2. Armazenamento (buckets, blobs, discos)

- Verificar se buckets de armazenamento não estão públicos (acesso a qualquer usuário da internet).
- Verificar se não há buckets com nomes óbvios que contenham dados sensíveis.
- Verificar se dados sensíveis são criptografados em repouso.
- Verificar se versionamento e backup estão habilitados quando necessário.
- Verificar se políticas de ciclo de vida estão configuradas.

## 3. Rede e segurança de rede

- Verificar se security groups e firewalls de rede seguem o princípio do mínimo privilégio.
- Verificar se não há regras que permitam `0.0.0.0/0` para portas sensíveis (SSH, RDP, banco de dados).
- Verificar se sub-redes privadas não têm acesso direto à internet sem passar por gateway/NAT controlado.
- Verificar se VPCs estão adequadamente segmentadas.

## 4. Máquinas virtuais e instâncias

- Verificar se imagens de VM estão atualizadas com patches de segurança.
- Verificar se instâncias não têm endereços IP públicos desnecessários.
- Verificar se metadados de instância estão protegidos (não acessíveis por aplicações rodando na instância).
- Verificar se não há credenciais embutidas em imagens de VM (AMI, imagens personalizadas).

## 5. Serviços gerenciados (bancos, filas, etc.)

- Verificar se bancos de dados gerenciados não estão expostos diretamente na internet.
- Verificar se conexões a bancos gerenciados usam TLS.
- Verificar se backups automáticos estão habilitados.
- Verificar se chaves de criptografia são gerenciadas adequadamente (KMS, etc.).

## 6. Secrets e gerenciamento de chaves

- Verificar se segredos são armazenados em serviço dedicado (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager).
- Verificar se não há credenciais em variáveis de ambiente expostas em código.
- Verificar se chaves de criptografia são rotacionadas periodicamente.
- Verificar se acesso a chaves é restrito a identidades que realmente precisam.

## 7. Logs e monitoramento

- Verificar se logs de auditoria do cloud (CloudTrail, Audit Logs, etc.) estão habilitados.
- Verificar se logs são enviados para armazenamento separado e imutável.
- Verificar se há alertas para eventos suspeitos (login de novas localizações, mudanças em políticas de segurança).

## 8. Checklist rápido

- [ ] Nenhum bucket de armazenamento está público.
- [ ] Usuário raíz não é usado para operações diárias.
- [ ] MFA está habilitado para contas administrativas.
- [ ] Nenhuma política concede `*` (todas as ações).
- [ ] Nenhuma porta sensível (SSH, RDP, banco) está aberta para `0.0.0.0/0`.
- [ ] Segredos estão em serviço dedicado, não em código ou variáveis de ambiente.
- [ ] Logs de auditoria do cloud estão habilitados.
- [ ] Discos e backups são criptografados.
- [ ] Chaves de acesso de longa duração não estão em código-fonte.

---