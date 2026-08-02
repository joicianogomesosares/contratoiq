# 03 — Construtor de Cursos (A FÁBRICA) ⭐

**Local:** `CAMOMILA/CEO/03_Construtor_de_Cursos/`
**Função:** o departamento mais importante do redesenho. Pega **conteúdo
bruto** e transforma em **curso completo**.

```
Entrada de Conhecimento (02)
        ↓
   CONSTRUTOR (03)   ← você está aqui
        ↓
Base de Conhecimento (04)
        ↓
     Cursos (08)
```

## As etapas da linha de produção

### Etapa 1 — Análise
Recebe (ex.: livro inteiro de álgebra, 500 páginas) e extrai:
conceitos · assuntos · **dependências** · dificuldade · sequência.

```
Antes:  500 páginas de texto corrido
Depois: Curso Matemática → Módulo Álgebra
        Nó 001: Expressões
        Nó 002: Variáveis
        Nó 003: Equações
```

### Etapa 2 — Criação dos Nós
Cada conceito vira uma pasta de Nó (formato padrão definido pelo CEO):
```
NO_001/
├── Conteudo_Tecnico/
├── Explicacao_Camomila/
├── Analogias/
├── Exemplos_Praticos/
├── Exemplos_Visuais/
├── Exercicios/
├── Respostas/
├── Revisao/
└── Imagens/
```

### Etapa 3 — Construção visual
Adiciona imagens, diagramas, gráficos e ilustrações (puxando/solicitando à
Biblioteca Visual — 10).
```
Ensinar equação →
  Conceito: equilíbrio matemático
  Analogia: balança
  Visual:   imagem de balança equilibrada
```

E reescreve exercícios em contexto:
```
❌ Resolva: 2x + 5 = 10
✅ Uma pessoa tem uma quantidade desconhecida de moedas.
   [imagem: pessoa + moedas]
   Somando 5, o total vira 10. Quantas moedas ela tem?
```

## Entradas / saídas
- **Recebe de 02:** fichas de material cru validado.
- **Usa 09 (Metodologia)** para *como* explicar e **10 (Visual)** para imagens.
- **Entrega para 04:** cursos estruturados em Nós.

## Fronteiras
- ❌ Não recebe upload (isso é 02) nem publica para o aluno (isso é 04/08).
- ❌ Não decide a agenda de revisão (06) nem aplica provas (07).
- ✅ É onde a IA "pensa" e monta o produto.

## Base no código atual
A geração via Gemium/Gemini dentro de `admin.html` (`gem()` → Worker). Aqui
ela vira um pipeline explícito de 3 etapas, separado da tela de admin.
