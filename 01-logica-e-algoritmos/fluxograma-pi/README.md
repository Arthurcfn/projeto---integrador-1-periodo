# Fluxograma do Projeto Integrador (NutriAção)

O NutriAção tem duas regras de negócio principais: o **cadastro da instituição parceira (ONG)** e o **registro de coleta**. Este fluxograma representa o registro de coleta.

## Arquivo

| Arquivo | Descrição |
|---|---|
| [`Fluxograma Nutriacao.drawio.png`](Fluxograma%20Nutriacao.drawio.png) | Fluxograma "Registrar Coleta (ONG)". |

## O que o fluxograma faz

1. Lê o CNPJ da instituição e verifica se ela está cadastrada. Se não estiver, a coleta não continua.
2. Cria a coleta e entra num laço para informar os produtos retirados.
3. Para cada produto, compara a quantidade pedida com o estoque. Se o estoque for insuficiente, avisa e não registra aquele item.
4. Se houver estoque, registra o item na coleta e dá baixa no estoque.
5. Repete até não haver mais produtos e confirma a coleta.

## Ligação com as outras disciplinas

- **Banco de dados:** usa as tabelas `Instituicao`, `Coleta`, `Produto_Coleta` e `Produto` e segue as regras RN02 (toda coleta é feita por 1 instituição), RN03 (instituição identificada pelo CNPJ), RN05 (a coleta tem de 1 a N produtos) e RN07 (não retirar mais do que existe no estoque).
- **Front-end:** é a lógica da tela **Registrar Coleta** do protótipo.
