# Sistema de Estoque, Serviços e Financeiro

Sistema web que criei para a **Eletro Comercial Montesc**, empresa de instalação elétrica de Itajaí/SC, como projeto de extensão da faculdade. Ele junta em um só lugar o estoque de material, as ordens de serviço e o financeiro.

> Esta é uma versão pública do código. A empresa que aparece nas telas é a "Empresa Exemplo", e **todos os dados deste repositório são de exemplo**: produtos, preços, fornecedores e clientes.

## A história

Quem trabalha com instalação elétrica tira material do próprio estoque para cada obra. O controle era manual, e daí vinham perguntas difíceis de responder: quanto material ainda há? O que precisa ser comprado? Quanto foi usado em cada serviço, e quanto custou?

A ideia inicial era um controle de estoque e financeiro genérico. Conversando sobre a rotina da empresa, vi que o ponto central era outro: **ligar o material ao serviço em que ele foi usado**. Daí nasceram as ordens de serviço, que não estavam na proposta e viraram uma das partes principais do sistema.

## O que ele faz

- **Estoque:** cadastro de produtos, busca por nome ou código (SKU), histórico de tudo que entrou e saiu e lista do que repor.
- **Recebimento:** a nota inteira de uma vez, com conversão de unidade (2 rolos viram 200 metros), custo médio recalculado e conta a pagar opcional.
- **Ordens de serviço:** o eletricista retira material, devolve a sobra e fecha a ordem. O sistema soma mão de obra e material e lança o valor a receber.
- **Financeiro:** contas a pagar e a receber, fluxo de caixa, resultado do mês (DRE) e curva ABC, que mostra os produtos que mais trazem receita.
- **Equipe:** o gestor cria os acessos; não existe tela de cadastro aberto.
- **Importação:** o catálogo inteiro por planilha. Se uma linha tiver erro, nada é gravado.

Também há uma tela de venda de balcão pronta, mas desligada, porque o foco aqui são os serviços. Para ligar, troque `VENDAS_ATIVAS` para `true` em `web/src/lib/modulos.ts`.

### Telas por perfil

| Tela | Gestor | Atendente | Eletricista |
| :--- | :---: | :---: | :---: |
| Início e reposição | ✅ | ✅ | — |
| Produtos (consulta e histórico) | ✅ | ✅ | ✅ |
| Cadastro, importação, ajuste e perda | ✅ | — | — |
| Recebimento de mercadoria | ✅ | — | — |
| Ordens de serviço | todas | — | só as dele |
| Financeiro e relatórios | ✅ | — | — |
| Equipe | ✅ | — | — |

## Decisões técnicas

- **As regras moram no banco.** Funções e triggers em PL/pgSQL valem para qualquer caminho de escrita: tela, script ou SQL direto. A tela só chama.
- **O saldo é consequência.** Ele só muda por movimentação, nunca fica negativo e não pode ser editado à mão.
- **O histórico não se apaga.** Erro se corrige com um novo lançamento, e não mexendo no antigo.
- **Tudo ou nada.** Receber uma nota ou importar uma planilha acontece em uma única transação.
- **Cada um vê só o que precisa.** O Row Level Security separa empresas e perfis dentro do próprio banco, mesmo que a tela falhe.
- **Menos dados pessoais (LGPD).** O atendente não lê telefone nem endereço de clientes, e o banco tem uma função que apaga os dados de um cliente sem perder o histórico financeiro.

Triggers e Row Level Security eram novidade para mim, assim como termos de gestão como DRE e custo médio. O maior aprendizado, porém, foi ouvir antes de programar: a parte mais importante do sistema saiu de uma conversa.

## Tecnologias

Next.js 16, React 19, TypeScript e Tailwind CSS nas telas. PostgreSQL com PL/pgSQL e Row Level Security no banco, com autenticação pelo Supabase.

## Como rodar

```bash
supabase init && supabase start && supabase db reset   # banco local com dados de exemplo

cd web
cp .env.example .env.local                             # preencha com o seu projeto do Supabase
npm install
npm run dev                                            # http://localhost:3000
```

O passo a passo, com a criação do primeiro usuário, está em [`docs/COMO-RODAR.md`](docs/COMO-RODAR.md). Nenhum login ou chave vem no repositório.

## Testes

`tests/test_regras.sql` tem 101 verificações das regras e das permissões. Elas simulam o login de cada perfil e de uma segunda empresa, para conferir que ninguém enxerga o que não deve.

## Estrutura

```
supabase/migrations/   tabelas, regras, permissões e relatórios
supabase/seed.sql      dados de exemplo
tests/                 testes do banco
web/                   telas (Next.js)
docs/modelo.dbml       desenho do banco (abra em dbdiagram.io)
docs/COMO-RODAR.md     passo a passo
```
