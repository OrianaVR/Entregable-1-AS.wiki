# Reglas de Programación — Laravel

## 1. Reglas Generales

- El código debe mantenerse limpio, organizado, legible y consistente.
- Todo el código del proyecto debe estar escrito **100% en inglés**, incluyendo nombres de clases, métodos, variables, atributos, rutas, mensajes y demás elementos del código.
- Se debe aplicar el principio **DRY (Don't Repeat Yourself)**, evitando duplicar lógica innecesariamente.
- No se deben dejar instrucciones de depuración como `echo`, `die()` o `dd()` en código destinado a producción.
- El proyecto debe utilizar **Laravel Pint** para estandarizar automáticamente el formato del código y mantener una estructura consistente basada en estándares como PSR-12.
- Ningun archivo debe tener comentarios, excepto, el archivo correspondiente al modelo para listar los atributos de la clase. 
- Todo el equipo debe utilizar Laravel Pint para mantener un formato de código uniforme.

---

## 2. Reglas para Rutas (Routing)

### Responsabilidad exclusiva

- Toda ruta debe estar asociada a un **controlador**.
- Las rutas deben limitarse únicamente a invocar métodos de controladores.
- Está prohibido incluir en los archivos de rutas:
  - Lógica de negocio.
  - Closures.
  - Validaciones.
  - Procesamiento de datos.
  - Funciones complejas.
- Se debe utilizar el formato **String-based reference** para definir las rutas.

---

## 3. Reglas para Controladores (Controllers)

### Responsabilidad

- Los controladores deben extender de la clase base `Controller` proporcionada por Laravel.
- Los controladores deben comportarse como **"Traffic Hops"**: recibir la petición HTTP, delegar el trabajo correspondiente a otras capas de la aplicación y retornar una respuesta.
- Los controladores no deben contener lógica de negocio compleja.
- Está prohibido importar o invocar un controlador desde otro controlador.
- La lógica reutilizable debe aislarse en clases independientes, como **Service Objects**.

### Validaciones

- Está estrictamente prohibido realizar validaciones directamente dentro de los controladores.
- Todas las validaciones deben implementarse mediante **Form Request Validation**.
- Las reglas de validación no deben duplicarse entre diferentes controladores.

### Tipado

- Todos los parámetros de los métodos deben tener un tipo de dato explícito.
- Todos los métodos deben especificar explícitamente su tipo de retorno.

> > Ejemplo:

> > public function show(string $id): View

### Route Model Binding

* No se debe utilizar Route Model Binding para inyectar directamente un modelo completo en los métodos del controlador.
* Los métodos deben recibir el identificador como un string.

### Paso de datos a las vistas

* Todos los datos enviados desde el controlador a una vista deben estar contenidos en un único arreglo asociativo denominado $viewData.
* No se debe utilizar compact() para enviar datos a las vistas.

> > Ejemplo:

> > $viewData = [];
> > $viewData['title'] = 'Products';
> > $viewData['products'] = $products;

> > return view('product.index', $viewData);

### Separación de responsabilidades

* El controlador no debe definir ni contener elementos pertenecientes a la interfaz o capa visual.
* El controlador únicamente prepara y entrega los datos necesarios para la respuesta.

***

## 4. Reglas para Modelos y Bases de Datos (Eloquent)

### Encapsulamiento

* Los atributos del modelo deben estar declarados como private.
* Está prohibido acceder directamente a los atributos del modelo.
* Se deben utilizar exclusivamente getters y setters.

### Getters y Setters

* Todos los atributos deben disponer de métodos get y set cuando corresponda.
* Los setters deben recibir parámetros correctamente tipados.
* Los getters deben especificar su tipo de retorno.

### Orden de los métodos

Los métodos dentro de un modelo deben agruparse visualmente y respetar estrictamente el siguiente orden:

1. Setters primitivos
Métodos que modifican datos y reciben parámetros simples.
2. Getters primitivos
Métodos que devuelven datos primitivos y no reciben parámetros.
3. Métodos no primitivos / relaciones
Métodos relacionados con otros modelos, objetos complejos o colecciones.

### Eloquent y consultas

* Las interacciones con la base de datos deben realizarse mediante Eloquent o el Query Builder.
* Se deben evitar las sentencias SQL crudas cuando exista una alternativa equivalente mediante Eloquent.
* Las consultas deben utilizar parámetros correctamente vinculados para prevenir SQL Injection.

### Eager Loading
* Se debe utilizar Eager Loading mediante with() cuando se trabajen relaciones que puedan generar el problema N+1.

#### Mass Assignment
* Los modelos deben declarar explícitamente los campos permitidos o protegidos contra asignación masiva mediante $fillable o $guarded.

> > Ejemplo:

> > protected $fillable = [
> >     'name',
> >     'price',
> > ];

### Migraciones

* Toda modificación de la estructura de la base de datos debe realizarse mediante archivos de migrations.
* Las migraciones deben ejecutarse de manera cronológica.
* No se debe modificar manualmente la estructura de la base de datos cuando el cambio pueda realizarse mediante una migration.

***

## 5. Reglas para Vistas (Blade & HTML)

### Blade

* Todas las vistas deben utilizar el motor de plantillas Blade.
* Los archivos de vista deben tener la extensión:
.blade.php
* Está prohibido utilizar etiquetas de PHP puro:
> > <?php ?>
**Se deben utilizar las directivas proporcionadas por Blade:**
> > @if
> > @foreach
> > @while
> > @csrf
> > @extends
> > @section
> > @yield
* Las vistas deben reutilizar la estructura mediante Blade Template Inheritance.
* Toda vista debe extender del layout principal del proyecto, para evitar duplicación de estructuras HTML.

### Seguridad

* Los datos dinámicos deben renderizarse utilizando {{ }}, aprovechando el escape automático de Blade.
* Todos los formularios que utilicen el método POST deben incluir obligatoriamente:
@csrf

### Localización

* Los textos de las vistas no deben estar codificados permanentemente en un único idioma cuando requieran soporte multilingüe.
* Se debe utilizar el sistema de Localization proporcionado por Laravel.

***

## 6. Reglas de Estado y Configuración

### Sesiones

* En las variables de sesión únicamente se deben almacenar:
> > * Tipos de datos primitivos.
> > * Arreglos
* Está prohibido almacenar objetos completos de clases en la sesión.
* El archivo .env se utiliza para la configuración específica del entorno local.
* El archivo .env nunca debe subirse al control de versiones.
* Las credenciales, contraseñas, claves API y demás información sensible deben mantenerse fuera del repositorio.

***

## 7. Inversión de Dependencias y Arquitectura (SOLID & DIP)

* Las clases de alto nivel, como los controladores, no deben depender directamente de implementaciones concretas de bajo nivel.
* Las dependencias deben definirse mediante interfaces.
* La implementación concreta debe vincularse mediante un Service Provider.


