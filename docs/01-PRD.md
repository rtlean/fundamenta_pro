# PRD — FundamentaPro

> Status: rascunho v0.1 (2026-12-04). Hipóteses marcadas com **[validar]** dependem de entrevistas com clientes.

## 1. Visão
Ser a forma mais rápida e confiável de um contador transformar a Reforma Tributária do Consumo (CBS/IBS/IS — LC 214/2025) em um **parecer fundamentado** que ele possa assinar e entregar ao cliente.

**Tagline:** *A resposta que você pode assinar.*

## 2. Problema
- A transição para CBS/IBS (2026–2033) cria dúvida em praticamente todo cliente de escritório contábil. **[validar intensidade]**
- Contadores gastam horas montando simulações manuais e buscando base legal.
- Ferramentas de IA genéricas inventam números e citações — inaceitável para quem assina.

## 3. Proposta de valor (diferencial)
1. **Número oficial:** cálculos executados pelas calculadoras open source da Receita Federal (não pela IA).
2. **Lei verificada:** toda citação passa por verificação no acervo legal (juridico-open `verify_citation`).
3. **Entregável vendável:** PDF com marca do escritório → o contador revende como consultoria.

## 4. Público
| Segmento | Prioridade |
|---|---|
| Escritórios contábeis pequenos/médios (RS, SC, PR) | **Primário (MVP)** |
| Advogados tributaristas | Secundário (fase 2) |
| Advogados trabalhistas (TRT4/TRT9/TRT12) | Fase 3 |
| Empresário / público geral | Fora do escopo inicial |

## 5. Personas
- **Carla, contadora sócia (escritório com 80–200 clientes)** — quer responder clientes rápido e criar receita de consultoria.
- **Diego, analista fiscal** — executa simulações; quer menos planilha e menos retrabalho.

## 6. Escopo do MVP
**Dentro**
- Cadastro de escritório e clientes (perfil tributário: regime, CNAE, faturamento, mix de operações).
- Simulação: carga atual × CBS/IBS por ano de transição (2026–2033).
- Comparativo Simples Nacional × Regime Regular.
- Parecer em PDF com marca do escritório e base legal citada e verificada.
- Canal WhatsApp para pedir simulação rápida.

**Fora (por ora)**
- Emissão de nota fiscal / DANFSe.
- Jurisprudência de tribunais.
- Integração com ERPs contábeis.
- Atendimento ao público geral.

## 7. Requisitos funcionais
| ID | Requisito | Prioridade |
|---|---|---|
| RF01 | Login multiusuário por escritório | Must |
| RF02 | CRUD de clientes com perfil tributário | Must |
| RF03 | Executar simulação via APIs da Receita | Must |
| RF04 | Explicação em linguagem natural do resultado | Must |
| RF05 | Citação legal com status "verificada" | Must |
| RF06 | Gerar PDF com logo/cores do escritório | Must |
| RF07 | Histórico de pareceres por cliente | Should |
| RF08 | Pedido via WhatsApp | Should |
| RF09 | Alerta quando regra/tabela oficial mudar | Could |

## 8. Requisitos não funcionais
- Rastreabilidade: todo número aponta a versão da calculadora e data das tabelas.
- Nenhuma citação "não verificada" sai no PDF sem aviso explícito.
- LGPD: dados de clientes isolados por escritório (RLS).
- Parecer gerado em < 60 s (p95). **[validar]**

## 9. Métricas de sucesso
- **North Star:** pareceres entregues ao cliente final por mês.
- Ativação: 1º parecer gerado em até 24h após cadastro.
- Retenção: escritórios ativos no mês 3.
- Qualidade: % de citações verificadas (meta 100%).

## 10. Modelo de receita
**Decisão (2026-12-04):** assinatura mensal de **R$ 149/mês por escritório**, com franquia de **30 pareceres/mês**. Pareceres excedentes são cobrados avulsos (valor a definir). Público do MVP: somente escritórios.

**Referências de mercado** (páginas públicas capturadas em 2026-12-04; não verificadas ao vivo, podem ter mudado):
- LegJur Escritório: R$ 249,90/mês (100 processos, portal do cliente com marca). LegJur individual: R$ 39,90/mês.
- Jurídico AI: a partir de R$ 55,90/mês (plano individual).
- Jusbrasil: plano Premium ilimitado; contrato público de R$ 21.252,65/ano para 10 usuários (≈ R$ 177/usuário/mês).
- Escavador: R$ 9,90 a R$ 49,90/mês (consulta processual, não geração de parecer).
- Software contábil (ex.: Domínio): sem preço público encontrado.

**Premissa a validar:** a franquia de 30 pareceres por R$ 149 implica custo variável máximo de ≈ R$ 4,97 por parecer para manter margem positiva. Medir o custo real (LLM, hospedagem, PDF) antes do lançamento. **[validar custo]**

## 11. Riscos principais
Ver `06-Restricoes.md`.
