![Veritas & Justicia — La verdad como principio y justicia como fin](logo.jpg)

# ⚖️ Veritas & Justicia
*“La verdad como principio y justicia como fin.”*

Equipo virtual de especialistas en **derecho venezolano** para uso personal
del abogado: consultar dudas y responder a clientes.
**Civil · Penal · Mercantil · Sucesiones · Registral · LOPNNA**

- Respuestas **humanizadas** para el cliente + análisis técnico interno.
- Fundamento: norma vigente, doctrina venezolana y jurisprudencia del **TSJ**.
- **Verificación 100%**: ninguna sentencia se cita sin haberla localizado en
  tsj.gob.ve; lo no comprobado se marca `[VERIFICAR]`. Checklist de 10 puntos.
- **100% gratis**: sitio estático en Render + **API gratuita de Gemini**
  (Google AI Studio). Sin build, sin base de datos, sin servidor pago.

---

## 🚀 Desplegar en Render (gratis, 5 minutos)

### Opción A — Blueprint (automática, recomendada)
1. Sube esta carpeta a un repositorio de GitHub **público**
   (puede ser tu repo `Abogado-Virtual` hecho público, o uno nuevo).
2. En **Render** → **New +** → **Blueprint** → conecta el repo.
3. Render lee el `render.yaml` incluido y crea el servicio
   **`veritas-justicia`** (Static Site, sin build, publish `.`).
   Si la carpeta quedó en la raíz del repo, Publish Directory es `.`;
   si quedó dentro de una carpeta, ajústalo a `veritas-justicia`.
4. **Create Blueprint / Deploy**. Tu URL será algo como
   `https://veritas-justicia.onrender.com`

### Opción B — Manual
Render → New → **Static Site** → repo → Name: `veritas-justicia` →
Build Command: *(vacío)* → Publish Directory: `veritas-justicia` (o `.`) → Create.

> Plan gratuito de Render: los sitios estáticos no "duermen" como los
> servicios web con servidor; cargan siempre. No necesitas tarjeta.

Alternativas gratis: Vercel, Netlify o GitHub Pages (sin build).

---

## 🔑 API gratuita (Gemini, 1 minuto)
1. Entra a **aistudio.google.com/apikey** con tu cuenta de Google.
2. **Create API key** → cópiala.
3. Abre tu web de Render → pestaña **🔑 IA gratis** → pégala → Guardar.

- La clave queda **solo en tu navegador** (localStorage); no se sube a Render
  ni a ningún servidor. Ideal porque la herramienta es de uso personal.
- Sin clave, la web funciona igual con su base jurídica local.
- Errores frecuentes: `429` = límite gratuito alcanzado · `404` = modelo
  retirado (cambia el modelo en la pestaña) · `400/403` = clave inválida.
- Regla impuesta a la IA: **prohibido inventar jurisprudencia del TSJ**;
  lo no localizado se marca `[JURISPRUDENCIA A LOCALIZAR EN TSJ: Sala…, tema…]`.

## ✅ Protocolo de verificación
Completa la checklist de la pestaña **Verificación 100%** antes de enviar
cualquier respuesta: norma vigente, jurisprudencia real, doctrina real
(Mélich-Orsini, Maduro Luyando, Sojo Bianco, Protección Integral LOPNNA),
hechos sin suponer, plazos recalculados, privacidad y firma del abogado.
Por debajo del 100%, es solo un borrador.

## 📚 Fuentes oficiales integradas
TSJ (Decisiones y Jurisprudencia) · SAREN — Ley de Registros y Notarías
2021 (G.O.E. 6.668) · Código Civil · LOPNNA/IDENNA · Código de Comercio.
