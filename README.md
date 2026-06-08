# ¿Dónde comprar tabaco? — Deploy en Vercel

Sigue estos pasos para tener la app online en ~5 minutos y compartirla con quien quieras.

---

## Requisitos previos

- Cuenta gratuita en [vercel.com](https://vercel.com) (puedes entrar con GitHub, Google o email)
- Cuenta en [anthropic.com](https://console.anthropic.com) para obtener la API key

---

## Paso 1 — Sube el proyecto a GitHub

1. Ve a [github.com/new](https://github.com/new) y crea un repositorio nuevo (puede ser privado)
2. Sube esta carpeta al repositorio:
   ```bash
   git init
   git add .
   git commit -m "primer commit"
   git remote add origin https://github.com/TU_USUARIO/tabaco-finder.git
   git push -u origin main
   ```

---

## Paso 2 — Importa el proyecto en Vercel

1. Ve a [vercel.com/new](https://vercel.com/new)
2. Conecta tu cuenta de GitHub si no lo has hecho
3. Selecciona el repositorio `tabaco-finder`
4. Deja toda la configuración por defecto
5. **Antes de hacer clic en Deploy**, añade la variable de entorno (ver Paso 3)

---

## Paso 3 — Añade tu API key en Vercel

En la pantalla de configuración del proyecto, antes de hacer deploy:

1. Abre la sección **Environment Variables**
2. Añade:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** tu clave (empieza por `sk-ant-...`)
   - Obtén tu clave en: https://console.anthropic.com/settings/keys
3. Haz clic en **Add**

---

## Paso 4 — Deploy

1. Haz clic en **Deploy**
2. En ~1 minuto tendrás una URL del tipo:
   ```
   https://tabaco-finder-tu-usuario.vercel.app
   ```
3. Comparte esa URL con tus amigos — no necesitan instalar nada

---

## Estructura del proyecto

```
tabaco-finder/
├── api/
│   └── claude.js      ← Función serverless (proxy seguro a Anthropic)
├── public/
│   └── index.html     ← La aplicación web
├── vercel.json        ← Configuración de rutas de Vercel
├── package.json
└── README.md
```

---

## Seguridad

- La API key **nunca llega al navegador** — solo vive en los servidores de Vercel
- Los usuarios de la app nunca pueden ver ni acceder a tu clave

---

## Costes

- Vercel: **gratis** en el plan Hobby (más que suficiente para uso personal)
- Anthropic: se cobra por uso. Cada búsqueda consume ~1.000-1.500 tokens (~$0.003). Con uso normal es prácticamente gratuito.
