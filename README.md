# ElderEase

> Webapplikasjon for eldre og helsepersonell som gjør det enkelt å bestille hjemmetjenester og administrere ledige tidspunkt.

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-EF%20Core-003B57?logo=sqlite&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)

---

## Innhold

- [Om prosjektet](#-om-prosjektet)
- [Demo](#-demo)
- [Funksjoner](#-funksjoner)
- [Teknologi](#-teknologi)
- [Arkitektur](#-arkitektur)
- [Prosjektstruktur](#-prosjektstruktur)
- [Kom i gang](#-kom-i-gang)
- [API-oversikt](#-api-oversikt)
- [Datamodell](#-datamodell)
- [Tester](#-tester)
---

## Om prosjektet

**ElderEase** er en fullstack-applikasjon med to typer brukere i tankene:

- **Eldre brukere** logger inn, ser en oversikt over sine avtaler, og kan opprette, endre og avlyse avtaler.
- **Helsepersonell** administrerer sine **ledige dager**: de kan se, opprette, endre og slette tidspunkt de er tilgjengelige.

Eldre bestiller en avtale ved å velge blant helsepersonellets ledige dager, og velger hva slags hjelp de trenger (for eksempel medisin, handling eller transport).

## Demo

<img width="1892" height="1101" alt="ElderEase forside" src="https://github.com/user-attachments/assets/6841c0b4-0e02-486f-abf3-35885ac0a0a7" />

## Funksjoner

| | Funksjon | Beskrivelse |
|---|---|---|
| 🔐 | **Registrering og innlogging** | Brukere registreres og logger inn med ASP.NET Identity. API-et utsteder et JWT-token (gyldig i 120 minutter). |
| 🛡️ | **Beskyttede sider** | Frontend bruker `ProtectedRoute`, og endepunktene for ledige dager krever gyldig token. |
| 📅 | **Book avtale** | Velg en ledig dag, en tjenestetype og tidspunkt. |
| 📋 | **Mine avtaler** | Oversikt over egne avtaler med status *Scheduled*, *Completed* eller *Cancelled*. |
| ❌ | **Avlys / fullfør** | Egne endepunkter for å avlyse eller markere en avtale som fullført. |
| 🗓️ | **Ledige dager** | Helsepersonell kan opprette, endre og slette sine ledige dager. |
| ✅ | **Validering** | Regex og dataannotasjoner validerer navn, tjenestetype, status og tidspunkt. |
| 📝 | **Logging** | Serilog skriver logger til filer i `APILogs/`. |
| 📖 | **Swagger** | Interaktiv API-dokumentasjon med støtte for JWT, i utviklingsmodus. |

**Tjenestetyper:** Assistance, Medication, Shopping, Chores, Cooking, Companionship, Transport, PersonalCare.

## Teknologi

**Frontend** (`homecare/`)

| Område | Valg |
|---|---|
| Rammeverk | React 19 + TypeScript |
| Bygg | Vite 7 |
| Ruting | React Router 7 |
| UI | Bootstrap 5, React-Bootstrap, Bootstrap Icons, Lucide, React Icons |
| Auth | `jwt-decode`, token i `localStorage`, `AuthContext` |
| Lint | ESLint 9 + typescript-eslint |

**Backend** (`api/`)

| Område | Valg |
|---|---|
| Rammeverk | ASP.NET Core Web API (.NET 8) |
| Database | SQLite via Entity Framework Core 8 (to databaser: applikasjon og auth) |
| Auth | ASP.NET Core Identity + JWT Bearer |
| Dokumentasjon | Swagger / Swashbuckle |
| Logging | Serilog (fil) |
| JSON | Newtonsoft.Json |

**Tester** (`Homecare.Tests/`): xUnit, Moq og Moq.EntityFrameworkCore.

## Arkitektur

```
┌─────────────────────────┐   HTTP + JWT   ┌────────────────────────────────────┐
│  React-frontend         │ ─────────────► │  ASP.NET Core API                  │
│  http://localhost:5173  │ ◄───────────── │  http://localhost:5169             │
└─────────────────────────┘      JSON      │                                    │
                                           │  Controllers → Repositories → EF   │
                                           └───────────────┬────────────────────┘
                                                           │
                                         ┌─────────────────┴──────────────┐
                                         │ HomecareDatabase  AuthDatabase │
                                         │ (avtaler, dager)  (brukere)    │
                                         └────────────────────────────────┘
```

Backend bruker **repository-mønsteret**: controllere snakker med `IAppointmentRepository` og `IAvailableDayRepository`, og sender data ut som **DTO-er**. Kryssopprinnelse (CORS) er åpnet for `http://localhost:5173`.

## Prosjektstruktur

```
ElderEase/
├── Homecare.sln
├── api/                          # ASP.NET Core Web API
│   ├── Controllers/              # Appointment, AvailableDay, Auth
│   ├── DAL/                      # DbContext-er, repositories, DBInit (seed)
│   ├── DTOs/                     # AppointmentDto, AvailableDayDto, LoginDto, RegisterDto
│   ├── Models/                   # Appointment, AvailableDay, AuthUser, JwtSettings
│   ├── ViewModels/
│   ├── Migrations/               # EF Core-migrasjoner (Homecare + AuthDb)
│   ├── Properties/launchSettings.json
│   └── Program.cs                # Oppsett: Identity, JWT, CORS, Swagger, Serilog
├── homecare/                     # React + TypeScript (Vite)
│   └── src/
│       ├── auth/                 # LoginPage, RegisterPage, AuthContext, ProtectedRoute
│       ├── home/                 # HomePage
│       ├── Pages/
│       │   ├── AppointmentPages/     # BookAppointmentPage, MyAppointmentsPage
│       │   └── AvailableDayPages/    # Liste, opprett, oppdater, skjema
│       ├── shared/               # NavMenu
│       └── types/                # TypeScript-typer
└── Homecare.Tests/               # xUnit-tester for controllere
```

## Kom i gang

### Forutsetninger

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js](https://nodejs.org/) (nyere LTS) og npm
- Git

### 1. Klon repoet

```bash
git clone https://github.com/hibaanabih/ElderEase.git
cd ElderEase
```

### 2. Start API-et

```bash
cd api
dotnet restore
dotnet run --launch-profile http
```

API-et starter på **http://localhost:5169** og åpner Swagger (`/swagger`). I utviklingsmodus kjøres databasemigrasjonene automatisk ved oppstart, og SQLite-databasene opprettes.

### 3. Start frontend

Åpne en ny terminal:

```bash
cd homecare
npm install
npm run dev
```

Frontend starter på **http://localhost:5173**.

> ⚠️ Frontend forventer API-et på `http://localhost:5169` (satt i `homecare/src/auth/AuthService.ts`), og API-et tillater kun kall fra `http://localhost:5173`. Behold disse portene, eller endre begge stedene.

### 4. Logg inn

Registrer en bruker på `/register`, og logg deretter inn. Passordkravene er bevisst lempelige i utvikling (minst 3 tegn).

### Konfigurasjon

API-et leser disse innstillingene (for eksempel fra `appsettings.json` eller miljøvariabler):

| Nøkkel | Beskrivelse |
|---|---|
| `Jwt:Key` | Hemmelig nøkkel for signering av tokens (minst 32 tegn) |
| `Jwt:Issuer` | Utsteder, standard `http://localhost:5169` |
| `Jwt:Audience` | Mottaker, standard `http://localhost:5173` |
| `ConnectionStrings:HomecareDbContextConnection` | SQLite-tilkobling for avtaler og ledige dager |
| `ConnectionStrings:AuthDbContextConnection` | SQLite-tilkobling for brukere |

## 🌐 API-oversikt

Alle ruter starter med `/api`. Full dokumentasjon finner du i Swagger.

### Auth — `/api/Auth`

| Metode | Rute | Beskrivelse | Krever token |
|---|---|---|---|
| `POST` | `/register` | Registrer ny bruker | Nei |
| `POST` | `/login` | Logg inn og få JWT | Nei |
| `POST` | `/logout` | Logg ut | Ja |

### Avtaler — `/api/Appointment`

| Metode | Rute | Beskrivelse |
|---|---|---|
| `GET` | `/appointmentlist` | Alle avtaler |
| `GET` | `/{id}` | Hent én avtale |
| `POST` | `/create` | Opprett avtale |
| `PUT` | `/update/{id}` | Oppdater avtale |
| `PUT` | `/cancel/{id}` | Sett status til *Cancelled* |
| `PUT` | `/complete/{id}` | Sett status til *Completed* |
| `DELETE` | `/delete/{id}` | Slett avtale |

### Ledige dager — `/api/AvailableDay` (krever token)

| Metode | Rute | Beskrivelse |
|---|---|---|
| `GET` | `/availabledays` | Alle ledige dager |
| `GET` | `/{id}` | Hent én ledig dag |
| `POST` | `/create` | Opprett ledig dag |
| `PUT` | `/update/{id}` | Oppdater ledig dag |
| `DELETE` | `/delete/{id}` | Slett ledig dag |

## Datamodell

```
AvailableDay 1 ────────< Appointment
```

**AvailableDay**

| Felt | Type | Merknad |
|---|---|---|
| `AvailableDayId` | int | Primærnøkkel |
| `Date` | DateTime | Påkrevd |
| `StartTime`, `EndTime` | string | Påkrevd, f.eks. `"08:00"` |
| `HealthcareWorker` | string | 2–50 tegn |
| `ServiceType` | string | Standard `General Care` |
| `Notes` | string? | Valgfri |

**Appointment**

| Felt | Type | Merknad |
|---|---|---|
| `AppointmentId` | int | Primærnøkkel |
| `AvailableDayId` | int | Fremmednøkkel |
| `PatientName` | string | 2–50 tegn |
| `TaskType` | string | En av tjenestetypene over |
| `AppointmentDate` | DateTime | Påkrevd |
| `StartTime`, `EndTime` | string | Påkrevd |
| `CaregiverName` | string | 2–50 tegn |
| `Status` | string | `Scheduled`, `Completed` eller `Cancelled` |

## Tester

```bash
dotnet test
```

Testprosjektet `Homecare.Tests` dekker `AppointmentController` og `AvailableDayController` med xUnit og Moq.


---

<p align="center">Laget med ❤️ for et enklere hverdagsliv</p>
