# Sistema de Restaurante

## Estudiante

**Nombre:** Sherly Grefa

## Descripción

Este proyecto fue desarrollado en Python utilizando Programación Orientada a Objetos (POO). El sistema permite registrar, listar y buscar productos y clientes mediante un menú interactivo ejecutado desde la consola.

El objetivo es aplicar constructores, decoradores (@property y @setter), el decorador @dataclass y una arquitectura modular organizada por capas.

---

## Estructura del proyecto

```
restaurante_app/
│
├── modelos/
│   ├── __init__.py
│   ├── producto.py
│   └── cliente.py
│
├── servicios/
│   ├── __init__.py
│   └── restaurante.py
│
└── main.py
```

---

## Clase Producto

La clase **Producto** utiliza un constructor tradicional (`__init__`) para crear los objetos del sistema.

Los atributos son:

- Nombre
- Categoría
- Precio
- Disponible

Además, utiliza los decoradores **@property** y **@setter** para controlar el acceso y validar la información ingresada por el usuario.

Las validaciones implementadas son:

- El nombre no puede estar vacío.
- La categoría no puede estar vacía.
- El precio debe ser mayor que cero.

---

## Clase Cliente

La clase **Cliente** fue implementada utilizando el decorador **@dataclass**, lo que permite definir automáticamente el constructor y facilitar la creación de objetos.

Los atributos son:

- ID del cliente
- Nombre
- Correo electrónico

---

## Clase Restaurante

La clase **Restaurante** administra la información del sistema.

Sus funciones principales son:

- Registrar productos.
- Listar productos.
- Buscar productos.
- Registrar clientes.
- Listar clientes.
- Buscar clientes.

---

## Menú interactivo

El sistema presenta un menú en consola con las siguientes opciones:

1. Registrar producto.
2. Listar productos.
3. Buscar producto.
4. Registrar cliente.
5. Listar clientes.
6. Buscar cliente.
7. Salir del sistema.

Los objetos se crean utilizando la información ingresada mediante `input()`.

---

## Tecnologías utilizadas

- Python 3
- Programación Orientada a Objetos
- Visual Studio Code
- GitHub

---

## Reflexión

El desarrollo de este proyecto permitió comprender la importancia de la Programación Orientada a Objetos para organizar mejor el código. También ayudó a entender cómo los datos ingresados por el usuario pueden convertirse en objetos mediante constructores, aplicar validaciones con `@property` y `@setter`, utilizar `@dataclass` para simplificar clases y organizar el proyecto en módulos para facilitar su mantenimiento y reutilización.