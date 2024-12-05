```
// Definición de la case class
case class Persona(nombre: String, edad: Int, ciudad: String)

// Lista de objetos Persona
val personas = List(
  Persona("Juan", 25, "Madrid"),
  Persona("Ana", 32, "Barcelona"),
  Persona("Luis", 18, "Valencia"),
  Persona("Maria", 40, "Sevilla"),
  Persona("Carlos", 29, "Bilbao"),
  Persona("Lucia", 35, "Madrid"),
  Persona("Pedro", 22, "Barcelona")
)

// Pregunta 1 (usando map): ¿Cuál es el doble de la edad de cada persona?
val edadesDobles = personas.map(persona => persona.edad * 2)
println("Edades dobles: " + edadesDobles)

// Pregunta 2 (usando map): ¿Cuáles son las ciudades en mayúsculas donde viven?
val ciudadesMayusculas = personas.map(persona => persona.ciudad.toUpperCase)
println("Ciudades en mayúsculas: " + ciudadesMayusculas)

// Pregunta 3 (usando filter): ¿Quiénes tienen más de 30 años?
val mayoresDe30 = personas.filter(persona => persona.edad > 30)
println("Mayores de 30 años: " + mayoresDe30)

// Pregunta 4 (usando filter): ¿Quiénes viven en Madrid?
val vivenEnMadrid = personas.filter(persona => persona.ciudad == "Madrid")
println("Viven en Madrid: " + vivenEnMadrid)

// Pregunta 5 (combinación map y filter): ¿Cuáles son los nombres de las personas mayores de 25 años?
val nombresMayores25 = personas.filter(persona => persona.edad > 25).map(persona => persona.nombre)
println("Nombres de mayores de 25 años: " + nombresMayores25)

// Pregunta 6 (combinación map y filter): ¿Cuáles son las edades incrementadas en 5 años de las personas que viven en Barcelona?
val edadesBarcelona = personas.filter(persona => persona.ciudad == "Barcelona").map(persona => persona.edad + 5)
println("Edades incrementadas en Barcelona: " + edadesBarcelona)