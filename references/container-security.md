# Auditoria de Containers e Kubernetes

Este documento orienta a auditoria de segurança em Docker, contêineres e Kubernetes.

## 1. Imagens de contêiner

- Verificar se imagens usam versões específicas (tags imutáveis), não `latest`.
- Verificar se imagens base são oficiais e confiáveis.
- Verificar se não há segredos embutidos em camadas da imagem.
- Verificar se imagens são escaneadas para vulnerabilidades (Trivy, Grype, etc.).
- Verificar se imagens são assinadas e verificadas (notary, cosign, etc.).

## 2. Dockerfile

- Verificar se o contêiner roda como usuário não-root (`USER` não root).
- Verificar se não há instalação de pacotes desnecessários.
- Verificar se não há secrets embutidos no Dockerfile (ARG com senhas, etc.).
- Verificar se `.dockerignore` exclui arquivos sensíveis (`.env`, `.git`, chaves, etc.).
- Verificar se multi-stage build é usado para reduzir tamanho da imagem final.

## 3. Execução de contêineres

- Verificar se contêineres não rodam como root.
- Verificar se `--read-only` ou sistemas de arquivos somente leitura são usados quando possível.
- Verificar se `--read-only` ou sistemas de arquivos somente leitura são usados quando possível.
- Verificar se `--cap-drop=ALL` é usado e apenas capabilities necessárias são adicionadas.
- Verificar se `--no-new-privileges` está habilitado.
- Verificar se limites de recursos (CPU, memória) estão configurados.
- Verificar se `--pids-limit` está configurado para evitar fork bombs.

## 4. Volumes e armazenamento

- Verificar se volumes montados não expõem caminhos sensíveis do host.
- Verificar se volumes persistentes são criptografados.
- Verificar se não há montagem de sockets do Docker (`/var/run/docker.sock`) a menos que seja estritamente necessário.

## 5. Redes de contêineres

- Verificar se contêineres não estão em rede aberta desnecessariamente.
- Verificar se redes entre contêineres são isoladas quando necessário.
- Verificar se portas expostas são apenas as necessárias.

## 6. Kubernetes - Segurança geral

- Verificar se namespaces são usados para isolar cargas de trabalho.
- Verificar se namespaces não têm permissões excessivas.
- Verificar se não há contêineres rodando como root.

## 7. Kubernetes - RBAC

- Verificar se ServiceAccounts são usados com privilégios mínimos.
- Verificar se não há bindings que concedam `cluster-admin` a contas de serviço comuns.
- Verificar se `default` service account não tem permissões excessivas.
- Verificar se tokens de service account não são montados desnecessariamente em pods que não precisam da API do Kubernetes.

## 8. Kubernetes - Segurança de pods

- Verificar se `securityContext` está configurado (`runAsNonRoot: true`, `runAsUser`, `fsGroup`).
- Verificar se `allowPrivilegeEscalation: false` está definido.
- Verificar se `capabilities: drop: ALL` está definido.
- Verificar se `seccompProfile` está configurado quando possível.
- Verificar se `readOnlyRootFilesystem: true` é usado quando possível.

## 9. Kubernetes - Secrets e ConfigMaps

- Verificar se secrets não estão em texto plano em ConfigMaps ou manifests.
- Verificar se secrets são criptografados em repouso (encryption at rest no etcd).
- Verificar se secrets são montados como arquivos ou variáveis de ambiente apenas nos pods que precisam.
- Verificar se não há segredos hardcoded em manifiestos YAML versionados.

## 10. Kubernetes - Redes

- Verificar se Network Policies estão definidas para isolar pods.
- Verificar se não há tráfego desnecessário entre namespaces.
- Verificar se serviços expostos (LoadBalancer, NodePort) são realmente necessários.

## 11. Checklist rápido

- [ ] Nenhuma imagem usa tag `latest`.
- [ ] Contêineres não rodam como root.
- [ ] Não há secrets embutidos em Dockerfiles ou manifiestos Kubernetes.
- [ ] `.dockerignore` exclui arquivos sensíveis.
- [ ] ServiceAccounts não têm privilégios excessivos.
- [ ] Network Policies estão definidas.
- [ ] `allowPrivilegeEscalation: false` está definido onde possível.
- [ ] Imagens são escaneadas para vulnerabilidades.
- [ ] Volumes sensíveis não montam sockets do Docker desnecessariamente.

---