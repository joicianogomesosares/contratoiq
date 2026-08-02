# 🌼 CAMOMILA — Blueprint da Arquitetura

> **A ideia central:** conteúdo bruto **não é** um departamento final. Ele é
> **matéria-prima** que entra no sistema e passa por uma **fábrica** até virar
> um **curso pronto** entregue ao aluno.

Este documento é o mapa mestre. Ele é mantido pelo **CEO** (ver `CEO/`) e é a
única fonte de verdade sobre *quais departamentos existem*, *como conversam* e
*por onde o conhecimento flui*.

---

## 1. A metáfora da empresa

| Conceito | Papel na empresa | O que é no sistema |
|---|---|---|
| **Camomila** | A empresa inteira | O produto/plataforma como um todo |
| **Front-End** | A loja onde o aluno entra | Interface visual (o que o aluno vê) |
| **CEO** | Administração geral | Coordenação, padrões e integração |
| **Departamentos** | Setores especializados | Módulos com uma responsabilidade cada |
| **Conteúdo bruto** | Matéria-prima recebida | PDFs, livros, transcrições sem estrutura |
| **Construtor de Cursos** | A fábrica | Transforma matéria-prima em produto |
| **Cursos** | Produtos finais | O que o aluno consome |

**Regra de ouro:** nenhum chat/departamento constrói tudo. Cada um constrói
uma parte **altamente especializada**, seguindo o mapa definido pelo CEO.

---

## 2. Organograma

```
CAMOMILA/
├── Front_End/            ← CHAT 0 · a loja (o que o aluno vê)
│
└── CEO/                  ← CHAT 1 · o cérebro organizacional
    ├── 01_Nucleo_do_Sistema/
    ├── 02_Entrada_de_Conhecimento/   ← CHAT 2 · matéria-prima entra aqui
    ├── 03_Construtor_de_Cursos/      ← CHAT 3 · a FÁBRICA
    ├── 04_Base_de_Conhecimento/      ← CHAT 4 · cursos já estruturados
    ├── 05_Motor_de_Aprendizagem/     ← CHAT 5 · como ensinar
    ├── 06_Motor_de_Retencao/         ← CHAT 6 · memória / revisão espaçada
    ├── 07_Motor_de_Avaliacao/        ← CHAT 7 · verifica domínio
    ├── 08_Cursos/                    ← CHAT 8 · produtos finais
    ├── 09_Metodologia_Camomila/      ← método (Feynman, analogias…)
    ├── 10_Biblioteca_Visual/         ← imagens, diagramas, ilustrações
    ├── 11_Dados_do_Usuario/          ← progresso, conta, RLS
    ├── 12_Documentacao/              ← docs vivas
    ├── 13_Testes/                    ← qualidade
    └── 14_Build_Netlify/             ← publicação
```

---

## 3. O fluxo do conhecimento (o coração da ideia)

O conteúdo bruto **atravessa** a empresa. Ele não "mora" na Base de
Conhecimento — ele **chega** pela Entrada e só vira conhecimento estruturado
depois de passar pela fábrica.

```
Você fornece:  PDF · Livro · Texto · Transcrição · Material público
        │
        ▼
┌─────────────────────────────┐
│ 02 · ENTRADA DE CONHECIMENTO │  recebe, valida, classifica (ainda cru)
└─────────────────────────────┘
        │  status: "aguardando processamento"
        ▼
┌─────────────────────────────┐
│ 03 · CONSTRUTOR DE CURSOS    │  A FÁBRICA
│   ├─ Etapa 1: Análise        │  divide conceitos, dependências, sequência
│   ├─ Etapa 2: Cria os Nós    │  1 conceito = 1 Nó
│   ├─ Etapa 3: Construção     │  explicação, analogia, exercício, visual
│   └─ ...                     │
└─────────────────────────────┘
        │  produto estruturado
        ▼
┌─────────────────────────────┐
│ 04 · BASE DE CONHECIMENTO    │  cursos prontos, versionados
└─────────────────────────────┘
        │
        ▼
┌─────────────────────────────┐
│ 08 · CURSOS                  │  produto final publicado (ENEM, Idiomas…)
└─────────────────────────────┘
        │
        ▼
   O aluno acessa pelo FRONT-END
```

Os **motores** (05 Aprendizagem, 06 Retenção, 07 Avaliação) agem em cima dos
cursos já prontos, decidindo *como* ensinar, *quando* revisar e *como* medir.

---

## 4. Anatomia de um Nó

A menor unidade de aprendizagem. A fábrica (03) produz cada Nó assim:

```
NO_001/
├── Conteudo_Tecnico/     ← a verdade formal do conceito
├── Explicacao_Camomila/  ← reescrito no método Camomila (simples, Feynman)
├── Analogias/            ← ex.: equação → balança em equilíbrio
├── Exemplos_Praticos/
├── Exemplos_Visuais/
├── Exercicios/           ← contextualizados, não "resolva 2x+5=10"
├── Respostas/
├── Revisao/              ← alimenta o Motor de Retenção
└── Imagens/              ← referências da Biblioteca Visual (10)
```

**Exercício — antes vs. depois:**

| ❌ Cru | ✅ Camomila |
|---|---|
| `Resolva: 2x + 5 = 10` | *Uma pessoa tem uma quantidade desconhecida de moedas. Some 5 e o total vira 10. Quantas moedas ela tem?* + imagem (pessoa + moedas) |

---

## 5. Os "chats" do Claude Code

Cada pasta é o território de **um chat**. A ordem de criação:

| Chat | Departamento | Território |
|---|---|---|
| 0 | Front-End | `Front_End/` |
| 1 | CEO | `CEO/` |
| 2 | Entrada de Conhecimento | `CEO/02_Entrada_de_Conhecimento/` |
| 3 | Construtor de Cursos | `CEO/03_Construtor_de_Cursos/` |
| 4 | Base de Conhecimento | `CEO/04_Base_de_Conhecimento/` |
| 5 | Motor de Aprendizagem | `CEO/05_Motor_de_Aprendizagem/` |
| 6 | Motor de Retenção | `CEO/06_Motor_de_Retencao/` |
| 7 | Motor de Avaliação | `CEO/07_Motor_de_Avaliacao/` |
| 8+ | Demais departamentos | `CEO/08_…` em diante |

Cada `README.md` de departamento é o **briefing** daquele chat: o que ele
constrói, o que recebe, o que entrega e — importante — **o que ele NÃO faz**.

---

## 6. Como isso se conecta ao código atual (ContratoIQ)

Hoje o projeto já existe como 3 arquivos na raiz. O redesenho **reorganiza**,
não joga fora:

| Hoje | Vira, no modelo Camomila |
|---|---|
| `index.html` (landing) | **Front-End** → vitrine da loja |
| `app.html` (SPA do aluno) | **Front-End** → loja + consumo dos Cursos (08) |
| `admin.html` (sobe PDF → Gemini → conceitos) | quebra em **02 Entrada** + **03 Construtor** |
| Cloudflare Worker (`WORKER_URL`) | gateway do **01 Núcleo do Sistema** |
| Supabase (Auth + dados, RLS) | **11 Dados do Usuário** + **04 Base** |
| Gemini (IA que transforma) | motor de IA dentro do **03 Construtor** |
| Deploy Netlify | **14 Build Netlify** |

> O grande problema que o redesenho resolve: hoje `admin.html` faz *tudo de uma
> vez* (recebe cru e cospe conceito). O modelo Camomila separa **receber**
> (02) de **transformar** (03), tornando o pipeline visível, testável e
> versionável.

---

## 7. Estado atual

🟢 **Fase: "construir a ideia primeiro".** Este blueprint + os briefings de
cada departamento estão criados. Nenhum código de produção foi movido ainda —
o próximo passo é abrir os chats na ordem acima, começando pelo CEO validar
os padrões e depois cada departamento executar seu README.

Ver `CEO/12_Documentacao/` para o roteiro de execução.
