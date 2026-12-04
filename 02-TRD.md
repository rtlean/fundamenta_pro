# TRD — Documento Técnico

## 1. Arquitetura
```
[Web (Next.js)]   [WhatsApp API]
        \            /
         [n8n — orquestração]
              |
     [Backend API (Supabase: Postgres + Auth + Storage + Edge Functions)]
        |                 |                     |
[Calc. Regime Regular] [Calc. Simples Nacional] [juridico-open MCP]
 (Java/Spring, Docker)  (Java/Spring, Docker)    (Python, Docker)
        |
     [LLM — interpreta caso e redige explicação]
```

## 2. Componentes
| Componente | Tecnologia | Origem |
|---|---|---|
| Frontend | Next.js + Tailwind | novo |
| Banco/Auth/Storage | Supabase | gerenciado |
| Orquestração | n8n (self-hosted) | novo |
| Calculadora regime regular | Java 25 / Spring Boot 4 / SQLite | ReceitaFederal/calculadora-rtc-regime-regular (MIT) |
| Calculadora Simples | Java 21+ / Spring Boot 3.5 / SQLite | ReceitaFederal/calculadora-rtc-simples-nacional (MIT) |
| Acervo legal | Python 3.11 / SQLite FTS5 / MCP | criptogus/juridico-open (MIT; acervo com licença upstream ctresb/leis) |
| PDF | HTML → PDF (ex.: Playwright/Chromium) | novo |
| LLM | Provedor a definir | — |

## 3. Princípio de projeto: "IA não calcula"
- A LLM **só** (a) extrai parâmetros do caso e (b) redige a explicação.
- Todo número vem da resposta das calculadoras oficiais e é inserido no texto por template, nunca digitado pela LLM.
- Toda citação é validada pelo `verify_citation`; falha = citação removida ou marcada.

## 4. Integrações
- Calculadoras: REST interno (`/api/calculadora...`), Swagger disponível em cada serviço. Endpoints exatos devem ser lidos no Swagger da versão implantada — **não fixar contratos de memória**.
- juridico-open: servidor MCP em stdio; expor via wrapper HTTP interno (ferramentas `search_laws`, `read_law`, `verify_citation`, `corpus_status`).
- WhatsApp: API oficial (Cloud API) via n8n.

## 5. Implantação
- Containers Docker para as 3 dependências open source em uma VPS (rede privada; sem exposição pública).
- Supabase gerenciado; frontend em Vercel ou Netlify.
- Atualização: job semanal verifica novas releases dos repositórios da Receita e do acervo legal.

## 6. Segurança
- RLS por `escritorio_id` em todas as tabelas.
- Serviços de cálculo acessíveis apenas pela rede interna.
- Logs sem dados pessoais do cliente final.

## 7. Versionamento e auditoria
Cada parecer grava: versão de cada calculadora, versão do corpus legal, payload de entrada e resposta bruta.

## 8. Pendências técnicas
- Ler o repositório `calculadora-rtc-gerador-danfse` (não acessível na análise inicial).
- Escolher provedor de LLM e medir custo por parecer.
