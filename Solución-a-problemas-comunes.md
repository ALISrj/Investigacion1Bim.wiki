1. **Data race condition**: Python utiliza bloqueos (locks) y semáforos para proteger
los datos compartidos de accesos concurrentes.

2. **Deadlock**: Python no evita automáticamente los deadlocks, pero proporciona
herramientas como `RLock` (bloqueo recursivo) y `Lock` para ayudar a evitarlos
mediante un uso cuidadoso.

3. **Livelock**: Al igual que con los deadlocks, Python no resuelve automáticamente
los livelocks, pero proporciona primitivas de sincronización que, si se usan
correctamente, pueden ayudar a evitarlos.

4. **Resource starvation**: Python no tiene una solución integrada para evitar la
inanición de recursos, pero se puede mitigar mediante un diseño cuidadoso que
evite bloqueos prolongados y asegure una asignación justa de recursos.

5. **Priority inversion**: Python no aborda específicamente este problema, pero se
puede mitigar mediante el uso adecuado de bloqueos y semáforos, y asegurando
que las tareas de alta prioridad puedan acceder a los recursos que necesitan.
