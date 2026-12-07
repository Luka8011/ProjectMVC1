[README.md](https://github.com/user-attachments/files/35976116/README.md)


[README.md](https://github.com/user-attachments/files/35975787/README.md)
# MediCare C4 მოდელი

ASP.NET Core MVC აპლიკაცია, განთავსებული DigitalOcean Droplet-ზე.

## 1. სისტემის კონტექსტი

ვინ იყენებს სისტემას. კოდი გარე სერვისებს არ იძახებს: გადახდები მხოლოდ ბაზაში აღირიცხება.

```mermaid
flowchart TB
  patient["Patient<br/>[Person]<br/>Registered user, role 'User'"]:::person
  doctor["Doctor<br/>[Person]<br/>Role 'Doctor'"]:::person
  admin["Admin<br/>[Person]<br/>Role 'Admin'"]:::person
  sys["MediCare hospital system<br/>[Software System: ASP.NET Core MVC]<br/>Appointments, prescriptions, labs,<br/>medical records, invoicing"]:::system
  patient -->|"Books appointments, views results<br/>and records, pays invoices"| sys
  doctor -->|"Views appointments, prescribes,<br/>orders lab tests, reads records"| sys
  admin -->|"Creates and edits invoices,<br/>marks them paid"| sys
  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef system fill:#1168bd,stroke:#0b4884,color:#fff
  classDef comp fill:#85bbf0,stroke:#5d82a8,color:#000
  classDef db fill:#438dd5,stroke:#2e6295,color:#fff
```

## 2. კონტეინერები

რა ეშვება. ClassLibrary1 ვებ აპლიკაციაში კომპილირდება, ამიტომ ცალკე კონტეინერი არ არის.

```mermaid
flowchart TB
  users["Patient / Doctor / Admin<br/>[Person]"]:::person
  subgraph sys["MediCare hospital system"]
    browser["Web browser UI<br/>[Container: HTML, Bootstrap, jQuery]<br/>Server-rendered pages"]:::system
    subgraph droplet["DigitalOcean Droplet"]
      web["Web application<br/>[Container: ASP.NET Core MVC, .NET 10]<br/>Pages, business logic, auth,<br/>in-memory session. Includes ClassLibrary1"]:::system
    end
    db[("Hospital database<br/>[Container: PostgreSQL per migrations,<br/>SQL Server per Program.cs]<br/>Users, clinical and billing data")]:::db
  end
  users -->|Uses| browser
  browser -->|"HTTPS, form posts<br/>session and JWT cookies"| web
  web -->|"Reads and writes<br/>[EF Core 10]"| db
  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef system fill:#1168bd,stroke:#0b4884,color:#fff
  classDef comp fill:#85bbf0,stroke:#5d82a8,color:#000
  classDef db fill:#438dd5,stroke:#2e6295,color:#fff
```

## 3. კომპონენტები

ვებ აპლიკაციის შიგნით. აპლიკაცია აგებულია MVC (Model-View-Controller) არქიტექტურით: Model არის ProjectMVC/Models და ClassLibrary1-ის ენთითები, View არის Razor გვერდები (დიაგრამაზე გამოტოვებულია), Controller არის ქვემოთ ნაჩვენები კონტროლერები. კონტროლერები როლებს სესიიდან ამოწმებენ.

```mermaid
flowchart TB
  browser["Web browser"]:::system
  subgraph web["Web application: ASP.NET Core MVC on a DigitalOcean Droplet"]
    auth["Auth and session middleware<br/>JWT from cookie, 30 min session"]:::comp
    subgraph identity["Identity"]
      account["AccountController<br/>Register, login, logout"]:::comp
      jwt["JwtTokenService<br/>Signs tokens"]:::comp
      hasher["PasswordHasher<br/>ASP.NET Identity"]:::comp
    end
    subgraph clinical["Clinical"]
      doctors["DoctorsController<br/>Directory, booking"]:::comp
      slots["DoctorModel<br/>Free time slots"]:::comp
      meds["MedicationController<br/>Catalog, prescriptions"]:::comp
      orders["LabOrdersController<br/>List and create orders"]:::comp
      results["LabResultsController<br/>View results"]:::comp
      records["MedicalRecordsController<br/>View records"]:::comp
    end
    subgraph billing["Billing"]
      pay["PaymentController<br/>Patient invoices, pay"]:::comp
      adm["AdminController<br/>Invoice management"]:::comp
    end
    home["HomeController<br/>Landing page"]:::comp
    ctx["HospitalDbContext<br/>EF Core, in ClassLibrary1"]:::comp
  end
  db[("Hospital database")]:::db
  browser -->|HTTPS| auth
  auth -->|Routes to| identity
  auth -->|Routes to| clinical
  auth -->|Routes to| billing
  auth -->|Routes to| home
  account --> jwt
  account --> hasher
  doctors --> slots
  account --> ctx
  slots --> ctx
  doctors --> ctx
  meds --> ctx
  orders --> ctx
  results --> ctx
  records --> ctx
  pay --> ctx
  adm --> ctx
  ctx -->|SQL| db
  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef system fill:#1168bd,stroke:#0b4884,color:#fff
  classDef comp fill:#85bbf0,stroke:#5d82a8,color:#000
  classDef db fill:#438dd5,stroke:#2e6295,color:#fff
```

## 4. კოდი: მონაცემთა მოდელი

ClassLibrary1-ის ენთითები და მათ შორის კავშირები.

```mermaid
erDiagram
  User |o--o{ Patient : "account of"
  User |o--o{ Doctor : "account of"
  User |o--o{ Invoice : "billed to"
  User |o--o{ Payment : "made by"
  Department |o--o{ Doctor : employs
  Department |o--o{ Appointment : hosts
  Patient |o--o{ Appointment : books
  Doctor |o--o{ Appointment : attends
  Appointment |o--o{ LabOrder : "may lead to"
  Patient ||--o{ LabOrder : for
  Doctor ||--o{ LabOrder : orders
  LabOrder ||--o{ LabResult : contains
  LabTest ||--o{ LabResult : "measured by"
  Patient |o--o{ MedicalRecord : has
  Patient |o--o{ Prescription : receives
  Doctor |o--o{ Prescription : writes
  Medication |o--o{ Prescription : "prescribed in"
  Prescription |o--o{ Invoice : "charged by"
  Patient |o--o{ Invoice : owes
  Invoice |o--o{ Payment : "settled by"
```

## 5. განთავსება (Deployment)

ASP.NET Core MVC აპლიკაცია განთავსებულია DigitalOcean Droplet-ზე. ჰოსტინგის ინფორმაცია პროექტის ავტორისგანაა და არა რეპოზიტორიიდან.

```mermaid
flowchart TB
  device["User device<br/>[Web browser]"]:::system
  subgraph droplet["DigitalOcean Droplet [Virtual server]"]
    app["MediCare web application<br/>[ASP.NET Core MVC, .NET 10]"]:::system
  end
  db[("Hospital database<br/>[Location to be confirmed]")]:::db
  device -->|HTTPS| app
  app -->|EF Core| db
  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef system fill:#1168bd,stroke:#0b4884,color:#fff
  classDef comp fill:#85bbf0,stroke:#5d82a8,color:#000
  classDef db fill:#438dd5,stroke:#2e6295,color:#fff
```

