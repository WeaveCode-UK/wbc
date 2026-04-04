# Progresso da Correção

## Identificação
- dominio: codigo-manutenibilidade
- run_id: 2026-03-26_00-30-00
- branch: fix/codigo-manutenibilidade/2026-03-26_00-30-00
- data_inicio: 2026-04-05 10:00:00
- ultima_atualizacao: 2026-04-05 10:20:00
- fase_atual: executor
- status: em_andamento

## Resumo de Progresso
- total_aprovados: 7
- corrigidos_executor: 1
- revisados_revisor: 0
- corrigidos_pelo_revisor: 0
- nao_corrigiveis: 1
- nao_aprovados: 0
- pendentes: 6

## Achados

### ACH-007
- titulo: Web auth handler acessa Prisma diretamente
- severidade: medio
- classificacao: corrigivel
- status_executor: corrigido
- commit_executor: 89f03ef
- arquivos_alterados:
  - apps/web/src/app/api/send-otp/route.ts
- descricao_correcao: Import relativo substituido por alias workspace
- status_revisor: pendente
- commit_revisor: none
- observacoes: Parcialmente pre-resolvido pela migracao Auth 2.0

### ACH-001
- titulo: Telas mobile excessivamente grandes
- severidade: medio
- classificacao: corrigivel
- status_executor: pendente
- status_revisor: pendente
- commit_executor: none
- commit_revisor: none
- observacoes: none

### ACH-005
- titulo: Magic numbers em analytics
- severidade: baixo
- classificacao: corrigivel
- status_executor: pendente
- status_revisor: pendente
- commit_executor: none
- commit_revisor: none
- observacoes: none

### ACH-006
- titulo: Conversão Decimal-to-Number repetida
- severidade: baixo
- classificacao: corrigivel
- status_executor: pendente
- status_revisor: pendente
- commit_executor: none
- commit_revisor: none
- observacoes: none

### ACH-004
- titulo: Duplicação no WhatsApp adapter
- severidade: baixo
- classificacao: corrigivel
- status_executor: pendente
- status_revisor: pendente
- commit_executor: none
- commit_revisor: none
- observacoes: none

### ACH-002
- titulo: Duplicação em 22 repositórios Prisma
- severidade: medio
- classificacao: corrigivel_parcial
- status_executor: pendente
- status_revisor: pendente
- commit_executor: none
- commit_revisor: none
- observacoes: none

### ACH-003
- titulo: Duplicação em 16 tRPC routers CRUD
- severidade: medio
- classificacao: corrigivel_parcial
- status_executor: pendente
- status_revisor: pendente
- commit_executor: none
- commit_revisor: none
- observacoes: none

### ACH-008
- titulo: Convenções excelentes — ponto forte
- severidade: informativo
- classificacao: nao_corrigivel
- status_executor: nao_aplicavel
- status_revisor: nao_aplicavel
- commit_executor: none
- commit_revisor: none
- observacoes: Achado positivo — sem ação necessária
