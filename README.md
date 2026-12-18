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

## Run

```bash
dotnet restore
dotnet run --project Sending-Emails
```

Then open the URL printed in the console and go to `/swagger`. To send a real email, use the "send-welcome-message" endpoint first: it needs no upload and no local template path fiddling.

## Built with

- ASP.NET Core Web API with controllers
- MailKit and MimeKit for the SMTP connection and message building
- Swashbuckle for the OpenAPI document and Swagger UI
- A single HTML email template in `Templates/EmailTemplate.html`

## Screenshot

![Screenshot](Screenshot%202024-09-13%20044231.png)
