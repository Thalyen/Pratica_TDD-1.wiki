# Plano de Teste

## Classes de Equivalência
| Variáveis de Entrada | Condições | Classes Válidas | Classes Inválidas | Nº
| --- | --- | --- | --- | --- |
| ano (int) | ano é positivo | ano > 0 | ano < 0 | 1 |
| | ano é divisível por 4 e não é divisível por 100 | ano % 4 == 0 && ano % 100 != 0 | ano % 4 != 0 | 2 |
| | ano é divisível por 4, 100 e 400 | ano % 4 == 0 && ano % 100 == 0 && ano % 400 == 0 | ano % 4 == 0 && ano % 100 == 0 && ano % 400 != 0 | 3 |

## Casos de Teste
| Classes | Entrada| Saída esperada
| --- | --- | --- | 
| Classe válida | 2016 | Ano bissexto
| 1 | -1 | Não é ano bissexto
| 2 | 2017 | Não é ano bissexto
| 3 | 1500 | Não é ano bissexto


