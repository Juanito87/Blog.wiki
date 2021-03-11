# Hugo

Con este software podemos crear sitios estáticos, que luego podemos publicar a cloudflare o github pages.
Para poder realizar las gestiones en principio hay que definir:

- El tema a utilizar
- Las configuraciones a habilitar
- Las personalizaciones adicionales a las del tema

Para poder trabajar en dichos elementos deberemos:

1. Configurar Hugo a través de config.toml en la raíz del repo
2. Agregar los cambios del layout que querramos persistir en las carpetas de la web y no del tema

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

## SEO
Para configurar los componentes de SEO del sitio tenemos varios componentes.
Definir las taxonomias de maenera explicita, permite definir cuales deben usarse y cuales no.

```
# Taxonomies // definición de la sección
[taxonomies] 
   # Definición de las taxonomias a utilizar
   tag = "tags"
```


```


