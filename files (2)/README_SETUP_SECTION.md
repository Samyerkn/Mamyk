## Installation and Setup

> Adjust folder names (`backend/`, `frontend/`) and variable names to match the actual repository.

### Requirements
- Python 3.10+
- Node.js 18+ and npm
- PostgreSQL 14+
- Git

Works on Windows, macOS and Linux.

### 1. Clone
```bash
git clone https://github.com/Samyerkn/Mamyk.git
cd Mamyk
```

### 2. Database
```sql
CREATE DATABASE mamyk;
CREATE USER mamyk_user WITH PASSWORD 'choose_a_password';
GRANT ALL PRIVILEGES ON DATABASE mamyk TO mamyk_user;
```

### 3. Backend (Django)
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # then edit values (see below)
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
API runs at http://127.0.0.1:8000/

### 4. Frontend (React)
```bash
cd frontend
npm install
npm start                       # or: npm run dev
```
App runs at http://localhost:3000/

### Environment variables (`backend/.env.example`)
```
SECRET_KEY=change-me
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DB_NAME=mamyk
DB_USER=mamyk_user
DB_PASSWORD=choose_a_password
DB_HOST=localhost
DB_PORT=5432
```
Never commit the real `.env` file.

### User guide
- **Family:** register → create a help request → track donation progress in the dashboard.
- **Sponsor:** browse requests → sponsor or donate → see the contribution in the dashboard.
- **Buyer:** browse the catalog → place an order → track it under "Orders".

### Tests
```bash
python manage.py test
```

## License, Contributing and Policies
- License: [MIT](LICENSE)
- Contributors and ownership: [CONTRIBUTORS.md](CONTRIBUTORS.md)
- [Code of Conduct](CODE_OF_CONDUCT.md) · [Privacy Policy](PRIVACY.md) · [Security Policy](SECURITY.md)
