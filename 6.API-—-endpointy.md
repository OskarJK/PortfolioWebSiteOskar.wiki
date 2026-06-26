Baza URL: `http://localhost:8000/api/`

| Metoda | Endpoint | Opis |
|---|---|---|
| GET | `/personal/me/` | Dane osobowe |
| GET | `/skills/` | Lista skillów |
| GET | `/skills/?category=Language` | Filtrowanie po kategorii |
| GET | `/skills/?search=python` | Wyszukiwanie |
| GET | `/skills/{slug}/` | Szczegóły skilla |
| GET | `/education/` | Lista edukacji |
| GET | `/experience/` | Lista doświadczeń |
| GET | `/experience/{slug}/` | Szczegóły doświadczenia |
| GET | `/projects/` | Lista projektów |
| GET | `/projects/?skill={slug}` | Projekty według skilla |
| GET | `/projects/?search=...` | Wyszukiwanie projektów |
| GET | `/projects/{slug}/` | Szczegóły projektu + galeria |
| GET | `/projects/{slug}/reviews/` | Zatwierdzone opinie |
| POST | `/projects/{slug}/reviews/` | Dodaj opinię |

Dokumentacja interaktywna: `http://localhost:8000/api/docs/`

---