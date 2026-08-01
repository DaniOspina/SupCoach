# SuperCoach — marketplace de entrenamiento deportivo

MVP de marketplace que conecta deportistas con entrenadores personales en Colombia.
Next.js 15 (App Router) + TypeScript + Tailwind CSS + componentes shadcn/ui.

> **Marca provisional.** El nombre vive en [lib/site.ts](lib/site.ts); cambiarlo ahí
> lo propaga a logo, metadatos, footer y textos de compartir.

## Arranque

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # build de producción
npm run typecheck
```

## Rutas

| Ruta | Renderizado | Descripción |
| --- | --- | --- |
| `/` | Estático | Landing con hero de búsqueda, disciplinas, cómo funciona, destacados y CTA de entrenador. |
| `/buscar` | Dinámico | Resultados con filtros en URL, orden y listado de tarjetas. |
| `/entrenador/[id]` | SSG (12 perfiles) | Perfil completo con pestañas, certificaciones, opiniones y sugerencias. |
| `/registro` | Dinámico | Alta de usuario con selector de rol (`?rol=deportista\|entrenador`). |

## Estructura

```
app/
  layout.tsx                Navbar + Footer, fuente Inter, skip link
  page.tsx                  Home
  buscar/page.tsx           Resultados (+ loading.tsx con skeletons)
  entrenador/[id]/page.tsx  Perfil (+ not-found.tsx)
  registro/page.tsx         Registro
components/
  Navbar · Footer · Logo · StarRating · VerifiedBadge · CoachAvatar
  home/     HeroSearch · CategoriesGrid · HowItWorks · FeaturedCoaches · BecomeCoachCta
  search/   FiltersSidebar (+ MobileFilters) · CoachCard · SearchBar · SortSelect
  profile/  ProfileHeader · AboutSection · ReviewsSection · ShareButton
  auth/     RegisterForm
  ui/       primitivos shadcn/ui
lib/
  types.ts          Modelo de dominio (Coach, Discipline, Venue, SessionPack…)
  data.ts           Datos mock + consultas (getDisciplines, searchCoaches, …)
  search-params.ts  Contrato de la URL de búsqueda
  format.ts         Moneda COP, fechas es-CO, iniciales
  site.ts           Marca y locale
```

## Modelo de dominio

Un `Coach` no es un profesor con otro nombre: los campos son propios del entrenamiento deportivo.

- `pricePerSession` — tarifa por sesión de 60 min (no por hora de clase).
- `disciplineSlug` — disciplina principal, de las 12 de `DISCIPLINES`.
- `specialties` — objetivos que trabaja: "Pérdida de grasa", "Maratón", "Readaptación de lesión".
- `levels` — nivel del deportista: Principiante → Competitivo, más Infantil y Adulto mayor.
- `certifications` — titulaciones y avales (NSCA, licencias federativas, posgrados).
- `venues` — dónde ocurre el entrenamiento presencial: gimnasio, aire libre o a domicilio.
- `freeAssessment` — valoración física inicial sin costo.
- `packs` — planes por número de sesiones, con % de ahorro.
- Las opiniones registran el `goal` que perseguía el deportista, no una materia.

## Decisiones de arquitectura

**Estado de búsqueda en la URL.** Los filtros viven en la query string, no en estado de React. La página `/buscar` es un Server Component que filtra en servidor; el sidebar sólo reescribe la URL. Resultado: búsquedas compartibles, botón atrás funcional y cero hidratación de la lista. [lib/search-params.ts](lib/search-params.ts) es el contrato único entre ambos lados para que no se desincronicen los nombres de parámetros.

**Modalidad y lugar son ejes distintos.** `modalidad` (online / presencial) responde a *cómo*, y `lugar` (gimnasio / aire libre / domicilio) a *dónde*. Un entrenador presencial que sólo va a domicilio y otro que sólo atiende en su box son propuestas muy diferentes, y un único filtro los mezclaría.

**Frontera cliente/servidor mínima.** Sólo son `"use client"` los componentes que necesitan interacción: buscadores, filtros, pestañas, formulario y botón de compartir. Tarjetas, perfil y opiniones se renderizan en servidor.

**Capa de datos aislada.** Los componentes nunca importan el array de entrenadores: consumen `searchCoaches`, `getCoachById` y `getRelatedCoaches`, que ya son `async`. Sustituir el mock por Prisma o una API REST no debería tocar ningún componente.

**Sistema de diseño.** Base blanca y gris frío (`slate`) con un único acento azul (`--primary: 221 83% 53%`) reservado para CTA. Todos los tokens son variables CSS en [app/globals.css](app/globals.css), con tema oscuro ya definido. El amarillo de las estrellas es el único color fuera del sistema, por semántica.

**Responsive.** Móvil primero. Los filtros pasan de sidebar fijo a panel deslizante (`Sheet`), el perfil añade una barra de acción fija abajo, y las tarjetas reubican el precio para no partir el título.

**Advertencia de salud.** El footer incluye el aviso de que el contenido no sustituye una valoración médica, y el registro de deportista exige declarar aptitud física. En un producto real esto debería revisarlo un abogado y complementarse con un cuestionario PAR-Q antes de la primera sesión.

## Pendiente para producción

- Backend real (auth, base de datos, mensajería deportista–entrenador) y reemplazo del `setTimeout` simulado en `RegisterForm`.
- Flujo de verificación de certificaciones: hoy `verified` es un booleano en los datos, sin proceso de carga y revisión de documentos.
- Paginación o scroll infinito en `/buscar`; hoy se listan todos los resultados.
- Fotos reales de perfil: `CoachAvatar` acepta `src` y cae a iniciales sobre color estable cuando no hay imagen. `next.config.mjs` ya declara `remotePatterns`.
- Rutas enlazadas aún no implementadas: `/login`, `/entrenador/[id]/contactar`, `/ayuda/*`, `/legal/*`.
- Datos de [lib/data.ts](lib/data.ts) (12 entrenadores, disciplinas, ciudades) son de demostración.
# SupCoach
