```
MojaStrona/
├── mysite/                          # Główny folder Django
│   ├── config/                      # Konfiguracja projektu
│   │   ├── settings.py              # Ustawienia Django
│   │   ├── urls.py                  # Główne URL-e
│   │   └── wsgi.py
│   ├── core/                        # Aplikacja Django
│   │   ├── api/                     # Warstwa API
│   │   │   ├── __init__.py
│   │   │   ├── serializers.py       # Konwersja modeli → JSON
│   │   │   ├── views.py             # Logika endpointów
│   │   │   └── urls.py              # URL-e API
│   │   ├── models.py                # Modele bazy danych
│   │   ├── admin.py                 # Panel administracyjny
│   │   └── migrations/              # Migracje bazy danych
│   ├── media/                       # Przesłane pliki (zdjęcia)
│   └── manage.py
│
└── frontend/                        # Aplikacja React
    ├── src/
    │   ├── api/
    │   │   └── client.ts            # Axios + typy TypeScript
    │   ├── hooks/
    │   │   └── useApi.ts            # React Query hooks
    │   ├── components/
    │   │   └── Navbar.tsx           # Nawigacja
    │   ├── pages/
    │   │   ├── Home.tsx             # Strona główna
    │   │   ├── Projects.tsx         # Lista projektów
    │   │   ├── ProjectDetail.tsx    # Szczegóły projektu
    │   │   └── Experience.tsx       # Doświadczenie i edukacja
    │   ├── App.tsx                  # Router + layout
    │   ├── main.tsx                 # Punkt wejścia aplikacji
    │   └── index.css                # Tailwind CSS
    ├── package.json
    └── vite.config.ts
```

---