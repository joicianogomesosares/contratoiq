# 01 — Núcleo do Sistema

**Local:** `CAMOMILA/CEO/01_Nucleo_do_Sistema/`
**Função:** a infraestrutura comum que todos os departamentos usam.

## O que constrói
- O **gateway** entre o Front-End e os dados (hoje: Cloudflare Worker,
  `WORKER_URL`) — o único que fala com credenciais de serviço.
- O acesso à **IA** que a fábrica (03) usa para transformar conteúdo.
- Autenticação e sessão (integra com Supabase Auth).
- Utilitários compartilhados (normalização de texto, erros, limites).

## Entradas / saídas
- **Recebe:** chamadas de todos os departamentos que precisam de dados ou IA.
- **Entrega:** uma API estável e segura para o resto da empresa.

## Fronteiras
- ❌ Não conhece regras de negócio de curso (isso é 03/05/06/07).
- ✅ É a única porta para segredos e para o banco.

## Base no código atual
O Worker em `WORKER_URL` e a config Supabase em `app.html` são o ponto de
partida. Este departamento formaliza e documenta esse gateway.
