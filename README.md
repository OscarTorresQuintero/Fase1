# Fase1
readme fase1
Eco Huertas – Documentación del Proyecto


1. Mapa de Secciones del Proyecto
Sección	Descripción	Elementos principales
Header	Barra superior con logotipo, navegación y cambio de tema	Logo, menú, botón dark/light
Hero	Sección inicial que presenta la idea del proyecto	Imagen, título, botón CTA
Grid de Cultivos	Muestra los tipos de cultivos	Tarjetas con imágenes y descripciones
Seasons (Temporadas)	Cultivos según estación del año	Filtros, iconos, grilla
Testimonials	Opiniones de usuarios	Cards con fotos y citas
CTA	Invitación a participar del proyecto	Texto destacado y botón
Contacto	Formulario de contacto	Inputs, validación
Suscripción	Registro para recibir boletines	Campo email y botón enviar
Footer	Pie de página	Enlaces secundarios y créditos
2. Tokens de Diseño

Los tokens de diseño garantizan consistencia visual y experiencia uniforme.

Colores Base
--color-primary: #4CAF50;
--color-secondary: #A3D9A5;
--color-accent: #FFC107;
--color-bg: #FFFFFF;
--color-bg-dark: #1A1A1A;
--color-text: #333333;

Tipografía
--font-primary: 'Inter', sans-serif;
--font-secondary: 'Roboto Slab', serif;

Espaciado y Tamaños
--spacing-sm: 1rem;
--spacing-md: 1.5rem;
--spacing-lg: 2rem;
--radius-card: 1rem;
--shadow-base: 0 2px 8px rgba(0,0,0,0.1);

3. Utilidades TailwindCSS por Sección
Header

flex, justify-between, items-center, backdrop-blur

Modo oscuro: dark:bg-gray-900

Hero

grid place-items-center

Tipografía adaptativa: text-4xl md:text-6xl font-bold

Animación de botón: hover:scale-105

Grid de Cultivos

grid grid-cols-1 md:grid-cols-3 gap-6

Cards: shadow-lg rounded-2xl p-4 hover:shadow-xl

Seasons

flex gap-2 border-b

Estado activo: border-primary font-semibold

Testimonials

grid md:grid-cols-2 gap-4 p-6 rounded-xl

CTA

py-12 text-white rounded-2xl shadow-md

Suscripción

flex flex-col gap-4 max-w-md mx-auto

Accesibilidad: focus:ring focus:outline-none

Footer

flex justify-between items-center py-6 border-t

4. Modo Oscuro

Configuración:

darkMode: "class";


Ejemplo de activación mediante botón:

document.documentElement.classList.toggle("dark");


Beneficios:

Mejora accesibilidad visual

Reduce fatiga ocular

Mantiene coherencia visual con bajo costo técnico

5. Componentes Reutilizables (Tailwind + @apply)
Botón
.btn {
  @apply px-4 py-2 rounded-xl font-semibold bg-primary text-white hover:bg-green-600 transition;
}

Tarjetas de Cultivo
.card-cultivo {
  @apply bg-white dark:bg-gray-800 shadow-md rounded-2xl p-4;
}

Formularios
.input-form {
  @apply w-full border rounded-lg p-2 focus:ring-primary;
}


Ventajas:

Código más organizado

Reutilización y mantenimiento sencillo

Estilo consistente en todo el sitio

6. Accesibilidad

Prácticas aplicadas:

Contraste adecuado

Unidades tipográficas relativas

Elementos con roles ARIA

Foco visible en elementos interactivos

Animaciones suaves

Texto alternativo en imágenes

7. Propuestas de Mejora

Centralizar los tokens del proyecto

Añadir modo alto contraste

Integrar pruebas de accesibilidad (Lighthouse, axe)

Crear librería interna de componentes @eco/ui

Conclusión

TailwindCSS proporciona una estructura sólida para la creación de interfaces modernas, ordenadas y escalables. A través de sus utilidades, es posible desarrollar componentes reutilizables y mantener consistencia visual en todo el proyecto. La implementación del modo oscuro, los tokens de diseño y las buenas prácticas de accesibilidad fortalecen tanto la usabilidad como la experiencia del usuario.

En Eco Huertas, estas herramientas permitieron construir una interfaz clara y funcional que promueve educación ecológica y diseño responsable. Se recomienda continuar mejorando el sistema mediante la centralización de tokens, auditoría de accesibilidad y el desarrollo de una librería interna de componentes para facilitar la escalabilidad del proyecto.

Datos del Proyecto

Autor: Oscar Torres Quintero
Programa: Tecnólogo en Análisis y Desarrollo de Software – SENA
Ficha: 3293689
Fase: 1 — Exploración del proyecto EcoHuerta
