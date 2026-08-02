# 04 — Base de Conhecimento

**Local:** `CAMOMILA/CEO/04_Base_de_Conhecimento/`
**Função:** o almoxarifado de produtos prontos. Guarda os cursos **já
estruturados** que saíram da fábrica (03).

> Não confundir com a Entrada (02). Aqui **nada é cru** — só entra o que já
> passou pelo Construtor.

## O que guarda
Cursos organizados em hierarquia:
```
Matemática
  └── Álgebra
        ├── Nó 001
        ├── Nó 002
        └── Nó 003
```

## Entradas / saídas
- **Recebe de 03:** cursos estruturados em Nós.
- **Entrega para 08 (Cursos)** e para o Front-End (via 01) o conteúdo a exibir.
- **Alimenta 06 (Retenção)** com os itens revisáveis de cada Nó.

## Fronteiras
- ❌ Não transforma conteúdo (isso é 03).
- ✅ Versiona, indexa e serve. É a fonte de verdade do conteúdo pronto.

## Base no código atual
As tabelas Supabase de temas/trilhas/conceitos. Este departamento define o
schema canônico de um Nó e como ele é persistido.
