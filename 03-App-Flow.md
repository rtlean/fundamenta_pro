# App Flow

## Fluxo principal (web)
```mermaid
flowchart TD
  A[Landing] --> B[Cadastro do escritório]
  B --> C[Onboarding: logo, cores, responsável técnico CRC]
  C --> D[Dashboard]
  D --> E[Novo cliente: regime, CNAE, faturamento, operações]
  E --> F[Nova simulação]
  F --> G{Dados suficientes?}
  G -- não --> F1[Perguntas complementares] --> F
  G -- sim --> H[Cálculo nas APIs da Receita]
  H --> I[Explicação + citações verificadas]
  I --> J[Revisão pelo contador]
  J --> K[Gerar PDF]
  K --> L[Enviar ao cliente / baixar]
  L --> D
```

## Fluxo WhatsApp
1. Contador envia: "simula cliente X" ou dados avulsos.
2. Bot identifica o escritório pelo número cadastrado.
3. Pede dados que faltam (um por vez).
4. Retorna resumo (3 linhas) + link para o parecer completo no portal.

## Telas
| Tela | Objetivo |
|---|---|
| Dashboard | pareceres do mês, clientes, atalhos |
| Clientes | lista + perfil tributário |
| Simulação | formulário guiado + resultado |
| Parecer | revisão, edição de observações, PDF |
| Configurações | marca, usuários, plano |
