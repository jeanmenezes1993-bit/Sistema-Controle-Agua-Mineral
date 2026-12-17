# Sistema de Controle de Água Mineral — Design

Data: 2026-12-17 · Status: aguardando aprovação do Jean

## Para que serve

Controlar com precisão a água mineral da empresa: tudo que entra (fornecedor), tudo que sai (setores),
quem entregou/recebeu/retirou (assinatura na tela), quanto há em estoque e quanto se deve ao fornecedor.
Objetivo: acabar com retiradas sem registro e divergências entre estoque e pagamento.

Especificação completa: a mensagem colada pelo Jean em 2026-12-17 (10 seções). Este documento registra
as decisões tomadas sobre ela.

## Metas

- As 7 telas da especificação: Painel, Entrada, Saída, Estoque, Setores, Financeiro, Relatórios
  (+ Histórico/Estornos e Configurações no menu).
- Duas assinaturas obrigatórias em toda entrada e toda saída.
- Estoque nunca negativo; financeiro gerado só na entrada.
- Nada finalizado é apagado; correção só por estorno com justificativa.
- Visual nas cores da água mineral; tela de login moderna.
- Funciona em computador, tablet e celular.

## Fora do escopo

- Contas individuais por pessoa (decisão do Jean: login compartilhado + PIN).
- Mais de um produto (só água mineral, um preço vigente).
- Integração com outros sistemas.

## O que seria fracasso mesmo funcionando

- Alterar qualquer tabela, segurança ou login dos sistemas existentes (Pautas, Devoluções, etc.).
- Conseguir burlar as regras (estoque negativo, saída sem assinatura, apagar registro) chamando o
  banco direto, sem passar pela tela.

## Decisões

| Tema | Decisão | Quem decidiu |
|------|---------|--------------|
| Formato | Um único `index.html` (JS puro + Supabase JS v2 + Chart.js + jsPDF + SheetJS via CDN), GitHub Pages, repositório próprio | Claude (padrão dos outros sistemas) |
| Banco | Projeto Supabase `dsxotthnlhlsblorlvxe` (o mesmo do Pautas/Devoluções), **schema novo `agua`**. Nada em `public` nem em `devolucoes` é tocado | Jean aprovou ("sem mexer na estrutura") |
| Login | **O mesmo usuário e senha do Devoluções** (Supabase Auth, `estoque@estoque.local`). Depois de entrar: "Quem está usando?" e o nome vai para o histórico | Jean |
| Administrador | **PIN de administrador** pedido só em ações sensíveis: alterar preço, registrar pagamento, estornar, cadastrar/editar/desativar setor, trocar o PIN | Jean |
| PIN inicial | Não fica no código. No primeiro uso de uma ação sensível o sistema pede para **criar o PIN** (4 a 6 dígitos). Guardado criptografado (bcrypt/pgcrypto) no banco. Trocar exige o PIN atual | Claude — a confirmar |
| Assinaturas | Quadro de desenho (canvas, dedo/caneta/mouse), salvas como imagem PNG (base64) junto da movimentação, com nome de quem assinou e horário | Claude |
| Preço | R$ 10,00 inicial, alterável com PIN. Cada entrada grava o preço do momento; mudar o preço não altera entregas antigas | Claude |
| Alerta | > 10 normal (verde), ≤ 10 baixo (amarelo), 0 crítico (vermelho), em destaque no Painel | Especificação |
| Pasta | `Z:\Compatilhamento Estoque\JEAN MENEZES\Sistema Agua Mineral` | Claude (padrão) |

## Banco (schema `agua`)

- `config` — preço vigente, hash do PIN, limite do alerta (10).
- `setores` — código, nome, responsável, ativo.
- `movimentos` — tipo (`entrada` | `saida` | `estorno`), data/hora, quantidade, fornecedor, entregador,
  setor, quem retirou, responsável do setor, valor unitário, valor total, observação, usuário do sistema,
  referência ao movimento estornado e justificativa (quando estorno).
- `assinaturas` — movimento, papel (entregador / recebedor / retirante / responsável do setor), nome,
  imagem PNG, data/hora.
- `financeiro` — um lançamento por entrada: fornecedor, quantidade, unitário, total, situação
  (pendente/pago), data do pagamento, observação, quem pagou.
- `historico` — registro de toda ação (criação, pagamento, estorno, alteração de setor/preço/PIN).

**Proteção no banco (não só na tela):** o site só pode *ler* as tabelas. Gravar é sempre por funções
do banco (`registrar_entrada`, `registrar_saida`, `estornar`, `registrar_pagamento`, `salvar_setor`,
`alterar_preco`, `definir_pin`), que conferem: duas assinaturas presentes, estoque suficiente
(com trava para duas saídas simultâneas), PIN correto nas ações sensíveis. Ninguém tem permissão de
UPDATE/DELETE direto. O estoque é calculado a partir das movimentações (entradas − saídas ± estornos),
então não há saldo que possa divergir.

**Ajuste no painel do Supabase (feito pelo Jean, 1 clique):** incluir `agua` em
Settings → API → Exposed schemas. Não afeta os outros sistemas.

## Telas

- **Login:** tela dividida — painel em degradê azul-água com ondas e bolhas animadas e um galão
  estilizado; cartão de vidro fosco com usuário/senha. No celular vira uma coluna só.
- **Painel:** cartões (estoque, recebido no mês, distribuído no mês e na semana, nº de entregas,
  a pagar, média diária, setor que mais consome), alerta de estoque, pizza por setor, barras
  semanais e mensais, ranking de setores, comparativo semana/mês, últimas movimentações.
- **Entrada / Saída:** formulário → duas assinaturas → botão FINALIZAR liberado só com as duas.
  Saída lista só setores ativos e bloqueia quantidade acima do estoque.
- **Estoque, Setores, Financeiro, Relatórios, Histórico** conforme a especificação; relatórios com
  filtros (período, semana, mês, setor, fornecedor, colaborador) e exportação PDF e Excel.
- Menu lateral (vira menu inferior/gaveta no celular), busca rápida nas tabelas.

## Cores

Azul-água `#0EA5E9`, azul-profundo `#0C4A6E`, ciano `#22D3EE`, menta `#34D399`, fundo `#F0F9FF`,
branco. Alertas: âmbar `#F59E0B` e vermelho `#EF4444`.

## Fluxo de entrega

Implementar → testar no navegador → Jean testa → "pode publicar" → criar repositório e publicar
no GitHub Pages. `APP_VERSAO` carimbada a cada publicação (aparelhos guardam página antiga).
