# Sistema de Cadastro em C — Locadora e Catálogo de Filmes

Sistema de cadastro feito em linguagem C, com tema livre escolhido pela equipe. Ele guarda até 50 filmes e permite cadastrar, listar, alugar ou devolver, atualizar e excluir.

## Arquivos

| Arquivo | Descrição |
|---|---|
| [`main.c`](main.c) | Código-fonte do sistema. |
| [`Função Excluir Filme.drawio.png`](Função%20Excluir%20Filme.drawio.png) | Fluxograma da função `excluirFilme`: procura o filme pelo código, impede a exclusão se ele estiver alugado e, se não estiver, marca o filme como inativo. |

## Menu do sistema

```
1 Cadastrar Filme
2 Listar Filme
3 Alugar ou Devolver Filme
4 Atualizar Filme
5 Excluir Filme
0 Sair
```

## CRUD

| Operação | Função |
|---|---|
| **C**reate (cadastrar) | `cadastrarfilme` |
| **R**ead (ler/listar) | `listarFilme` |
| **U**pdate (atualizar) | `atualizarFilme` e `movimentarLocacao` (aluguel e devolução) |
| **D**elete (remover) | `excluirFilme` (exclusão lógica: o filme fica com `ativo = 0` e deixa de aparecer na lista) |

## Conteúdos da disciplina usados

| Conteúdo | Onde aparece |
|---|---|
| Variáveis e constantes | `#define Max_Filmes 50`, `total_filmes`, `opcao` |
| Operadores | Relacionais (`==`, `>=`, `<`), lógicos (`&&`) e aritméticos (`total++`) |
| Entrada e saída de dados | `scanf`, `printf`, `fgets` |
| Vetores | `catalogo[Max_Filmes]` e os textos `titulo`, `genero` e `locatario` |
| Struct | `struct Filme` (código, título, gênero, ano, nota, disponível, locatário, ativo) |
| Condicionais | `if`/`else` e `switch` do menu |
| Repetição | `for` nas buscas e `do-while` no menu |
| Funções criadas pela equipe | As 5 funções da tabela de CRUD |

## Como executar

Abrir o `main.c` no **Code::Blocks**, compilar e executar (F9).


## Integrantes (Sistema em C)

- Ana Júlia Góes
- Arthur César França do Nascimento
- Caio Miguel Martins Alves
- Gabriel Jose Henrique Ferreira de Lemos
- Karla Beatriz *(apenas sistema em C)*
- Maria Eduarda Marques da Silva
- Paulo Henrique de Gusmão
- Pedro Vinicius da Silva Feitoza


