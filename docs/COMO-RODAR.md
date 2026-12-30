# Como rodar

Você precisa de Node.js, da [Supabase CLI](https://supabase.com/docs/guides/cli) e do Docker, que a CLI usa para subir o banco local.

## 1. Banco

Na raiz do projeto:

```bash
supabase init        # cria supabase/config.toml, sem mexer nas migrações
supabase start       # banco e autenticação locais; mostra o endereço e as chaves
supabase db reset    # aplica as migrações e os dados de exemplo (seed.sql)
```

Para usar um projeto na nuvem: `supabase link --project-ref <id>` e `supabase db push`. O `seed.sql` é só para teste.

## 2. App

```bash
cd web
cp .env.example .env.local     # preencha com o endereço e as chaves do seu projeto
npm install
npm run dev                    # http://localhost:3000
```

| Variável | Para que serve |
| :--- | :--- |
| `NEXT_PUBLIC_SUPABASE_URL` | Endereço do projeto no Supabase |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Chave pública, usada com o login da pessoa |
| `SUPABASE_SECRET_KEY` | Só para a tela **Equipe** criar logins e trocar senhas |

A `SUPABASE_SECRET_KEY` dá acesso total ao banco: fica só no servidor, nunca no código e nunca com `NEXT_PUBLIC_`.

## 3. Primeiro usuário

O repositório não traz nenhum login. Crie um usuário no painel do Supabase (Authentication → Users) e dê a ele o perfil de gestor, no SQL Editor:

```sql
insert into profiles (id, organization_id, full_name, role)
values ('<id do usuário>', '00000000-0000-0000-0000-00000000a001', 'Gestor Exemplo', 'gestor');
```

Os outros acessos podem ser criados na tela **Equipe**. Se for publicar, desligue o cadastro aberto em Authentication → Sign In / Providers → Email.

## Se der "permission denied for table"

Alguns projetos novos do Supabase não liberam tabelas novas para a API. No SQL Editor:

```sql
grant usage on schema public to anon, authenticated;
grant select, insert, update, delete on all tables in schema public to authenticated;
grant usage, select on all sequences in schema public to authenticated;
```

O Row Level Security continua filtrando tudo.

## Testes do banco

Com PostgreSQL 15 ou mais novo e um usuário que possa criar banco e papéis:

```bash
PGHOST=localhost PGUSER=postgres ./tests/rodar_testes.sh
```

O script **apaga e recria** o banco `estoque_teste` e os papéis `anon` e `authenticated` desse servidor. Use um servidor só de teste. No fim aparece `TODOS OS TESTES PASSARAM`, ou ele para no primeiro `FALHOU`.
