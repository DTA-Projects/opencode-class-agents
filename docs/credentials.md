# Connect the Canvas helper

[Setup](SETUP.md) · [Helper commands](../README.md#canvas-helper)

Open `canvas/.env` in a local editor. If it's missing, copy `canvas/.env.example` first. Use the address you see after signing in, leaving off the course path.

```dotenv
CANVAS_API_BASE=https://school.instructure.com
```

## Choose one credential

Use a method your school allows. Keep the value out of chat, screenshots and Git, including private repositories.

- **API token**. If your account offers **New Access Token** under **Account → Settings**, put the token in `CANVAS_API_TOKEN`.
- **Browser session**. The Node helper expects the full Cookie header value in `CANVAS_COOKIE`. In the browser's Network panel, refresh Canvas and select a request to your own Canvas domain. Under Request Headers, copy the value of `Cookie` onto one line. Omit the field name and surrounding quotes. An ellipsis means the displayed value was cut short.

The separate Python project `canvas-reader` asks for just one cookie. Its login prompt and this file use different formats.

## Verify the account

Run `node canvas.mjs whoami` from the `canvas` directory. Check the name and ID before running `node canvas.mjs courses`. If the session has expired, sign in again and update the local value.

[Continue with your first course](SETUP.md#add-a-course)
