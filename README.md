# Analisis del repocitorio

my-reactive-farm/
├── .env <br>
├── .gitignore<br>
├── README.md<br>
├── eslint.config.js<br>
├── folder-structure.txt<br>
├── index.html<br>
├── package.json<br>
├── package-lock.json<br>
├── vite.config.js<br>
└── src/<br>

-Raiz del proyecto 
    -'.env' : el archivo se usa para almacenar variables, como URLs de API.

    -'package.json' : contiene información del proyecto, como nombre, versión y, lo más importante, las dependencias y scripts necesarios para ejecutar.

     'package-lock.json': asegura que todas las dependencias se instalen con exactamente las mismas versiones, evitando errores de compatibilidad

     -'vite.config.js': Este archivo configura Vite, que es el bundler y servidor de desarrollo del proyecto.

     -'eslint': Esto ayuda a mantener el código limpio y consistente, especialmente cuando varias personas trabajan en el mismo proyecto.

     -'folder': Indica que el proyecto está pensado para crecer de forma organizada, incluso si todavía no se han creado todos los elementos.

-Carpeta src/
    -Es donde se coloca todo el código fuente de la aplicación React, incluyendo componentes, vistas, hooks, servicios de API y estilos.

    -'componets/': en la carpeta se encuentrar los componentes del proyecto ya sean reutilizables o no

    -'hooks/': en la carpeta podemos encontrar una archivo `useFetchAnimal` el cual esta vacio

    -'pages/': en la carpeta se encuentra un archivo singular `farm.jxs` en cual es la paina priencipal del proyecto 

    -'services/': en la carpeta se encuebtre el archivo `animalApi.js` se encargan de toda seccion que se llama APi

    -'App.css','App.jsx','index.css','main.jsx':son los encargados de inocar y funcionar 

    -'index.html' : se usa para cargar la Single Page Aplication

 2-El manejo del estado (`useState`).
    -su funcio principal es para manejos de estado de los filtros para cuando sea cargado por primera vez 

 3.Los efectos (useEffect)

    useEffect sirve para que nuestra app haga cosas que no dependen directamente de la UI, como pedir datos a una API, trabajar con el navegador o actualizar información desde afuera. Gracias a este hook la página puede cargar animales al inicio o reaccionar a cambios que ocurren fuera del componente.

4 Consumo de API con Axios y MockAPI

    La aplicación usa MockAPI para guardar y traer los datos de los animales. Para conectarnos a esa API utilizamos Axios, el cual está en el archivo animalsApi.js. Desde ahí hacemos peticiones como GET, POST, PUT y DELETE sin tener que repetir código dentro de los componentes.

5 Manejo de formularios y validaciones

    El formulario está dentro del componente AnimalForm.jsx. Ahí cada campo está controlado con useState, así el programa revisa que el usuario escriba datos correctos y evita que se envíe algo vacío o con errores. Además, cuando el envío es correcto, se limpia el formulario y la API guarda el nuevo animal.

6-  Uso de TailwindCSS

    Para estilos, la app utiliza TailwindCSS, el cual está importado en index.css. Con Tailwind podemos usar clases rápidas para colores, tamaños, tipografías y también activar el modo oscuro sin tener que crear archivos CSS largos. Esto hace que el diseño sea más fácil de mantener.

# 2. Cuestionario de React
1- ¿Cuál es la diferencia entre un componente presentacional y un componente de página en React? Da ejemplos usando archivos del proyecto.

    Un componente presentacional solo muestra información, no maneja lógica complicada, y recibe datos mediante props.
    Un componente de página sí maneja estados, peticiones y toda la lógica grande.
    En este proyecto, AnimalCard, Alert, AnimalList solo muestran datos; Farm.jsx sí maneja toda la lógica, por eso es una página.

2- ¿Para qué se utiliza useState en el proyecto? Menciona dos estados distintos y su función.

    Se usa para guardar valores que cambian, como los filtros, los inputs del formulario, los mensajes de error, o cuando la app está cargando información. Así la interfaz se actualiza automáticamente cuando el usuario interactúa.

3- ¿Cómo se usa useEffect para cargar datos desde MockAPI al inicio? Explica el flujo.  

    Primero creamos los estados.
    Luego usamos useEffect cuando el componente se renderiza.
    Dentro creamos una función que pide los animales a la API.
    Esa función se ejecuta una sola vez al inicio de la página.

4-¿Cómo maneja el proyecto los estados de loading, error y lista vacía? ¿Qué se muestra al usuario en cada caso?

    Loading: muestra Loader.jsx mientras se cargan los animales.

    Error: muestra Alert.jsx con el error si algo falla.

    Lista vacía: si no hay animales, la lista muestra un mensaje avisando que no hay datos.

5- ¿Qué significa que un formulario sea controlado en React? Relaciónalo con el formulario del proyecto.

    Significa que todos los inputs usan useState para guardar lo que el usuario escribe. React controla los valores y no el DOM directamente. Esto permite validar y actualizar el formulario fácilmente.

6- ¿Por qué es buena práctica separar la lógica de datos en archivos como animalsApi.js en vez de hacer peticiones dentro de los componentes?

    Mantiene los componentes más limpios.
    Permite reutilizar la misma función en varias partes.
    Si hay un cambio en la API, solo se modifica un archivo.
    Ayuda a entender mejor el proyecto.

7- ¿Qué hace que AnimalCard sea un componente reutilizable? ¿Cómo se podría usar una tarjeta similar en otro contexto?

    Se puede usar para mostrar cualquier información que tenga un título, texto o datos parecidos. Solo necesita recibir información por props. Podría servir para mostrar productos, perfiles, cursos, etc.

8- ¿Qué elementos del proyecto contribuyen a la accesibilidad? Menciona tres y explica su importancia.

    Modo oscuro para los ojos.
    Alertas claras que informan errores.
    Lista ordenada con tarjetas fáciles de leer.
    Etiquetas que ayudan a lectores de pantalla.

9- Antes de agregar una funcionalidad nueva, ¿qué pasos debes pensar según la filosofía de React? (ej.: qué datos, qué estado, dónde vive la lógica)

    Qué estado necesitamos y cómo va a cambiar. 
    Si se debe crear un nuevo componente o modificar uno.
    Separar la lógica de la parte visual.

10- ¿Qué conceptos de React aprendidos en este proyecto podrías reutilizar en otro tipo de aplicación? Da al menos cuatro ejemplos.

    useState para manejar cambios de datos.
    Componentes reutilizables para no repetir código.
    useEffect para trabajar con APIs.
    Estructura del proyecto para organizar carpetas.

# actividad 1: modificar y explicar un estado.
    - al momento de modificar el 'loading' la cuales la encargada de mostrar la pantalla de carga, ya que al inicio tenia 'true'.

# actividad 2: agregar un filtro nuevo.
    - se agrego uun nuevo filtro que se basa en al edad minima 'minage' lo cuial usamos 'useState'.

    tambine se agrego un control ''<input type="number"/>'' y ajustamos la logica del 'useMemo()'

# actividad 3: Mejorar el formulario.
    -
    


    

