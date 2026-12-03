# Auditoria de APIs e Serviços

Este documento orienta a auditoria de segurança em APIs (REST, GraphQL, WebSockets, gRPC, Webhooks) e serviços web.

## 1. Autenticação e autorização de endpoints

- Verificar se todos os endpoints sensíveis exigem autenticação.
- Verificar se o token de autenticação é validado em cada requisição.
- Verificar se tokens JWT são assinados, têm expiração e são validados no servidor.
- Verificar se tokens de refresh são armazenados de forma segura.
- Verificar se não há endpoints sem autenticação que expõem dados sensíveis.
- Verificar se o controle de acesso é feito no servidor, não apenas no frontend.

## 2. Controle de acesso por objeto (BOLA/BFLA)

- Para cada endpoint que aceita um ID de recurso, verificar se o sistema checa se o usuário autenticado possui permissão sobre aquele objeto específico.
- Para endpoints administrativos, verificar se o usuário tem o papel necessário.
- Testar cenários onde o usuário A tenta acessar o recurso do usuário B.
- Verificar se não há endpoints "escondidos" que dependem apenas de não conhecer a URL (security by obscurity).

## 3. Validação de entrada e saída

- Verificar se todos os parâmetros de entrada são validados (tipo, tamanho, formato, intervalo).
- Verificar se payloads de requisição (JSON, XML) são validados contra um esquema.
- Verificar se respostas da API não expõem dados sensíveis internos (stack traces, depuração, chaves internas).
- Verificar se não há vazamento de informações em cabeçalhos de resposta.

## 4. Rate limiting e quotas

- Verificar se existem limites de requisições por cliente/IP/usuário.
- Verificar se o limite é aplicado de forma consistente.
- Verificar se não há bypass do rate limiting através de cabeçalhos (X-Forwarded-For, etc.).
- Verificar se a resposta ao exceder o limite é adequada (HTTP 429).

## 5. CORS e origem de requisições

- Verificar se `Access-Control-Allow-Origin` não está configurado como `*` em endpoints que lidam com dados sensíveis.
- Verificar se origens permitidas são explicitamente listadas.
- Verificar se credenciais são enviadas apenas para origens confiáveis.

## 6. TLS e transporte

- Verificar se a API expõe apenas HTTPS.
- Verificar se não há redirecionamento HTTP para HTTP.
- Verificar se certificados são válidos e não expirados.
- Verificar se não há suporte a protocolos obsoletos (SSLv3, TLS 1.0, TLS 1.1).

## 7. Versionamento e inventário de endpoints

- Listar todos os endpoints disponíveis.
- Verificar se endpoints versões antigas (v1, etc.) ainda estão expostos e se contêm vulnerabilidades.
- Verificar se endpoints de debug ou admin estão expostos em produção.
- Verificar se documentação exposta (Swagger, OpenAPI) não revela informações sensíveis.

## 8. Proteção contra abuso

- Verificar se existem limites de tamanho de payload.
- Verificar se existem timeouts para requisições longas.
- Verificar se operações pesadas têm limitações de concorrência.
- Verificar se webhooks são validados (assinatura de HMAC, etc.).

## 9. Checklist rápido para APIs

- [ ] Todo endpoint sensível exige autenticação.
- [ ] Todo endpoint que acessa um recurso verifica se o usuário possui permissão sobre ele.
- [ ] Todos os parâmetros de entrada são validados.
- [ ] Tokens JWT são assinados e têm expiração.
- [ ] Cookies usam flags `HttpOnly`, `Secure`, `SameSite`.
- [ ] Não há endpoints de debug expostos em produção.
- [ ] CORS não permite origens arbitrárias (`*`).
- [ ] Há rate limiting por cliente/usuário.
- [ ] Respostas não expõem dados internos (stack traces, versões, caminhos).
- [ ] Requisições usam apenas HTTPS.

---