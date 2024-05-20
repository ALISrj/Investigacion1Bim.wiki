1. **Colas (Queues)**: Tanto `threading` como `multiprocessing` tienen clases
`Queue` que permiten el intercambio seguro de datos entre hilos o procesos.

2. **Pipes**: El módulo `multiprocessing` también proporciona tuberías (pipes)
que permiten la comunicación bidireccional entre procesos.

3. **Eventos**: Python tiene clases `Event` en los módulos `threading` y
`multiprocessing` que permiten la sincronización entre tareas concurrentes.

4. **Semáforos**: Los semáforos se utilizan para controlar el acceso a recursos
compartidos. Python tiene clases `Semaphore` en `threading` y `multiprocessing`.