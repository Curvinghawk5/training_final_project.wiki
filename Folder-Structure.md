portfolio-app/
│
├── backend/                         # REST API
│   ├── src/
│   │   ├── main/ (or app/)          # depends on language (Java/Python)
│   │   │   ├── controllers/         # API routes
│   │   │   ├── models/              # Data models (Portfolio, Holding, etc.)
│   │   │   ├── services/            # Business logic (performance, analytics)
│   │   │   ├── repositories/        # DB access (CRUD)
│   │   │   └── utils/               # Helpers
│   │   └── test/                    # Unit tests
│   ├── Dockerfile                   # Backend container
│   ├── requirements.txt / pom.xml   # Dependencies (Python/Java/etc.)
│   ├── openapi.yaml                 # API spec
│   └── README.md
│
├── frontend/                        # Vanilla HTML/CSS/JS UI
│   ├── public/
│   │   └── index.html               # Single entry HTML
│   ├── css/
│   │   ├── base.css
│   │   ├── layout.css
│   │   └── components.css
│   ├── js/
│   │   ├── main.js                  # boot, router init
│   │   ├── router.js                # hash-based routing
│   │   ├── http.js                  # fetch wrapper
│   │   ├── api.js                   # REST API functions
│   │   ├── utils.js                 # helpers (currency, dates, toasts)
│   │   └── features/
│   │       └── portfolios/
│   │           ├── list.page.js
│   │           ├── detail.page.js
│   │           ├── holdings.table.js
│   │           ├── performance.chart.js
│   │           ├── allocation.donut.js
│   │           └── addHolding.modal.js
│   ├── Dockerfile                   # Frontend container (serves static files)
│   └── README.md
│
├── ops/                             # DevOps & Deployment
│   ├── docker-compose.yml           # Runs backend + DB + frontend
│   ├── ci/                          # Concourse/GitHub Actions configs
│   │   └── pipeline.yml
│   └── seed/                        # Optional: seed scripts for DB
│
├── docs/
│   ├── architecture-diagram.png     # For presentation
│   ├── data-model.png               # ER diagram or schema
│   └── demo-script.md               # Presentation notes
│
├── .gitignore
├── README.md                        # Root README
└── LICENSE (optional)
