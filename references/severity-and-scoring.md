# Classificação de Risco e Severidade

Este documento orienta a classificação de risco de vulnerabilidades encontradas durante a auditoria.

## 1. CVSS 4.0

Utilizar o CVSS 4.0 (Common Vulnerability Scoring System) como base para pontuação técnica. O CVSS 4.0 considera:

- **Base**: características intrínsecas da vulnerabilidade (ataque, complexidade, privilégios necessários, interação do usuário, impacto em confidencialidade, integridade, disponibilidade, segurança subsequente).
- **Ameaça**: evidências de exploração ativa, maturidade de exploit.
- **Ambiente**: modificações baseadas no contexto específico do ambiente (modificações de confidencialidade, integridade, disponibilidade, necessidade de recuperação).

## 2. Níveis de severidade

| Nível | Pontuação CVSS | Descrição |
|-------|---------------|-----------|
| Crítica | 9.0 - 10.0 | Vulnerabilidade de fácil exploração, alto impacto, pode levar a comprometimento completo do sistema ou roubo de dados sensíveis. |
| Alta | 7.0 - 8.9 | Vulnerabilidade de exploração moderada, impacto significativo, pode levar a acesso não autorizado a dados ou funções. |
| Média | 4.0 - 6.9 | Vulnerabilidade de exploração difícil ou impacto limitado. |
| Baixa | 0.1 - 3.9 | Vulnerabilidade de baixo impacto ou dificuldade muito alta de exploração. |
| Informativa | 0.0 | Não é uma vulnerabilidade, mas uma observação ou boa prática a ser seguida. |

## 3. Justificativa da classificação

Para cada achado, documentar:

- Por que a pontuação CVSS foi atribuída.
- Quais fatores ambientais aumentam ou diminuem o risco.
- Quem pode explorar (usuário autenticado, não autenticado, administrador, atacante externo).
- Quais dados ou sistemas estão expostos.
- Qual o impacto no negócio.

## 4. Exemplo de classificação

**Exemplo 1 - Crítica:**
- SQL Injection em endpoint de login acessível publicamente.
- Permite extração de todos os dados do banco, incluindo senhas de usuários.
- Não requer autenticação.
- CVSS 9.8 (Crítica).

**Exemplo 2 - Média:**
- Ausência de cabeçalho CSP em página pública sem dados sensíveis.
- Dificulta ataque de XSS, mas não permite exploração direta.
- Requer interação do usuário.
- CVSS 4.3 (Média).

**Exemplo 3 - Baixa:**
- Versão do servidor web exposta em cabeçalho HTTP.
- Informação que pode auxiliar atacante, mas não permite exploração direta.
- CVSS 2.7 (Baixa).

## 5. Regras de classificação

- Nunca classificar como "Crítica" uma vulnerabilidade que exija acesso físico ao servidor ou credenciais de administrador, a menos que haja impacto direto em usuários finais.
- Nunca classificar como "Baixa" uma vulnerabilidade que expõe dados pessoais sensíveis de muitos usuários.
- Não confiar cegamente na pontuação automática de ferramentas; sempre revisar manualmente.
- Nunca classificar uma vulnerabilidade como "não se aplica" sem investigação adequada.

## 6. Riscos residuais

Após a correção, avaliar se há riscos residuais:

- Vulnerabilidades não corrigidas por limitação técnica.
- Riscos aceitos pelo proprietário do sistema.
- Riscos que não podem ser mitigados totalmente.

Documentar os riscos residuais no relatório final.

---