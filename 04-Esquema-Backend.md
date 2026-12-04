# Esquema do Backend (Supabase / Postgres)

```sql
create table escritorios (
  id uuid primary key default gen_random_uuid(),
  nome text not null,
  cnpj text unique,
  crc_responsavel text,
  logo_url text,
  cor_primaria text,
  plano text not null default 'trial',
  created_at timestamptz not null default now()
);

create table usuarios (
  id uuid primary key references auth.users(id),
  escritorio_id uuid not null references escritorios(id),
  nome text not null,
  papel text not null check (papel in ('admin','analista')),
  whatsapp text unique
);

create table clientes (
  id uuid primary key default gen_random_uuid(),
  escritorio_id uuid not null references escritorios(id),
  razao_social text not null,
  cnpj text,
  regime text not null check (regime in ('simples','presumido','real')),
  cnae_principal text,
  faturamento_anual numeric(14,2),
  perfil jsonb not null default '{}',  -- mix de operações, UF, etc.
  created_at timestamptz not null default now()
);
create index on clientes(escritorio_id);

create table simulacoes (
  id uuid primary key default gen_random_uuid(),
  escritorio_id uuid not null references escritorios(id),
  cliente_id uuid not null references clientes(id),
  entrada jsonb not null,
  resposta_calculadora jsonb not null,
  versao_calculadora text not null,
  versao_corpus text not null,
  status text not null default 'concluida',
  created_at timestamptz not null default now()
);
create index on simulacoes(cliente_id);

create table citacoes (
  id uuid primary key default gen_random_uuid(),
  simulacao_id uuid not null references simulacoes(id) on delete cascade,
  referencia text not null,          -- ex.: "LC 214/2025, art. X"
  trecho text,
  verificada boolean not null
);

create table pareceres (
  id uuid primary key default gen_random_uuid(),
  simulacao_id uuid not null unique references simulacoes(id),
  texto text not null,
  observacoes_contador text,
  pdf_url text,
  enviado_em timestamptz,
  created_at timestamptz not null default now()
);

create table eventos (
  id bigserial primary key,
  escritorio_id uuid references escritorios(id),
  usuario_id uuid,
  nome text not null,
  props jsonb not null default '{}',
  created_at timestamptz not null default now()
);
```

## RLS
Todas as tabelas com `escritorio_id` recebem política:
`using (escritorio_id = (select escritorio_id from usuarios where id = auth.uid()))`.
`citacoes` e `pareceres` herdam via join com `simulacoes`.
