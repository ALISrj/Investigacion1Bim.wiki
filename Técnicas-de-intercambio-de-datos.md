
![image](https://github.com/ALISrj/Investigacion1Bim/assets/115765047/41864837-727a-4685-bd15-268c6cffb7ac)

   
# >>>>>¿Cómo se comparte datos entre hilos?<<<<<<


1. **Colas (Queues)**: Tanto `threading` como `multiprocessing` tienen clases
`Queue` que permiten el intercambio seguro de datos entre hilos o procesos.
Ejemplo con `threading`:

```python 
from threading import Thread
from queue import Queue

# Crear una cola
q = Queue()

# Función para producir datos
def producer():
    for i in range(10):
        q.put(i)

# Función para consumir datos  
def consumer():
    while True:
        item = q.get()
        print(f"Consumido: {item}")
        q.task_done()

# Crear y ejecutar hilos
producer_thread = Thread(target=producer)
consumer_thread = Thread(target=consumer)

producer_thread.start()
consumer_thread.start()

q.join()  # Esperar a que se procesen todos los elementos
```
En este ejemplo, un hilo produce números y los envía a la cola, mientras que otro hilo los consume de la cola y los imprime. La cola se encarga de la sincronización y el acceso seguro a los datos compartidos
***


2. **Pipes**: Los pipes permiten la comunicación bidireccional entre procesos. En Python, el módulo `multiprocessing` proporciona la función `Pipe()` para crear un par de objetos de conexión que representan los extremos de un pipe.

EJEMPLO:
```python 
from multiprocessing import Process, Pipe

def send_data(conn):
    conn.send("Hola desde el proceso hijo")
    response = conn.recv()
    print(response)

def receive_data(conn):
    msg = conn.recv()
    print(msg)
    conn.send("Recibido")

if __name__ == '__main__':
    parent_conn, child_conn = Pipe()
    
    p1 = Process(target=send_data, args=(child_conn,))
    p2 = Process(target=receive_data, args=(parent_conn,))
    
    p1.start()
    p2.start()
    
    p1.join()
    p2.join()
```
En este ejemplo, dos procesos se comunican a través de un pipe. Un proceso envía un mensaje y espera una respuesta, mientras que el otro proceso recibe el mensaje, lo imprime y envía una respuesta.

***

3. **Eventos**: Python tiene clases `Event` en los módulos `threading` y
`multiprocessing` que permiten la sincronización entre tareas concurrentes.

Los eventos permiten la sincronización entre tareas concurrentes. Python tiene la clase Event en los módulos threading y multiprocessing que representa un objeto de señal que puede ser establecido por un hilo o proceso y esperado por otros.

Ejemplo con `threading`:

```python
from threading import Thread, Event

def wait_for_event(e):
    print("Esperando evento...")
    e.wait()
    print("Evento recibido!")

def set_event(e):
    input("Presiona Enter para establecer el evento")
    e.set()

# Crear un evento
event = Event()

# Crear y ejecutar hilos
t1 = Thread(target=wait_for_event, args=(event,))
t2 = Thread(target=set_event, args=(event,))

t1.start()
t2.start()

t1.join()
t2.join()
```
En este ejemplo, un hilo espera a que se establezca un evento, mientras que otro hilo establece el evento cuando el usuario presiona Enter. Esto permite la sincronización entre los hilos.

***
4. **Semáforos**: Los semáforos se utilizan para controlar el acceso a recursos compartidos. Python tiene la clase `Semaphore` en los módulos `threading` y `multiprocessing` que representa un contador de permisos.
Ejemplo con `threading`:

```python 
from threading import Thread, Semaphore
import threading
# Crear un semáforo con un límite de 3 permisos
semaphore = Semaphore(3)

def access_resource():
    with semaphore:
        print(f"{threading.current_thread().name} accediendo al recurso")
        # Hacer algo con el recurso
        
threads = []
for _ in range(5):
    t = Thread(target=access_resource)
    t.start()
    threads.append(t)

for thread in threads:
    thread.join()
```
En este ejemplo, se crea un semáforo con un límite de 3 permisos. Cinco hilos intentan acceder al recurso protegido por el semáforo. Solo tres hilos pueden acceder simultáneamente, ya que el semáforo solo tiene tres permisos disponibles. Los demás hilos esperan hasta que se libere un permiso.
