# ⚡ Actividad de Herencia: Sistema de Hechizos en Java (`Actividad-Herencia-Hechizos`)

![Gryffindor](https://img.shields.io/badge/Gryffindor-Java%20POO-740001?style=flat-square&labelColor=D3A625)
![Slytherin](https://img.shields.io/badge/Slytherin-Herencia-1A472A?style=flat-square&labelColor=AAAAAA)
![Ravenclaw](https://img.shields.io/badge/Ravenclaw-Polimorfismo-0E1A40?style=flat-square&labelColor=946B2D)
![Hufflepuff](https://img.shields.io/badge/Hufflepuff-Colecciones-ECB939?style=flat-square&labelColor=372E29)

Aplicación en Java orientada a objetos inspirada en el universo de Harry Potter para modelar y ejecutar distintos tipos de hechizos mediante **herencia**, **encapsulamiento** y **polimorfismo**, utilizando colecciones (`ArrayList` y `HashMap`) y un recorrido iterativo con ciclo `for` desde `Main`[cite: 1].

## 🏰 Estructura del Proyecto y Jerarquía de Clases

* **Superclase `Hechizo`:** Define los atributos base encapsulados y el comportamiento común de cualquier hechizo.
* **Subclase `HechizoDefensivo`:** Extiende `Hechizo` con atributos y lógica específica para hechizos de protección y defensa.
* **Subclase `HechizoOfensivo`:** Extiende `Hechizo` con atributos y lógica específica para hechizos de ataque o daño.
* **Subclase `HechizoEncantamiento`:** Extiende `Hechizo` con atributos y lógica específica para encantamientos o efectos especiales.
* **Clase `Main`:** Almacena y gestiona los hechizos mediante `ArrayList` y `HashMap`, recorre la colección con un ciclo `for` e invoca polimórficamente `conjurarHechizo`[cite: 1].

### 🪄 Requerimientos Técnicos Cubiertos

* Atributos privados y encapsulados con acceso controlado mediante *getters*/*setters* y constructores.
* Siete tipos de datos intercalados a lo largo del modelo y la ejecución.
* Uso combinado de `ArrayList` (secuencia ordenada de hechizos) y `HashMap` (búsqueda/asociación por clave).
* Polimorfismo aplicado al método `conjurarHechizo` según el tipo concreto de hechizo.
* Recorrido con ciclo `for` en `Main` para ejecutar y mostrar los hechizos registrados[cite: 1].

## 🛡️ Diagrama de Clases UML (Colores de Hogwarts)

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

    style Hechizo fill:#fff5d6,stroke:#D3A625,stroke-width:2.5px,color:#3d0814
    style HechizoDefensivo fill:#fde2e4,stroke:#740001,stroke-width:2px,color:#4a0404
    style HechizoOfensivo fill:#e2f3e8,stroke:#1A472A,stroke-width:2px,color:#0d2818
    style HechizoEncantamiento fill:#e3eafc,stroke:#0E1A40,stroke-width:2px,color:#0E1A40
    style Main fill:#fef3c7,stroke:#ECB939,stroke-width:2px,color:#372E29
```

*(Cada clase lleva un tono inspirado en Hogwarts: **Hogwarts/Dorado** para `Hechizo`, **Gryffindor** para `HechizoDefensivo`, **Slytherin** para `HechizoOfensivo`, **Ravenclaw** para `HechizoEncantamiento` y **Hufflepuff** para `Main`)*.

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

## 📜 Resultados Esperados al Ejecutar

* Se inicializan y registran instancias de `HechizoDefensivo`, `HechizoOfensivo` y `HechizoEncantamiento` en las colecciones (`ArrayList` y `HashMap`).
* El ciclo `for` en `Main` recorre los hechizos y ejecuta `conjurarHechizo` de forma polimórfica, mostrando la salida específica de cada subclase junto con sus datos encapsulados.
* Al finalizar la ejecución, el programa termina sin errores ni excepciones no controladas[cite: 1].
