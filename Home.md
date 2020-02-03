Tipos de datos Kotlin: Se manejan como objetos
* Double
* Float (f)
* Long (L)
* Int
* Short
* Byte

Kotlin puede diferir el tipo de dato que se declaro, funciona de la misma manera
a excepto de un short, si no se indica, kotlin va a inferir que es un tipo Int

Si no se indica que es un float, kotlin va inferir que es un double
Acepta underscore para separar numeros

val oneMillion = 1_000_000

Para convertir un número int a un long se utilizan funciones  que ya existen en kotlin,
por ejemplo: 

`var a:Int = 5`
`var b:Long`

`b= a.toLong()`
 