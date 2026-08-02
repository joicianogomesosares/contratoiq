# 12 — Documentação

**Local:** `CAMOMILA/CEO/12_Documentacao/`
**Função:** as docs vivas do sistema e o **roteiro de execução** dos chats.

## O que guarda
- Índice de toda a documentação (o mapa mestre está em `../../README.md`).
- Decisões de arquitetura (por que separamos 02 de 03, etc.).
- Contratos entre departamentos (formatos de dados).

## Roteiro de execução (ordem dos chats)
```
CHAT 0 → Front_End           (a loja)
CHAT 1 → CEO                 (validar padrões e contratos)
CHAT 2 → 02 Entrada          (receber matéria-prima)
CHAT 3 → 03 Construtor       (a fábrica)
CHAT 4 → 04 Base             (guardar produtos)
CHAT 5 → 05 Aprendizagem
CHAT 6 → 06 Retenção
CHAT 7 → 07 Avaliação
CHAT 8+→ 08..14 demais departamentos
```

Regra: cada chat abre no seu território e segue o `README.md` do departamento.
Nenhum chat sai da própria pasta sem alinhar com o CEO.

## Fronteiras
- ✅ Documenta. Não implementa produto.
