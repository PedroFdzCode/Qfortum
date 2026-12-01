# SEO · Tareas que dependen de ti

Rama: `seo/auditoria-mejoras`. Origen: auditoría de 2026-11-22 (informe en `Code/qfortum.es-audit/`).

Todo lo que se podía hacer solo con el código ya está hecho (ver "Qué incluye la rama" al final).
Lo de esta lista necesita datos, accesos o decisiones tuyas.

## 1. Publicar y que los cambios se vean (hazlo primero)

- [ ] **Subir los archivos al bucket S3 `www.qfortum.es`**, incluidos los nuevos: `robots.txt`, `404.html`, `assets/*.webp`, `assets/favicon.png`, `assets/logo-pequeno.png` y `assets/og-image.jpg`. Los PNG/JPG antiguos ya no se usan.
- [ ] **Invalidar la caché de CloudFront** (ruta `/*`). La caché es de 1 año (`s-maxage=31536000`), así que sin invalidar no verás nada. La distribución `d1yfcrwhykyw2m.cloudfront.net` **no está en la cuenta AWS `442426886107`**: hay que localizar la cuenta dueña (ver más abajo).
- [ ] **Página 404 real:** en esa distribución, añadir una *Custom error response* para 403 y 404 → `/404.html` con código de respuesta **404**. Ahora, una URL inexistente devuelve un 301 y luego el HTML de la home con 404.
- [ ] **Enviar el sitemap de nuevo** en Search Console y pedir indexación de la home y de las 5 páginas de servicio.
- [ ] **Comprobar la previsualización al compartir** (por ejemplo con el depurador de Facebook o LinkedIn) una vez publicado.

## 2. Datos que solo tú tienes (no los he inventado)

- [ ] **Teléfono y dirección postal** para añadir al pie, a la sección de contacto y al JSON-LD (`telephone`, `streetAddress`, `postalCode`). Ahora el JSON-LD solo lleva "Almería, Andalucía, ES" y el correo `info@qfortum.es`. Mejora mucho el SEO local.
- [ ] **Casos de éxito** con nombre del cliente, el reto y el resultado (ya hay logos de 12 clientes). Hace falta autorización de cada cliente.
- [ ] **Testimonios** y, si existen, **reseñas de Google**.
- [ ] **Certificaciones, acreditaciones o asociaciones** a las que pertenezca Qualitas Fortum (logos y enlaces).
- [ ] **Quién está detrás:** nombres, cargos, formación y años de experiencia del equipo (página "Nosotros" o sección). Es lo que más pesa en E-E-A-T.
- [ ] **Confirmar las cifras** "+200 proyectos" y "+12 años" (se mantienen tal cual en la home).
- [ ] **Ciudades y provincias** donde trabajáis, para crear páginas por zona (p. ej. "Consultoría ISO 9001 en Almería / Granada / Murcia").
- [ ] **Plazos y precios orientativos** por servicio, si queréis publicarlos. He puesto una respuesta genérica en la FAQ de calidad ("depende del tamaño…").

## 3. Contenido que conviene escribir con vuestro criterio

- [ ] **Revisar el borrador de contenido añadido el 2026-11-30.** Cada página de servicio tiene ahora "Cómo se desarrolla un proyecto" y "Errores habituales", redactados de forma genérica a partir de la propia norma, sin plazos, cifras ni clientes. Hay que revisar que el tono y los datos normativos (artículos del RGPD, clases EXC, etc.) son los que queréis, y completar con vuestra experiencia real.
- [ ] **Ampliar cada página de servicio a ~900–1.500 palabras.** Calidad y medio ambiente ya superan las 1.000; riesgos laborales, protección de datos y alimentaria rondan las 750. He añadido FAQ (4 preguntas por página, con respuestas genéricas y comprobables sobre las normas), pero falta la parte propia: cómo trabajáis paso a paso, cuánto dura un proyecto típico, qué se entrega y errores habituales de los clientes.
- [ ] **Blog o recursos:** coste de certificarse en ISO 9001, plazos, subvenciones disponibles, diferencias entre normas, cómo preparar una auditoría de certificación.
- [ ] **Páginas por servicio y zona**, sin repetir el mismo texto en todas.
- [ ] **Imágenes reales:** el hero y las fotos de sectores parecen de banco de imágenes o generadas. Fotos reales del equipo y de proyectos refuerzan la confianza. Si las cambias, mantén el tamaño (hero 1200×760, sectores 800×380) y el formato WebP.
- [ ] **Revisar los textos de `legal.html`** con asesoría legal (ya figuraba en el README). Además, la política de cookies enlaza a la de privacidad.

## 4. Cuentas y herramientas

- [ ] **Localizar la cuenta de AWS de la distribución antigua.** Mientras no esté en `442426886107`, no se puede invalidar la caché ni configurar el 404 desde aquí. Si quieres traerla a esta cuenta, habría que crear una distribución nueva con los dominios que ahora tiene la antigua, que primero hay que liberar.
- [ ] **Quitar la política `qfortum-apex-fix`** de `TFG-Admin` en IAM, si no lo has hecho ya.
- [ ] **Instalar analítica** (GA4 o Plausible) y medir el envío del formulario como conversión. Si usas GA4, hay que añadir consentimiento de cookies antes (hoy el aviso solo menciona las cookies en `legal.html`).
- [ ] **Google Business Profile:** crear o reclamar la ficha, con categoría "Consultor" o "Consultoría de empresas", zona de servicio, horario, teléfono y reseñas.
- [ ] **Enlaces externos:** asociaciones empresariales, cámaras de comercio, directorios del sector, entidades certificadoras y clientes que enlacen a la web.
- [ ] **Medir:** pasar PageSpeed Insights (móvil) antes y después de publicar. La nota de rendimiento de la auditoría era una estimación.

## 5. Decisiones pendientes

- [x] **`/legal.html`:** hecho (2026-11-30). Lleva `noindex, follow`. Tras publicar, Google la irá sacando del índice.
- [x] **Formulario de contacto:** hecho (2026-11-30). El destinatario es `info@qfortum.es` (coincide con el README) y se ha borrado la línea con el Gmail personal, que estaba visible en producción. **Falta:** en el primer envío desde el dominio publicado, FormSubmit mandará un correo de activación a `info@qfortum.es`; hay que pulsar el enlace una vez.
- [ ] **README:** actualizar el apartado "Pendiente" cuando completes lo anterior.

---

## Qué incluye la rama (hecho)

- **Imágenes:** de ~21 MB a ~0,5 MB en total (WebP redimensionado). `loading="lazy"`, `width`/`height` y `fetchpriority` en el hero. Alt añadido a la imagen principal. Quitada la referencia a `yasu.png`, que daba 404.
- **Títulos y descripciones únicos** por página, con servicio y norma. H1 de servicios reescritos con "Consultoría de…".
- **Datos estructurados (JSON-LD):** `ProfessionalService` en la home; `Service`, `BreadcrumbList` y `FAQPage` en las 5 páginas de servicio.
- **FAQ visible** en cada servicio (4 preguntas), CTA "¿Hablamos de tu proyecto?", enlaces a los otros servicios y `mailto:`.
- **Home:** sección "Normas y certificaciones en las que te ayudamos" con enlaces a cada norma, correo visible y `aria-label` en los campos del formulario.
- **Open Graph y Twitter Cards** con imagen `og-image.jpg` (1200×630).
- **Favicon** `favicon.png` (192 px) y renombrado del logo pequeño a un nombre ASCII (`logo-pequeno.png`).
- **`robots.txt`** con la referencia al sitemap, y **`sitemap.xml`** con `lastmod` y prioridad.
- **`404.html`** (noindex) con enlaces a los servicios.
- **`legal.html`:** descripción propia, canonical, y solo un H1.
