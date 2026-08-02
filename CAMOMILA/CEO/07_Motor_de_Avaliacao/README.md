# 07 — Motor de Avaliação

**Local:** `CAMOMILA/CEO/07_Motor_de_Avaliacao/`
**Função:** verifica o aprendizado. Mede **aprendizado · erros · domínio**.

## O que faz
- Corrige exercícios e respostas dos Nós.
- Detecta padrões de erro (onde o aluno tropeça).
- Calcula domínio por conceito/Nó.

## Entradas / saídas
- **Recebe do Front-End:** respostas do aluno.
- **Usa 04:** o gabarito (`Respostas/` do Nó).
- **Entrega para 06 (Retenção):** acertou/errou → ajusta a agenda.
- **Entrega ao Front-End:** feedback e nível de domínio.

## Fronteiras
- ❌ Não agenda revisões (06) nem cria os exercícios (03).
- ✅ Só julga desempenho e reporta.
