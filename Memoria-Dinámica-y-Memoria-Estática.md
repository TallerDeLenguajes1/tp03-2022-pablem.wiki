### Memorias Dinámica Vs. Estática

> La memoria dinámica se reserva en tiempo de ejecución, por lo tanto su tamaño puede cambiar durante este tiempo; mientras que la memoria estática es reservada al declarar una variable y no puede cambiarse ni liberarse durante la ejecución.

#### **Características**

* M. Dinámica:
    - Suele estar alojada en el heap (o almacenamiento libre) está limitada sólo por la memoria que el sistema operativo permita direccionar a un proceso. 
    - Se reserva de forma explícita y continúa existiendo hasta que sea liberada (en C, por el programador).
    - Puede afectar el rendimiento. Cuando se reserva memoria de manera dinámica se realizan varias tareas, como buscar un de memoria libre y almacenar la posición y tamaño de la memoria asignada.
    - _Se usa:_ cuando no se conoce de ante mano el tamaño de un arreglo, lista, etc.

* M. Estática:
    - Suele estar alojada en el stack (o pila) que, en generalmente es una zona muy limitada. 
    - Tiene una duración fija, se reserva y libera de forma automática.
    - Se reserva con un proceso eficiente, puesto que el tamaño de las variables se conoce en tiempo de compilación y esta información está incluida en el código objeto generado.
    - _Se usa:_ cuando se conoce de ante mano la cantidad de elementos de un arreglo, lista, etc.

