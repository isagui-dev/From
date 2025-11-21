# Analisis del repocitorio

my-reactive-farm/
├── .env
├── .gitignore
├── README.md
├── eslint.config.js
├── folder-structure.txt
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── src/

-Raiz del proyecto 
    -``.env`` : el archivo se usa para almacenar variables, como URLs de API.

    -``package.json`` : contiene información del proyecto, como nombre, versión y, lo más importante, las dependencias y scripts necesarios para ejecutar.

     ``package-lock.json``: asegura que todas las dependencias se instalen con exactamente las mismas versiones, evitando errores de compatibilidad

     -``vite.config.js``: Este archivo configura Vite, que es el bundler y servidor de desarrollo del proyecto.

     -``eslint``: Esto ayuda a mantener el código limpio y consistente, especialmente cuando varias personas trabajan en el mismo proyecto.

     -``folder``: Indica que el proyecto está pensado para crecer de forma organizada, incluso si todavía no se han creado todos los elementos.

-Carpeta src/
    -Es donde se coloca todo el código fuente de la aplicación React, incluyendo componentes, vistas, hooks, servicios de API y estilos.

    -``componets/``: en la carpeta se encuentrar los componentes del proyecto ya sean reutilizables o no

    -``hooks/``: en la carpeta podemos encontrar una archivo `useFetchAnimal` el cual esta vacio

    -``pages/``: en la carpeta se encuentra un archivo singular `farm.jxs` en cual es la paina priencipal del proyecto 

    -``services/``: en la carpeta se encuebtre el archivo `animalApi.js` se encargan de toda seccion que se llama APi

    -``App.css``,``App.jsx``,``index.css``,``main.jsx``:son los encargados de inocar y funcionar 

    -``index.html`` : se usa para cargar la Single Page Aplication

 2-El manejo del estado (`useState`).
    -su funcio principal es para manejos de estado de los filtros para cuando sea cargado por primera vez 

3-Los efectos (`useEffect`).:








# actividad 1: modificar y explicar un estado.
    - al momento de modificar el 'loading' la cuales la encargada de mostrar la pantalla de carga, ya que al inicio tenia 'true'.

    


    

