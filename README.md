# MIPS Assembly - Parte 3 (PUC-SP)

Terceira lista de exercícios em Assembly MIPS da disciplina de Arquitetura de Computadores da PUC-SP (março de 2026). Aqui os programas já conversam com o usuário: leem números do teclado com *syscalls* e usam desvios e laços.

## Exercícios
- **`ex1.asm` (Classificação de radiação):** lê um valor e classifica em Tipo 1 (até 30), Tipo 2 (até 79) ou Tipo 3 (acima de 79). O resultado fica em `$t5`.
- **`ex2.asm` (Número primo):** lê um inteiro maior que 1 e mostra se ele é primo.
- **`ex3.asm` (MDC):** lê A e B e calcula o máximo divisor comum pelo algoritmo de Euclides. O resultado fica em `$t5`.

## Conceitos
- Seção `.data` com mensagens (`.asciiz`).
- *Syscalls* para imprimir texto, ler inteiros e encerrar o programa.
- Desvios condicionais (`ble`, `beq`) e laços com `j`.
- Resto da divisão com `rem`.

## Como executar
Use o simulador **MARS** ([download do MARS 4.5](https://github.com/dpetersanderson/MARS/releases/tag/v.4.5)):
1. Abra o MARS e vá em `File > Open`.
2. Escolha um dos arquivos `.asm`.
3. Clique na engrenagem (Assemble) ou aperte F3.
4. Clique no Play verde e digite os valores pedidos.

---
*Exercícios feitos em grupo: Guilherme Rivoredo, João Lucas de Lima Souza e Pedro Chagas.*
