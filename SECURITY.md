# Política de Segurança

Este documento descreve como relatar vulnerabilidades de segurança nesta própria skill.

## Reportando uma vulnerabilidade

Se você encontrou uma vulnerabilidade nesta skill, por favor reporte através de:

1. Abra uma issue privada no repositório (se disponível) ou
2. Envie um e-mail para o mantenedor

Não divulgue publicamente vulnerabilências antes que elas tenham sido analisadas e corrigidas.

## Escopo

Esta skill é uma ferramenta de análise estática e orientação de auditoria. Ela não executa código fornecido por usuários nem acessa sistemas remotos sem autorização. O principal risco é a interpretação incorreta de resultados de auditoria, que pode levar a falsos positivos ou falsos negativos.

## Boas práticas para usuários

- Sempre revise as sugestões da skill antes de aplicá-las
- Nunca execute correções em produção sem testes em ambiente de homologação
- Não confie cegamente em ferramentas automatizadas; revise manualmente achados críticos
- Mantenha a skill atualizada para versões mais recentes dos padrões de segurança

## Contato

Para questões de segurança, abra uma issue no repositório GitHub.