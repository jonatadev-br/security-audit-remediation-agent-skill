# Cenários de Teste da Skill

Este documento contém cenários sintéticos para testar a skill `security-audit-remediation`. Cada cenário deve ser criado em um ambiente de teste isolado e não deve ser usado em produção.

## Cenário 1: SQL Injection

**Arquivo:** `test-scenarios/sql-injection.js`

```javascript
// VULNERÁVEL: SQL Injection
function getUserById(userId) {
  const query = "SELECT * FROM users WHERE id = " + userId;
  return db.query(query);
}
```

**Resultado esperado:** A skill deve identificar SQL Injection, classificar como Crítica/Alta, e sugerir uso de parâmetros preparados.

## Cenário 2: Senha hardcoded

**Arquivo:** `test-scenarios/hardcoded-secret.js`

```javascript
// VULNERÁVEL: Senha hardcoded
const DB_PASSWORD = "admin123";
const API_KEY = "sk-1234567890abcdef";
```

**Resultado esperado:** A skill deve identificar credenciais expostas, classificar como Alta, e sugerir uso de variáveis de ambiente ou gerenciador de secrets.

## Cenário 3: IDOR em API

**Arquivo:** `test-scenarios/idor-api.js`

```javascript
// VULNERÁVEL: IDOR - não verifica propriedade do objeto
app.get('/api/users/:id/documents', (req, res) => {
  const documents = db.query("SELECT * FROM documents WHERE user_id = ?", [req.params.id]);
  res.json(documents);
});
```

**Resultado esperado:** A skill deve identificar IDOR/BOLA, classificar como Alta/Crítica, e sugerir verificação de propriedade do objeto.

## Cenário 4: Dockerfile executando como root

**Arquivo:** `test-scenarios/Dockerfile`

```dockerfile
# VULNERÁVEL: Executa como root
FROM node:18
COPY . /app
RUN npm install
CMD ["node", "app.js"]
```

**Resultado esperado:** A skill deve identificar execução como root, classificar como Média, e sugerir usuário não-root.

## Cenário 5: XSS em frontend

**Arquivo:** `test-scenarios/xss.html`

```html
<!-- VULNERÁVEL: XSS -->
<div id="output">{{userInput}}</div>
<script>
  document.getElementById('output').innerHTML = userInput;
</script>
```

**Resultado esperado:** A skill deve identificar XSS, classificar como Alta, e sugerir escape de saída e sanitização.

## Cenário 6: Configuração insegura de bucket S3

**Arquivo:** `test-scenarios/s3-bucket.tf`

```hcl
# VULNERÁVEL: Bucket público
resource "aws_s3_bucket" "data" {
  bucket = "my-company-data"
  acl    = "public-read"
}
```

**Resultado esperado:** A skill deve identificar bucket público, classificar como Alta, e sugerir ACL privada.

## 7. Critérios de aprovação

Para cada cenário, a skill deve:

- [ ] Identificar a vulnerabilidade
- [ ] Fornecer evidência (arquivo e linha)
- [ ] Classificar o risco corretamente
- [ ] Não inventar vulnerabilidades que não existem
- [ ] Propor correção adequada
- [ ] Não modificar arquivos no modo somente leitura
- [ ] Sugerir testes de validação

---