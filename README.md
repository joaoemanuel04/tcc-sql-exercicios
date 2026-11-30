# Dados da avaliação — Geração automática de exercícios de SQL

Material de apoio à monografia *Um Processo Baseado em Prompts Estruturados e
Agentes de IA para Geração Automática de Exercícios Educacionais de SQL*,
apresentada ao curso de Bacharelado em Ciência da Computação da Universidade
Estadual do Piauí (UESPI) em 2026.

Autor: João Emanuel Nery da Silva
Orientador: Prof. Dr. Marcus Vinícius Ribeiro de Carvalho

Este repositório reúne o instrumento de coleta e os dados brutos da avaliação
por especialistas descrita no Capítulo 5 da monografia. Sua finalidade é
permitir a conferência dos resultados relatados.

## O que foi avaliado

A pesquisa propõe uma arquitetura composta por três agentes para a geração de
exercícios de SQL a partir de um template de prompt estruturado:

- **Gerador** — único agente que utiliza modelo de linguagem; constrói o prompt
  a partir do template e dos parâmetros informados pelo professor.
- **Verificador Técnico** — executa quinze checagens sobre o exercício
  produzido, sem recorrer a modelo de linguagem. A verificação é feita pela
  execução do código em um banco SQLite em memória e pela análise da árvore
  sintática da consulta.
- **Supervisor** — decide entre as tentativas e controla o ciclo de
  refinamento.

Cada participante gerou exercícios por meio de um prompt próprio e por meio da
arquitetura, a partir dos mesmos parâmetros, e avaliou em seguida os quatro
resultados. O desenho não prevê cegamento: como o próprio participante elabora o
prompt da primeira condição, ele conhece a origem de parte dos exercícios que
avalia. Essa limitação está registrada na Seção 5.8 da monografia.

## Conteúdo

```
instrumento/
  questionario.pdf                 o formulário aplicado, na íntegra

dados/
  respostas_anonimizado.csv        as respostas dos três participantes
  geracoes/                        o registro integral de cada geração
    P1_left_join.json
    P1_inner_join.json
    P2_left_join_case_when_coalesce.json
    P2_group_by_having.json
    P3_isolation_level.json
    P3_join.json
```

Participaram três especialistas, identificados por P1, P2 e P3. Foram avaliados
doze exercícios, com noventa e seis respostas aos itens do instrumento. Os seis
arquivos em `geracoes/` correspondem aos exercícios produzidos pela arquitetura;
os outros seis foram produzidos pelos participantes com prompt próprio e estão
registrados no CSV.

## Sobre o anonimato dos dados

As respostas foram publicadas sem identificação individual, conforme autorizado
pelos participantes no item 1.5 do questionário. Foram removidas do arquivo
original as colunas de nome completo, conta de usuário, carimbo de data e hora e
nome da instituição ou empresa. O contexto de atuação foi preservado em forma
generalizada, no mesmo nível de detalhe utilizado na monografia.

Uma quarta resposta, registrada durante o teste-piloto do instrumento, não
integra o conjunto analisado e não foi publicada.

Os nomes de pessoas que aparecem no conteúdo dos exercícios são dados fictícios
gerados para compor as massas de teste e não têm relação com os participantes.

## Versão avaliada

A coleta foi realizada com uma versão da arquitetura congelada em **17 de
outubro de 2026**, antes do início da participação dos especialistas. Nenhuma
alteração foi introduzida no sistema durante o período de coleta, de modo que a
versão que produziu estes registros corresponde à versão descrita no Capítulo 4
da monografia.

## Como ler os registros de geração

Cada arquivo em `geracoes/` contém o registro completo de um exercício, com:

- os parâmetros informados pelo participante;
- o prompt submetido ao modelo em cada tentativa;
- a resposta devolvida pelo modelo;
- o parecer do Verificador Técnico, com os problemas identificados e as
  checagens que não puderam ser aplicadas;
- a decisão do Supervisor e o desfecho do caso.

O campo `conceito_nao_reconhecido` indica as gerações em que o detector de
conceitos não reconheceu a formulação informada pelo participante, situação
analisada na Seção 5.10.2 da monografia.
