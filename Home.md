Las funciones sin nombre, también conocidas como funciones anónimas, son funciones que se definen sin asignarles un nombre específico. Estas funciones se suelen utilizar en contextos donde solo se necesitan una vez o en un ámbito específico. 

Función con nombre

def f(n: Int) = (1 to n).product

Función sin nombre

val productFunc = (n: Int) => (1 to n).product

Función con nombre: 
Más legible, reutilizable y fácil de depurar. Se usa cuando necesitas una lógica que será llamada varias veces y es útil para mejorar la claridad en proyectos grandes.
Función sin nombre:
 Más flexible y adecuada para operaciones rápidas o como parámetro en funciones de orden superior (map, filter). Es útil para tareas puntuales, pero puede reducir la legibilidad y dificultar la depuración.
