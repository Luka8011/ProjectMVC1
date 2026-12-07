[README.md](https://github.com/user-attachments/files/35975787/README.md)
# MediCare C4 მოდელი

ASP.NET Core MVC აპლიკაცია, განთავსებული DigitalOcean Droplet-ზე.

## 1. სისტემის კონტექსტი

ვინ იყენებს სისტემას. კოდი გარე სერვისებს არ იძახებს: გადახდები მხოლოდ ბაზაში აღირიცხება.

```mermaid
%%{init: {"theme":"default"}}%%
flowchart TB
  patient["პაციენტი<br/>[ადამიანი]<br/>რეგისტრირებული, როლი 'User'"]:::person
  doctor["ექიმი<br/>[ადამიანი]<br/>როლი 'Doctor'"]:::person
  admin["ადმინისტრატორი<br/>[ადამიანი]<br/>როლი 'Admin'"]:::person
  sys["MediCare საავადმყოფოს სისტემა<br/>[პროგრამული სისტემა: ASP.NET Core MVC]<br/>ვიზიტები, რეცეპტები, ანალიზები,<br/>სამედიცინო ჩანაწერები, ინვოისები"]:::system
  patient -->|"ჯავშნის ვიზიტებს, ნახულობს შედეგებს<br/>და ჩანაწერებს, იხდის ინვოისებს"| sys
  doctor -->|"ნახულობს ვიზიტებს, წერს რეცეპტებს,<br/>ნიშნავს ანალიზებს, კითხულობს ჩანაწერებს"| sys
  admin -->|"ქმნის და ცვლის ინვოისებს,<br/>ნიშნავს გადახდილად"| sys
  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef system fill:#1168bd,stroke:#0b4884,color:#fff
  classDef comp fill:#85bbf0,stroke:#5d82a8,color:#000
  classDef db fill:#438dd5,stroke:#2e6295,color:#fff
```

## 2. კონტეინერები

რა ეშვება. ClassLibrary1 ვებ აპლიკაციაში კომპილირდება, ამიტომ ცალკე კონტეინერი არ არის.

```mermaid
%%{init: {"theme":"default"}}%%
flowchart TB
  users["პაციენტი / ექიმი / ადმინისტრატორი<br/>[ადამიანი]"]:::person
  subgraph sys["MediCare საავადმყოფოს სისტემა"]
    browser["ინტერფეისი ბრაუზერში<br/>[კონტეინერი: HTML, Bootstrap, jQuery]<br/>სერვერზე გენერირებული გვერდები"]:::system
    subgraph droplet["DigitalOcean Droplet"]
      web["ვებ აპლიკაცია<br/>[კონტეინერი: ASP.NET Core MVC, .NET 10]<br/>გვერდები, ბიზნეს ლოგიკა, ავტორიზაცია,<br/>სესია მეხსიერებაში. მოიცავს ClassLibrary1-ს"]:::system
    end
    db[("საავადმყოფოს მონაცემთა ბაზა<br/>[კონტეინერი: PostgreSQL მიგრაციებით,<br/>SQL Server Program.cs-ით]<br/>მომხმარებლები, კლინიკური და ფინანსური მონაცემები")]:::db
  end
  users -->|იყენებს| browser
  browser -->|"HTTPS, ფორმების გაგზავნა<br/>სესიისა და JWT cookie-ები"| web
  web -->|"კითხულობს და წერს<br/>[EF Core 10]"| db
  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef system fill:#1168bd,stroke:#0b4884,color:#fff
  classDef comp fill:#85bbf0,stroke:#5d82a8,color:#000
  classDef db fill:#438dd5,stroke:#2e6295,color:#fff
```

## 3. კომპონენტები

ვებ აპლიკაციის შიგნით. აპლიკაცია აგებულია MVC (Model-View-Controller) არქიტექტურით: Model არის ProjectMVC/Models და ClassLibrary1-ის ენთითები, View არის Razor გვერდები (დიაგრამაზე გამოტოვებულია), Controller არის ქვემოთ ნაჩვენები კონტროლერები. კონტროლერები როლებს სესიიდან ამოწმებენ.

```mermaid
%%{init: {"theme":"default"}}%%
flowchart TB
  browser["ვებ ბრაუზერი"]:::system
  subgraph web["ვებ აპლიკაცია: ASP.NET Core MVC, DigitalOcean Droplet-ზე"]
    auth["ავტორიზაციისა და სესიის middleware<br/>JWT cookie-დან, 30 წთ სესია"]:::comp
    subgraph identity["იდენტიფიკაცია"]
      account["AccountController<br/>რეგისტრაცია, შესვლა, გასვლა"]:::comp
      jwt["JwtTokenService<br/>ხელს აწერს ტოკენებს"]:::comp
      hasher["PasswordHasher<br/>ASP.NET Identity"]:::comp
    end
    subgraph clinical["კლინიკური"]
      doctors["DoctorsController<br/>ექიმების სია, დაჯავშნა"]:::comp
      slots["DoctorModel<br/>თავისუფალი დრო"]:::comp
      meds["MedicationController<br/>კატალოგი, რეცეპტები"]:::comp
      orders["LabOrdersController<br/>შეკვეთების სია და შექმნა"]:::comp
      results["LabResultsController<br/>შედეგების ნახვა"]:::comp
      records["MedicalRecordsController<br/>ჩანაწერების ნახვა"]:::comp
    end
    subgraph billing["ბილინგი"]
      pay["PaymentController<br/>პაციენტის ინვოისები, გადახდა"]:::comp
      adm["AdminController<br/>ინვოისების მართვა"]:::comp
    end
    home["HomeController<br/>მთავარი გვერდი"]:::comp
    ctx["HospitalDbContext<br/>EF Core, ClassLibrary1-ში"]:::comp
  end
  db[("საავადმყოფოს მონაცემთა ბაზა")]:::db
  browser -->|HTTPS| auth
  auth -->|გადამისამართება| identity
  auth -->|გადამისამართება| clinical
  auth -->|გადამისამართება| billing
  auth -->|გადამისამართება| home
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
%%{init: {"theme":"default"}}%%
erDiagram
  User |o--o{ Patient : "ანგარიში"
  User |o--o{ Doctor : "ანგარიში"
  User |o--o{ Invoice : "ინვოისის ადრესატი"
  User |o--o{ Payment : "გადამხდელი"
  Department |o--o{ Doctor : "ასაქმებს"
  Department |o--o{ Appointment : "მასპინძლობს"
  Patient |o--o{ Appointment : "ჯავშნის"
  Doctor |o--o{ Appointment : "ატარებს"
  Appointment |o--o{ LabOrder : "შეიძლება მოჰყვეს"
  Patient ||--o{ LabOrder : "ვისთვის"
  Doctor ||--o{ LabOrder : "ნიშნავს"
  LabOrder ||--o{ LabResult : "შეიცავს"
  LabTest ||--o{ LabResult : "იზომება"
  Patient |o--o{ MedicalRecord : "აქვს"
  Patient |o--o{ Prescription : "იღებს"
  Doctor |o--o{ Prescription : "გამოწერს"
  Medication |o--o{ Prescription : "გამოწერილია"
  Prescription |o--o{ Invoice : "ერიცხება"
  Patient |o--o{ Invoice : "ვალი აქვს"
  Invoice |o--o{ Payment : "იფარება" 
```

## 5. განთავსება (Deployment)

ASP.NET Core MVC აპლიკაცია განთავსებულია DigitalOcean Droplet-ზე. ჰოსტინგის ინფორმაცია პროექტის ავტორისგანაა და არა რეპოზიტორიიდან.

```mermaid
%%{init: {"theme":"default"}}%%
flowchart TB
  device["მომხმარებლის მოწყობილობა<br/>[ვებ ბრაუზერი]"]:::system
  subgraph droplet["DigitalOcean Droplet [ვირტუალური სერვერი]"]
    app["MediCare ვებ აპლიკაცია<br/>[ASP.NET Core MVC, .NET 10]"]:::system
  end
  db[("საავადმყოფოს მონაცემთა ბაზა<br/>[მდებარეობა დასაზუსტებელია]")]:::db
  device -->|HTTPS| app
  app -->|EF Core| db
  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef system fill:#1168bd,stroke:#0b4884,color:#fff
  classDef comp fill:#85bbf0,stroke:#5d82a8,color:#000
  classDef db fill:#438dd5,stroke:#2e6295,color:#fff
```

