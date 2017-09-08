Versão: 1.00

# GQM (Goal (Objetivo), Question (Questões) ,Metric (Metricas))

## Objetivo

Dado que o sistema proposto será desenvolvidos por graduandos em Engenharia de Softwares. O _software_ em produção será desenvolvido seguido as boas praticas e padrões de desenvolvimento, desta forma o mesmo terá a característica de alta manutenibilidade. Isto é, um produto de software documentado, altamente padronizado e com bons indicadores de orientação a objeto.

## Questões

| Foco na qualidade | Fatores de variação |
|-------------------|---------------------|
|   O produto apresenta uma boa manutenibilidade? |  Conhecimento da equipe limitado. |

---

| Hipótese de baseline | Impacto das hipóteses de baseline |
|----------------------|-----------------------------------|
|   50% de cobertura de teste. |  Baixa qualidade do produto de _software_;   Baixa manutenibilidade. |

## Métricas

Para cada métrica será dada uma descrição do que é a métrica, seus respectivos indicadores interpretativos, os resultados esperados para o projeto e as melhorias propostas para reverter quadros desfavoráveis, isto é, possíveis medidas que a equipe deve tomar para obter índices positivos quando estes estiverem comprometidos.

| Métrica | Cobertura de teste |
|---------|--------------------|
| **Objetivo da Medição** | Garantir que o software não contenha erros de lógica ou digitação, assim tendo uma garantia de qualidade. |
| **Descrição** | A cobertura de código é importante para acompanhar o andamento dos desenvolvimento dos testes. Testes estes que garantem a qualidade e quantidades mínimas de erros de desenvolvimento. |
| **Fórmula** | O resultado será gerado automaticamente através de automação. |
| **Escala da Medição** | Racional |
| **Coleta** | Responsável: Equipe da Qualidade. |
| **Ferramenta:**| Sonar |
| **Procedimentos** |Será feito o uso da ferramenta no último commit para obter os dados. Será mantido junto com as outras métricas em uma tabela para acompanhar o software.|
| **Análise** |“Dentro do esperado” dado por CoberturaTeste > 50%; “Fora do planejado” dado por CoberturaTeste < 50%|
| **Providências** | Caso a métrica esteja abaixo do esperado, na primeira semana a equipe de desenvolvimento deve ser alertada apontada para possíveis materiais de ajuda. Se continuar por uma segunda semana, a equipe de gerência deve interferir, participando do desenvolvimento de testes. |


| Métrica | Duplicações de Código |
|---------|--------------------|
| **Objetivo da Medição** | Garantir o reaproveitamento de código, reduzindo duplicação de código idêntico ou semelhante. |
| **Descrição** | A análise estática também pode identificar código idêntico e semelhante. |
| **Fórmula** | Quantidade de sintaxes idênticas ou semelhantes presentes no código. |
| **Escala da Medição** | Racional |
| **Coleta** | Responsável: Equipe da Qualidade. |
| **Ferramentas** | Rubycritic ou sonar |
| **Procedimentos** | Será feito o uso da ferramenta no último commit para obter os dados. Será mantido junto com as outras métricas em uma tabela para acompanhar o software. |
| **Análise** | Os resultados devem apresentar índices abaixo de 25, o que indica um código com pouquíssima duplicação de código e potencialmente manutenível. |
| **Providências** | Caso a métrica esteja acima do esperado, na primeira semana a equipe de desenvolvimento deve ser alertada e apontada para possíveis materiais de ajuda. Se continuar por uma segunda semana, a equipe de gerência de interferir, participando da manutenção do código. |


| Métrica | Cobertura de teste |
|---------|--------------------|
| **Objetivo da Medição** ||
| **Descrição** ||
| **Fórmula** ||
| **Escala da Medição** ||
| **Coleta** ||
| **Procedimentos** ||
| **Análise** ||
| **Providências** ||

