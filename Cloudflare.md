# Qué es Cloudflare?

Es un proveedor de servicios en la nube, con un foco en mejorar internet facilitando el acceso de los usuarios finales a:

- Redes de entrega de contenido (CDN), que implica sitios más rápidos
- Certificados ssl, que implica sitios más seguros
- Gestión de dominios (DNS) simplificada a través de una GUI
- Etc

La totalidad de los servicios de cloudflare es amplía; también tienen tiers pagos y servicios orientados a empresas.
Pero en líneas generales, si uno esta buscando empezar un negocio, o aprender, cloudflare ofrece la oportunidad de hacerlo.
Para poder gestionar el blog, utilizaremos los servicios mencionados arriba.
Para más información de cloudflare, [aquí](https://www.cloudflare.com/)

## DNS

Lo primero que necesitamos es comprar un dominio para poder publicar el sitio.
Donde comprar el dominio va a depender de varias cosas, pero en mi caso, lo adquirí a través de [nic.ar](https://nic.ar/) (el ente que regular los dominios en argentina).
El costo es barato, y teniendo el dominio podemos hostear el blog o cualquier otro servicio con el que querramos experimentar.
Como hosting utilizo los workers de cloudflare, por lo que solo necesito crear un cname para el blog dentro del dominio y cloudflare se encarga de manera automatizada de resolver el nombre de dominio dentro de su red.


## Certificados ssl

Al estar hosteando el sitio como contenido estático dentro del cdn, utilizamos los certificados que cloudflare otorga dentro de su red. Esta gestión también se hace de manera automatizada.
Si el sitio estuviera hosteado en un servicio externo, tendríamos que generar e instalar el certificado en nuestro servidor para encriptar la comunicación de manera end-to-end.
O podríámos optar por realizar un proceso automatizado con let's encrypt.
A la hora de gestionar certificados, cloudflare por defecto emite certificados para el dominio y los subdominios.
Pero también permite la utilización de certificados entregados por otras entidades; el proceso consiste en subir el archivo dentro de tu cuenta, para que cloudflare lo gestione de manera adecuada.

## Hosting

Para hostear el sitio en cloudflare, utilizaremos una herramienta llamada workers.
Esta nos permite hostear contenido estático y aplicaciones serverless de manera sencilla utilizando wrangler.
Podemos realizar 100.000 request gratis por día, luego nos cobrán por el servicio.
Si bien en el caso de mi blog no es relevante, una de las grandes ventajas de esté tipo de deployment, es que es global.
La otra ventaja de este enfoque es que no hay que saber administrar servidores, porque no hay que saber hacerlo

# Conclusión

Cloudflare entrega un producto de calidad, y acerca la posibilidad de tener un sitios de mejor calidad para todo tipo de usuarios.
La facilidad de uso, y la posibilidad de realizar las cosas por GUI facilita el acceso a usuarios menos técnicos.
Pero con un poco de conocimiento, el proceso es incluso más rápido y con todos los pasos automatizados.