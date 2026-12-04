# Funil e Eventos

## Funil
| Etapa | Evento-chave | Meta inicial **[validar]** |
|---|---|---|
| Visita | `landing_viewed` | — |
| Cadastro | `office_signed_up` | 5% das visitas |
| Ativação | `parecer_generated` (1º) | 60% em 24h |
| Valor percebido | `parecer_sent_to_client` | 50% dos pareceres |
| Conversão | `subscription_started` | 30% dos trials |
| Retenção | ≥ 4 pareceres no mês | 70% no mês 3 |

## Eventos
| Evento | Props |
|---|---|
| `landing_viewed` | utm_source, utm_campaign |
| `office_signed_up` | uf, tamanho_escritorio |
| `branding_configured` | — |
| `client_created` | regime |
| `simulation_started` | canal (web/whatsapp), regime |
| `simulation_completed` | duracao_ms, versao_calculadora |
| `simulation_failed` | motivo |
| `citation_unverified` | referencia |
| `parecer_generated` | n_citacoes |
| `parecer_pdf_downloaded` | — |
| `parecer_sent_to_client` | canal |
| `subscription_started` | plano |
| `subscription_canceled` | motivo |

Gravados na tabela `eventos` (ver `04-Esquema-Backend.md`).
