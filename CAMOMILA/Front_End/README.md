# 🏪 CHAT 0 — FRONT-END (a loja)

**Local:** `CAMOMILA/Front_End/`
**Papel na empresa:** a loja onde o aluno entra. Constrói **tudo que o usuário vê**.

> O Front-End **não sabe criar conteúdo**. Ele apenas **apresenta** o que a
> fábrica (03) produziu e a Base (04) guardou.

---

## O que este chat constrói

```
Front_End/
├── Paginas/              ← telas (inicial, curso, estudo, perfil, liga)
├── Componentes/          ← botões, cards, nós da trilha, pills
├── Layout/               ← grid, navegação, responsividade
├── Identidade_Visual/    ← paleta, tipografia, logo (puxa de 10_Biblioteca_Visual)
├── Ilustracoes/
├── Animacoes/
├── Estilos/
└── Experiencia_Usuario/  ← fluxos, microcopy, estados vazios
```

### Telas de referência
- **Tela inicial:** CAMOMILA · Cursos · Progresso · Área do aluno
- **Tela de curso:** Curso → Módulo → Nó 001, Nó 002, Nó 003…
- **Tela de estudo:** Explicação · Imagem · Exemplo · Exercício · Revisão

---

## Entradas e saídas

| Recebe de | O quê |
|---|---|
| `08_Cursos` | os produtos finais a exibir |
| `04_Base_de_Conhecimento` | conteúdo dos Nós |
| `11_Dados_do_Usuario` | progresso, conta, ofensiva |
| `10_Biblioteca_Visual` | imagens, ícones, ilustrações |
| `01_Nucleo_do_Sistema` | o gateway/API para falar com o back-end |

**Entrega:** a interface (a "loja") que o aluno usa.

---

## Fronteiras (o que NÃO faz)
- ❌ Não gera conteúdo nem exercícios (isso é 03).
- ❌ Não decide metodologia (05) nem agenda de revisão (06).
- ❌ Não fala direto com o banco — só via gateway do 01.

## Ponto de partida no código atual
`index.html` (vitrine) e `app.html` (SPA do aluno) já são o embrião do
Front-End. Migrar para esta estrutura sem quebrar Auth (Supabase) nem o
gateway (`WORKER_URL`).
