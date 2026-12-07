# Diversificação das Receitas Bancárias

Repositório de códigos Python desenvolvidos para a demonstração computacional apresentada no trabalho da disciplina Métodos Estatísticos Aplicados.

**Artigo de referência:**

FERREIRA, Jorge H. L.; ZANINI, Francisco A. M.; ALVES, Tiago W. A diversificação das receitas bancárias: seu impacto sobre o risco e o retorno dos bancos brasileiros. Revista Contabilidade & Finanças, v. 30, n. 79, p. 91–106, 2019.

## Objetivo

Documentar o processo de extração, tratamento e análise de dados contábeis de instituições financeiras brasileiras, utilizando informações disponibilizadas pelo Banco Central do Brasil no IF.data.

## Estrutura do projeto

- `01_extracao_ifdata.py`: obtenção dos dados.
- `02_tratamento_dados.py`: limpeza, organização e integração das bases.
- `03_calculo_indicadores.py`: construção dos indicadores econômicos.
- `04_estatisticas_correlacoes.py`: estatísticas descritivas e matriz de correlação.

## Fonte dos dados

Banco Central do Brasil – IF.data.

https://www3.bcb.gov.br/ifdata/

## Período analisado

Dezembro de 2014.

## Limitações

A implementação apresentada constitui uma reprodução parcial e exploratória, baseada em uma seção transversal de 2014. Não corresponde à reprodução integral do painel não balanceado de 2003 a 2014 nem das estimações econométricas por GMM realizadas pelos autores.
