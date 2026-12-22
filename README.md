# PowerPoint to PDF Converter

Select a `.ppt` or `.pptx` presentation, check its name and size, and download a PDF with the same base filename. The Angular 19 client handles file selection and validation. A separate Express service uses Google Drive to import the deck as Google Slides and export it as a PDF.

| Ready to convert | File size validation |
| --- | --- |
| ![A sample PowerPoint file selected with its size shown](file-selection.png) | ![An oversized presentation rejected before upload](size-check.png) |

## How conversion works

1. [AppComponent](src/app/app.component.ts) disables the controls while a conversion is in progress. The [conversion service](src/app/services/conversion.service.ts) checks the file type and size, then posts a multipart form with the field `file` to `/api/convert`.
2. [Express and Multer](server/src/server.ts) stage the upload in `server/uploads/`. The server creates a Slides presentation in the configured Google account, waits two seconds and requests a PDF export.
3. The browser checks for `application/pdf` and downloads the response as a Blob. The server attempts to delete the temporary Drive file and local files after delivery or on error.

**File limits.** The active client and server accept an input up to 50 MiB. [Google Drive limits exported content to 10 MB](https://developers.google.com/workspace/drive/api/reference/rest/v3/files/export), so a valid upload can still fail during export. Use a small, non-sensitive deck for the first test.

## Run locally

Use Git, Node.js 22 and npm. The interface runs independently of the conversion service.

```sh
git clone https://github.com/BAHER1088/PowerPoint-to-PDF-converter.git
cd PowerPoint-to-PDF-converter
npm ci
npm start
```

Open [localhost:4200](http://localhost:4200) and select a presentation to see its size. To enable downloads, configure the API below.

### Configure Google Drive

1. Enable the Google Drive API in a Google Cloud project. Configure the consent screen and a web OAuth client with a registered redirect URI.
2. Follow Google's [OAuth web server guide](https://developers.google.com/identity/protocols/oauth2/web-server) to authorize a test account with offline access. Request [the `drive.file` scope](https://developers.google.com/workspace/drive/api/guides/api-specific-auth) for files the app creates. The server expects an existing refresh token and has no sign-in route.
3. Create `server/.env` with values from the same OAuth client and authorization flow. Keep this file private.

```dotenv
PORT=3000
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
GOOGLE_REDIRECT_URI=your_registered_redirect_uri
GOOGLE_REFRESH_TOKEN=your_refresh_token
```

### Start the conversion API

In a second terminal at the repository root, run

```sh
cd server
npm ci
npm run build
npm start
```

The API creates its upload directory on startup. Keep the browser on `http://localhost:4200` to match the server's allowed origin.

**Check the connection.** An empty `POST` to `http://localhost:3000/api/convert` returns HTTP 400 with `No file uploaded`. To test the full flow, select a one-slide presentation and click **Convert to PDF**. Open the downloaded PDF and check the layout and fonts. All conversions use the server's configured Drive account.
