### Wymagania
- Python 3.10+
- Node.js 20+ (LTS)

### Backend

```bash
# 1. Utwórz i aktywuj środowisko wirtualne
python -m venv moja_strona
moja_strona\Scripts\activate        # Windows
source moja_strona/bin/activate     # Mac/Linux

# 2. Zainstaluj zależności
pip install -r requirements.txt

# 3. Przejdź do folderu Django
cd mysite

# 4. Wykonaj migracje
python manage.py migrate

# 5. Utwórz konto administratora
python manage.py createsuperuser

# 6. Uruchom serwer
python manage.py runserver
```

Backend dostępny na: `http://localhost:8000`

### Frontend

```bash
# W osobnym terminalu
cd frontend
npm install       # tylko przy pierwszym uruchomieniu
npm run dev
```

Frontend dostępny na: `http://localhost:5173`

---