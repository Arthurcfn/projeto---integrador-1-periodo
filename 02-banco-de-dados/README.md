# Introdução a Banco de Dados — NutriAção

Levantamento de requisitos e modelagem do banco de dados do NutriAção (banco de alimentos: doações, estoque e coletas).

---

## 🔗 Links de Acesso Rápido

* **Documento de Requisitos (3º ciclo):** [`NutriAção - Análise de Requisitos 3-ciclo.pdf`](https://github.com/arthurcfn/projeto---integrador-1-periodo/blob/main/02-banco-de-dados/NutriA%C3%A7%C3%A3o%20-%20An%C3%A1lise%20de%20Requisitos%203-ciclo.pdf)
* **Entregáveis do Ciclo 3 (Revisão das Entidades, DER, Modelo Lógico e Dicionário de Dados):** [`NutriAcao_Entregaveis_BD_Ciclo3.pdf`](https://github.com/arthurcfn/projeto---integrador-1-periodo/blob/main/02-banco-de-dados/NutriAcao_Entregaveis_BD_Ciclo3.pdf)

---

## 📄 O que tem no Documento de Requisitos

* Problema, objetivos, indicadores, stakeholders e personas
* Entrevistas com os usuários (simuladas)
* Regras de negócio (RN01 a RN10), requisitos funcionais (RF) e não funcionais (RNF)
* Épicos e histórias de usuário com critérios de aceitação
* Modelo conceitual e modelo lógico
* Rastreabilidade entre requisitos e tabelas, e o que ficou fora do escopo

---

## 🗂️ O que tem nos Entregáveis do Ciclo 3

1. **Revisão das Entidades Candidatas:** das 13 entidades candidatas do 1º ciclo, 4 foram mantidas ou refinadas, 9 foram descartadas e 3 foram adicionadas, chegando a 5 entidades: `Empresa`, `Instituicao`, `Doacao`, `Produto` e `Coleta`.
2. **Modelo Conceitual (DER):** notação de Peter Chen, com identificadores sublinhados e cardinalidades (mín, máx).
3. **Modelo Lógico:** 7 tabelas (as 5 entidades e as tabelas associativas `Doacao_Produto` e `Produto_Coleta`), com chaves primárias e estrangeiras, tipos de dados, restrições (NOT NULL, DEFAULT, CHECK e unicidade) e normalização até a 3FN.
4. **Dicionário de Dados:** cada coluna de cada tabela com tipo, tamanho, chave, restrições e descrição.

O Relatório de Uso da IA foi entregue em documento separado.

---

## 📌 Sobre a versão

No 1º ciclo, o NutriAção era um sistema de refeitório corporativo com banco de alimentos, que incluía cardápio, confirmação de presença, avaliações, QR Code e assinatura. Ao partir para os modelos conceitual e lógico, a equipe enxugou o escopo para o banco de alimentos (doações, estoque e coletas). Assim, cada tabela passou a ter base em uma regra de negócio. O que saiu está na seção 18 do documento de requisitos ("Fora do escopo").
