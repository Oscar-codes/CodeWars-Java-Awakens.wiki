Los conceptos básicos de Java son fundamentales para entender y desarrollar aplicaciones en este lenguaje de programación. A continuación, se explican algunos de los elementos esenciales:

###  1. Code Style (Estilo de Codificación):
* Convenciones de Nombres: En Java, se siguen convenciones para nombrar clases, variables y métodos. Por ejemplo, las clases se nombran usando CamelCase (PrimeraLetraEnMayúscula) y las variables y métodos se nombran en lowerCamelCase (primeraLetraMinúscula).
* Indentación: Java utiliza indentación para organizar el código en bloques, lo que facilita la lectura y comprensión.
* Comentarios: Se deben usar comentarios (// para una línea y /* */ para múltiples líneas) para explicar el código, especialmente en partes complejas o poco intuitivas.

## Explicación del Code Style:
# Nombres de Clases y Métodos:
* Los nombres de las clases (Alien y Main) usan el formato PascalCase.
* Los nombres de los métodos (getName, getAge, getPlanet, y displayInfo) usan el formato camelCase.
# Comentarios:
* Los comentarios explicativos se utilizan para describir el propósito de las secciones de código, tales como atributos, constructor, métodos getter y métodos funcionales.
# Indentación y Espaciado:
* La indentación se realiza con cuatro espacios por nivel.
* Los bloques de código están claramente delimitados con llaves en líneas separadas.
# Declaración de Variables:
* Las variables de instancia (name, age, planet) están declaradas al principio de la clase.
* Los métodos getter y displayInfo están ordenados y agrupados de manera lógica.
# Organización del Código:
* El código está organizado en dos archivos: Alien.java para la definición de la clase Alien y Main.java para la ejecución del programa.
* Cada archivo tiene un propósito claro y está bien estructurado para una fácil comprensión.

**Este ejemplo sigue las mejores prácticas de estilo para Java, haciendo el código más legible y mantenible.**
`// Alien.java
public class Alien {
    // Atributos de la clase
    private String name;
    private int age;
    private String planet;

    // Constructor de la clase
    public Alien(String name, int age, String planet) {
        this.name = name;
        this.age = age;
        this.planet = planet;
    }

    // Métodos getter
    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }

    public String getPlanet() {
        return planet;
    }

    // Método para mostrar información del alienígena
    public void displayInfo() {
        System.out.println("Alien Name: " + name);
        System.out.println("Alien Age: " + age);
        System.out.println("Home Planet: " + planet);
    }
}
// Main.java
public class Main {
    public static void main(String[] args) {
        // Crear una instancia de Alien
        Alien alien = new Alien("Zorg", 120, "Zeta Reticuli");

        // Mostrar información del alienígena
        alien.displayInfo();
    }
}
`

## 2. Sintaxis Básica:
* Clases y Métodos: En Java, todo el código se organiza dentro de clases. Una clase es como un plano para crear objetos. Los métodos son funciones que se definen dentro de las clases y describen el comportamiento de los objetos.
* Sintaxis: Java es sensible a mayúsculas y minúsculas. Cada línea de código en Java debe terminar con un punto y coma (;).
![image](https://github.com/user-attachments/assets/ea946921-eb7c-4a82-a02a-30c65fc6a236)

**Recurso Detallado: **[Link](https://codegym.cc/es/groups/posts/es.484.sintaxis-de-java-una-breve-introduccion-al-lenguaje-de-programacion)

## 3. Tipos de Datos Primitivos:
1. Enteros: int, byte, short, long.
1. Decimales: float, double.
1. Caracteres: char para representar un solo carácter.
1. Booleanos: boolean que puede ser true o false.

## 4. Variables:
Declaración y Asignación: Una variable es un espacio en la memoria para almacenar datos. Se declara especificando el tipo de dato seguido por el nombre de la variable, y opcionalmente se le asigna un valor inicial.
`int edad = 25;
`

