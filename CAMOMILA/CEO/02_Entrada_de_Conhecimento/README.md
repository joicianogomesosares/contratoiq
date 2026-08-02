# 02 — Entrada de Conhecimento (a matéria-prima)

**Local:** `CAMOMILA/CEO/02_Entrada_de_Conhecimento/`
**Função:** o portão de recebimento. Aqui entra a **matéria-prima crua**.

> ⚠️ Conteúdo bruto mora **aqui**, não na Base de Conhecimento (04). Porque
> ele ainda **não é** conhecimento estruturado — é uma *entrada*.

## O que este chat faz
Gerencia a entrada dos materiais. **Não transforma em curso** — apenas garante:
- **organização** (por área);
- **validação** (o arquivo é legível? tem conteúdo?);
- **classificação inicial** (categoria + área + status).

## Pastas de entrada
```
02_Entrada_de_Conhecimento/
├── Matematica/
├── Historia/
├── Ingles/
├── Programacao/
└── Outros/
```
Um arquivo aqui pode ser totalmente bagunçado: capítulo inteiro, texto
corrido, sem divisão, sem exercícios, sem imagens. Tudo bem — é cru.

## Exemplo
**Entrada:** `Matematica/livro_algebra.txt`
**Saída (ficha):**
```
Material recebido.
Categoria: Matemática
Área: Álgebra
Status: Aguardando processamento.
```

## Fronteiras
- ❌ Não divide conceitos, não cria Nós, não escreve explicações.
- ✅ Só entrega para o Construtor (03) uma ficha limpa: "isto é X, área Y,
  pronto para processar".

## Base no código atual
O upload de PDF em `admin.html` é a semente. Aqui ele é separado da geração —
`admin.html` hoje recebe **e** transforma; este departamento fica só com o
**receber**.
