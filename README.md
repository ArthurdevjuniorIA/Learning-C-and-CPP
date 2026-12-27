# Jornada de Aprendizagem em C e C++

![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-em%20breve-lightgrey?logo=cplusplus)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

Repositório de estudos em C e C++ e em fundamentos de Ciência da Computação. Registra minha evolução, da sintaxe básica à gestão de memória, estruturas de dados e programação orientada a objetos.

## Sumário

- [Status](#status)
- [Exercícios](#exercícios)
- [Como compilar e executar](#como-compilar-e-executar)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Roteiro de estudos](#roteiro-de-estudos)
- [Ferramentas](#ferramentas)
- [Referências](#referências)
- [Autor](#autor)
- [Licença](#licença)

## Status

Em andamento: **Módulo 1, Fundamentos em C**.

## Exercícios

| Arquivo | Descrição | Conceitos | Plataforma |
|---|---|---|---|
| [`hello.c`](Conceitos%20iniciais/hello.c) | Exibe "Hello World" | Estrutura básica, `printf` | Multiplataforma |
| [`variables.c`](Conceitos%20iniciais/variables.c) | Demonstra tipos de dados e medição de tempo | Variáveis, `if/else`, funções, `time.h` | Windows |
| [`subtracao.c`](Conceitos%20iniciais/subtracao.c) | Lê três inteiros e subtrai o segundo do primeiro | `scanf`, operadores aritméticos | Multiplataforma |
| [`minutos.c`](Conceitos%20iniciais/minutos.c) | Converte minutos em horas e minutos restantes | Laço `while` | Windows |

## Como compilar e executar

**Pré-requisito:** GCC (no Windows, via MinGW-w64).

```bash
git clone https://github.com/ArthurdevjuniorIA/Learning-C-and-CPP.git
cd "Learning-C-and-CPP/Conceitos iniciais"
gcc minutos.c -o minutos
```

```bash
# Windows (PowerShell)
.\minutos.exe

# Linux/macOS (apenas programas multiplataforma)
./nome-do-programa
```

> `variables.c` e `minutos.c` usam `windows.h` e só compilam no Windows. `variables.c` também requer um compilador com padrão C23 (GCC 15 ou superior).

## Estrutura do repositório

```text
.
├── .vscode/                 # Configuração de build do VS Code
├── Conceitos iniciais/      # Sintaxe, variáveis, entrada/saída e operadores
├── LICENSE
└── README.md
```

Novos módulos (controle de fluxo, funções e escopo, ponteiros e memória, estruturas de dados) serão publicados conforme o avanço dos estudos.

## Roteiro de estudos

### Módulo 1: Fundamentos em C
- [ ] Sintaxe e tipos primitivos
- [ ] Controle de fluxo (`if`, `switch`, `for`, `while`)
- [ ] Funções e modularização
- [ ] Arrays, strings e matrizes

### Módulo 2: Baixo nível e gestão de memória
- [ ] Ponteiros e aritmética de ponteiros
- [ ] Stack, heap e alocação dinâmica (`malloc`, `calloc`, `realloc`, `free`)
- [ ] Tipos estruturados (`struct`, `union`, `typedef`)
- [ ] Manipulação de arquivos (`stdio.h`)

### Módulo 3: Estruturas de dados e algoritmos
- [ ] Listas simplesmente e duplamente encadeadas
- [ ] Pilhas e filas
- [ ] Árvores binárias de busca
- [ ] Algoritmos de ordenação e busca

### Módulo 4: Introdução ao C++
- [ ] Transição de C para C++ (`std::cout`, namespaces, referências)
- [ ] Programação orientada a objetos (classes, construtores, encapsulamento)
- [ ] Herança e polimorfismo
- [ ] STL (`std::vector`, `std::map`, `std::string`)

## Ferramentas

- **Compilador:** GCC / G++ (MinGW-w64)
- **Editor:** Visual Studio Code
- **Depuração:** GDB
- **Análise de memória:** Valgrind (Linux)
- **Versionamento:** Git e GitHub

## Referências

- [CS50x (Harvard)](https://cs50.harvard.edu/x/)
- [Nand2Tetris](https://www.nand2tetris.org/)
- *C Programming: A Modern Approach*, K. N. King
- [*Dive into Systems*](https://diveintosystems.org/)
- [Beej's Guide to C Programming](https://beej.us/guide/bgc/)
- [cppreference.com](https://en.cppreference.com/)
- [Compiler Explorer](https://godbolt.org/)

## Autor

**Arthur Kauã**, estudante de Ciência da Computação. [GitHub](https://github.com/ArthurdevjuniorIA)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
