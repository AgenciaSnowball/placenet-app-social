# Placenet · Landing "App de citas" (app social para tu local)

Landing de captación **self-serve** para **Placenet**, con el ángulo *"tu local puede tener su propia app de citas"*. Dirigida a propietarios de **discotecas, bares musicales, salas de eventos y locales de ocio**: las personas que ya están dentro se conocen y chatean desde el móvil, y el local gana un canal propio para promociones y eventos por **25 €/mes**.

Cliente: **Placenet** · Mantenido por **Agencia Snowball**.

Es una variante de test frente a la landing "clásica" (otro ángulo), que vive en el repo [`Placenet-snowball`](https://github.com/agenciasnowball/Placenet-snowball).

---

## 🔗 Enlaces

| Qué | Dónde |
|-----|-------|
| Producción (Vercel) | https://placenet-app-social.vercel.app |
| Producto | https://placenet.app |
| Landing "hermana" (otro ángulo) | https://github.com/agenciasnowball/Placenet-snowball |

---

## 🧱 Stack

- HTML + CSS + JS **estático**, sin build ni dependencias (todo inline en `index.html`).
- Tipografías: **Outfit** (display) + **DM Sans** (texto), vía Google Fonts.
- Analítica: **Google Tag Manager** (`GTM-KG39HR5C`) con eventos `dataLayer`.
- Animaciones de aparición con `IntersectionObserver`.

## 📁 Estructura

```
index.html        # TODA la landing: estilos y JS inline
img/              # imágenes, logos, favicons y mockup de la app
  hero-mockup.jpg   # captura de ejemplo de la app de un local ("Neon Voices Karaoke")
  placenet-logo*.png, favicon*, apple-touch-icon.png
  caso-*.jpg, ambiente.png  # fotos de secciones/casos de uso
.claude/          # config local opcional para previsualizar
README.md
```

## ▶️ Ejecutar en local

No necesita instalación. Levanta cualquier servidor estático en la carpeta:

```bash
python3 -m http.server 5680
# luego abre http://localhost:5680
```

(o usa la extensión *Live Server* de VS Code, o `npx serve`).

## 🚀 Deploy (Vercel)

Sitio estático (framework "Other", sin build). El proyecto en Vercel se llama **`placenet-app-social`** (cuenta `p-snowball`) y es **independiente** de la landing anterior.

```bash
vercel --prod
```

## 🧩 Bloques de la página (en orden)

1. **Hero** — claim "app de citas" + precio 25 €/mes visible al instante.
2. **Franja de confianza** (setup en 5 min · sin desarrollos · pago con Stripe).
3. **Precio** — toggle Mensual/Anual + mockup de la app de un local al lado.
4. **Puesta en marcha** — setup en 5 pasos estilo asistente (Datos → Ubicación → Personalización → Pago → QR), cada uno con su mockup.
5. **La oportunidad** — bloque oscuro con 3 ventajas (chat sin dar datos · sin descargar nada · canal propio).
6. **Cómo funciona** — 4 pasos de la experiencia del cliente.
7. **Funcionalidades**.
8. **Casos de uso** (discotecas, bares musicales, bares sociales, eventos).
9. **FAQ**.
10. **CTA final** + formulario de contacto.

## ⚙️ Configuración pendiente / a revisar

> Lo más importante si vas a continuar el proyecto. Está al final de `index.html`, dentro del `<script>`:

- **`CHECKOUT_URL`** *(vacío)* — URL de la pasarela de pago real. Mientras esté vacío, los botones *"Activar mi local / Empezar el setup"* muestran un aviso y bajan al formulario. Al rellenarlo, redirigen al checkout.
- **`VIDEO_URL`** — vídeo del botón *"Ver cómo funciona"* (abre un modal). Ahora apunta a un YouTube de ejemplo; cambiar por el definitivo.
- **Formulario de contacto** → webhook de **Make**: `https://hook.eu1.make.com/xlhv9a44ugjh6tr2rz3qprdv0pg6eyii` (revisar/actualizar el destino).
- **GTM** — contenedor `GTM-KG39HR5C`. Eventos que envía: `landing_view`, `click_start_setup`, `pricing_toggle`, `video_open`, `form_start`, `form_submit`, `scroll_depth`. Todos con `page_version: 'app-social-v2'` para diferenciar esta landing de las demás en analítica.

## 🎨 Marca (referencia rápida)

- Colores: indigo `#635FE5`, violeta `#C389FF`, azul `#8ACAF2`, naranja `#FF9052`, oro `#EFC041`, tinta `#000122`, crema `#EFE5D7` / `#FFFCF6`.
- Gradiente **cool** (violeta→indigo→azul) = firma decorativa. Gradiente **warm** (naranja→oro) reservado a acentos (p. ej. el paso "QR" y las promociones).

## 🖼️ Assets a sustituir cuando haya material real

- `img/hero-mockup.jpg`: mockup de ejemplo de la app de un local ("Neon Voices Karaoke"). Cambiar por el del local real si se personaliza.
- Fotos de fondo y de casos de uso: son imágenes de ejemplo.

---

_Última actualización: julio 2026._
