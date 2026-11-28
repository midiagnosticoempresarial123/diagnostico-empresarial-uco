# Diagnóstico empresarial para pymes

Plataforma web para evaluar el nivel de madurez de la gestión de pequeñas y medianas empresas colombianas (comercio, servicios y manufactura). Desarrollada como trabajo de grado, con el apoyo de la Universidad Católica de Oriente.

## ¿Qué evalúa?

Seis áreas funcionales, organizadas en sub-dimensiones:

| Área | Ejemplos de lo que se evalúa |
|---|---|
| Financiera | Estados financieros, liquidez, rentabilidad, endeudamiento, cartera |
| Marketing | Segmento y propuesta de valor, 4P, fuerza de ventas, posventa |
| Operaciones y calidad | Procesos, productividad, inventarios, calidad, entregas |
| Gestión humana | Estructura, selección, capacitación, clima, indicadores |
| Comercio exterior | Capacidad internacional, exportaciones, importaciones, logística, riesgos |
| Legal | Formalización, obligaciones laborales, SG-SST, consumidor, datos personales |

## ¿Cómo funciona?

- **Escala de madurez de 5 niveles:** No existe · Informal · Definido · Implementado · Mejorado.
- **Filtros por perfil:** según la actividad y las características de la empresa (inventarios, comercio exterior, venta a consumidor final, etc.), se muestran solo las prácticas que le aplican. Lo que no aplica no afecta el puntaje.
- **Glosas:** los términos técnicos (ROA, ROE, prueba ácida, Incoterms, SG-SST…) tienen una explicación sencilla con ejemplos.
- **Alertas críticas:** prácticas legales y financieras clave generan una alerta cuando no existen o son informales, aunque el promedio del área sea bueno.
- **Ingreso por NIT:** con un código de acceso opcional, la empresa guarda su avance y, si vuelve, sus datos se cargan automáticamente.
- **Informe reservado:** la empresa solo recibe una confirmación al enviar. El informe completo (puntajes, gráfico radar, alertas, plan de acción y PDF) se consulta en un panel privado del equipo.

## Tecnología

- HTML, CSS y JavaScript, sin frameworks ni proceso de compilación.
- [Supabase](https://supabase.com) como base de datos, con seguridad a nivel de filas (RLS): el público solo puede enviar respuestas; leerlas requiere iniciar sesión como administradora.
- [jsPDF](https://github.com/parallax/jsPDF) para los informes y [SheetJS](https://sheetjs.com) para la exportación a Excel.
- Publicado en [Vercel](https://vercel.com).

## Archivos

| Archivo | Contenido |
|---|---|
| `index.html` | Encuesta para las empresas |
| `admin.html` | Panel de resultados (requiere inicio de sesión) |
| `banco.js` | Banco de prácticas, filtros, glosas y recomendaciones |
| `nucleo.js` | Cálculo de puntajes, alertas, gráfico radar e informe PDF |
| `estilos.css` | Diseño visual |
| `config.js` | Conexión a Supabase (solo la clave pública) |
| `logos.js`, `logo-uco*.png` | Logotipos |

## Cálculo de resultados

- **Sub-dimensión:** promedio de las prácticas que aplican.
- **Área:** promedio de sus sub-dimensiones.
- **Puntaje global:** promedio de las áreas aplicables, todas con el mismo peso.
- **Niveles:** Inicial (< 1,80) · Básico (1,80–2,59) · En desarrollo (2,60–3,39) · Consolidado (3,40–4,19) · Avanzado (≥ 4,20).

---

Trabajo de grado · Universidad EAFIT · Con el apoyo de la Universidad Católica de Oriente
