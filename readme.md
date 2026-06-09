# Nodemailer with Gmail OAuth2

A complete guide to sending emails in Node.js using **Nodemailer** and **Gmail OAuth2 Authentication**.

## Features

* Gmail OAuth2 Authentication
* Secure email sending
* Environment variable support
* Reusable email service
* Suitable for:

  * Email Verification
  * OTP Authentication
  * Forgot Password
  * Welcome Emails
  * Notifications

---

## Prerequisites

* Node.js installed
* Google Account
* Gmail API enabled
* OAuth2 Client ID and Client Secret

---

## Step 1: Create OAuth2 Credentials

### Enable Gmail API

1. Open Google Cloud Console.
2. Create a new project or select an existing one.
3. Navigate to **APIs & Services → Library**.
4. Search for **Gmail API**.
5. Enable it.

### Create OAuth Credentials

1. Go to **APIs & Services → Credentials**.
2. Click **Create Credentials → OAuth Client ID**.
3. Select **Web Application**.
4. Add the following Redirect URIs:

```txt
http://localhost
https://developers.google.com/oauthplayground
```

5. Copy your:

* Client ID
* Client Secret

---

## Step 2: Generate Refresh Token

1. Open OAuth 2.0 Playground.
2. Click the settings icon.
3. Enable:

```txt
Use your own OAuth credentials
```

4. Paste your:

* Client ID
* Client Secret

5. Set Access Type:

```txt
Offline
```

6. Add Gmail Scope:

```txt
https://mail.google.com/
```

7. Click **Authorize APIs**.
8. Sign in with your Google account.
9. Click **Exchange authorization code for tokens**.
10. Copy the generated Refresh Token.

---

## Installation

Initialize project:

```bash
npm init -y
```

Install dependencies:

```bash
npm install nodemailer dotenv
```

If using OAuth2 with Google APIs:

```bash
npm install googleapis
```

---

## Environment Variables

Create a `.env` file:

```env
CLIENT_ID=your-client-id
CLIENT_SECRET=your-client-secret
REFRESH_TOKEN=your-refresh-token
EMAIL_USER=your-email@gmail.com
```

---

## Project Structure

```txt
project-root/
│
├── services/
│   └── email.js
│
├── .env
├── .gitignore
├── app.js
├── package.json
└── README.md
```

---

## Email Service

Create `services/email.js`

```javascript
require("dotenv").config();
const nodemailer = require("nodemailer");

const transporter = nodemailer.createTransport({
  service: "gmail",
  auth: {
    type: "OAuth2",
    user: process.env.EMAIL_USER,
    clientId: process.env.CLIENT_ID,
    clientSecret: process.env.CLIENT_SECRET,
    refreshToken: process.env.REFRESH_TOKEN,
  },
});

transporter.verify((error) => {
  if (error) {
    console.error("Connection Error:", error);
  } else {
    console.log("Email server ready");
  }
});

const sendEmail = async (to, subject, text, html) => {
  try {
    const info = await transporter.sendMail({
      from: process.env.EMAIL_USER,
      to,
      subject,
      text,
      html,
    });

    console.log("Email Sent:", info.messageId);
  } catch (error) {
    console.error(error);
  }
};

module.exports = sendEmail;
```

---

## Sending an Email

```javascript
const sendEmail = require("./services/email");

sendEmail(
  "recipient@example.com",
  "Test Email",
  "Hello World",
  "<h1>Hello World</h1>"
);
```

Run:

```bash
node app.js
```

---

## Security Notes

Add `.env` to `.gitignore`

```gitignore
node_modules
.env
```

Never expose:

* Client ID
* Client Secret
* Refresh Token

---

## Common Errors

### Invalid Credentials

```txt
535-5.7.8 Username and Password not accepted
```

**Fix**

* Verify Client ID
* Verify Client Secret
* Verify Refresh Token
* Ensure Gmail API is enabled

---

### Invalid Grant

```txt
invalid_grant
```

**Fix**

Generate a new Refresh Token using OAuth Playground.

---

## Use Cases

* Email Verification
* OTP Emails
* Forgot Password
* Welcome Emails
* Contact Form Emails
* Notifications

---

## References

* Nodemailer Documentation
* Gmail API Documentation
* OAuth 2.0 Playground

---

## License

MIT License
