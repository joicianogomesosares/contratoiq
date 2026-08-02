# 14 — Build / Netlify

**Local:** `CAMOMILA/CEO/14_Build_Netlify/`
**Função:** a expedição. Empacota e **publica** a loja para o mundo.

## O que faz
- Configuração de build e deploy (Netlify).
- Variáveis de ambiente e segredos de publicação.
- Ligação com o gateway do 01 (Worker) e com o Supabase em produção.
- Domínio, redirects e cabeçalhos.

## Entradas / saídas
- **Recebe:** o Front-End pronto (0) e a config do Núcleo (01).
- **Entrega:** o site publicado que o aluno acessa.

## Fronteiras
- ❌ Não altera conteúdo nem lógica de curso.
- ✅ Só constrói, publica e mantém o ambiente no ar.

## Base no código atual
Deploy estático do `index.html` / `app.html` / `admin.html`. Aqui isso é
formalizado (config de build, headers, redirects) conforme a nova estrutura.
