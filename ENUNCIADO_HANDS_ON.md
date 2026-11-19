# HANDS-ON — Da Bronze à Gold: salvando um pipeline de vendas

**Disciplina:** Banco de Dados II | **SGBD:** MySQL 8.0+ | **Modalidade:** duplas ou trios | **Duração sugerida:** 90–120 min.

## Cenário

A empresa fictícia **AgroTech Digital** migrou dados de clientes e vendas de sistemas legados para um ambiente analítico. A carga inicial preservou os valores conforme recebidos, incluindo e-mails incompletos, datas heterogêneas e valores monetários em formatos diferentes. Sua equipe de engenharia de dados foi acionada para construir uma arquitetura Medalhão simulada em bancos MySQL, corrigir o pipeline e entregar indicadores gerenciais confiáveis.

**Objetivo de aprendizagem:** diferenciar dado bruto, dado tratado e indicador agregado; aplicar `CASE`, `REGEXP`, `REPLACE`, `STR_TO_DATE`, `CAST`, `JOIN`, `GROUP BY`, `SUM`, `COUNT`, `AVG` e stored procedures. **Isto é uma simulação relacional da arquitetura Medalhão, não um Data Lake/Lakehouse real.**

## Arquivos e execução inicial

Execute nesta ordem: `01_camada_bronze.sql`, `02_camada_silver.sql`, `03_camada_gold.sql`, `04_procedure_silver_desafio.sql`. Depois tente `CALL db_sp.sp_carregar_silver();` numa aba de consulta. O script 05 contém consultas de apoio para os checkpoints.

**Atenção:** os scripts 01–03 reinicializam tabelas do laboratório com `DROP TABLE IF EXISTS`. Use apenas as bases criadas para a atividade. Os dados Bronze não podem ser alterados durante a resolução.

## Parte 1 — Investigue a origem (Bronze)

1. Conte clientes e vendas na Bronze. Identifique pelo menos quatro formatos de data presentes nos registros.
2. Localize e-mails incompletos. Explique por que a mesma regra não serve para `fernanda@gmail` e `joao.souza@`.
3. Localize valores monetários em formatos distintos. Explique por que `1.200,00` e `150.5` precisam de tratamentos diferentes.
4. Localize vendas com valor não numérico, zero ou negativo, cliente inexistente e data inválida.
5. Registre as consultas de diagnóstico em um arquivo SQL, sem dar `UPDATE` ou `DELETE` na Bronze.

**Checkpoint A:** apresente as contagens da Bronze e três exemplos reais de inconsistência encontrados na base.

## Parte 2 — Corrija a procedure e construa a Silver

A procedure inicial é propositalmente inadequada para o dado bruto. Tente executá-la, registre a mensagem recebida e substitua a carga direta por transformações.

6. Padronize as datas aceitando `YYYY-MM-DD`, `YYYY/MM/DD`, `DD-MM-YYYY` e `YYYY.MM.DD`. Datas não reconhecidas devem resultar em rejeição da venda, não em modificação da Bronze.
7. Normalize dinheiro: quando houver vírgula, interprete ponto como separador de milhar e vírgula como decimal; quando não houver vírgula, interprete ponto como decimal. Converta para `DECIMAL(12,2)` **somente quando o texto for numérico válido**.
8. Preserve todos os clientes na Silver. Para e-mail válido, mantenha-o; para endereço terminado exatamente em `@gmail`, acrescente `.com`; para outros incompletos, armazene `NULL` e status `INVALIDO`.
9. Grave somente vendas com cliente existente, valor numérico maior que zero e data válida em `db_silver.tb_vendas`.
10. Grave as vendas descartadas em `db_silver.tb_vendas_rejeitadas`, com **um único motivo principal** pela seguinte prioridade: `CLIENTE_INEXISTENTE`, `VALOR_INVALIDO`, `VALOR_NAO_POSITIVO`, `DATA_INVALIDA`.
11. Torne a procedure reexecutável: repetir o `CALL` não pode duplicar registros. Considere uma transação com `ROLLBACK` em caso de falha.

**Checkpoint B:** mostre quantidade de clientes, vendas aceitas, vendas rejeitadas e quantidade por motivo. Demonstre que uma segunda execução mantém as mesmas contagens.

## Parte 3 — Transforme dados em indicadores (Gold)

12. Preencha `db_gold.tb_relatorio_vendas` a partir da Silver, **uma linha por cliente**, incluindo clientes sem vendas válidas.
13. Calcule `total_vendas` como soma, `qtd_vendas` como contagem das vendas válidas e `ticket_medio` como média por venda, com duas casas decimais. Clientes sem vendas devem receber zero nas três métricas.
14. Garanta que uma segunda execução da carga Gold não gere linhas duplicadas.
15. Crie consultas para encontrar: (a) os três clientes com maior faturamento; (b) o cliente com maior ticket médio; (c) clientes sem vendas válidas.
16. Compare `SUM(db_silver.tb_vendas.valor_venda)` com `SUM(db_gold.tb_relatorio_vendas.total_vendas)`. Explique por que esses totais devem coincidir.

**Checkpoint C:** mostre os três principais clientes, a consulta de reconciliação de receita e a explicação de qual camada alimenta a Gold.

## Parte 4 — Reflexão técnica (respostas curtas)

17. Por que não corrigimos diretamente os dados da Bronze?
18. Por que um e-mail incompleto não pode ser sempre corrigido automaticamente?
19. Qual seria o impacto de contar uma venda de valor `NaN` no cálculo do ticket médio?
20. O que pode acontecer se a procedure apagar a Silver e falhar antes de recarregá-la? Como a transação evita esse problema?

## Entregáveis

- **`equipe_pipeline.sql`** com consultas de diagnóstico, procedure Silver corrigida, carga Gold e consultas analíticas. Organize em quatro seções comentadas.
- **`relatorio_equipe.md` ou PDF (1–2 páginas)** com resultado dos checkpoints, critérios de tratamento/rejeição e respostas às quatro perguntas finais.

**Avaliação sugerida:** Bronze/diagnóstico 20%; Silver/qualidade e procedure 40%; Gold/KPIs 30%; justificativas e organização 10%.

**Regra:** não modificar a Bronze, não excluir registros simplesmente para esconder erros e não usar valores de receita digitados manualmente na Gold.
