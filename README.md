# Sending Emails

A small ASP.NET Core Web API that sends email through your own SMTP account. It covers the three things most apps need: a plain message, an HTML message built from a template, and file attachments.

## Endpoints

| Method | Route | Input | What it does |
| --- | --- | --- | --- |
| POST | `/api/Email/send-mail` | multipart form: `EmailTo`, `Subject`, `Body`, optional `Attachments` files | Sends one email, with the uploaded files attached |
| POST | `/api/Email/send-welcome-message` | JSON: `Username`, `Email` | Loads `Templates/EmailTemplate.html`, fills in the `[username]` and `[email]` placeholders and sends the result as a welcome email |

Swagger is enabled in Development, so you can try both endpoints from the browser at `/swagger`.

## Requirements

- .NET SDK 11 or newer
- An SMTP account. The defaults point at Gmail (`smtp.gmail.com`, port 587, STARTTLS), which needs an app password rather than the account password.

## Configure

Fill in `Sending-Emails/appsettings.json` under `EmailSettings`:

```json
"EmailSettings": {
  "Host": "smtp.gmail.com",
  "Port": 587,
  "Email": "your-email",
  "Password": "your-email-app-password",
  "DisplayName": "Your Name"
}
```

`DisplayName` is the name the recipient sees next to the address.

## Run it with Docker

```bash
cp .env.example .env      # then fill in a real mailbox
docker compose up --build
```

Open **http://localhost:8080/swagger** and try `send-welcome-message`. Nothing else needs to be installed.

The SMTP settings come from the environment (`.env` is read by compose and is git-ignored); nothing is baked into the image. Gmail needs an app password rather than the account password. The container runs as a non-root user on port 8080, and compose leaves the environment at Development so the Swagger UI is on; set `ASPNETCORE_ENVIRONMENT=Production` to turn it off.

## Run it without Docker

```bash
dotnet restore
dotnet run --project Sending-Emails
```

Then open the URL printed in the console and go to `/swagger`. To send a real email, use the "send-welcome-message" endpoint first: it needs no upload and no local template path fiddling.

## Built with

- ASP.NET Core Web API with controllers
- MailKit and MimeKit for the SMTP connection and message building
- Swashbuckle for the OpenAPI document and Swagger UI
- A single HTML email template in `Templates/EmailTemplate.html`, copied into the publish output so it exists in the container
- Docker: multi-stage build, non-root runtime, compose with the mail settings passed as environment variables

## Screenshot

![Screenshot](Screenshot%202024-09-13%20044231.png)
