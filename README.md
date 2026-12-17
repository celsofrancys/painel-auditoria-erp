# Painel de Auditoria ERP

Aplicação web interativa de **auditoria, integridade de dados e governança** voltada à fiscalização de lançamentos de empresas-clientes, com **SQLite rodando direto no navegador via WebAssembly (`sql.js`)**, sem necessidade de servidor ou backend.

🔗 **Acessar aplicação:** [https://celsofrancys.github.io/painel-auditoria-erp/](https://celsofrancys.github.io/painel-auditoria-erp/)

---

## Contexto e Caso de Uso

Simula a rotina de uma operação de auditoria e fiscalização sobre dados e lançamentos de **empresas-clientes**, permitindo identificar falhas operacionais, aplicar regras de alçada, registrar evidências em log e exportar relatórios.

### Principais Funcionalidades
- **Banco SQLite real no navegador (`sql.js`):** execução de consultas e DDL/DML diretamente no cliente, com persistência em `localStorage`.
- **Detecção de divergências e duplicidades:**
  - Compara o `valor_cobrado` com `preco_tabela * quantidade` e sinaliza descontos elevados.
  - Identifica lançamentos duplicados no mesmo dia para o mesmo cliente, produto e valor (`GROUP BY` / `HAVING`).
- **Auditoria de qualidade e integridade de dados:** aponta clientes inativos, registros órfãos (ex.: pedido `#107` com `cliente_id` inexistente), valores zerados ou campos vazios, permitindo reatribuição para cliente ativo.
- **Governança e controle de alçada:** perfis (`Auditor Jr.`, `Analista Fiscal`, `Gestor ERP`), exigência de justificativa e bloqueio de ações fora da alçada com notificação visual.
- **Trilha de auditoria (`Antes -> Depois`):** registra responsável, data/hora, ação, justificativa e comparativo do que foi alterado.
- **Editor SQL, `TRIGGER` e `EXPLAIN QUERY PLAN`:** espaço para testar consultas, bloqueio preventivo na origem (`BEFORE INSERT`) e inspeção de planos de execução com índices (`CREATE INDEX`).
- **Visualização e exportação:** gráficos alternáveis, ordenação/filtros, exportação `.csv`, geração de parecer em `.txt` e backup/restauração em `.json`.

---

## Arquitetura do Banco de Dados

O modelo relacional é composto por **4 tabelas**:

- **`clientes`** (`id`, `nome`, `cidade`, `status`): cadastro das empresas-clientes fiscalizadas (`Ativo` / `Inativo`).
- **`produtos`** (`id`, `nome`, `categoria`, `preco_tabela`): tabela de referência oficial para conferência de valores.
- **`pedidos`** (`id`, `cliente_id`, `produto_id`, `data`, `quantidade`, `valor_cobrado`, `situacao`): lançamentos auditados (`Pago`, `Pendente`, `Estornado`).
- **`logs_auditoria`** (`id`, `pedido_id`, `data_hora`, `auditor`, `acao`, `detalhe`): histórico de correções, reatribuições, estornos e simulações.

> **Nota de modelagem:** a ausência de `FOREIGN KEY` rígida em `cliente_id` na carga inicial é intencional para simular cenários de auditoria retroativa e saneamento de dados órfãos em integrações/legados, complementada por `CHECK`, índices e exemplos de `TRIGGER` e `EXPLAIN QUERY PLAN`.

---

## Tecnologias Utilizadas
- **SQL & SQLite (`sql.js` / WebAssembly)**
- **HTML5, CSS / Tailwind CSS e JavaScript (ES6+)**
- **`localStorage`, JSON, CSV e TXT**
- **GitHub Pages**
