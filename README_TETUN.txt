PROJETO: WEBSITE PORTOFOLIU PESSOÁL - DJANGO + MYSQL

REQUISITU
- Python 3.10 ka foun liu
- MySQL ka XAMPP (MySQL)
- Internet atu carrega Bootstrap CDN (bele troka ba ficheiru lokal)

1. KRIA DATABASE
Loke XAMPP, ativa MySQL. Iha phpMyAdmin ka MySQL terminal, hala'o:
    CREATE DATABASE db_portfolio CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

2. ABRE PROJETO IHA VS CODE
Extrai ZIP no loke pasta portfolio_django_mysql.

3. KRIA VIRTUAL ENVIRONMENT (iha terminal VS Code)
Windows:
    py -m venv venv
    venv\Scripts\activate

4. INSTALA PACOTE
    pip install -r requirements.txt

Nota: mysqlclient presiza compiler/Build Tools iha Windows balu. Se instalasaun falla, instala Microsoft C++ Build Tools ka uza ambiente Python ne'ebé suporta wheel mysqlclient.

5. KONFIGURA MYSQL
Loke portfolio_project/settings.py no haree DATABASES:
- NAME = db_portfolio
- USER = root (troka se ita nia MySQL uza user seluk)
- PASSWORD = "" (troka se ita nia root iha password)
- HOST = 127.0.0.1
- PORT = 3306

6. KRIA TABELA DJANGO
Iha terminal:
    python manage.py makemigrations
    python manage.py migrate

Django sei kria tabela sira ba Profile, Education, Skill, Project, Experience no ContactMessage, no tabela autentikasaun Django.

7. KRIA ADMIN
    python manage.py createsuperuser
Hatama username, email (bele husik mamuk se husu) no password.

8. RUN WEBSITE
    python manage.py runserver

Loke browser:
    Website: http://127.0.0.1:8000/
    Admin:   http://127.0.0.1:8000/admin/

9. HATAMA DADUS
Login ba /admin/ ho superuser. Klik Profile, Education, Skill, Project, Experience atu hatama dadus.
Kria Profile ida uluk. Upload fotografia iha Profile.photo no imajen projetu iha Project.image.
ContactMessage sei simu mensajen husi form website.

10. TABELA DATABASE
Modelu Django mak kria tabela automaticamente. Naran tabela default:
- portfolio_profile
- portfolio_education
- portfolio_skill
- portfolio_project
- portfolio_experience
- portfolio_contactmessage

KONSELLU
- Profile: hatama naran, title, introdusaun, biografia, email no foto.
- Skill proficiency: uza númeru 0 to'o 100.
- Project: hatama naran, deskrisaun, teknolojia no link.
- Admin dashboard proteje ho login Django.
- Antes publica online, muda SECRET_KEY, DEBUG=False no ALLOWED_HOSTS.
