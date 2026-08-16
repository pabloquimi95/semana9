# Sistema de Restaurante — restaurante_app

**Estudiante:** Pablo Quimi Pin

**Asignatura:** Programación Orientada a Objetos — Semana 9

## Descripción

Sistema de consola que administra productos y usuarios de un restaurante. Permite
registrar, buscar, actualizar, eliminar y listar productos, así como registrar y
listar usuarios y mostrar las categorías únicas de los productos. El proyecto
aplica las estructuras de datos de Python (list, tuple, dict y set) dentro de una
arquitectura modular de modelos, servicios y punto de entrada.

## Estructura del proyecto

```text  
restaurante_app/  
│  
├── modelos/  
│   ├── __init__.py  
│   ├── producto.py  
│   └── usuario.py  
│  
├── servicios/  
│   ├── __init__.py  
│   └── restaurante.py  
│  
├── main.py  
└── README.md  
```

## Responsabilidad de los componentes

| Componente | Responsabilidad |
|:-----------|:----------------|
| `modelos/producto.py` | Define la clase `Producto` con código, nombre, categoría y precio, incluyendo validaciones. |
| `modelos/usuario.py` | Define la clase `Usuario` con identificación, nombre y correo, incluyendo validaciones. |
| `servicios/restaurante.py` | Define la clase `Restaurante`, administra las colecciones y las operaciones del sistema. |
| `main.py` | Punto de arranque: muestra el menú, solicita datos y utiliza los métodos del servicio. |

## Estructuras de datos utilizadas

| Estructura | Dónde se usa | Para qué |
|:-----------|:-------------|:---------|
| `list` | `servicios/restaurante.py` | Administrar las colecciones dinámicas de productos (`_productos`) y usuarios (`_usuarios`), permitiendo registrar, buscar, actualizar, eliminar y listar. |
| `tuple` | `main.py` | Representar las opciones estables del menú principal (`OPCIONES_MENU`), que no cambian durante la ejecución. |
| `dict` | `main.py` | Relacionar cada opción del menú con la función que debe ejecutarse (clave → valor), evitando cadenas extensas de condicionales. |
| `set` | `servicios/restaurante.py` | Obtener las categorías únicas de los productos (`obtener_categorias_unicas`), sin duplicados. |

## Cómo ejecutar el programa

Desde la carpeta `restaurante_app`, ejecutar:

```bash  
python main.py  
```

## Reflexión

Seleccionar una estructura de datos adecuada es una decisión de diseño importante:
no existe una estructura mejor para todos los casos, sino la más apropiada según
cómo se necesite almacenar, consultar y modificar la información. En este proyecto,
las listas permiten administrar colecciones que cambian durante la ejecución; la
tupla protege información estable como el menú; el diccionario ofrece una relación
directa clave → valor para ejecutar acciones; y el conjunto garantiza valores únicos
en las categorías. Elegir bien la estructura hace que el código sea más claro,
eficiente y exprese mejor la intención del programador.
