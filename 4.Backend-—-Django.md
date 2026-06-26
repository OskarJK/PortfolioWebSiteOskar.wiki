### Modele (`core/models.py`)

#### `PersonalInformation`
Dane osobowe właściciela portfolio. Powinien istnieć tylko jeden rekord.

| Pole | Typ | Opis |
|---|---|---|
| name | CharField | Imię i nazwisko |
| email | EmailField | Adres email |
| phone_number | CharField | Numer telefonu |
| address | TextField | Adres |
| photo | ImageField | Zdjęcie profilowe |
| description | TextField | Krótki opis / bio |
| github_link | URLField | Link do GitHub (opcjonalny) |
| linkedin_link | URLField | Link do LinkedIn (opcjonalny) |

#### `Skill`
Umiejętność techniczna.

| Pole | Typ | Opis |
|---|---|---|
| name | CharField | Nazwa (np. Python) |
| slug | SlugField | Unikalny identyfikator URL |
| category | CharField | Language / Framework / Tool / Other |
| proficiency | CharField | Beginner / Intermediate / Advanced / Expert |
| icon | CharField | Klasa Devicon (np. devicon-python-plain) |
| description | TextField | Opis umiejętności |

#### `Education`
Wykształcenie.

| Pole | Typ | Opis |
|---|---|---|
| school | CharField | Nazwa uczelni |
| degree | CharField | Tytuł (np. Inżynier) |
| field_of_study | CharField | Kierunek |
| start_date | DateField | Data rozpoczęcia |
| end_date | DateField | Data ukończenia (blank = w trakcie) |
| description | TextField | Opis (opcjonalny) |

#### `Experience`
Doświadczenie zawodowe.

| Pole | Typ | Opis |
|---|---|---|
| title | CharField | Stanowisko |
| slug | SlugField | Unikalny identyfikator URL |
| company | CharField | Nazwa firmy |
| start_date | DateField | Data rozpoczęcia |
| end_date | DateField | Data zakończenia (blank = obecnie) |
| skills_earned | ManyToMany | Umiejętności zdobyte |
| description | TextField | Opis obowiązków |

#### `Project`
Projekt w portfolio.

| Pole | Typ | Opis |
|---|---|---|
| title | CharField | Nazwa projektu |
| slug | SlugField | Unikalny identyfikator URL |
| main_image | ImageField | Główne zdjęcie |
| short_description | CharField | Krótki opis (max 255 znaków) |
| description | TextField | Pełny opis |
| skills_used | ManyToMany | Użyte technologie |
| github_link | URLField | Link do GitHub (opcjonalny) |
| live_preview_link | URLField | Link do wersji live (opcjonalny) |
| created_at | DateField | Data utworzenia projektu |
| end_date | DateField | Data ukończenia (opcjonalna) |
| order | PositiveIntegerField | Kolejność wyświetlania |

#### `ProjectImage`
Dodatkowe zdjęcia w galerii projektu.

| Pole | Typ | Opis |
|---|---|---|
| project | ForeignKey | Powiązany projekt |
| image | ImageField | Zdjęcie |
| caption | CharField | Podpis (opcjonalny) |
| order | PositiveIntegerField | Kolejność w galerii |

#### `ProjectReview`
Opinia o projekcie zostawiona przez odwiedzającego.

| Pole | Typ | Opis |
|---|---|---|
| project | ForeignKey | Powiązany projekt |
| name | CharField | Imię autora opinii |
| email | EmailField | Email autora (nie jest publiczny) |
| message | TextField | Treść opinii |
| created_at | DateTimeField | Data dodania (auto) |
| is_approved | BooleanField | Czy zatwierdzona (domyślnie False) |

---

### Serializers (`core/api/serializers.py`)

Konwertują obiekty Django na JSON i odwrotnie.

| Serializer | Model | Opis |
|---|---|---|
| `PersonalInformationSerializer` | PersonalInformation | Wszystkie pola |
| `SkillSerializer` | Skill | Wszystkie pola |
| `EducationSerializer` | Education | + wyliczone pole `duration` |
| `ExperienceSerializer` | Experience | + zagnieżdżone skille + `duration` |
| `ProjectListSerializer` | Project | Lekki — bez opisu i galerii |
| `ProjectDetailSerializer` | Project | Pełny — z opisem i galerią |
| `ProjectImageSerializer` | ProjectImage | Wszystkie pola |
| `ProjectReviewSerializer` | ProjectReview | Bez `is_approved` (tylko admin) |

---

### Views (`core/api/views.py`)

| ViewSet | Typ | Opis |
|---|---|---|
| `PersonalInformationViewSet` | ReadOnly | + akcja `/me/` |
| `SkillViewSet` | ReadOnly | Filtrowanie po category, proficiency |
| `EducationViewSet` | ReadOnly | — |
| `ExperienceViewSet` | ReadOnly | prefetch skills |
| `ProjectViewSet` | ReadOnly | Filtrowanie po skill, search |
| `ProjectReviewViewSet` | ModelViewSet | GET (zatwierdzone) + POST (nowe) |

---