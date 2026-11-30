# Criação

**LainComand** é uma linguagem de programação original, com raízes em Lisp, e
**AliceLinha** é o seu interpretador. O projeto é inspirado em *Serial
Experiments Lain* (1998).

## Quando

- **Começo:** 26 de novembro de 2026.
- **Situação:** em desenvolvimento.
- **Versão atual:** AliceLinha 0.19, de 30 de novembro de 2026.

## O que já está feito

- **Núcleo da linguagem:** leitura, avaliação, ambientes, redefinição com o
  programa rodando, registro das alterações e terminal interativo.
- **Macros**, com expansão que pode ser inspecionada.
- **Controle:** saídas de bloco, `catch` e `throw`, e limpeza garantida.
- **Memória:** regiões, coleta manual e erro claro ao usar algo já liberado.
- **Três idiomas:** a mesma linguagem em português, inglês e japonês.
- **Sintaxe criada por quem programa.**
- **Biblioteca** escrita na própria LainComand.
- **Ambientes isolados**, quatro de oito passos: criar e trocar, ler nomes de
  outro ambiente, avisos com opção de voltar atrás e alterar outro ambiente.
- **Filtro Lain**, uma regra permanente da linguagem.
- **Interpretador em C**, com testes automáticos.

## O que falta fazer

- **Ambientes:** importar um nome; importar tudo e repassar; importar sintaxe;
  e o teste final nos três idiomas.
- **Proteção e persistência:** selos, cópia e recuperação do estado, e
  importação e exportação de ambientes.
- **Runtime próprio:** concluir essa etapa, com testes de equivalência e menos
  dependências externas.
- **Integração com o LainRS:** a ligação entre a linguagem e o sistema.
- **Linguagem escrita nela mesma:** passar aos poucos partes do C para a
  LainComand.
- **Compilador próprio.**
- **Página do projeto:** atualizar.

Esta é a lista do que está planejado. Nem tudo precisa ficar pronto até o
lançamento.

## Lançamento

**6 de julho de 2027**, junto com o lançamento do **LainRS**. O repositório com
o código será liberado nesse dia.

**Por que essa data:** *Serial Experiments Lain* estreou no Japão em 6 de julho
de 1998. Em 2027, a série completa 29 anos.

Este projeto é, antes de tudo, sobre Lain: isso importa mais do que fazer algo
perfeito.
