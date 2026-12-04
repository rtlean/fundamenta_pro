# Restrições e Riscos

## Restrições
- **Legais:** o produto não presta consultoria jurídica/contábil; o parecer é responsabilidade do profissional que assina. Termos de uso e disclaimer revisados por advogado.
- **Licenças:** código das calculadoras e do juridico-open sob MIT; o acervo legal segue licença do upstream (ctresb/leis) — manter NOTICE.
- **Fontes de dados:** não fazer scraping de sites de tribunais; usar apenas APIs/dados oficiais abertos.
- **LGPD:** dados de clientes dos escritórios isolados, finalidade declarada, exclusão sob pedido.
- **Técnicas:** calculadoras da Receita rodam localmente (sem API pública) — custo de hospedagem e atualização é nosso.
- **Regulatória:** regulamentação da Reforma ainda em evolução; regras e tabelas mudam.

## Riscos
| Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|
| Cálculo desatualizado | Média | Alto | monitorar releases; versão exibida no PDF |
| LLM inventar número/lei | Média | Alto | LLM não calcula; verify_citation obrigatório |
| Baixa adesão de contadores | Média | Alto | validação antes de construir; contador parceiro |
| Conflito de marca "Fundamenta" | Desconhecida | Médio | busca INPI antes de investir em marca |
| Concorrente grande lançar similar | Média | Médio | foco regional + parecer revendável + velocidade |
