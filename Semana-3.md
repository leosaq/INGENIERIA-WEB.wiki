En esta práctica se dejó listo un **servidor local** utilizando **XAMPP**, un paquete que reúne en una sola instalación lo básico para desarrollar sitios dinámicos:

- **Apache** (servidor web)  
- **MariaDB/MySQL** (base de datos)  
- **PHP** (lenguaje del lado del servidor)  
- **phpMyAdmin** (administración visual de bases)

### Instalación paso a paso

1. Descargar la versión actual de XAMPP para Windows (64 bits) desde **[Apache Friends](https://www.apachefriends.org/download.html)**.  
2. Completar la descarga a través de **SourceForge**, donde se aloja el instalador oficial.  
3. Ejecutar el asistente y marcar los componentes necesarios: Apache, MySQL/MariaDB, PHP y phpMyAdmin.  
4. Al finalizar, comprobar el panel en **`http://localhost/dashboard`** para verificar que los servicios estén activos.

Con esto, el entorno quedó operativo para iniciar el desarrollo.

---
## Instalación y configuración inicial de WordPress

1. **Descarga y ubicación de archivos**  
   Descargar WordPress desde la página oficial y colocar la carpeta en el directorio `htdocs` de XAMPP.

2. **Inicio del instalador**  
   Acceder desde el navegador a [http://localhost/ingWeb/tia](http://localhost/ingWeb/megasantiago) para iniciar el asistente de instalación.

3. **Datos de configuración**  
   - **Nombre del sitio:** “Almacenes Tía”  
   - **Usuario administrador:** anthonyJoel  
   - **Contraseña:** una clave robusta  
   - **Correo electrónico:** ajromero12@utpl.edu.ec  

   Una vez enlazado con la base `basePrueba`, el sistema creó automáticamente las tablas (`wp_users`, `wp_posts`, `wp_options`, etc.) y notificó la instalación exitosa.
![Imagen de WhatsApp 2025-10-22 a las 11 07 54_83b6d25c](https://github.com/user-attachments/assets/8f8abd7b-1fe5-425f-a90e-ce0f4d397120)



---

## Acceso al escritorio (wp-admin)

Con la instalación completada, se ingresó al panel administrativo **wp-admin**, desde donde se puede:  
- Publicar entradas y páginas.  
- Administrar usuarios.  
- Instalar y configurar plugins.  
- Cambiar el tema y personalizar el diseño.  

![Imagen de WhatsApp 2025-10-22 a las 11 10 04_54dbde04](https://github.com/user-attachments/assets/c0531265-716c-4e41-8bd1-81b5ef63ad91)
---

## Verificación del sitio público

Al abrir [http://localhost/ingWeb/tia/](http://localhost/ingWeb/tia/) se mostró la página inicial con el mensaje **“¡Hola, mundo!”**, confirmando la correcta integración entre servidor, base de datos y WordPress.

---
# Personalización y extensiones en WordPress

## Selección de temas y ajustes de apariencia

Para modificar la identidad visual del sitio se revisaron varios temas desde **Apariencia → Temas**.  
Se activó **Twenty Twenty-Four** y también se probaron **Twenty Twenty-Five** y **Twenty Twenty-Three**, comparando sus estilos y estructuras.

---

## Creación de contenido y páginas

Se creó una página titulada **“Misión y Visión”**, añadiendo texto e imagen institucional mediante el editor de bloques.  
Al revisar el menú principal se confirmó que la nueva página se integró correctamente a la navegación del sitio.

---

## Instalación de plugins para construcción visual

Con el objetivo de ampliar funciones se añadieron complementos de **SiteOrigin**:  
- **Page Builder by SiteOrigin:** para construir páginas mediante arrastrar y soltar.  
- **SiteOrigin Widgets Bundle:** con botones, iconos y otros elementos visuales.  
- **SiteOrigin CSS:** para personalizar estilos con hojas de estilo.  

Gracias a estos plugins se diseñó una **página de inicio personalizada** con encabezados, iconos y bloques de texto.

---

## Prueba de una tienda en línea (WooCommerce)

Se instaló el plugin **WooCommerce** para habilitar funciones de comercio electrónico.  
Con él se añadieron productos de prueba con precios y descuentos, comprobando:  
- Listado de artículos en la sección **Tienda**.  
- Visualización de detalle y agregado al carrito.  
- Flujo básico de compra dentro del entorno local.  

Este ejercicio demostró cómo WordPress puede pasar de un blog a una **plataforma de ventas online** con muy poca configuración.

---

## Conclusiones

- **XAMPP** permite desplegar un servidor local completo en pocos pasos.  
- **WordPress** se integra fácilmente con MySQL y ofrece un panel listo para gestionar contenido.  
- Los **temas** modifican rápidamente la apariencia del sitio.  
- Los **plugins** añaden funciones sin necesidad de programar.  
- Con **WooCommerce**, el mismo sitio puede convertirse en una tienda virtual funcional para pruebas en ambiente local.
