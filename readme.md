# CRUD de Libros con Django

## Parte 1: Teoría y Conceptos

**1. ¿Qué es un CRUD y cuál es su propósito en el desarrollo de aplicaciones web?**
CRUD es el acrónimo de Create, Read, Update, Delete. Su propósito es definir las cuatro operaciones básicas que un sistema debe realizar sobre una entidad de datos en la base de datos. En desarrollo web, estandariza la interacción del usuario con la persistencia de datos. 
*Ejemplo:* Un sistema de gestión de biblioteca permite *Crear* un registro de un libro nuevo, *Leer* el catálogo, *Actualizar* el estado de un libro prestado y *Eliminar* libros perdidos.

**2. Patrones de Arquitectura y Django**
* **Patrón MVC (Modelo-Vista-Controlador):** Separa la aplicación en tres capas: Modelo (datos y lógica), Vista (interfaz de usuario) y Controlador (enrutamiento e intermediario).
* **Patrón MVT (Modelo-Vista-Template):** Variante donde el *Modelo* maneja los datos, el *Template* es la interfaz (HTML), y la *Vista* es el controlador lógico que une ambos.
* **Diferencias:** En MVT, el framework asume gran parte del enrutamiento del Controlador, dejando la "Vista" estrictamente para el procesamiento lógico y el "Template" para la presentación.
* **¿Cuál usa Django?:** Django utiliza el patrón MVT.

**3. Estructura de un proyecto en Django**
* **Modelos:** Definen la estructura de la base de datos mediante clases de Python (ORM).
* **Vistas:** Contienen la lógica de negocio; procesan el request y devuelven un response.
* **Templates:** Archivos HTML dinámicos para la capa de presentación.
* **URLs:** Enrutador que mapea direcciones web a las funciones de las vistas.
* **Signo `%%`:** En los templates (específicamente `{% %}`), se usa para ejecutar lógica de programación como bucles o condicionales dentro del HTML.

**4. Flujo de datos entre un formulario HTML y la base de datos**
El usuario envía el formulario (POST) -> `urls.py` enruta la petición -> La Vista recibe el request, instancia un formulario de Django y valida los datos -> Si es válido, se invoca al Modelo -> El ORM traduce esto a SQL y lo inserta en la base de datos.

**5. Herramientas y comandos de Django**
* `startapp`: Crea la estructura base de un nuevo módulo/aplicación.
* `makemigrations`: Genera archivos de migración basados en los cambios de los modelos.
* `migrate`: Aplica las migraciones a la base de datos real.
* `runserver`: Levanta el servidor web local de desarrollo.
* `ModelForm`: Clase que autogenera formularios HTML validados a partir de un Modelo.
* `admin`: Panel de administración preconstruido e inyectado dinámicamente.

**6. Funcionamiento del Admin de Django**
Es un CMS integrado. Al registrar un modelo, Django lee sus metadatos y genera automáticamente una interfaz web segura para realizar operaciones CRUD sobre los registros sin programar la UI.

**7. Arquitectura REST y Django Rest Framework**
Django nativo no usa arquitectura REST (renderiza HTML en el servidor). Django Rest Framework (DRF) es una librería que se añade para crear APIs RESTful, permitiendo serializar los datos del ORM a JSON para ser consumidos por clientes externos (React, Angular, Móvil).