Python soporta varios modelos de concurrencia, incluyendo:
1. **Hilos (Threads)**: Python tiene un módulo llamado `threading` que permite crear
y manejar hilos de ejecución. Los hilos comparten el mismo espacio de memoria,
lo que facilita el intercambio de datos entre tareas concurrentes.


2. **Procesos**: El módulo `multiprocessing` de Python permite crear y manejar
procesos independientes que se ejecutan en paralelo. Los procesos tienen su
propio espacio de memoria, lo que los hace más robustos ante problemas de
concurrencia.


3. **Asincronía**: Python 3 introdujo el módulo `asyncio` que permite programación
asíncrona basada en eventos. Esto se logra mediante el uso de corrutinas, que
son funciones especiales que pueden ser suspendidas y reanudadas.
