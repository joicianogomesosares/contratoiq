# 06 — Motor de Retenção

**Local:** `CAMOMILA/CEO/06_Motor_de_Retencao/`
**Função:** controla a **memória**. Decide *quando* cada Nó deve ser revisto
(repetição espaçada).

## A curva de revisão
```
Nó 001
  Aprendido: Dia 1
  Revisão:   Dia 6 → Dia 16 → Dia 36 → Dia 76 → Dia 156
```
Cada acerto empurra o item para o próximo intervalo; cada erro o traz de volta.

## Entradas / saídas
- **Recebe de 04:** os itens revisáveis (bloco `Revisao/` de cada Nó).
- **Recebe de 07 (Avaliação):** se o aluno acertou ou errou.
- **Entrega ao Front-End:** "o que revisar hoje" por aluno.

## Fronteiras
- ❌ Não julga se a resposta está certa (isso é 07).
- ✅ Só administra o calendário da memória.

## Base no código atual
Conecta ao progresso do aluno em `11_Dados_do_Usuario`. Formaliza os
intervalos 1/6/16/36/76/156 como configuração do sistema.
