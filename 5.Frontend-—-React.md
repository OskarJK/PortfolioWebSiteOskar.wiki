### `main.tsx`
Punkt wejścia aplikacji. Montuje React w `<div id="root">` z `index.html`. Opakowuje całą aplikację w `QueryClientProvider` — dzięki temu każdy komponent może używać React Query.

### `App.tsx`
Konfiguracja routera. Definiuje które ścieżki URL renderują które strony. Zawiera `Navbar` widoczny na wszystkich stronach.

### `src/api/client.ts`
Konfiguracja Axios i definicje typów TypeScript dla wszystkich modeli. Eksportuje obiekt `api` z funkcjami do każdego endpointu.

### `src/hooks/useApi.ts`
React Query hooks. Każdy hook odpowiada jednemu endpointowi API:
- `usePersonalInfo()` — dane osobowe
- `useSkills()` — lista skillów
- `useEducation()` — edukacja
- `useExperiences()` — doświadczenie
- `useProjects()` — lista projektów
- `useProject(slug)` — jeden projekt
- `useReviews(slug)` — opinie projektu
- `usePostReview(slug)` — wysłanie opinii (mutacja)

### Strony (`src/pages/`)

| Plik | URL | Zawartość |
|---|---|---|
| `Home.tsx` | `/` | Hero, skille, kontakt |
| `Projects.tsx` | `/projects` | Siatka projektów, wyszukiwarka, filtr |
| `ProjectDetail.tsx` | `/projects/:slug` | Szczegóły, galeria, formularz opinii |
| `Experience.tsx` | `/experience` | Timeline doświadczenia i edukacji |

---