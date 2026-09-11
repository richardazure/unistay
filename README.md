# UniStay

## Testing booking QR codes from a phone

Set `PUBLIC_BASE_URL` in `.env` to this computer's LAN address, for example
`PUBLIC_BASE_URL=http://192.168.1.10:5000`. Then start the development server with:

```powershell
py -3.13 -m flask --app wsgi.py run --host 0.0.0.0 --port 5000
```

Connect the phone to the same Wi-Fi network and allow port 5000 through the local firewall.
Do not hard-code the LAN address in application code. In production, set
`PUBLIC_BASE_URL=https://your-real-domain.example` and enable trusted proxy headers only
for the known reverse proxy.

Complete documentation starts at [docs/README.md](docs/README.md).

UniStay is a Flask-based student accommodation platform for universities in Ghana.

Documentation: [Installation](docs/INSTALLATION.md) · [Deployment](docs/DEPLOYMENT.md) ·
[User manual](docs/USER_MANUAL.md) · [Developer guide](docs/DEVELOPER.md) ·
[Project structure](docs/PROJECT_STRUCTURE.md) · [API](docs/API.md) ·
[Acceptance testing](docs/ACCEPTANCE_TESTING.md) ·
[Project summary](docs/PROJECT_SUMMARY.md) · [Database summary](docs/DATABASE.md) ·
[Remaining recommendations](docs/RECOMMENDATIONS.md)

## Current implementation

- Application-factory architecture with modular blueprints
- Student, owner, and administrator roles
- Centralized 12-character password policy, bcrypt hashing, CSRF protection, and role policies
- Seeded Ghanaian universities
- Administrator owner/hostel approval flows
- Owner-scoped hostel and room inventory
- Public hostel discovery and live capacity display
- Transactional 12-hour room reservation service
- Reservation expiry command and in-app notifications
- Completeable student profiles with private student-ID and profile uploads
- Payment-proof submission and protected owner-only document review
- Owner approval/rejection with immediate capacity release on rejection
- Auditable booking status history and payment decision records
- Administrator-managed universities, faculties, departments, and programmes
- Dependent academic-data JSON endpoints
- Public hostel/room image galleries with owner-scoped management
- Location, price, university, and amenity discovery filters
- Student favourites and verified-booking multi-category reviews
- Explainable university, budget, room-type, amenity, availability, rating, and demand recommendations
- Advanced hostel search with price, room, space, gender, rating, popularity, newest, and GPS-distance controls
- Revenue, booking-demand, and popular-university analytics
- Signed QR check-in verification with tamper detection and check-in audit events
- Downloadable and printable professional PDF receipts with secure check-in QR codes
- Opt-in roommate compatibility matching restricted to confirmed room occupants
- Consent-based roommate connection requests without exposing raw preferences
- Hostel-specific emergency contacts
- Student notification centre and private listing reports
- Administrator report-resolution workflow
- CSP, clickjacking, MIME-sniffing, referrer, permissions, and HSTS headers
- Authentication/API rate limits with shared Redis storage in production
- Content-verified uploads with image resizing, compression, metadata stripping, pixel limits, and active-PDF rejection
- Private no-store response policies, bounded public-media caching, and sanitized request correlation IDs
- Paginated hostel discovery and administrator audit trails
- Composite indexes for public inventory, unread notifications, activity timelines, and audit queries
- Durable email notification outbox with retry tracking
- Administrator management views for students, owners, hostels, bookings, and payments
- Liveness/readiness probes, request IDs, structured request logs, and scheduler logs
- Non-root Docker image, MySQL 8.4, Redis, Gunicorn, and scheduler Compose services
- Owner hostel/room editing and recoverable archival with active-booking safeguards
- Immutable audit records for booking, payment, owner, inventory, report, and account actions
- Student and owner activity timelines
- Administrator audit-log viewer and authorized booking/payment/occupancy CSV exports
- One-time hashed email-verification and password-reset tokens
- Password-reset replay, purpose-confusion, and account-enumeration protections
- Required private owner certificate and profile-image uploads
- Console and authenticated TLS SMTP notification delivery adapters
- Complete student onboarding with personal, emergency, academic, profile, and ID data
- Server-side programme/university consistency validation
- Hostel office, check-in, and check-out scheduling
- Structured standard furniture/amenity selection plus custom amenities
- Unified academic hierarchy administration with editing and parent reassignment
- Dependency-safe academic deletion with disable-instead guidance
- Audited academic enable/disable and deletion actions
- Administrator account activation controls in user management tables
- Student cancellation of unpaid reservations with immediate capacity release
- Owner checkout/completion workflow for checked-in occupants
- Administrator emergency cancellation controls
- Automatic QR revocation on cancellation or completion
- Audited cancellation/completion history and lifecycle notifications
- Owner verified-revenue, capacity, occupancy, and total-booking metrics
- Owner reservation-expiry monitoring and recent booking history
- Per-hostel live availability, occupancy, and demand insights
- Owner-specific notification centre with cross-owner isolation
- Platform occupancy and popular-hostel administrator analytics
- Student current-booking summary with synchronized reservation countdown
- Student payment and review history
- Dynamic student profile-completion calculation
- Student unread-notification, favourite, and booking-history metrics
- Review eligibility state that prevents duplicate review prompts
- Root-scoped, installable PWA with manifest shortcuts, 192px/512px maskable icons, Apple touch support, and standalone splash theming
- Privacy-aware service worker with versioned shell/media caches, network-first navigation, offline fallback, update prompts, and connection-state feedback
- Responsive install prompts for supported browsers plus iOS Add to Home Screen guidance and safe-area layout support
- Browser install prompt and app shortcuts
- Explicit exclusion of authentication, dashboards, bookings, and private media from caches
- CSP-compatible confirmation and retry interactions without inline JavaScript
- Centralized branded 400/403/404/413/429/500 error handling
- JSON-safe API and health-path error responses
- Database rollback and structured logging for unhandled failures
- Keyboard skip navigation, visible focus states, and reduced-motion support
- ARIA live regions, invalid-field descriptions, and accessible countdown timers
- Responsive Bootstrap interface, persistent dark mode, and a PWA shell
- Automated tests for core security and booking invariants
- Release-gated migration service, container health checks, build-context exclusions, and operational smoke tests
- Installation, deployment, user, developer, project-structure, API, and acceptance documentation

The remaining external work is provider- and infrastructure-dependent: configure
an email/SMS vendor, object storage, managed MySQL/Redis, TLS, monitoring transport,
backup automation, and deployment secrets.

## Production deployment

Production startup rejects the development secret and SQLite configuration. Set
at minimum:

```text
SECRET_KEY=<random secret of at least 32 characters>
MYSQL_PASSWORD=<database user password>
MYSQL_ROOT_PASSWORD=<database administrator password>
DATABASE_URL=mysql+pymysql://unistay:<password>@db/unistay
RATELIMIT_STORAGE_URI=redis://redis:6379/0
FLASK_ENV=production
```

On a Docker-enabled host:

```powershell
docker compose build
docker compose up -d
```

Health probes:

```text
GET /health/live
GET /health/ready
```

Dispatch queued notifications manually:

```powershell
python -m flask --app wsgi.py dispatch-notifications
```

For SMTP delivery, set:

```text
NOTIFICATION_EMAIL_BACKEND=smtp
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=<username>
SMTP_PASSWORD=<secret>
SMTP_USE_TLS=true
MAIL_FROM=no-reply@example.com
```

Run a non-production read-path load probe:

```powershell
python -m scripts.load_test --base-url http://127.0.0.1:8000 --requests 1000 --concurrency 50
```

## Local setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
flask --app wsgi.py init-db
flask --app wsgi.py create-admin
flask --app wsgi.py ensure-super-admin
flask --app wsgi.py run
```

The development fallback is SQLite. Set `DATABASE_URL` in `.env` to a MySQL 8
connection string for staging and production:

```text
mysql+pymysql://unistay:password@localhost/unistay
```

Run the idempotent expiry command every minute in production:

```powershell
flask --app wsgi.py expire-reservations
```

## Tests

```powershell
python -m pip install -r requirements-dev.txt
python -m ruff check app scripts tests
python -m pytest --cov=app --cov-branch --cov-report=term-missing --cov-fail-under=85
```

The 85% branch-coverage threshold is the enforced baseline; the current suite
contains 148 tests with at least 85% enforced branch coverage across all completed milestones. GitHub Actions
also provisions MySQL 8.4 and Redis 7.4, applies every database migration, seeds
the application, and runs database and rate-limit connectivity smoke checks.

## Security notes

- Never use the `.env.example` secret in production.
- Terminate TLS at the reverse proxy and use the production configuration.
- Store identity, business, payment, and student-ID documents in private object storage.
- Scan uploads before making them available to reviewers.
- Back up the MySQL database and routinely test restoration.
