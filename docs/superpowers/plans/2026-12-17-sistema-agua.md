# Sistema de Água Mineral — Plano de Implementação

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Sistema web de entrada/saída/estoque/financeiro de água mineral com assinaturas digitais.

**Architecture:** Schema Postgres `agua` no projeto Supabase `dsxotthnlhlsblorlvxe`; toda gravação por funções `security definer` que validam regras; site lê por SELECT. Front-end em um único `index.html`.

**Tech Stack:** Postgres 17 + pgcrypto, Supabase JS v2, Chart.js 4, jsPDF + autotable, SheetJS (CDN).

**Spec:** `docs/superpowers/specs/2026-12-17-sistema-agua-design.md`

## Global Constraints

- Nada em `public`, `devolucoes` ou `auth` é alterado.
- Login: Supabase Auth, usuário "estoque" → `estoque@estoque.local` (mesmo do Devoluções).
- PIN 4–6 dígitos, hash bcrypt (`crypt(pin, gen_salt('bf'))`), nunca no código.
- Preço inicial R$ 10,00; alerta ≤ 10; crítico = 0.
- Sem UPDATE/DELETE direto para `authenticated`; `anon` sem acesso algum.

## Review Focus

1. Duas saídas simultâneas que juntas passariam do estoque → a segunda falha (lock em `config`).
2. Estorno de estorno, ou estornar duas vezes o mesmo movimento → recusado.
3. Estorno de entrada que deixaria estoque negativo → recusado.
4. Estorno de entrada já paga → recusado (pagamento precisa ser tratado antes); estorno de entrada pendente cancela o lançamento.
5. Assinatura vazia (canvas em branco) → botão FINALIZAR não libera; servidor exige imagem com tamanho mínimo.

---

### Task 1: Banco (migração `agua_schema_inicial`)

Tabelas: `config(id=1, preco_unitario, pin_hash, limite_alerta)`, `setores`, `movimentos`, `assinaturas`, `financeiro`, `historico`.
Funções (schema `agua`, `security definer`, `search_path=agua,public,extensions`):
- `estoque_atual() -> int`
- `pin_definido() -> bool`
- `definir_pin(p_pin_atual text, p_pin_novo text, p_usuario text)`
- `registrar_entrada(p jsonb) -> bigint` (data, hora, fornecedor, entregador, quantidade, observacao, usuario, assinaturas[2] {papel,nome,imagem})
- `registrar_saida(p jsonb) -> bigint` (data, hora, retirante, setor_id, responsavel, quantidade, observacao, usuario, assinaturas[2])
- `estornar(p_movimento bigint, p_justificativa text, p_usuario text, p_pin text) -> bigint`
- `registrar_pagamento(p_ids bigint[], p_data date, p_obs text, p_usuario text, p_pin text)`
- `salvar_setor(p jsonb, p_usuario text, p_pin text) -> bigint`
- `alterar_preco(p_preco numeric, p_usuario text, p_pin text)`

- [ ] Aplicar migração; [ ] testes SQL: entrada sem 2 assinaturas falha; saída > estoque falha; PIN errado falha; estoque bate; financeiro criado por entrada; estornos (Review Focus 2–4).

### Task 2: index.html — login, shell, navegação
### Task 3: Entrada e Saída com assinaturas
### Task 4: Painel, Estoque, Setores
### Task 5: Financeiro, Relatórios (PDF/Excel), Histórico/Estorno, Configurações
### Task 6: Teste no navegador (desktop + celular) com dados de teste no banco, depois limpar dados de teste
### Task 7: Publicar (após "pode publicar")
