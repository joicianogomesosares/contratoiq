# 🧠 CHAT 1 — CEO (administração geral)

**Local:** `CAMOMILA/CEO/`
**Papel na empresa:** o cérebro organizacional. Coordena os departamentos.

> O CEO **não cria cursos**. Ele **coordena quem cria** e garante que todos
> falem a mesma língua.

---

## O que este chat cuida

```
CEO/
├── Arquitetura_Geral/      ← o mapa mestre (ver ../README.md)
├── Integracao/             ← como os departamentos conversam (contratos/APIs)
├── Padroes/                ← convenções de código, nomes, formato dos Nós
├── Controle_de_Modulos/    ← quais departamentos existem e suas versões
├── Documentacao_Central/   ← índice das docs (aponta p/ 12_Documentacao)
└── Regras_do_Sistema/      ← regras invioláveis (segurança, RLS, limites)
```

## Responsabilidades
1. Saber **quais departamentos existem**.
2. Definir **como eles conversam** (formatos e contratos de dados).
3. Manter **padrões** (nomes de pastas, schema de um Nó, estilo).
4. **Controlar versões** e a ordem de execução dos chats.

## Fronteiras (o que NÃO faz)
- ❌ Não escreve o conteúdo dos cursos.
- ❌ Não desenha telas.
- ✅ Aprova o formato que todos devem seguir.

---

## Os 14 departamentos sob o CEO

| # | Departamento | Função em uma linha |
|---|---|---|
| 01 | Núcleo do Sistema | gateway, IA, infraestrutura comum |
| 02 | Entrada de Conhecimento | recebe e classifica a matéria-prima |
| 03 | Construtor de Cursos | **a fábrica** — transforma cru em curso |
| 04 | Base de Conhecimento | guarda cursos já estruturados |
| 05 | Motor de Aprendizagem | decide *como* ensinar cada área |
| 06 | Motor de Retenção | agenda de revisão espaçada |
| 07 | Motor de Avaliação | mede aprendizado e domínio |
| 08 | Cursos | os produtos finais |
| 09 | Metodologia Camomila | Feynman, analogias, aprendizagem ativa |
| 10 | Biblioteca Visual | imagens, diagramas, ilustrações |
| 11 | Dados do Usuário | conta, progresso, RLS |
| 12 | Documentação | docs vivas e roteiro de execução |
| 13 | Testes | qualidade |
| 14 | Build Netlify | publicação |

Cada um tem seu `README.md` (briefing). O CEO garante que ninguém saia do
seu território.
