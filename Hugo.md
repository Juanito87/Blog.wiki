# Hugo

Con este software podemos crear sitios estáticos, que luego podemos publicar a cloudflare o github pages.
Para poder realizar las gestiones en principio hay que definir:

- El tema a utilizar
- Las configuraciones a habilitar
- Las personalizaciones adicionales a las del tema

Para poder trabajar en dichos elementos deberemos:

1. Configurar Hugo a través de config.toml en la raíz del repo
2. Agregar los cambios del layout que queramos persistir en las carpetas de la web y no del tema

Una vez hechas las configuraciones, podemos utilizar la línea de comandos para generar una versión del sitio para visualizar.
Para esto realizaremos:

`hugo server -D`

Esto generará un borrador en memoria del sitio, incluyendo los borradores, y se podrá visualizar en localhost:1313
Otro parámetro útil es --renderToDisk, que nos generará los archivos a la ruta que indiquemos.
Esto nos permite, por ejemplo, sacar una copia del archivo sitemap.xml, y aplicarle las personalizaciones que querramos, en vez de usar el autogenerado.

Para incorporar nuevo contenido se debe ejecutar:

`hugo new post/post.md` 

De está manera se crea la plantilla para el nuevo posteo de acuerdo a la configuración.

## Tema

El tema puede ser creado desde 0 por el usuario, o se pueden implementar  temas hechos por usuarios.
A estos podemos acceder a una galería para definir si los queremos implementar [aquí](https://themes.gohugo.io/)
Una vez definido el tema a utilizar hay que configurarlo.
En el caso de los temas predefinidos hay que seguir las configuraciones indicadas por el tema.
Adicionalmente de las definiciones que tomemos.
El sitios actualmente usa el tema [terminal](https://themes.gohugo.io/hugo-theme-terminal/).
Es importante la correcta indentación del archivo de configuración para que el sitio pueda ser rendereado de manera correcta.

El código necesario para que funcione es el siguiente:

```
theme = "terminal"
paginate = 5

[params]
  # dir name of your main content (default is `content/posts`).
  # the list of set content will show up on your index page (baseurl).
  contentTypeName = "posts"

  # ["orange", "blue", "red", "green", "pink"]
  themeColor = "orange"

  # if you set this to 0, only submenu trigger will be visible
  showMenuItems = 2

  # show selector to switch language
  showLanguageSelector = false

  # set theme to full screen width
  fullWidthTheme = false

  # center theme with default width
  centerTheme = false

  # set a custom favicon (default is a `themeColor` square)
  # favicon = "favicon.ico"

  # set post to show the last updated
  # If you use git, you can set `enableGitInfo` to `true` and then post will automatically get the last updated
  showLastUpdated = false
  # Provide a string as a prefix for the last update date. By default, it looks like this: 2020-xx-xx [Updated: 2020-xx-xx] :: Author
  # updatedDatePrefix = "Updated"

  # set all headings to their default size (depending on browser settings)
  # it's set to `true` by default
  # oneHeadingSize = false

[params.twitter]
  # set Twitter handles for Twitter cards
  # see https://developer.twitter.com/en/docs/tweets/optimize-with-cards/guides/getting-started#card-and-content-attribution
  # do not include @
  creator = ""
  site = ""

[languages]
  [languages.en]
    languageName = "English"
    title = "Terminal"
    subtitle = "A simple, retro theme for Hugo"
    owner = ""
    keywords = ""
    copyright = ""
    menuMore = "Show more"
    readMore = "Read more"
    readOtherPosts = "Read other posts"
    missingContentMessage = "Page not found..."
    missingBackButtonLabel = "Back to home page"

    [languages.en.params.logo]
      logoText = "Terminal"
      logoHomeLink = "/"

    [languages.en.menu]
      [[languages.en.menu.main]]
        identifier = "about"
        name = "About"
        url = "/about"
      [[languages.en.menu.main]]
        identifier = "showcase"
        name = "Showcase"
        url = "/showcase"
```

*Nota:* La parte de lenguajes puede ser modificada, para más detalles, ver en el código.

Para lograr el correcto funcionamiento del sitio es importante validar que el archivo de configuración utilice la indentación correcta.

## SEO
Para configurar los componentes de SEO del sitio tenemos varias consideraciones que realizar.
Definir las taxonomías de manera explicita, permite definir cuales deben usarse y cuales no.

```
# Taxonomies // definición de la sección
[taxonomies] 
   # Definición de las taxonomias a utilizar
   tag = "tags"
```

Si no por defecto se utilizan tags y categories.
También podemos utilizar taxonomías personalizadas que hay que definir en la configuración:

```
series = "series"
```

A la hora de definir taxonomías personalizadas, se debe considerar la forma
llave singular = valor plural
Para más información de taxonomías, la documentación de Hugo la puede encontrar [aquí](https://gohugo.io/content-management/taxonomies/)

En mi caso, utilizo tags para mis posteos.

Para que el archivo sitemap.xml sea formado de manera automática de manera correcta, en el archivo config.toml, se debe modificar las siguientes líneas:

```
baseURL = "https://yoursite.com/"
canonifyURLs = true
disableSitemap = false
[sitemap]
    changefreq = "monthly"
    filename = "sitemap.xml"
    priority = 0.5
```

El protocolo debe ser incluido en la línea y se recomienda utilizar https, ya que esto otorga mejor ranking en SEO.
Canonifyurls se utiliza para transformar las urls relativas en absolutas.

Finalemente, habilitaremos la configuraciónpara habilitar los agentes de parseo de los buscadores con la siguiente línea:

`enableRobotsTXT = true`

Para ver más parámetros para hugo, puede consultar [aquí](https://gohugo.io/getting-started/configuration/#all-configuration-settings)