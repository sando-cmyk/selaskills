# Sela Skills

The landing page for https://selaskills.com. It introduces Craig (Sando) Sanders’ *SELA* Founder’s Edition and directs readers to https://selattm.com/ for the book and Sela Implementation Exam.

The site is static and needs no build step. Serve the `public/` directory to preview it.

## Firebase Hosting

From the repository root, run the following using the Firebase CLI signed in to the Google account with deployment access to the `selaskills` project.

```sh
firebase deploy --only hosting --project selaskills
```

Firebase Hosting is configured for the `selaskills` site.
