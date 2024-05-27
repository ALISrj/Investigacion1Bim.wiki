# Python soporta varios modelos de concurrencia, incluyendo:
![image](https://github.com/ALISrj/Investigacion1Bim/assets/116311718/2dd30f45-d979-42c9-abbf-d5b6ff9bd056)

## 1.Hilos (Threads): 
Python tiene un módulo llamado `threading` que permite crear
y manejar hilos de ejecución.Los hilos nos permiten aprovechar las capacidades multiprocesador de nuestras máquinas para ejecutar varias instrucciones a la vez, como subprocesos independientes.

### Existen dos maneras principales de crear un hilo en Python:
La primera consiste en extender la clase Thread sobreescribiendo su método run en donde se especifica el código que se ejecutará en el hilo.

La segunda se basa en instanciar directamente a Thread indicándole el código a ejecutar.

**Extender de la clase thread**

**Instanciar directamente thread**

Para crear un nuevo hilo, se instancia de la clase Thread. Durante la instanciación, s e puede proporcionar varios argumentos, pero los más comunes son target y args. target es la función que quieres que el hilo ejecute, y args es una tupla de argumentos que quieres pasar a esa función.

Una vez que se a instanciado un hilo se puede iniciarlo con el metodo start().

Si se necesita esperar que un hilo termine antes de continuar se puede usar el metodo join().


**Problema de CPython con el paralelismo**

En la actualidad la mayoría de los lenguajes de programación soportan la programación concurrente y la programación en paralelo, pudiendo así ejecutar diferentes tareas en diferentes procesadores, sin embargo, con Python esto no es así.

Con Python al utilizar Threads nunca seremos capaces de lograr un verdadero paralelismo, ya que el lenguaje está diseñado para que un thread y solo un thread pueda ejecutarse a la vez, esto pasa en la implementacion estandar de python CPython, esto se debe al GIl(Global Interpreter Lock).

EL GIL permite que sólo un thread tome el control del intérprete, es decir, que solo un thread puede estar en ejecución a la vez. Python posee un concepto llamado conteo de referencias, el cual le permite conocer al intérprete cuando un objeto está siendo utilizando y cuando no. Es algo bastante simple.

el trabajo de GIL es impedir que múltiples threads decrementen la referencia de algún objeto mientras otros están haciendo uso de ella. Como la naturaleza de un thread es trabajar de forma concurrente, en teoría, es posible que un thread le indique al intérprete que una variable se ha dejado de utilizar, cuando realmente otro thread aun sigue trabajando con ella. GIL no solo se resolvio el problema del conteo de referencias, también hizo que la implementación de Python sea mucho más sencilla, a la vez que incrementa la velocidad de ejecución cuando trabajamos con un único thread.

## 2.Procesos:
El módulo `multiprocessing` de Python permite crear y manejar
procesos independientes que se ejecutan en paralelo. Los procesos tienen su
propio espacio de memoria, lo que los hace más robustos ante problemas de
concurrencia. Ademas permite eludir las limitaciones de GIL.

Cada proceso en Python es un programa independiente que tiene su propio intérprete de Python y su propio espacio de memoria, lo que significa que las variables no se comparten entre procesos. Puedes crear un proceso utilizando la clase Process.

Una vez que has creado un proceso, puedes iniciar su ejecución con el método start(). Este método inicia el proceso y Python llama al método run(). Para asegurarte de que un proceso ha terminado antes de continuar con la ejecución de tu programa, puedes usar el método join()

Dado que cada proceso tiene su propio espacio de memoria, los procesos no pueden comunicarse entre sí a través de la compartición de variables. En su lugar, Python ofrece varias formas de comunicación entre procesos, incluyendo tuberías y colas.

## 3.Asincronía:

Python 3 introdujo el módulo `asyncio` que permite programación
asíncrona basada en eventos. Esto se logra mediante el uso de corrutinas.

Corutinas: Las corutinas son la base de async en Python. Son funciones especializadas que pueden pausar su ejecución y luego retomarla desde donde lo dejaron. Esto permite que otras partes de tu programa se ejecuten mientras la corutina está en pausa.

async/await: Estas son dos palabras clave en Python que se utilizan para definir corutinas. La palabra clave async define una función como una corutina. La palabra clave await se utiliza para suspender la ejecución de la corutina hasta que la operación de E/S se complete.

Event Loop: El bucle de eventos es el núcleo de cualquier programa asyncio. Gestiona y distribuye la ejecución de diferentes tareas. El bucle de eventos puede cambiar entre tareas a medida que se completan.

Es importante mencionar que no todas las operaciones de E/S pueden ser awaited. Solo las operaciones que han sido diseñadas para trabajar con asyncio pueden ser awaited.



## Bibliografia:
https://www.codigopiton.com/como-usar-hilos-o-threads-en-python/

https://superfastpython.com/extend-thread-class/

https://www.pythontutorial.net/python-concurrency/python-thread-class/

https://www.datacamp.com/tutorial/python-multiprocessing-tutorial

https://stackoverflow.com/questions/29269370/how-to-properly-create-and-run-concurrent-tasks-using-pythons-asyncio-module

https://docs.python.org/3/library/asyncio.html
