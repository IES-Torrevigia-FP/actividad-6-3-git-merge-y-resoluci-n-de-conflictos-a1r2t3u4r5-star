¿Qué es un conflicto de merge y cuándo ocurre?

Un conflicto de merge pasa cuando dos ramas cambian la misma parte de un archivo y Git no sabe cuál elegir. Suele ocurrir cuando varias personas (o ramas) editan las mismas líneas.

Marcadores del conflicto:

<<<<<<< HEAD - lo que está en tu rama actual
======= - separa las dos versiones
>>>>>>> nombre-de-la-rama - lo que viene de la otra rama


Buenas prácticas para evitar conflictos:

Hacer commits pequeños, hacer merge a menudo y comunicarse con el equipo para no trabajar todos en lo mismo.
