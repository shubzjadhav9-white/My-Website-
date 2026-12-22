# White Bell Global — website package

This folder contains the extracted multi-page HTML website, its local CSS/JavaScript and image assets, plus a Vercel serverless enquiry endpoint. It is separate from the existing React/Vite project so it can be reviewed without replacing the current app.

## Files
- `index.html` and route folders: 15 HTML routes (including the 404 page).
- `assets/css/styles.css`: responsive styles.
- `assets/js/main.js`: shared navigation and contact-form behaviour.
- `assets/images/`: image assets extracted from the original preview file.
- `api/enquiry.js`: sends the form enquiry to the business inbox through Resend and attempts a visitor confirmation email.

## Email setup required before the form can send
1. Create a Resend account and verify a domain you control.
2. In the Vercel project settings, add these Environment Variables for the environment you intend to use:
   - `RESEND_API_KEY` — secret API key from Resend.
   - `RESEND_FROM_EMAIL` — a sender address on the verified domain, e.g. `White Bell Global <enquiries@your-verified-domain.com>`. Replace this example with your actual verified sender.
   - `ENQUIRY_TO_EMAIL` — optional; defaults to `shubham@whitebellglobal.com`.
3. Redeploy after setting the variables. Never put the Resend API key in HTML or JavaScript.
4. Submit a test enquiry and confirm both the business notification and visitor acknowledgement.

## WhatsApp
The existing site has a floating WhatsApp chat link and a WhatsApp option in the contact form. They currently point to `+91 9595202302`. These links open a visitor-initiated chat; they do not send the submitted form data to WhatsApp automatically. Automatic WhatsApp notifications require a separate WhatsApp Business Platform/API integration and approved configuration.

## GitHub / Vercel caution
Upload this folder as `standalone-html-site/` in the existing repository if you want to keep the current React/Vite app untouched. Do not replace the repository-root `index.html`, `package.json`, or `vercel.json`. To deploy this version later, create/use a Vercel project whose Root Directory is `standalone-html-site`. This package has not been deployed.

## QA notes
- The extracted source contains 15 routes, 129 embedded image assets, responsive CSS breakpoints, and a contact form that posts to `/api/enquiry`.
- The form backend is included, but email sending will remain inactive until the Resend environment variables above are configured.
- Test at desktop and mobile viewport sizes, check every image and route, and verify the real sender domain before production launch.
