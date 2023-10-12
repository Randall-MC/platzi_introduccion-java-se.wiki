# ¿Qué es Java?

Java es un lenguaje de programación Compilado e Interpretado

## Método main

Es el punto de entrada de una aplicación Java. Declara todas las acciones realizadas por tu aplicación. Si el método main no está presente, la aplicación no se ejecutará y mostrará un error.

`In class NoMain: void main(String args[])`

---

### Clase 9: La JShell de Java

#### Ejercicio 1 - Investiga cómo cambiar la versión de Java desde tu consola de comandos o terminal.

En mi caso, en Windows 11, las versiones de OpenJDK se encuentran en `C:\Program Files\Eclipse Adoptium`

![OpenJDK versions folders](https://github.com/Randall-MC/platzi_introduccion-java-se/assets/36461757/a83b5e6f-b16c-4295-9d72-08c89a9392ae)

Para ver las versiones de java en la consola de Windows (cmd) `java -version`

![OpenJDK versions console](https://github.com/Randall-MC/platzi_introduccion-java-se/assets/36461757/107a3b20-dbcb-402b-9f6c-e6a39e666263)

Como ejemplo cambiaremos a la version 1.8 con los siguientes comandos.

~~~
set JAVA_HOME=C:\Program Files\Eclipse Adoptium\jdk-8.0.382.5-hotspot\jre
set PATH=%JAVA_HOME%\bin;%PATH%
~~~

Volvemos a ejecutar el comando `java -version`

![OpenJDK versions folders](https://github.com/Randall-MC/platzi_introduccion-java-se/assets/36461757/2bc2ae7e-e556-4b75-a84d-8eb2f8e163f4)

#### Ejercicio 2 - Abre la JShell

Ejecuta el siguiente comando. Asegurate de tener definida una versión superior a la 8. Imprime en la consola "Hola Mundo".

~~~
jshell
~~~

![jshell](https://github.com/Randall-MC/platzi_introduccion-java-se/assets/36461757/5a092603-dd23-48f0-9cf1-f1ed1fe27a78)

