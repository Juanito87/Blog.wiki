# SEO

Esto nos permitirá mejorar la manera en la que el sitio es indexado por los buscadores.
Hay herramientas especificas para cada buscador, pero las configuraciones suelen no variar entre si.
Para tener un buen ranking de seo hay dos objetivos separados:

* El usuario final
* Los robots que hacen el index


# Medidas para el usuario final
## Contenido

Lo importante respecto al contenido es que sea relevante y de calidad para la audiencia a la que uno apunta.
La incorporación de imágenes únicas, contenido desarrollado en profundidad y/o que responde preguntas concretas ayuda a mejorar el ranking.
Lograr que nos linkeen desde otros sitios también va a ayudar a calificar nuestro sitio, por lo que buscar sinergia con otros creadores de contenido ayuda. Incluso si el medio es es distinto (youtube, un podcast, etc.)
Finalmente, es importante que el sitio tenga un buen rendimiento, y que los usuarios que llegan al sitio a través del navegador, se queden la mayor cantidad de tiempo posible.

## Cloudflare

Cloudflare es un servicio de DNS (domain name service) que nos va a permitir gestionar como los usuario acceden a nuestro sitio.
A su vez, ofrece un servicio de CDN (content delivery network), lo que aumenta la velocidad de respuesta de nuestro sitio.
Finalmente nos otorga la posibilidad de poner certificados ssl (propios u otorgados por cloudflare), para poder exponer el sitio a través de https.
La importancia de tener un certificado ssl en el sitio, brindar el contenido a través de https y a través de un CDN; no solo mejora nuestro ranking seo, si no la percepción del usuario final que accede a un sitio seguro y más rápido.
No todos los usuarios le van a prestar atención a esto, pero a menos que el usuario ya conozca el sitio, si el navegador arroja un mensaje de error por la falta de cifrado o un problema de certificado, lo más probable es que el usuario se vaya del sitio.
Se puede sacar una cuenta gratuita para realizar todas las gestiones, y obtener algunas herramientas adicionales sin costo.
También nos permite, en el caso de Hugo, publicar el contenido creado directamente en la web de ellos, con un tier gratuito.
Esto permite que en caso de webs que buscan monetizar, no tener que realizar una inversión antes de poder generar ingresos para sostenerla.
Para más información sobre los servicios y costos de cloudflare, puede hacer click [aquí](https://www.cloudflare.com/).

# Medidas para los robots
## Creación de robots.txt

Este archivo le indica a los motores de búsqueda que partes de tu web pueden indexar y cuales no.
Si el acceso a esa web está protegido por un password, tampoco es indexado.
La ventaja de este enfoque es que te permite definir que partes del sitio pueden encontrarse desde una búsqueda.

*Nota:* esto es relevante, por ejemplo, si estás usando gestores de contenido con paneles de administración como wordpress.
El mover el panel de administración a una url no estándar y poniéndole password a la página; evita que el panel de administración sea indexado y aparezca en búsquedas.

Para que hugo cree este archivo, debemos agregar lo siguiente a nuestro archivo de configuración:

```
enableRobotsTXT = true
```

Algunas limitaciones de esta técnica son:

- No todos los motores de búsqueda la soportan
- Dependiendo del crawler utilizado pueda cambiar la manera de interpretar la sintaxis
- Si otro sitio pone un link al tuyo, por más que figure en robots.txt será indexado

Para mayores detalles de como funciona esto, se debe acceder a la documentación del motor de búsqueda objetivo.
Para leer más información de como google gestiona esto, puede presionar [aquí](https://developers.google.com/search/docs/advanced/robots/intro).

## Creación del sitemap.xml

La creación del sitemap, permite a los crawlers tener mejor entendimiento de la estructura del sitio.
Los mayores beneficios de está técnica, se pueden observar cuando:

- Se crean páginas dinámicas
- La estructura y los links internos del sitio presentan errores
- El sitios es nuevo o tiene pocas referencias desde links externos
- Hay mucho contenido archivado

Es importante que validemos el contenido del sitemap.
Podemos encontrar información relevante del seo de nuestro sitio a través de:

- [google](https://search.google.com/search-console/about)
- [bing](https://www.bing.com/toolbox/webmaster/)
- [duckduckgo](https://webmaster.yandex.com/welcome/)

En el caso de encontrar errores en el sitemap, se debe proceder a la corrección manual de los mismos.
En todos los casos, los sitios nombrados, requieren registrar una cuenta y verificación del dominio.

*Nota:* la ruta para la versión manual del sitemap.xml es layouts/sitemap.xml

## Creación de estructura de datos (seo_schema)

Esta herramienta nos permite darle una estructura al contenido de nuestro sitio.
Dicha estructura permite que google pueda acceder al contenido del mismo y exponerlo a través de las funciones especiales del buscador.
Para esto debemos incorporaren la sección layouts/partials/header.html

```
{{ partial "seo_schema" . }}
```

Luego debemos incluir el archivo que llamamos en la misma carpeta, layouts/partial/seo_schema.html .
El ejemplo sería como el siguiente:

```
<script type="application/ld+json">
{
    "@context" : "http://schema.org",
    "@type" : "BlogPosting",
    "mainEntityOfPage": {
        "@type": "WebPage",
        "@id": "{{ .Site.BaseURL }}"
    },
    "articleSection" : "{{ .Section }}",
    "name" : "{{ .Title }}",
    "headline" : "{{ .Title }}",
    "description" : "{{ if .Description }}{{ .Description }}{{ else }}{{if .IsPage}}{{ .Summary }}{{ end }}{{ end }}",
    "inLanguage" : "es-AR",
    "author" : "{{ range .Site.Author }}{{ . }}{{ end }}",
    "creator" : "{{ range .Site.Author }}{{ . }}{{ end }}",
    "publisher": "{{ range .Site.Author }}{{ . }}{{ end }}",
    "accountablePerson" : "{{ range .Site.Author }}{{ . }}{{ end }}",
    "copyrightHolder" : "{{ range .Site.Author }}{{ . }}{{ end }}",
    "copyrightYear" : "{{ .Date.Format "2021" }}",
    "datePublished": "{{ .Date }}",
    "dateModified" : "{{ .Date }}",
    "url" : "{{ .Permalink }}",
    "wordCount" : "{{ .WordCount }}",
    "keywords" : [ {{ if isset .Params "tags" }}{{ range .Params.tags }}"{{ . }}",{{ end }}{{ end }}"Blog" ]
}
</script>
```