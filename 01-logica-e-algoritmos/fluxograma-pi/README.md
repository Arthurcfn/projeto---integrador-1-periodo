# Fluxogramas do Projeto Integrador (NutriAção)

O NutriAção tem duas regras de negócio principais, que movimentam o estoque do Banco de Alimentos: o **registro de doação**, quando uma empresa doa alimentos e o estoque aumenta, e o **registro de coleta**, quando uma ONG retira alimentos e o estoque diminui. Cada uma tem o seu fluxograma.

## Arquivos

| Arquivo | Regra de negócio |
|---|---|
| [`Registrar Doação.drawio.png`](Registrar%20Doação.drawio.png) | Registro de doação (entrada no estoque). |
| [`Fluxograma Nutriacao.drawio.png`](Fluxograma%20Nutriacao.drawio.png) | Registro de coleta pela ONG (saída do estoque). |

## 1. Registrar Doação

1. Lê o CNPJ da empresa doadora e verifica se ela está cadastrada. Se não estiver, a doação não continua.
2. Inicia o registro da doação com a data.
3. Entra num laço para informar cada produto e sua quantidade.
4. Para cada produto, verifica se a quantidade é maior que zero e se o alimento está próprio para consumo. Se não estiver, mostra um alerta e não registra aquele item.
5. Se estiver tudo certo, registra o item na doação e soma a quantidade ao estoque.
6. Ao terminar, verifica se pelo menos 1 item válido foi registrado. Se sim, salva a doação; se não, cancela.

**Regras do banco de dados:** RN01 (toda doação pertence a 1 empresa), RN03 (empresa identificada pelo CNPJ), RN04 (a doação tem de 1 a N produtos) e RN06 (o estoque aumenta com cada doação). Tabelas `Empresa`, `Doacao`, `Doacao_Produto` e `Produto`.

## 2. Registrar Coleta

1. Lê o CNPJ da instituição e verifica se ela está cadastrada. Se não estiver, a coleta não continua.
2. Cria a coleta e entra num laço para informar os produtos retirados.
3. Para cada produto, compara a quantidade pedida com o estoque. Se o estoque for insuficiente, avisa e não registra aquele item.
4. Se houver estoque, registra o item na coleta e dá baixa no estoque.
5. Repete até não haver mais produtos e confirma a coleta.

**Regras do banco de dados:** RN02 (toda coleta é feita por 1 instituição), RN03 (instituição identificada pelo CNPJ), RN05 (a coleta tem de 1 a N produtos) e RN07 (não retirar mais do que existe no estoque). Tabelas `Instituicao`, `Coleta`, `Produto_Coleta` e `Produto`.

**Front-end:** é a lógica da tela **Registrar Coleta** do protótipo.
