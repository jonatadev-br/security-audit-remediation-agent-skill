# Auditoria de Frontend e Navegadores

Este documento orienta a auditoria de segurança em interfaces web (HTML, CSS, JavaScript, TypeScript, React, Vue, Angular e outros frameworks).

## 1. Cross-Site Scripting (XSS)

- Verificar se entrada do usuário não é renderizada diretamente no DOM sem escape.
- Verificar se `innerHTML`, `dangerouslySetInnerHTML`, `v-html` não são usados com entrada do usuário.
- Verificar se bibliotecas de sanitização (DOMPurify, etc.) são usadas quando HTML do usuário é necessário.
- Verificar se não há `eval()`, `setTimeout()` com string, `Function()` com entrada do usuário.

## 2. Armazenamento no navegador

- Verificar se dados sensíveis (tokens, senhas, dados pessoais) não são armazenados em `localStorage` ou `sessionStorage`.
- Verificar se cookies sensíveis usam flags `HttpOnly`, `Secure`, `SameSite`.
- Verificar se não há dados sensíveis em `indexedDB` sem criptografia.

## 3. Content Security Policy (CSP)

- Verificar se cabeçalho `Content-Security-Policy` está configurado.
- Verificar se não há `unsafe-inline` ou `unsafe-eval` desnecessários.
- Verificar se fontes de scripts, estilos e imagens são explicitamente listadas.

## 4. CORS

- Verificar se `Access-Control-Allow-Origin` não está configurado como `*` em endpoints que lidam com dados sensíveis.
- Verificar se origens permitidas são explicitamente listadas.
- Verificar se credenciais não são enviadas para origens arbitrárias.

## 5. Links e redirecionamentos

- Verificar se não há redirecionamentos abertos (open redirect) baseados em parâmetros de URL.
- Verificar se links externos têm `rel="noopener noreferrer"` quando abrem em nova aba.

## 6. Source maps

- Verificar se source maps não estão disponíveis em builds de produção (revelam código-fonte original).

## 7. Dependências frontend

- Verificar se bibliotecas JavaScript/CSS estão atualizadas.
- Verificar se não há dependências com vulnerabilidades conhecidas (npm audit, yarn audit).
- Verificar se CDNs usados têm integridade verificada (atributo `integrity`).

## 8. Dados sensíveis no frontend

- Verificar se chaves de API não estão expostas no código frontend.
- Verificar se não há dados sensíveis em comentários de código.
- Verificar se não há informações sensíveis em comentários HTML ou console.log.

## 9. Checklist rápido

- [ ] Nenhum dado sensível em localStorage/sessionStorage sem criptografia.
- [ ] Cookies sensíveis usam flags `HttpOnly`, `Secure`, `SameSite`.
- [ ] CSP está configurado e restritivo.
- [ ] CORS não permite origens arbitrárias.
- [ ] Não há redirecionamentos abertos baseados em parâmetros de URL.
- [ ] Source maps não estão disponíveis em produção.
- [ ] Dependências frontend não têm vulnerabilidades conhecidas críticas.
- [ ] Chaves de API não estão expostas no frontend.
- [ ] `rel="noopener noreferrer"` em links externos com `target="_blank"`.

---