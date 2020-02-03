> Tipos de datos Kotlin: Se manejan como objetos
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
``` kotlin
var a:Int = 5
var b:Long

b= a.toLong()
```
Para realizar operaciones matematicas se utilizan los métodos:
plus(), minus(), times(), div()

Para comparar dos valores a.compareTo(b)

shl (operaciones con desplazamiento de signo a la izquierda)
shr (operaciones con desplazamiento de signo a la derecha)
ushr (operaciones con desplazamiento sin signo a la derecha)
inv (invierte un número bit a bit)
and
or
xor


--------CARACTERES -----------
``` kotlin
var a: Char = 'a'

a = '\t'

a = '\uFF00'
```

--------VARIABLES --------------

Las variables **var** son aquellas que se pueden modificar son mutables.

las variables **val** no se pueden modificar, son inmmutables. val es como tener una variable final en Java.

--------STRINGS -----------------
Imprime caracter por carácter
``` kotlin
`val str="Hola Mundo"
for (c in str){
    println(c)
}`

val str="Hola Mundo"
print( str[3])
```
--------STRINGS TEMPLATES ------------
``` kotlin
val i = 10

val s = "i = $i"

val s2 ="abc"

val str = "$s2.length is ${s2.length}"

println(i)

println(s)

println(s2)

println(str)
```

Otro Ejemplo: 
``` kotlin
val str="Mundo"

println("Hola ${if(str.length > 3) "Curso Kotlin" else str}")
```

--------ARRAYS -------
``` kotlin
var array: Array<Any>

array = arrayOf(1,2,'a', 4.5, "Hola")
```
No se pueden colocar valores null, al menos que se indique con el operador ?
``` kotlin
var array: Array<Any?>

array = arrayOf(1,2,'a', 4.5, "Hola", null)
```
Kotlin infiere sobre el tipo,
``` kotlin
var array = arrayOf(1,2,'a', 4.5, "Hola", null)
```
---- Métodos para usar en arrays -----------
``` kotlin
var array = arrayOf(1,2,'a', 4.5, "Hola", null)

array.forEach { println(it) }

array.reverse()

array.forEachIndexed{i, valor -> println("Indice: $i y valor: $valor")}
```
Si queremos eliminar los valores nulos que están contenidos en el arreglo
``` kotlin
var array = arrayOf(1,2,'a', 4.5, "Hola", null)

var arrayNotNull=array.filterNotNull()

arrayNotNull.forEach{println(it)}
```
**Una forma diferente de declarar arrays:**
``` kotlin
val arrayZeros = Array(5, {0})

var arrayAscendente = Array(5, {i -> i})

arrayZeros.forEach { println("$it, ") }

println()

arrayAscendente.forEach { println("$it, ") }
```

------ VARIABLES NULL -------------

**Causas de NullPointerException**

* Llamada explicita a throw NullPointerException()
* Uso de operador !!.
* Causado por un código externo de Java.

``` kotlin
Manda error de compilación porque **a** no debe aceptar valores nulos.
var a: String = "abc"
a= null

fun test(){
    var b: String ?= "abc" //el objeto puede contener valores nulos
    b=null
    //val l = if(b != null) b.length else -1
    val l = b?.length ?: -1  //Elvis operator
    println(l)
}
```

Si se quiere obtener un null pointer exception se utiliza el operador !!
``` kotlin
fun test(){
    var b: String ?= "abc" //el objeto puede contener valores nulos
    b=null

    val l = b!!.length

    println(l)
}
```

