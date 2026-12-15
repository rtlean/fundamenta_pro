# Diagram — Arquitetura-alvo

Diagrama da arquitetura descrita no [TRD](02-TRD.md), com os pontos em aberto encontrados ao desenhá-la. Este documento **não altera o TRD**; as decisões abaixo precisam ser confirmadas e então refletidas lá.

## 1. Arquitetura como está no TRD

```mermaid
flowchart TD
  subgraph NUVEM["Nuvem gerenciada"]
    WEB["Web (Next.js)<br/>Vercel ou Netlify"]
    WPP["WhatsApp Cloud API"]
    SB["Supabase<br/>Postgres, Auth, Storage, Edge Functions"]
    LLM["LLM<br/>provedor a definir"]
  end

  subgraph VPS["VPS — rede privada"]
    N8N["n8n<br/>orquestração"]
    CR["Calculadora regime regular<br/>Java 25 / Spring Boot 4"]
    CS["Calculadora Simples Nacional<br/>Java 21+ / Spring Boot 3.5"]
    JO["juridico-open<br/>MCP em stdio"]
  end

  WEB --> N8N
  WPP --> N8N
  N8N --> SB
  SB -. "conflito de rede" .-> CR
  SB -. "conflito de rede" .-> CS
  SB -. "conflito de rede" .-> JO
  SB -.-> LLM

  linkStyle 3,4,5 stroke:#E24B4A,stroke-width:2px
```

## 2. Pontos em aberto

### 2.1 Conflito de rede (bloqueante)
O TRD coloca as calculadoras e o juridico-open numa VPS **sem exposição pública**, mas o fluxo faz o Supabase chamá-los. O Supabase gerenciado roda na infraestrutura do próprio Supabase, fora da VPS; até onde sabemos, as Edge Functions não alcançam uma rede privada. **A confirmar** na documentação do plano contratado.

Opções:
1. **Recomendada:** o n8n (já dentro da VPS) chama calculadoras e juridico-open e grava o resultado no Supabase. Nenhum serviço fica exposto.
2. Expor os serviços por um gateway com autenticação. Funciona, mas cria superfície de ataque.

### 2.2 Fluxo síncrono pela Web
Hoje a Web passa pelo n8n a cada simulação. Se uma calculadora demorar, a tela trava ou estoura o tempo limite.
Proposta: a Web cria a simulação com status `pendente`; o n8n processa e muda para `concluida` (ou `erro`). Isso exige alterar o default de `simulacoes.status`, hoje `'concluida'`, no [Esquema do Backend](04-Esquema-Backend.md).

### 2.3 Componentes ausentes na tabela do TRD
- Wrapper HTTP do juridico-open (o servidor MCP só fala stdio).
- Serviço de geração de PDF: tecnologia citada, local de execução não definido.

### 2.4 Quem chama a LLM
O princípio "IA não calcula" depende de um componente definido que (a) envie o caso à LLM para extrair parâmetros e (b) monte o texto final por template com os números das calculadoras. O TRD não diz qual componente faz isso.

## 3. Arquitetura proposta (se a opção 1 for aceita)

```mermaid
flowchart TD
  WEB["Web (Next.js)"] -->|"cria simulação 'pendente'"| SB["Supabase"]
  WPP["WhatsApp Cloud API"] --> N8N
  SB -->|"webhook"| N8N["n8n (VPS)"]
  N8N --> CR["Calc. regime regular"]
  N8N --> CS["Calc. Simples Nacional"]
  N8N --> JO["juridico-open via wrapper HTTP"]
  N8N --> LLM["LLM: extrai parâmetros e redige"]
  N8N -->|"grava resultado, status 'concluida'"| SB
```
