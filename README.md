# DatingApp-net8

A dating web app built with .NET 8 and Angular 18. I built it by working through a course section by section, writing and running the code myself; the API and the client in this repo are mine.

## Stack

- API: ASP.NET Core 8, EF Core 8 on SQLite, ASP.NET Identity, JWT bearer authentication, AutoMapper, Cloudinary for photo storage
- Client: Angular 18, Bootstrap and Bootswatch, ngx-bootstrap, ngx-spinner, ngx-toastr, ng2-file-upload, ng-gallery
- Data: EF Core migrations plus seed data applied on startup

## What works

- Register and log in. ASP.NET Identity hashes the passwords and the API issues the JWT the client carries.
- Browse members, open a member profile, edit your own profile.
- Photos: upload to Cloudinary, set a main photo, delete a photo. The main photo cannot be deleted.
- Client plumbing: auth guard, unsaved-changes guard, and JWT, error and loading interceptors.
- API plumbing: a global exception middleware returning one consistent error shape, plus a buggy controller used to exercise it.

## What is not here

- Real-time messaging and the likes and matching features from the later sections of the course. The messages page in the client is a placeholder.
- Member filtering and pagination.

## Running it

1. API: cd API, fill in your Cloudinary account values and a token key in the API's appsettings files, then dotnet run. On startup it applies the EF Core migrations and seeds test users into a local SQLite file, dating.db.
2. Client: cd client, npm install, ng serve. It serves on http://localhost:4200, which the API already allows through CORS.
3. Log in with one of the seeded users listed in API/Data/UserSeedData.json.

## What it demonstrates

Full-stack delivery in one repository: a REST API with EF Core migrations and seeding, identity and JWT, a typed Angular client with guards and interceptors, and error handling that stays consistent on both sides.
