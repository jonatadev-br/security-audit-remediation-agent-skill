# Auditoria de Aplicações Móveis

Este documento orienta a auditoria de segurança em aplicações Android e iOS.

## 1. Armazenamento local

- Verificar se dados sensíveis (tokens, senhas, dados pessoais) não são armazenados em texto plano no dispositivo.
- Verificar se SharedPreferences (Android) e UserDefaults (iOS) não contêm dados sensíveis sem criptografia.
- Verificar se bancos de dados locais (SQLite, Realm, Core Data) usam criptografia quando armazenam dados sensíveis.
- Verificar se arquivos em cache não contêm dados sensíveis.

## 2. Comunicação de rede

- Verificar se toda comunicação usa HTTPS (TLS).
- Verificar se Certificate Pinning está implementado quando apropriado.
- Verificar se não há aceitação de certificados inválidos ou auto-assinados sem validação.
- Verificar se WebViews não permitem execução de JavaScript inseguro ou acesso a esquema `file://`.

## 3. Permissões do aplicativo

- Verificar se o aplicativo solicita apenas permissões necessárias para sua função.
- Verificar se permissões perigosas (câmera, microfone, localização, contatos) têm justificativa clara.
- Verificar se o aplicativo não solicita permissões desnecessárias para sua funcionalidade.

## 4. Autenticação e sessão

- Verificar se tokens de autenticação são armazenados de forma segura (Keychain no iOS, Keystore/EncryptedSharedPreferences no Android).
- Verificar se sessões expiram após inatividade.
- Verificar se logout remove dados locais sensíveis.
- Verificar se autenticação biométrica é usada quando apropriado.

## 5. Comunicação com APIs

- Verificar se a aplicação valida certificados do servidor.
- Verificar se não há bypass de validação de certificados.
- Verificar se chaves de API não estão embutidas no código do aplicativo.
- Verificar se requisições à API são autenticadas e autorizadas no servidor.

## 6. Deep Links e esquemas de URL

- Verificar se deep links validam entrada antes de executar ações.
- Verificar se esquemas de URL personalizados não expõem funcionalidades sensíveis sem autenticação.

## 7. WebViews

- Verificar se JavaScript está habilitado apenas quando necessário.
- Verificar se WebViews não executam JavaScript de fontes não confiáveis.
- Verificar se não há JavaScriptInterface exposto indevidamente no Android.

## 8. Build e assinatura

- Verificar se o aplicativo é assinado com chave de release em produção.
- Verificar se chaves de assinatura não estão embutidas no código.
- Verificar se builds de debug não são usados em produção.
- Verificar se minificação e ofuscação (ProGuard/R8) estão habilitadas para builds de release.

## 9. Checklist rápido

- [ ] Nenhuma credencial ou token hardcoded no código do aplicativo.
- [ ] Toda comunicação usa HTTPS com validação de certificado.
- [ ] Dados sensíveis não estão em SharedPreferences/UserDefaults sem criptografia.
- [ ] Permissões solicitadas são justificadas pela funcionalidade.
- [ ] WebViews não executam JavaScript de fontes não confiáveis.
- [ ] Deep links validam entrada antes de executar ações.
- [ ] Aplicação é assinada em builds de release.
- [ ] Não há dados sensíveis em cache visível a outros aplicativos.

---