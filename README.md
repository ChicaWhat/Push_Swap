# push_swap

*Este proyecto ha sido creado como parte del currículo de 42 por carmegon.*

*This project has been created as part of the 42 curriculum by carmegon.*

---

## 🇪🇸 Español

---

### Descripción

push_swap es un proyecto de algoritmia de 42. El programa recibe una lista de números enteros y tiene que ordenarlos usando dos pilas (**A** y **B**) y un conjunto limitado de operaciones, con el **menor número de movimientos posible**. La salida es la lista de operaciones que ordenan la pila.

El reto no es solo ordenar, sino hacerlo de forma eficiente: la nota depende del número de movimientos usados para 100 y 500 números.

**Características principales:**
- Validación completa de la entrada: números no válidos, duplicados y valores fuera del rango de `int` muestran `Error`
- Acepta los números como argumentos separados (`./push_swap 3 2 1`) o en una sola cadena (`./push_swap "3 2 1"`)
- Casos pequeños resueltos a mano: 2 elementos (como mucho un `sa`) y 3 elementos (máximo 2 movimientos)
- Para más de 3 elementos, **algoritmo turco** basado en el cálculo de costes
- Las pilas se implementan con listas enlazadas

**Operaciones disponibles:**

| Operación | Efecto |
|---|---|
| `sa` / `sb` / `ss` | Intercambia los dos primeros elementos de A, de B o de ambas |
| `pa` / `pb` | Pasa el primer elemento de B a A, o de A a B |
| `ra` / `rb` / `rr` | Rota hacia arriba: el primero pasa a ser el último |
| `rra` / `rrb` / `rrr` | Rota hacia abajo: el último pasa a ser el primero |

**Funcionamiento del algoritmo turco:**
1. **Preparación** – Se pasan a B todos los elementos menos 3, y se ordenan los 3 que quedan en A.
2. **Índices** – Se asigna a cada número su posición en el orden final.
3. **Bucle principal** – Para cada elemento de B se busca su posición objetivo en A y se calcula cuántos movimientos cuesta llevarlo allí. Se ejecuta el más barato y se repite hasta vaciar B.
4. **Rotación final** – Se rota A hasta dejar el número más pequeño arriba.

En el repositorio hay diagramas de flujo de todo el proceso: [`diagrama.md`](diagrama.md) y [`d-movimientos.md`](d-movimientos.md).

---

### Instrucciones

**Requisitos del sistema:**
- Sistema operativo Linux o macOS
- Compilador `cc` (`gcc` o `clang`)
- `make`

**Compilación:**
```bash
git clone <url-del-repositorio>
cd Push_Swap
make
```

**Ejecución:**
```bash
./push_swap 3 2 5 1 4
```

**Limpieza:**
```bash
make clean    # elimina objetos
make fclean   # elimina objetos y binario
make re       # recompila desde cero
```

---

### Ejemplos de uso y pruebas

```bash
# Ordenar 5 números
./push_swap 3 2 5 1 4

# Los números también pueden ir en una sola cadena
./push_swap "3 2 5 1 4"

# Contar los movimientos
./push_swap 3 2 5 1 4 | wc -l

# Errores
./push_swap 1 a 2          # Error (no es un número)
./push_swap 1 2 2          # Error (duplicado)
./push_swap 2147483648     # Error (fuera de rango)

# Comprobar el resultado con el checker de 42 (se descarga desde la intra)
ARG="4 67 3 87 23"; ./push_swap $ARG | ./checker_linux $ARG
```

El script `push_swap_test_linux.sh` automatiza pruebas con listas aleatorias.

---

### Recursos

**Documentación y artículos:**
- [Sorting algorithm (Wikipedia)](https://en.wikipedia.org/wiki/Sorting_algorithm) — visión general de algoritmos de ordenación
- `man 3 malloc` y `man 3 free` — gestión de memoria de las listas

**Uso de Inteligencia Artificial:**
Este README se ha redactado con ayuda de IA (Claude, de Anthropic) a partir del código del proyecto.

---
---

## 🇬🇧 English

---

### Description

push_swap is a 42 algorithms project. The program receives a list of integers and has to sort them using two stacks (**A** and **B**) and a limited set of operations, with the **fewest moves possible**. The output is the list of operations that sorts the stack.

The challenge is not only to sort, but to do it efficiently: the grade depends on the number of moves used for 100 and 500 numbers.

**Main features:**
- Full input validation: invalid numbers, duplicates and values outside the `int` range print `Error`
- Accepts the numbers as separate arguments (`./push_swap 3 2 1`) or as a single string (`./push_swap "3 2 1"`)
- Small cases solved by hand: 2 elements (at most one `sa`) and 3 elements (at most 2 moves)
- For more than 3 elements, the **Turkish algorithm**, based on move cost calculation
- Stacks are implemented as linked lists

**Available operations:**

| Operation | Effect |
|---|---|
| `sa` / `sb` / `ss` | Swap the first two elements of A, B or both |
| `pa` / `pb` | Move the first element of B to A, or of A to B |
| `ra` / `rb` / `rr` | Rotate up: the first element becomes the last |
| `rra` / `rrb` / `rrr` | Rotate down: the last element becomes the first |

**How the Turkish algorithm works:**
1. **Preparation** – Every element except 3 is pushed to B, and the 3 left in A are sorted.
2. **Indexing** – Each number is given its position in the final order.
3. **Main loop** – For every element in B, its target position in A is found and the number of moves needed to take it there is calculated. The cheapest one is executed, and this repeats until B is empty.
4. **Final rotation** – A is rotated until the smallest number is on top.

The repository includes flowcharts of the whole process: [`diagrama.md`](diagrama.md) and [`d-movimientos.md`](d-movimientos.md) (in Spanish).

---

### Instructions

**System requirements:**
- Linux or macOS operating system
- `cc` compiler (`gcc` or `clang`)
- `make`

**Build:**
```bash
git clone <repository-url>
cd Push_Swap
make
```

**Run:**
```bash
./push_swap 3 2 5 1 4
```

**Cleanup:**
```bash
make clean    # removes object files
make fclean   # removes objects and binary
make re       # full recompile from scratch
```

---

### Usage examples and tests

```bash
# Sort 5 numbers
./push_swap 3 2 5 1 4

# The numbers can also be given as a single string
./push_swap "3 2 5 1 4"

# Count the moves
./push_swap 3 2 5 1 4 | wc -l

# Errors
./push_swap 1 a 2          # Error (not a number)
./push_swap 1 2 2          # Error (duplicate)
./push_swap 2147483648     # Error (out of range)

# Check the result with the 42 checker (downloaded from the intra)
ARG="4 67 3 87 23"; ./push_swap $ARG | ./checker_linux $ARG
```

The `push_swap_test_linux.sh` script automates tests with random lists.

---

### Resources

**Documentation and articles:**
- [Sorting algorithm (Wikipedia)](https://en.wikipedia.org/wiki/Sorting_algorithm) — overview of sorting algorithms
- `man 3 malloc` and `man 3 free` — memory management for the lists

**Use of Artificial Intelligence:**
This README was written with the help of AI (Claude by Anthropic), based on the project's code.
