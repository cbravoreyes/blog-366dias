# 📚 App Móvil: Listado y Buscador de Artículos 2025

**Autor:** Carlos Bravo Reyes  
**Colaboración:** Observatorio de Tecnología e Innovación Educativa  
**Licencia:** [Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## 🌐 Descripción

Aplicación **HTML5 responsiva** desarrollada para visualizar, buscar y gestionar el listado completo de artículos publicados en el blog de Carlos Bravo Reyes durante el año **2025**. Permite navegar por los artículos, filtrar por palabras clave, añadir nuevos enlaces personalizados y exportar o importar tus propios registros.

El proyecto está optimizado para **dispositivos móviles** y preparado para alojarse en **GitHub Pages**.

---

## 🚀 Características principales

- 🔍 **Buscador dinámico**: Filtra artículos por coincidencia de palabras en título o etiquetas.
- ➕ **Agregar artículos personalizados**: Guarda tus propios enlaces en localStorage.
- 💾 **Exportar / Importar JSON**: Respalda tus artículos agregados manualmente.
- 🌗 **Modo día/noche**: Conmutador de tema visual con persistencia.
- 📱 **Diseño responsivo**: Adaptado para pantallas móviles, tablets y escritorio.
- ♻️ **Persistencia local**: Guarda tus datos directamente en el navegador (sin servidor).

---

## 🛠️ Instrucciones de uso

1. Clona o descarga este repositorio:
   ```bash
   git clone https://github.com/tu-usuario/articulos-2025.git
   ```

2. Abre el archivo `index.html` en tu navegador.

3. Usa el buscador superior para localizar artículos por palabra clave.

4. En la sección **“Agregar artículo manualmente”**, introduce título, URL y palabras clave (opcional) para añadir tus propios recursos.

5. Exporta tus artículos en formato `.json` para compartirlos o respaldarlos.

---

## 📁 Estructura del repositorio

```
articulos-2025/
│
├── index.html        # Aplicación principal (HTML5, CSS, JS en un solo archivo)
├── README.md         # Este archivo descriptivo
└── LICENSE.txt       # Licencia Creative Commons BY-NC-SA 4.0
```

---

## 💡 Créditos

Proyecto educativo desarrollado por **Carlos Bravo Reyes** y el **Observatorio de Tecnología e Innovación Educativa**.  
Inspirado en el blog 366-dias.blogspot.com.

---

## 🧩 Compatibilidad

Funciona en navegadores modernos (Chrome, Edge, Firefox, Safari) y en dispositivos Android/iOS mediante instalación directa o GitHub Pages.

---

## 🧱 Tecnologías empleadas

- **HTML5 + CSS3 + JavaScript Vanilla**  
- **LocalStorage API** para persistencia  
- **Responsive Design (Mobile First)**

---

## 🧭 Próximas mejoras sugeridas

- Filtros por mes o categoría.
- Soporte PWA (instalable en el móvil).
- Integración con la API de Blogger para sincronizar automáticamente los artículos.

---

> _“De googlear con la IA al diálogo mediado” — Carlos Bravo Reyes_


## 📲 Modo PWA
- `manifest.json` enlazado en `<head>`.
- `sw.js` registrado al final de `index.html`.
- Íconos `icon-192.png` y `icon-512.png` incluidos.

En GitHub Pages, abre la URL del sitio desde tu móvil y usa **“Añadir a la pantalla principal”**.
