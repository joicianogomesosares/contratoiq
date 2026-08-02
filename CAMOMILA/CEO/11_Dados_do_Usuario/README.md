# 11 — Dados do Usuário

**Local:** `CAMOMILA/CEO/11_Dados_do_Usuario/`
**Função:** guarda tudo que é **do aluno**: conta, progresso, ofensiva,
histórico de revisão.

## O que guarda
- Conta e autenticação (Supabase Auth).
- Progresso por Nó/curso.
- Estado de retenção (alimenta e é alimentado por 06).
- Métricas de avaliação (de 07).

## Regras
- **RLS (Row Level Security):** cada aluno só enxerga os próprios dados.
- Acesso **sempre** via gateway do 01 — nunca direto do Front-End.

## Fronteiras
- ❌ Não contém conteúdo de curso (isso é 04) — só dados pessoais e progresso.
- ✅ É a fonte de verdade sobre "quem é o aluno e onde ele está".

## Base no código atual
Supabase (Auth + tabelas de progresso) com RLS, acessado pelo Worker.
