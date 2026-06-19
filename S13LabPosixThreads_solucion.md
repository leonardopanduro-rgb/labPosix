# S13: POSIX y Threads en C - guia paso a paso

## 0. Preparacion en Linux

Trabaja en una carpeta limpia:

```bash
mkdir -p s13-posix-threads
cd s13-posix-threads
```

Compilacion general:

```bash
# Programas con procesos/fork
gcc archivo.c -o programa -Wall -Wextra

# Programas con pthreads
gcc archivo.c -o programa -Wall -Wextra -pthread
```

---

## 1. Gestion de retorno de fork()

`fork()` duplica el proceso actual.

- En el proceso padre devuelve el PID del hijo, un valor mayor que 0.
- En el proceso hijo devuelve `0`.
- Si falla devuelve `-1`, y no se crea ningun hijo.

Se usa con una estructura `if`:

```c
pid_t pid = fork();

if (pid < 0) {
    perror("fork");
} else if (pid == 0) {
    // Codigo del hijo
} else {
    // Codigo del padre
}
```

---

## 2. Zombie vs huerfano y uso de wait()

Un proceso zombie es un hijo que ya termino, pero su padre aun no recogio su estado de salida con `wait()` o `waitpid()`. No ejecuta codigo, pero conserva una entrada en la tabla de procesos.

Un proceso huerfano es un hijo cuyo padre termino antes que el. El sistema lo adopta, normalmente `init` o `systemd`, y el proceso sigue ejecutandose.

`wait()` evita zombies porque el padre recoge el codigo de salida del hijo y permite que el sistema elimine su entrada de la tabla de procesos.

---

## 3. Mutex vs semaforo

Un mutex protege una seccion critica. Normalmente solo el hilo que bloquea el mutex debe desbloquearlo. Sirve para exclusion mutua:

```c
pthread_mutex_lock(&mutex);
// recurso compartido
pthread_mutex_unlock(&mutex);
```

Un semaforo es un contador. `sem_wait()` decrementa el contador y bloquea si esta en 0; `sem_post()` incrementa el contador. Sirve para controlar disponibilidad de recursos o senales entre hilos.

Ejemplo donde conviene un semaforo contador: limitar el acceso a 3 conexiones disponibles. Hasta 3 hilos pueden entrar al mismo tiempo; el cuarto debe esperar. Un mutex solo permitiria 1.

---

## 4. Condiciones de Coffman para deadlock

Las cuatro condiciones necesarias son:

1. Exclusion mutua: al menos un recurso no puede compartirse.
2. Retencion y espera: un proceso mantiene un recurso mientras espera otro.
3. No expropiacion: no se puede quitar el recurso por la fuerza.
4. Espera circular: existe una cadena circular de procesos esperando recursos.

Estrategia practica: imponer un orden global de bloqueo. Por ejemplo, si un programa usa `mutex_a`, `mutex_b` y `mutex_c`, todos los hilos deben tomarlos siempre en el mismo orden: primero `a`, luego `b`, luego `c`.

---

## 5. Jerarquia de procesos: padre con 3 hijos directos

Crea `jerarquia.c`:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    for (int i = 0; i < 3; i++) {
        pid_t pid = fork();

        if (pid < 0) {
            perror("fork");
            return 1;
        }

        if (pid == 0) {
            printf("Hijo %d: PID=%ld, PPID=%ld\n",
                   i + 1, (long)getpid(), (long)getppid());
            sleep(2);
            return 0;
        }
    }

    for (int i = 0; i < 3; i++) {
        wait(NULL);
    }

    printf("Padre: todos los hijos terminaron. PID=%ld\n", (long)getpid());
    return 0;
}
```

Compila y ejecuta:

```bash
gcc jerarquia.c -o jerarquia -Wall -Wextra
./jerarquia
```

Debes ver 3 lineas de hijos. Todos deben tener el mismo `PPID`, porque son hijos directos del mismo padre.

---

## 6. Hilos concurrentes con estructura

Crea `hilos_mensaje.c`:

```c
#include <stdio.h>
#include <pthread.h>

typedef struct {
    int id;
    const char *mensaje;
} DatosHilo;

void *imprimir_mensaje(void *arg) {
    DatosHilo *datos = (DatosHilo *)arg;

    for (int i = 0; i < 5; i++) {
        printf("Hilo %d: %s (%d/5)\n", datos->id, datos->mensaje, i + 1);
    }

    return NULL;
}

int main(void) {
    pthread_t hilos[2];
    DatosHilo datos[2] = {
        {1, "Primer mensaje"},
        {2, "Segundo mensaje"}
    };

    for (int i = 0; i < 2; i++) {
        pthread_create(&hilos[i], NULL, imprimir_mensaje, &datos[i]);
    }

    for (int i = 0; i < 2; i++) {
        pthread_join(hilos[i], NULL);
    }

    return 0;
}
```

Compila y ejecuta:

```bash
gcc hilos_mensaje.c -o hilos_mensaje -Wall -Wextra -pthread
./hilos_mensaje
```

La salida puede intercalarse, porque ambos hilos se ejecutan concurrentemente.

---

## 7. Race condition sin proteccion

Crea `race_condition.c`:

```c
#include <stdio.h>
#include <pthread.h>
#include <sched.h>

#define NUM_HILOS 10
#define ITERACIONES 100000

volatile long long contador = 0;

void *incrementar(void *arg) {
    (void)arg;

    for (int i = 0; i < ITERACIONES; i++) {
        long long temp = contador;

        if (i % 1000 == 0) {
            sched_yield();
        }

        contador = temp + 1;
    }

    return NULL;
}

int main(void) {
    pthread_t hilos[NUM_HILOS];

    for (int i = 0; i < NUM_HILOS; i++) {
        pthread_create(&hilos[i], NULL, incrementar, NULL);
    }

    for (int i = 0; i < NUM_HILOS; i++) {
        pthread_join(hilos[i], NULL);
    }

    printf("Valor esperado: %d\n", NUM_HILOS * ITERACIONES);
    printf("Valor obtenido: %lld\n", contador);

    return 0;
}
```

Compila sin optimizaciones fuertes:

```bash
gcc race_condition.c -o race_condition -Wall -Wextra -pthread -O0
for i in {1..5}; do ./race_condition; done
```

El valor esperado es `1000000`, pero el valor obtenido normalmente sera menor o variable. Eso demuestra la condicion de carrera: varios hilos leen y escriben `contador` al mismo tiempo sin mutex.

---

## 8. pthread_join y valores de retorno con pthread_exit()

Crea `factorial_threads.c`:

```c
#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>

typedef struct {
    int id;
    unsigned int n;
} Tarea;

void *calcular_factorial(void *arg) {
    Tarea *tarea = (Tarea *)arg;
    unsigned long long *resultado = malloc(sizeof(*resultado));

    if (resultado == NULL) {
        pthread_exit(NULL);
    }

    *resultado = 1;
    for (unsigned int i = 2; i <= tarea->n; i++) {
        *resultado *= i;
    }

    printf("Hilo %d calculo %u! = %llu\n",
           tarea->id, tarea->n, *resultado);

    pthread_exit(resultado);
}

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "Uso: %s <numero_pequeno>\n", argv[0]);
        return 1;
    }

    unsigned int n = (unsigned int)strtoul(argv[1], NULL, 10);
    if (n > 20) {
        fprintf(stderr, "Usa un numero entre 0 y 20 para evitar overflow.\n");
        return 1;
    }

    pthread_t hilos[4];
    Tarea tareas[4];

    for (int i = 0; i < 4; i++) {
        tareas[i].id = i + 1;
        tareas[i].n = n;
        pthread_create(&hilos[i], NULL, calcular_factorial, &tareas[i]);
    }

    for (int i = 0; i < 4; i++) {
        void *retorno = NULL;
        pthread_join(hilos[i], &retorno);

        if (retorno != NULL) {
            unsigned long long *resultado = (unsigned long long *)retorno;
            printf("Main recibio del hilo %d: %llu\n", i + 1, *resultado);
            free(resultado);
        }
    }

    return 0;
}
```

Compila y ejecuta:

```bash
gcc factorial_threads.c -o factorial_threads -Wall -Wextra -pthread
./factorial_threads 5
```

Cada hilo devuelve su resultado usando `pthread_exit(resultado)`. El hilo principal lo recoge con `pthread_join()`.

---

## 9. Comunicacion basica: completar fork, salida y wait

Codigo completado:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    pid_t pid;
    pid = fork();

    if (pid < 0) return 1;
    if (pid == 0) {
        printf("Soy el hijo\n");
        _exit(0);
    } else {
        wait(NULL);
        printf("Hijo finalizado\n");
    }
    return 0;
}
```

Nota: tambien puedes usar `exit(0)`, pero entonces agrega `#include <stdlib.h>`.

---

## 10. Proteccion con mutex

Los espacios se completan asi:

```c
pthread_mutex_lock(&cerrojo);
contador++;
pthread_mutex_unlock(&cerrojo);
```

Tambien inicializa el mutex:

```c
pthread_mutex_t cerrojo = PTHREAD_MUTEX_INITIALIZER;
```

La idea es que solo un hilo pueda modificar `contador` a la vez.

---

## 11. Variables de condicion: productor-consumidor

Completa los espacios asi:

```c
pthread_cond_wait(&cond_prod, &mutex);
pthread_cond_signal(&cond_cons);
pthread_cond_wait(&cond_cons, &mutex);
pthread_cond_signal(&cond_prod);
```

Queda logicamente asi:

- Productor espera en `cond_prod` mientras el buffer esta lleno.
- Productor senala `cond_cons` cuando produce un dato.
- Consumidor espera en `cond_cons` mientras el buffer esta vacio.
- Consumidor senala `cond_prod` cuando libera espacio.

Se usa `while`, no `if`, porque al despertar el hilo debe volver a comprobar la condicion.

---

## 12. Pipe, dup2 y simulacion de `ls | grep .c`

Los espacios se completan asi:

```c
pipe(fd)
dup2(fd[1], STDOUT_FILENO)
dup2(fd[0], STDIN_FILENO)
```

Programa completo:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    int fd[2];
    if (pipe(fd) == -1) return 1;

    if (fork() == 0) {
        dup2(fd[1], STDOUT_FILENO);

        close(fd[0]);
        close(fd[1]);

        execlp("ls", "ls", NULL);
    }

    if (fork() == 0) {
        dup2(fd[0], STDIN_FILENO);

        close(fd[0]);
        close(fd[1]);

        execlp("grep", "grep", ".c", NULL);
    }

    close(fd[0]);
    close(fd[1]);
    wait(NULL);
    wait(NULL);
    return 0;
}
```

Compila y ejecuta:

```bash
gcc pipe_grep.c -o pipe_grep -Wall -Wextra
./pipe_grep
```

Si hay archivos `.c` en la carpeta, el programa los listara igual que:

```bash
ls | grep .c
```

