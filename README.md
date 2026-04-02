# DIAGNOSTICO
## 1-¿A qué nos referimos cuando hablamos de APP?
 Son programas diseñados para ejecutarse en dispositivos específicos, en este caso móviles, y cumplir funciones concretas para el usuario – desde herramientas de productividad hasta juegos o servicios de entretenimiento.

## 2-¿Qué es el Frontend y qué es el Backend? De una definición con sus palabras y explique cómo se comunican habitualmente.
Frontend: Es la parte visible de la aplicación, la que interactúa directamente con el usuario. Incluye la interfaz gráfica, botones, pantallas y cómo el usuario navega por la APP.
Backend: Es la parte "oculta", que se encarga de procesar datos, gestionar bases de datos, realizar cálculos y dar soporte a las operaciones que el usuario no ve.
Se comunican habitualmente a través de peticiones y respuestas: el Frontend envía una solicitud de información (por ejemplo, pedir una lista de usuarios) al Backend, y este le devuelve los datos procesados para que el Frontend los muestre al usuario.

## 3-¿Qué es una API REST? ¿Cuál es su función principal cuando desarrollamos una aplicación para dispositivos móviles?
Una API REST es un conjunto de reglas y protocolos que permite que diferentes sistemas se comuniquen entre sí de forma estandarizada. La palabra REST se refiere a un estilo de arquitectura que usa métodos como GET (para obtener datos) o POST (para enviar datos).
Su función principal en apps móviles es permitir que la aplicación se conecte a servicios externos o a un servidor backend, intercambiando datos de manera organizada y eficiente – por ejemplo, para cargar información de un perfil de usuario o enviar datos de una compra.

## 4-¿Qué es el formato JSON? Escribe un ejemplo simple de cómo se vería un objeto "Alumno" con nombre, apellido y una lista de 3 notas en este formato.
JSON es un formato ligero para intercambiar datos, fácil de leer tanto para humanos como para máquinas. Se basa en pares clave-valor.
 
Ejemplo:
 
json
  
{
  "nombre": "Juan",
  "apellido": "Pérez",
  "notas": [8, 9, 7]
}

## 5-¿Qué es una librería (o biblioteca) y qué es un Framework? ¿Son lo mismo? Justifique su respuesta.
Librería: Es un conjunto de código preescrito que podemos usar en nuestro proyecto para realizar tareas específicas (por ejemplo, una librería para manejar fechas). Nosotros decidimos cuándo y cómo usarla.
Framework: Es una estructura completa que define el flujo general del proyecto. Nos proporciona reglas y herramientas para construir la aplicación, y nosotros trabajamos dentro de esa estructura (ejemplo: Flutter para apps móviles).
No son lo mismo: la librería es una herramienta que llamamos cuando la necesitamos, mientras que el Framework dicta cómo organizar y desarrollar el proyecto en su totalidad.

## 6-¿Qué es un sistema de control de versiones y para qué sirve? Explique qué sucede si dos desarrolladores modifican la misma línea de código en el mismo archivo y cómo se resuelve.
Es una herramienta que registra los cambios realizados en los archivos de un proyecto a lo largo del tiempo. Sirve para seguir el historial de modificaciones, recuperar versiones antiguas y permitir que varios desarrolladores trabajen en el mismo proyecto al mismo tiempo.
Si dos desarrolladores modifican la misma línea de código, el sistema detecta un "conflicto". Para resolverlo, se debe revisar ambas versiones, decidir cuál es la correcta o combinar los cambios de forma manual, y luego guardar la versión ajustada en el sistema.

## 7-¿Qué es la Programación Orientada a Objetos (POO)? Defina brevemente los conceptos de Clase, Objeto y Herencia.
La POO es un paradigma de programación que organiza el código en torno a "objetos" que representan elementos del mundo real o abstractos, combinando datos y comportamientos.
  Clase: Es el modelo o plantilla que define las características (atributos) y acciones (métodos) que tendrán los objetos.
 Objeto: Es una instancia de una clase – es decir, un elemento concreto creado a partir de la plantilla.
 Herencia: Es una característica que permite crear nuevas clases (hijas) a partir de clases existentes (padres), heredando sus atributos y métodos, y agregando o modificando funcionalidades según sea necesario.

 ## 8-¿Cuál es el propósito de los modificadores de acceso public y private en el contexto de la programación orientada a objetos?
 public: Los atributos o métodos marcados como public son accesibles desde cualquier parte del código, incluso fuera de la clase donde están definidos.
 private: Solo son accesibles desde dentro de la propia clase donde están definidos.
Su propósito es controlar el acceso a los elementos de una clase, protegiendo los datos (evitando modificaciones no deseadas) y manteniendo el orden y la seguridad del código.

## 9-Explique las principales diferencias entre los sistemas operativos iOS (iPhone) y Android desde el punto de vista del desarrollo (lenguajes nativos, tiendas de aplicaciones y tipos de dispositivos). Además, mencione si conoce algún otro sistema operativo para móviles que exista o haya existido en el mercado.
 Lenguajes nativos: iOS usa Swift (o Objective-C antiguamente); Android usa Kotlin (o Java antiguamente).
 Tiendas de aplicaciones: iOS tiene la App Store (gestionada exclusivamente por Apple); Android tiene Google Play, además de tiendas alternativas (como Amazon Appstore o tiendas de marcas de dispositivos).
 Tipos de dispositivos: iOS solo corre en dispositivos Apple (iPhone, iPad); Android corre en dispositivos de múltiples marcas (Samsung, Xiaomi, Motorola, etc.), con diferentes tamaños de pantalla y especificaciones.
Otro sistema operativo para móviles fue Windows Phone, que dejó de recibir soporte hace algunos años; actualmente también existe HarmonyOS de Huawei.

## 10-¿Cómo piensa que una aplicación móvil podría facilitar la vida de una persona con discapacidad visual en Las Lajitas?
Podría incluir funciones como reconocimiento de voz para navegar por la interfaz, lectura en voz alta de textos y mensajes, identificadores de objetos o señales de tránsito mediante la cámara, y acceso a información local adaptada – como direcciones de lugares accesibles, horarios de servicios públicos o información de comercios en Las Lajitas, todo en formato audible. También podría integrarse con dispositivos de asistencia como lectores de pantalla para optimizar la experiencia.




