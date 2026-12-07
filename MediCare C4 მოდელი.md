[README.md](https://github.com/user-attachments/files/35976244/README.md)
[README.md](https://github.com/user-attachments/files/35975787/README.md)
# MediCare Hospital Management system C4 მოდელი

ASP.NET Core MVC აპლიკაცია, განთავსებული DigitalOcean Droplet-ზე.

## 1. სისტემის კონტექსტი

ვინ იყენებს სისტემას. კოდი გარე სერვისებს არ იძახებს: გადახდები მხოლოდ ბაზაში აღირიცხება.

```mermaid
%%{init: {"theme":"default","flowchart":{"padding":30,"wrappingWidth":600}}}%%
flowchart TB
  patient["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;პაციენტი&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;[ადამიანი]&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;რეგისტრირებული, როლი 'User'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::person
  doctor["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;ექიმი&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;[ადამიანი]&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;როლი 'Doctor'&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::person
  admin["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;ადმინისტრატორი&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;[ადამიანი]&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;როლი 'Admin'&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::person
  sys["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MediCare საავადმყოფოს სისტემა&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[პროგრამული სისტემა: ASP.NET Core MVC]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ვიზიტები, რეცეპტები, ანალიზები,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;სამედიცინო ჩანაწერები, ინვოისები&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::system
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
%%{init: {"theme":"default","flowchart":{"padding":30,"wrappingWidth":600}}}%%
flowchart TB
  users["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;პაციენტი / ექიმი / ადმინისტრატორი&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;[ადამიანი]&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::person
  subgraph sys["MediCare საავადმყოფოს სისტემა"]
    browser["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ინტერფეისი ბრაუზერში&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[კონტეინერი: HTML, Bootstrap, jQuery]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;სერვერზე გენერირებული გვერდები&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::system
    subgraph droplet["DigitalOcean Droplet"]
      web["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;ვებ აპლიკაცია&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[კონტეინერი: ASP.NET Core MVC, .NET 10]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;გვერდები, ბიზნეს ლოგიკა, ავტორიზაცია,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;სესია მეხსიერებაში. მოიცავს ClassLibrary1-ს&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::system
    end
    db[("&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;საავადმყოფოს მონაცემთა ბაზა&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[კონტეინერი: PostgreSQL მიგრაციებით,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SQL Server Program.cs-ით]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;მომხმარებლები, კლინიკური და ფინანსური მონაცემები&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;")]:::db
  end
  users -->|"იყენებს"| browser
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
%%{init: {"theme":"default","flowchart":{"padding":30,"wrappingWidth":600}}}%%
flowchart TB
  browser["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;ვებ ბრაუზერი&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::system
  subgraph web["ვებ აპლიკაცია: ASP.NET Core MVC, DigitalOcean Droplet-ზე"]
    auth["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ავტორიზაციისა და სესიის middleware&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;JWT cookie-დან, 30 წთ სესია&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
    subgraph identity["იდენტიფიკაცია"]
      account["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AccountController&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;რეგისტრაცია, შესვლა, გასვლა&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
      jwt["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;JwtTokenService&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ხელს აწერს ტოკენებს&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
      hasher["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;PasswordHasher&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ASP.NET Identity&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
    end
    subgraph clinical["კლინიკური"]
      doctors["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DoctorsController&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ექიმების სია, დაჯავშნა&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
      slots["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;DoctorModel&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;თავისუფალი დრო&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
      meds["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MedicationController&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;კატალოგი, რეცეპტები&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
      orders["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LabOrdersController&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;შეკვეთების სია და შექმნა&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
      results["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LabResultsController&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;შედეგების ნახვა&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
      records["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MedicalRecordsController&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ჩანაწერების ნახვა&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
    end
    subgraph billing["ბილინგი"]
      pay["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PaymentController&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;პაციენტის ინვოისები, გადახდა&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
      adm["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;AdminController&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ინვოისების მართვა&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
    end
    home["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;HomeController&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;მთავარი გვერდი&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
    ctx["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;HospitalDbContext&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EF Core, ClassLibrary1-ში&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::comp
  end
  db[("&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;საავადმყოფოს მონაცემთა ბაზა&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;")]:::db
  browser -->|HTTPS| auth
  auth -->|"გადამისამართება"| identity
  auth -->|"გადამისამართება"| clinical
  auth -->|"გადამისამართება"| billing
  auth -->|"გადამისამართება"| home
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
%%{init: {"theme":"default","flowchart":{"padding":30,"wrappingWidth":600}}}%%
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
%%{init: {"theme":"default","flowchart":{"padding":30,"wrappingWidth":600}}}%%
flowchart TB
  device["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;მომხმარებლის მოწყობილობა&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;[ვებ ბრაუზერი]&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::system
  subgraph droplet["DigitalOcean Droplet [ვირტუალური სერვერი]"]
    app["&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MediCare ვებ აპლიკაცია&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[ASP.NET Core MVC, .NET 10]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;"]:::system
  end
  db[("&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;საავადმყოფოს მონაცემთა ბაზა&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[მდებარეობა დასაზუსტებელია]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;")]:::db
  device -->|HTTPS| app
  app -->|EF Core| db
  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef system fill:#1168bd,stroke:#0b4884,color:#fff
  classDef comp fill:#85bbf0,stroke:#5d82a8,color:#000
  classDef db fill:#438dd5,stroke:#2e6295,color:#fff
```

