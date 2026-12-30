<div align="center">

# Olá, eu sou Guilherme Alves 👋

### Analista de Dados | SQL · Modelagem · Qualidade de Dados · BI

Transformo planilhas e bases operacionais em dados confiáveis, indicadores e ferramentas que as pessoas usam no dia a dia.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/guilhermealvessantana/)

</div>

## Sobre mim

Trabalho com análise de dados e gestão de informações em ambientes corporativos. Meu foco é o caminho completo do dado: receber a planilha como ela é, tratar e validar, modelar em um banco relacional e entregar o indicador para quem decide.

## Projetos em destaque

### 📊 Painel de Faltas

Painel web para acompanhar faltas e ocorrências de um projeto de formação de jovens, com uma visão para a gestão e outra para cada instrutor.

**O que demonstra**

- **SQL:** carga incremental em PL/pgSQL que insere registros novos, atualiza os existentes e mantém os que não vieram no arquivo. Reenviar a mesma planilha não duplica ocorrências.
- **Modelagem:** granularidade definida (uma falta = aluno + turma + data + módulo) e identificador estável, que preserva o histórico de acompanhamento entre uma carga e outra.
- **Qualidade de dados:** página própria com linhas repetidas, datas inválidas e campos vazios, além do registro de cada carga realizada.
- **Segurança:** cada instrutor lê somente os próprios registros, com a regra aplicada no banco (Row Level Security).

`PostgreSQL` `Supabase` `JavaScript` `Chart.js` `SheetJS`

🔒 Projeto interno, apresentado aqui sem identificar a organização.

### 🚜 Gestão financeira de uma associação rural

Sistema para uma associação que presta serviços com tratores. Substituiu anos de controle em planilhas por um banco relacional com serviços, pagamentos, mensalidades, despesas e livro-caixa.

**O que demonstra**

- **Modelagem:** esquema relacional com chaves estrangeiras, restrições, preços com data de vigência e exclusão lógica.
- **SQL:** views de inadimplência por faixa de atraso, resumo mensal, livro-caixa e saldo por conta. Uma função de janela (`LAG`) encontra saltos e sobreposições no horímetro dos tratores.
- **Qualidade de dados:** padronização de nomes e datas, sinalização dos valores estimados, fila de revisão, unificação assistida de cadastros duplicados e conferência dos totais com as planilhas de origem.
- **Rastreabilidade:** auditoria por gatilhos, com autor, data e valores antes e depois de cada alteração.

`PostgreSQL` `Supabase` `React` `Recharts`

🔗 [Versão pública do banco, com dados fictícios](https://github.com/Guihggs/gestao-associacao-rural). O código do sistema em uso é privado.

### 🥩 Gestão de mercadinho e açougue

Aplicativo para celular feito para uma loja de bairro. Registra vendas, fiado, compras, estoque e livro caixa, funciona sem internet e envia os dados quando o sinal volta.

**O que demonstra**

- **SQL:** curva ABC, média móvel de vendas, dias de estoque e idade do fiado com funções de janela, além de uma função de agregação própria para o custo médio.
- **Modelagem:** estoque calculado a partir de movimentos que nunca são alterados, e custo guardado em cada venda para preservar o lucro da época.
- **Qualidade de dados:** estoque, custo, fiado, caixa e lucro são calculados pelo aplicativo e pelo banco, e um teste confere se os dois batem.
- **Sincronização:** fila de envio sem duplicar registros e regra no banco para edições feitas em celulares diferentes.

`PostgreSQL` `Supabase` `TypeScript` `React` `IndexedDB`

🔗 [Versão pública, com dados fictícios](https://github.com/Guihggs/gestao-mercadinho-acougue). O código do sistema original é privado.

### 🐍 Análise de inadimplência e receita por trator

Notebook que vai da planilha bruta aos gráficos, com dados 100% fictícios.

**O que demonstra**

- **Python:** limpeza com pandas de datas sem ano, grafias diferentes, horários no lugar do horímetro e pagamentos sem data.
- **SQL:** views em DuckDB para saldo por idade da dívida, maiores devedores e receita, despesas e valor por hora de cada trator.
- **Qualidade de dados:** o resultado da limpeza é conferido contra um gabarito.

`Python` `pandas` `DuckDB` `SQL` `Jupyter`

🔗 [Ver o repositório](https://github.com/Guihggs/analise-inadimplencia-receita)

## Tecnologias e ferramentas

**Nos projetos acima**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**Também trabalho com**

Power BI · Power Query · Excel · TOTVS

---

<div align="center">

### Dados confiáveis, processos eficientes e decisões melhores.

</div>
