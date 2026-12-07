# ⚡ Actividad de Herencia: Sistema de Hechizos en Java (`Actividad-Herencia-Hechizos`)

Aplicación en Java orientada a objetos inspirada en el universo de Harry Potter para modelar y ejecutar distintos tipos de hechizos mediante **herencia**, **encapsulamiento** y **polimorfismo**, utilizando colecciones (`ArrayList` y `HashMap`) y un recorrido iterativo con ciclo `for` desde `Main`[cite: 1].

## 🪄 Estructura del Proyecto y Jerarquía de Clases

* **Superclase `Hechizo`:** Define los atributos base encapsulados y el comportamiento común de cualquier hechizo.
* **Subclase `HechizoDefensivo`:** Extiende `Hechizo` con atributos y lógica específica para hechizos de protección y defensa[cite: 1].
* **Subclase `HechizoOfensivo`:** Extiende `Hechizo` con atributos y lógica específica para hechizos de ataque o daño[cite: 1].
* **Subclase `HechizoEncantamiento`:** Extiende `Hechizo` con atributos y lógica específica para encantamientos o efectos especiales[cite: 1].
* **Clase `Main`:** Almacena y gestiona los hechizos mediante `ArrayList` y `HashMap`, recorre la colección con un ciclo `for` e invoca polimórficamente `conjurarHechizo`[cite: 1].

### Requerimientos Técnicos Cubiertos

* Atributos privados y encapsulados con acceso controlado mediante *getters*/*setters* y constructores[cite: 1].
* Siete tipos de datos intercalados a lo largo del modelo y la ejecución[cite: 1].
* Uso combinado de `ArrayList` (secuencia ordenada de hechizos) y `HashMap` (búsqueda/asociación por clave)[cite: 1].
* Polimorfismo aplicado al método `conjurarHechizo` según el tipo concreto de hechizo[cite: 1].
* Recorrido con ciclo `for` en `Main` para ejecutar y mostrar los hechizos registrados[cite: 1].

## 📊 Diagrama de Clases UML

```mermaid
classDiagram
    class Hechizo {
        -String nombre
        -int nivelPoder
        -double costoMana
        -boolean requiereVarita
        -char categoria
        -long duracionMs
        -float factorPrecision
        +conjurarHechizo()* String
    }

    class HechizoDefensivo {
        -int resistenciaEscudo
        +conjurarHechizo() String
    }

    class HechizoOfensivo {
        -int poderAtaque
        +conjurarHechizo() String
    }

    class HechizoEncantamiento {
        -String efectoEspecial
        +conjurarHechizo() String
    }

    class Main {
        -ArrayList~Hechizo~ libroHechizos
        -HashMap~String, Hechizo~ indiceHechizos
        +main(String[] args) void
    }

    Hechizo <|-- HechizoDefensivo
    Hechizo <|-- HechizoOfensivo
    Hechizo <|-- HechizoEncantamiento
    Main --> Hechizo : gestiona y conjura
```

*(Ajusta los nombres exactos de atributos y métodos en el diagrama si en tu código les pusiste nombres distintos).*

## ▶️ Cómo Ejecutar el Proyecto

### Desde IntelliJ IDEA

1. Abre el proyecto **`Actividad-Herencia-Hechizos`**.
2. Revisa que `Hechizo`, `HechizoDefensivo`, `HechizoOfensivo`, `HechizoEncantamiento` y `Main` estén compilables dentro de `src/`.
3. Abre `Main.java` y haz clic en **Run** (o presiona `Shift + F10`).

### Desde la consola / terminal

Desde la carpeta raíz del proyecto:

```bash
javac -d out src/*.java
java -cp out Main
```

## 📋 Resultados Esperados al Ejecutar

* Se inicializan y registran instancias de `HechizoDefensivo`, `HechizoOfensivo` y `HechizoEncantamiento` en las colecciones (`ArrayList` y `HashMap`)[cite: 1].
* El ciclo `for` en `Main` recorre los hechizos y ejecuta `conjurarHechizo` de forma polimórfica, mostrando la salida específica de cada subclase junto con sus datos encapsulados[cite: 1].
* Al finalizar la ejecución, el programa termina sin errores ni excepciones no controladas.
