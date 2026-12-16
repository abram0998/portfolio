# Abram portfolio on Vercel

- `public/index.html`: the portfolio (static, served at `/`)
- `api/contact.js`: serverless function behind the contact form (`POST /api/contact`)

## Deploy
1. Create a free account at resend.com and make an API key.
2. Push this folder to a GitHub repo, then import it at vercel.com/new. No build command needed.
3. In Vercel, Project Settings, Environment Variables, add:
   - `RESEND_API_KEY` = your key
   - `CONTACT_TO` = okumuabraham609@gmail.com (optional, this is the default)
   - `CONTACT_FROM` = a sender on your verified domain (optional)
4. Redeploy. Test the form on the live site.

Without a verified domain, Resend only delivers from `onboarding@resend.dev` to the email you signed up with, so sign up with okumuabraham609@gmail.com.

## Local test
`npm i -g vercel`, then `vercel dev` inside this folder (add the env vars with `vercel env pull`).
