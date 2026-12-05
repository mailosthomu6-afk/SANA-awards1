# SANA – South African National Awards

## Included
- Member registration and login
- Application form with multiple category selection and required profile photo
- Admin dashboard to approve/reject category applications
- Automatic nominee creation for each approved category
- Automatic downloadable nominee poster using the applicant photo and SANA logo
- Online voting with one vote per account per nominee
- Admin winner selection and PDF certificate generation
- Optional PDF certificate email via SMTP
- Admin-managed gallery, About page, scrolling announcements
- Supplied SANA logo and categories poster
- Responsive layout for Android and desktop

## Official dates
- Registration: 02 December 2026 – 10 January 2027
- Voting: 18 January 2027 – 03 March 2027

## Categories
Best Artist (Music), Best DJ, Best Dancer, Best Comedian, Best Entertainer (TV & Film),
Best Newcomer, Best Radio Personality, Best TV Personality, Best Visual Artist,
Best Fashion Designer, Best Chef, Best Community Leader, Best Business of the Year,
Lifetime Achievement Award, People's Choice Award.

## Run on Pydroid 3
1. Extract the ZIP on your Android phone.
2. Open the project folder in Pydroid 3.
3. Run `pip install -r requirements.txt`.
4. Run `app.py`.
5. Open `http://127.0.0.1:5000` in your browser.

## Deploy on Render

This project includes `runtime.txt` to pin Render to Python 3.13.4. This avoids the Python 3.14 build environment that can force Pillow 11.2.1 to compile from source and fail during deployment.

1. Upload all project files to a GitHub repository.
2. In Render, create a new Blueprint and connect the repository (or create a Python web service).
3. Build command: `pip install -r requirements.txt`
4. Start command: `gunicorn app:app`
5. Set `SECRET_KEY`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` in Render environment variables.
6. Deploy.

## Local test admin login
- Email: `admin@sana.local`
- Password: `ChangeMe123!`

Change these credentials before public launch. If you change the admin email/password environment variables after the first database has been created, update the admin user in the database or start with a fresh database before real users register.

## Email certificates
To send certificates automatically by email, configure:
- `SMTP_HOST`
- `SMTP_PORT` (normally 587)
- `SMTP_USER`
- `SMTP_PASSWORD`
- `SMTP_FROM` (optional)

Without SMTP settings, winners can download their PDF certificate from their member account, but automatic email delivery is not active.

## Important before public launch
The starter app uses a local SQLite database and local upload folder. Render's normal filesystem may be temporary. Before real public use, attach persistent storage and preferably move the database to managed PostgreSQL and uploads to durable object storage. Configure SMTP, test certificate emails, add your privacy/consent policy, and consider CAPTCHA/rate-limiting and additional anti-fraud controls before opening voting.
