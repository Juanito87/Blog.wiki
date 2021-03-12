# Qué es github?

Github es un repositorio de git remoto.
Esto nos permite tener un respaldo externo del código con el que trabajemos fuera de casa.
Permitiendonos recuperar el trabajo en caso de:

* Perdida
* Robo
* Ataque de malware
* Etc

El repositorio de git a su vez, nos permite llevar el control de los distintos cambios que realizamos en nuestro código.
Adicionalmente contamos con servicios para:

* Automatización (github actions)
* Documentación (wiki)
* Gestión de incidencias (issues)
* Planificación (projects)

Todo estó, orientado al trabajo colaborativo. Por lo que podemos definir si los repositorios son públicos o privados.
Quien puede tomar acciones en nuestro repositorio. Distintos niveles de responsabilidad para los integrantes del equipo.
Y varias cosas más.
Para la gestión del blog nos interesan fundamentalmente 2 cosas:

## Repositorio

Aquí es donde guardaremos y versionaremos toda la información que publicamos con el sitio:

- Imágenes
- Contenido
- Configuración 
- Etc

Hay que considerar que si el repositorio es público, debemos eliminar la información sensible de los archivos de configuración.
Si el repositorio es privado no es estrictamente necesario pero es una buena práctica.
Si vas a utilizar la automatización del deployment a cloudflare, es recomendable migrar la información sensible a github secrets.
Esto sera utilizado en el paso siguiente, cuando interactuemos con github actions.

## Automatización

Para automatizar la publicación del blog cada vez que hago un cambio en el repositorio, utilizaré github action y secrets.
En el caso de github secrets, nos permite almacenar información sensible de manera segura, y llamarla a la hora de ejecutar una acción como si fuera una variables.
Una vez definidos los secretos, nos queda definir el flujo de acciones que se tomaran para realizar la publicación del sitio.
Para eso, utilizaremos el siguiente script:

```
# Nombre del flujo
name: Deploy to cloudflare

# Cuando vamos a realizar las acciones
on:
  # El evento que gatilla el flujo (push de nuevo contenido al repositorio)
  push:
    # Los detalles del evento (solo cuando el push es en la rama main)
    branches: [ main ]

# Las tareas que se vana  realizar en el flujo
jobs:
  # La o las tareas a realizar
  build:
    # El tipo de servicio en el que se van a correr las tareas.
    runs-on: ubuntu-latest

    # Definimos los pasos a realizar para alcanzar nuestro cometido (publiccar el blog)
    steps:
      # Se realiza un checkout del repositorio en $GITHUB_WORKSPACE, para que el job pueda acceder al contenido
      - uses: actions/checkout@v2
        with:
            # Especificaciones de como se debe ejecutar la acción
            submodules: true
            fetch-depth: 1

      # Instalar la última versión de hugo
      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v2
        with:
          hugo-version: 'latest'

      # Construir el sitio estático para poder publicar el contenido
      - name: Build site
        run: hugo

      # Publicarlo a los workers de cloudflare
      - name: Publish to cloudflare
        uses: cloudflare/wrangler-action@1.3.0
        env:
            # Definición de variables de entorno
            # Las definidas ${{ secrets.algo }} son las almacenadas en secrets
            USER: root
            CF_ACCOUNT_ID: ${{ secrets.CF_ACCOUNT_ID }}
            CF_ZONE_ID: ${{ secrets.CF_ZONE_ID }}
        with:
          apiToken: ${{ secrets.CF_API_TOKEN }}
```

Una vez que la ejecución finaliza, podremos accerder a la última versión del sitio en la url que hayamos definido.
En mi caso https://blog.juanito87.com.ar