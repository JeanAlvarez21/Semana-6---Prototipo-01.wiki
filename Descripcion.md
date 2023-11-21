## Descripción: 

### Lenguaje utilizado:
Para el desarrollo de este proyecto he optado por trabajar con Scala, que es un lenguaje de programación versátil y conciso que se ejecuta en la máquina virtual de Java (JVM), además de ser el lenguaje con el que estamos trabajando este ciclo en la materia de programación. 

Y como  sistema de administración de bases de datos relacionales usé MySQL, que es una opción muy usada porque funciona bien y es confiable, ademas de ser el sistema con el que estamos trabajando en la materia de bases de datos.

### Primeros pasos 

Una vez ya creada nuestra base de datos debemos conectar las dependencias necesarias a nuestro proyecto, esto mediante SBT (Scala Build Tool) del siguiente modo:

```scala
libraryDependencies += "mysql" % "mysql-connector-java" % "8.0.23"
```


