# Invasores do Espaço

Jogo de terminal em C em que você defende a última base da humanidade contra ondas de invasores. Cada ataque tem um tipo, e só a arma do mesmo tipo consegue destruí-lo. Nas ondas noturnas a tela fica escura e você precisa identificar os ataques pelo som.

Trabalho 1 da disciplina **ELC1067 – Laboratório de Programação II** da Universidade Federal de Santa Maria (UFSM), semestre 2026/2, ministrada pelo prof. Benhur Stein.

## Sobre o trabalho

O primeiro trabalho da disciplina servia para revisar a linguagem C. A proposta era implementar, individualmente, o jogo descrito no [enunciado do professor](https://github.com/BenhurUFSM/l226b/blob/main/Trabalhos/t1/README.md), seguindo algumas regras:

- todo o estado do jogo em um registro (`struct`) passado por referência entre as funções;
- leitura do teclado com o terminal em modo cru e tela redesenhada em uma única linha;
- som diferente para cada tipo de ataque;
- arquivo com as três maiores pontuações, sem falhar se ele não existir;
- regras de formatação: funções com no máximo 25 linhas, linhas com no máximo 75 colunas e um comentário antes de cada função.

Depois da primeira entrega, reorganizei o programa em módulos, separando o menu, a partida, a onda, o placar, o som e o terminal.

## Como jogar

O jogo acontece em uma linha de texto que é redesenhada constantemente:

```
 14 10 5)))      1071
```

Da esquerda para a direita: **pontos** (14), **tiros restantes** (10), **arma selecionada** (5), **escudos** (`)))`) e **ataques inimigos** (`1071`). Os ataques aparecem na direita e andam para a esquerda. Se um ataque encosta em um escudo, os dois são destruídos. Se encosta na sua base, a partida acaba.

### Teclas

| Tecla | Ação |
| ----- | ---- |
| `Tab` | Troca para a próxima arma |
| `Enter` | Atira com a arma selecionada, destruindo o ataque mais à esquerda do mesmo tipo |
| `Espaço` | Aciona o sonar, que toca o som de cada posição do campo, em ordem |
| `Esc` | Desiste da partida |

Nos menus, `J` começa uma partida, `P` mostra o placar e `Esc` sai. Entre as ondas, `R` continua para a próxima.

### Ondas diurnas e noturnas

|  | Diurna | Noturna |
| --- | --- | --- |
| Tipos de ataque | `0` a `9` e `N` | `0`, `2`, `4`, `6`, `8` e `N` |
| Ataques por onda | 20 | 15 |
| Tamanho do campo | 13 posições (3 escudos + 10) | 8 posições (3 escudos + 5) |
| Intervalo entre movimentos | 2 s na 1ª onda, 10% menor a cada onda | o triplo do diurno |
| O que aparece na tela | tudo | só a pontuação |

A primeira onda é sempre diurna. A chance de uma onda ser diurna cai 20 pontos percentuais a cada onda, até ficar em 20%. O ataque `N` precisa de dois tiros: o primeiro o transforma em `n`, e o segundo o destrói.

### Pontuação

- Destruir um ataque vale 1 ponto, mais 1 para cada posição que ele já andou. O `n` vale o dobro.
- No fim de cada onda, cada tiro não disparado vale 2 pontos e cada escudo restante vale 10.
- Nas ondas noturnas, todos os pontos são dobrados.

As três maiores pontuações ficam salvas no arquivo `placar.txt`.

## Como compilar e executar

### Requisitos

- Compilador C (`cc`, `gcc` ou `clang`) e `make`.
- Um terminal com o programa `stty`, presente no macOS e no Linux.
- Para o som: `afplay` no macOS (já vem instalado) ou `aplay` no Linux (pacote `alsa-utils`). Sem ele, o jogo funciona, mas fica sem som e mostra erros na tela.

### Comandos

```sh
make          # compila e gera o executável main
make run      # compila e executa
make debug    # compila com AddressSanitizer e UndefinedBehaviorSanitizer
make clean    # apaga o executável
```

> [!NOTE]
> Execute o jogo de dentro da pasta do repositório. Os sons são lidos da pasta `sons/` e o placar é gravado em `placar.txt`, ambos relativos à pasta atual.

## Estrutura do repositório

```
.
├── main.c                # laço principal: alterna entre menu, placar e partida
├── programa/             # struct com o estado do jogo e constantes
├── menus/                # menu principal e tela de melhores pontuações
├── partida/              # laço de uma partida: sorteia e encadeia as ondas
├── onda/                 # laço de uma onda: desenho, tiros, movimento e pontuação
├── placar/               # leitura e gravação das três maiores pontuações
├── som/                  # sons dos ataques e sonar
├── terminal/             # modo cru do terminal, leitura de teclas e cronômetro
├── sons/                 # arquivos .wav
└── makefile
```

## Créditos

- Os **sons** da pasta `sons/` e as funções base de terminal e de cronômetro (`configura_terminal`, `normaliza_terminal`, `lechar`, `crono_inicia` e `crono_parcial`) vêm do material da disciplina, disponível no [repositório do prof. Benhur Stein](https://github.com/BenhurUFSM/l226b).
- O restante do código foi escrito por mim.

## Autor

Caetano Facco da Rosa
