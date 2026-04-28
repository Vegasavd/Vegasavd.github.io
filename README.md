# Blog: Estudio de Factibilidad

Blog académico que presenta una guía completa sobre estudios de factibilidad con conceptos clave, análisis, métodos de estimación y un caso real de Colombia.

## 📋 Contenido del Blog

### 1. **Conceptos Clave**
   - Diferencia entre viabilidad y factibilidad
   - Las 5 dimensiones de un estudio de factibilidad (técnica, operativa, legal, financiera, ambiental)
   - Métodos de estimación: FPA y Puntos de Caso de Uso

### 2. **Cuadro Comparativo**
   - Contraste entre Estudio de Factibilidad y Estudio de Viabilidad
   - Dimensiones: alcance, profundidad, resultado típico

### 3. **Partes Típicas de un Estudio de Factibilidad**
   - Lista de 10 apartados estándar que debe contener un estudio profesional

### 4. **Ejemplo Real (PDF)**
   - Caso académico: Catering del Oriente S.A.S. en Casabe, Yondó (Colombia)
   - Análisis de índice y contraste con la estructura estándar
   - Identificación de apartados presentes, faltantes y adicionales

### 5. **Mapa Conceptual**
   - Visualización SVG que sintetiza el flujo de un estudio de factibilidad

### 6. **Recursos Integrados**
   - **Pinterest:** Tablero con contenido visual sobre factibilidad
   - **Genially:** Presentación interactiva con 3 pantallas de conceptos

## 📁 Estructura de Archivos

```
Blog Factibilidad/
├── index.html                        # Página principal (blog)
├── concept_map.svg                   # Mapa conceptual (SVG)
├── estudio_factibilidad_PIN.pdf      # Ejemplo real (PDF)
└── README.md                         # Este archivo
```

## 🚀 Cómo Desplegar en GitHub Pages

### Opción 1: Desde GitHub (Recomendado)

1. **Crea un repositorio en GitHub:**
   - Abre [github.com/new](https://github.com/new)
   - Nombre: `blog-factibilidad` (o el que prefieras)
   - Selecciona "Public"
   - Click en "Create repository"

2. **Sube los archivos:**
   ```bash
   cd /home/vegas/Documents/Blog\ Factibilidad
   git init
   git add .
   git commit -m "Agregar blog de factibilidad"
   git branch -M main
   git remote add origin https://github.com/tu_usuario/blog-factibilidad.git
   git push -u origin main
   ```

3. **Habilita GitHub Pages:**
   - Ve a **Settings** del repositorio
   - Baja a **Pages** (GitHub Pages)
   - En "Source", selecciona `main` y carpeta `/root`
   - Click en Save

4. **Tu blog estará en:**
   ```
   https://tu_usuario.github.io/blog-factibilidad/
   ```

### Opción 2: Despliegue Local (Sin GitHub)

Para probar localmente, abre el archivo en el navegador:
```bash
# En Linux/Mac
open /path/to/Blog\ Factibilidad/index.html

# O directamente en navegador: file:///path/to/Blog Factibilidad/index.html
```

## 🔗 Enlaces Externos

- **Pinterest:** https://pin.it/7m4XaGWCU
- **Genially:** https://view.genially.com/69ea4561bb8ef0fb07482bdb

## 🎨 Tecnología

- **HTML5** con estructura semántica
- **CSS3** con variables y diseño responsivo
- **Fuentes:** Manrope (sans-serif), Cormorant Garamond (serif)
- **Imágenes:** Unsplash (de demostración)

## 📱 Responsividad

El blog es completamente responsivo:
- Desktop (1180px+)
- Tablet (720px - 960px)
- Mobile (< 720px)

## ✅ Validación

El HTML ha sido validado con `xmllint` sin errores.

## 📝 Notas

- El PDF local (`estudio_factibilidad_PIN.pdf`) incluye un caso real académico de la Universidad Industrial de Santander (Colombia)
- El mapa conceptual es un SVG embebido que se renderiza directamente en el navegador
- Los enlaces a Pinterest y Genially son externos y abrirán en nueva pestaña

---

**Última actualización:** 28 de abril de 2026  
**Versión:** 1.0
