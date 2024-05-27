1. **Data race condition**: Python utiliza bloqueos (locks) y semáforos para proteger
los datos compartidos de accesos concurrentes. [Ejemplo](https://github.com/ALISrj/Investigacion1Bim/blob/main/data_race_condition.py)

2. **Deadlock**: Python no evita automáticamente los deadlocks, pero proporciona herrmientas `Lock` para ayudar a evitarlos
mediante un uso cuidadoso. [Ejemplo](https://github.com/ALISrj/Investigacion1Bim/blob/main/dead_lock.py)

3. **Livelock**: Al igual que con los deadlocks, Python no resuelve automáticamente
los livelocks. [Ejemplo](https://github.com/ALISrj/Investigacion1Bim/blob/main/live_lock.py)

4. **Resource starvation**: Python no tiene una solución integrada para evitar la
inanición de recursos, pero se puede mitigar mediante un diseño cuidadoso que
evite bloqueos prolongados y asegure una asignación justa de recursos. [Ejemplo](https://github.com/ALISrj/Investigacion1Bim/blob/main/resource_starvation.py)

5. **Priority inversion**: Python no aborda específicamente este problema, pero se
puede mitigar mediante el uso adecuado de bloqueos y semáforos, y asegurando
que las tareas de alta prioridad puedan acceder a los recursos que necesitan. [Ejemplo](https://github.com/ALISrj/Investigacion1Bim/blob/main/priority_inversion.py)

Referencias

Claude, la Inteligencia Artificial creada por Anthropic. Ejemplos de prioridad de inversión en hilos de Python y soluciones [Conversación través de chat].

Claude, la Inteligencia Artificial creada por Anthropic. Conversación con Claude sobre problemas de concurrencia en Python [Conversación través de chat].

Claude, la Inteligencia Artificial creada por Anthropic. Ejemplo de resource starvation en Python con hilos [Conversación través de chat].

