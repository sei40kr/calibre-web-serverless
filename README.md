# Calibre-Web Serverless

> [!WARNING]
> This project is under active development and many features are not yet implemented.

A modern, serverless reimplementation of [Calibre-Web](https://github.com/janeczku/calibre-web) built with Next.js and TypeScript.

## Screenshots

<table>
  <tr>
    <td align="center">
      <a href="docs/images/library.png"><img src="docs/images/library.png" alt="The library dashboard: a grid of book covers with a bookshelf sidebar" width="420"></a><br>
      <sub>Library</sub>
    </td>
    <td align="center">
      <a href="docs/images/book-details.png"><img src="docs/images/book-details.png" alt="The details page of Alice's Adventures in Wonderland, with its cover, rating, tags, reading progress, description and metadata" width="420"></a><br>
      <sub>Book details</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="docs/images/edit-metadata.png"><img src="docs/images/edit-metadata.png" alt="The metadata editor for a book, with its cover and fields for title, authors and series" width="420"></a><br>
      <sub>Edit metadata</sub>
    </td>
    <td align="center">
      <a href="docs/images/fetch-metadata.png"><img src="docs/images/fetch-metadata.png" alt="The fetch-metadata dialog listing candidate editions from Google Play Books, each with a cover, author, year and a Use this button" width="420"></a><br>
      <sub>Fetch metadata from the internet</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="docs/images/reader.png"><img src="docs/images/reader.png" alt="The built-in reader showing a page of The Metamorphosis" width="420"></a><br>
      <sub>Built-in reader</sub>
    </td>
  </tr>
</table>

## Why Not Calibre-Web?

Calibre-Web does the job well. This project exists because of what running it costs and demands, not because of what it does:

- **The stack has aged** — Python/Flask with server-rendered templates and a jQuery-era frontend, and no static typing to lean on. Reading the code and changing it safely costs more than it should.
- **You pay for an instance around the clock** — tending a library takes a few minutes at a time: upload a book, correct its metadata, send a file to a reader. Because it is not serverless, the instance has to stay up and billing through all the hours in between.
- **TLS on a single instance is awkward** — for one long-lived instance, the major cloud providers offer few managed certificate options. You end up either paying for a load balancer to sit in front of it or renewing certificates yourself.
- **The library sits on ephemeral storage** — a Calibre library on an instance disk has no redundancy and needs a backup story of its own. Pointing it at NFS makes it durable but slow, and a grid of cover images makes that latency impossible to miss.

## Why This Project?

Reading happens on a dedicated e-reader; the web app is only needed for those brief moments in between. A serverless architecture fits that shape:

- **Reduce costs** — Pay only for actual usage, not idle time
- **Ensure reliability** — Leverage managed services (Firebase) for affordable, redundant storage
- **Improve maintainability** — Use static typing with TypeScript for safer code, and leverage a modern tech stack to minimize codebase size
- **Provide a refined UI** — Deliver a modern, polished user experience

## Goals

Cover the Calibre-Web features that fit a serverless app, built on modern web technologies. [Comparison with Calibre-Web](#comparison-with-calibre-web) records the decision for each feature.

## Tech Stack

- **Framework**: Next.js (App Router), React
- **UI**: Chakra UI, Emotion
- **Forms**: react-hook-form
- **Backend**: Firebase (Auth, Firestore, Storage)
- **Language**: TypeScript
- **Testing**: Vitest, Playwright, Storybook
- **Linting/Formatting**: Biome

## Setup

### Prerequisites

- [Nix](https://nixos.org/download/) with flakes and [direnv](https://direnv.net/): `direnv allow` enters the devshell — bun, a headless JDK for the Firebase emulators, and Chromium for the E2E tests — and loads the development environment variables.
- Without Nix, install those yourself: bun, a JDK (the Firestore and Storage emulators run on Java), and Chromium for `bun run test:e2e`.

### Local development

```bash
direnv allow   # or: nix develop
bun install
bun run dev
```

`bun run dev` bundles the Cloud Functions, starts the Firebase emulators, seeds them, and serves the app on <http://localhost:3000>. Nothing talks to a real Firebase project, so no account or credentials are needed. Sign in as `test@example.com` / `password123`; [docs/seeding.md](docs/seeding.md) covers the rest of the seeded library.

### Stabilizing the metadata search locally

The "fetch metadata from the internet" feature calls the Google Books API. Without an API key it falls back to the public, IP-rate-limited quota and quickly returns `429`, which makes local verification flaky. For stable local testing, set a Google Books API key in `.envrc.local` (gitignored):

```bash
# .envrc.local
export GOOGLE_BOOKS_API_KEY=your-google-books-api-key
```

`.envrc` sources `.envrc.local` automatically — run `direnv allow` after creating it. The key is only needed locally; deployed environments read it from Secret Manager.

### Deploying

Everything the deployed environments need is Terraform (`terraform/`): the Firebase projects, Firestore, Cloud Storage, Identity Platform, App Check, the functions' IAM and secrets, and the Workload Identity Federation that the GitHub Actions deploy authenticates with. It describes one deployment target, a single GCP project; a personal deployment needs just that.

Before the first apply you need, outside Terraform:

- A GCP project linked to a billing account (2nd-gen Cloud Functions need the Blaze plan), with Owner for your account. Terraform configures the project but does not create it.
- A GCS bucket for the Terraform state.
- [Terraform](https://developer.hashicorp.com/terraform/install) 1.5 or later and the [gcloud CLI](https://cloud.google.com/sdk/docs/install), signed in with `gcloud auth application-default login`. The Nix devshell provides neither.

Then:

1. Copy `terraform/terraform.tfvars.example` to `terraform.tfvars` and fill it in.
2. Run `terraform init -backend-config="bucket=<your tfstate bucket>"`, then `terraform apply`. It writes `web/.env.production` (gitignored: it holds your project's client config) and outputs the Workload Identity provider and the deploy service account.
3. Set these variables on the `production` GitHub environment, then run the Deploy workflow:

   | Variable                   | Value                                               |
   | -------------------------- | --------------------------------------------------- |
   | `WIF_PROVIDER`             | the `wif_provider` output                           |
   | `FIREBASE_SERVICE_ACCOUNT` | the `service_account_email` output                  |
   | `FIREBASE_PROJECT_ID`      | the project ID                                      |
   | `WEB_ENV`                  | the contents of the generated `web/.env.production` |

4. Create your account in the Firebase console under **Authentication → Users → Add user**. Sign-up is disabled on purpose: the web API key ships in the client, so open sign-up would let anyone mint an account.

To try changes before they reach production, apply the same configuration to a second project as a `staging` target: put its values (including `environment = "staging"` and, if you like, a test user) in `staging.tfvars`, and apply it in a workspace of the same name so the two states stay apart:

```bash
terraform workspace new staging   # once; `terraform workspace select staging` afterwards
terraform apply -var-file=staging.tfvars
```

It writes `web/.env.staging`, which goes into a `staging` GitHub environment the same way. Setting the repository variable `DEPLOY_STAGING_ON_PUSH` to `true` then deploys it on every push to `master`.

App Check enforcement takes effect the moment `terraform apply` creates it; from then on a deployed web build without the site key is locked out. A new deployment is safe in the order above, since nothing is deployed yet and the first deploy carries the key. To add App Check to a target that already serves a client:

1. `terraform apply -target=local_file.dotenv` creates the key and writes the env file without enforcing anything.
2. Update `WEB_ENV` and deploy.
3. Run the full `terraform apply`.

[docs/security.md](docs/security.md) covers what App Check adds.

## Comparison with Calibre-Web

Not every Calibre-Web feature belongs in a serverless app where each account owns its own library. Each row records what this project does about one feature.

✅ shipped · 🟡 partly shipped · 🗓️ planned · ❌ not planned · — not offered

### Library

| Feature                            | Calibre-Web | This project | Notes                                                                                                            |
| ---------------------------------- | :---------: | :----------: | ---------------------------------------------------------------------------------------------------------------- |
| Upload books                       |     ✅      |      ✅      | Several files at once, in a background queue that resumes uploads interrupted mid-transfer                       |
| Multiple formats per book          |     ✅      |      ✅      | EPUB, PDF, MOBI, AZW, AZW3, CBZ, FB2, TXT                                                                        |
| Book details page                  |     ✅      |      ✅      |                                                                                                                  |
| Delete books                       |     ✅      |      ✅      |                                                                                                                  |
| Bookshelves                        |     ✅      |      ✅      |                                                                                                                  |
| Share bookshelves                  |     ✅      |      🗓️      | Read-only, with other accounts on the same deployment                                                            |
| Filter and sort                    |     ✅      |      🟡      | Filters on only one of author, tag and language at a time, a Firestore query limit                               |
| Text search                        |     ✅      |      🗓️      | By title and author, in the web app and the OPDS catalog                                                         |
| Advanced search                    |     ✅      |      ❌      | Exclusions, date ranges and description search do not map onto Firestore queries; the filter covers everyday use |
| Category list pages                |     ✅      |      ❌      | The filter's author, series, publisher, tag and language pickers do the same job                                 |
| Duplicate detection on upload      |      —      |      🗓️      |                                                                                                                  |
| Bulk edit and merge books          |     ✅      |      ❌      | Editing one book at a time is enough for a personal library                                                      |
| Manual order within a bookshelf    |     ✅      |      ❌      | Bookshelves sort like the library; membership is stored on each book, so a custom order needs a new data model   |
| Discover, Hot and download history |     ✅      |      ❌      | Of little use in a personal library; sorting by recently read and Continue reading cover it                      |
| Archive books                      |     ✅      |      ❌      | Bookshelves and read status already organize the library                                                         |

### Metadata

| Feature                            | Calibre-Web | This project | Notes                                                                                             |
| ---------------------------------- | :---------: | :----------: | ------------------------------------------------------------------------------------------------- |
| Edit metadata                      |     ✅      |      ✅      |                                                                                                   |
| Manage covers                      |     ✅      |      ✅      | Including custom cover upload                                                                     |
| Extract metadata on upload         |     ✅      |      🟡      | EPUB, PDF and CBZ; MOBI, AZW, AZW3 and FB2 planned                                                |
| Fetch metadata from the internet   |     ✅      |      🟡      | Google Play Books only; Japanese sources and ComicVine planned                                    |
| Custom columns                     |     ✅      |      🗓️      |                                                                                                   |
| Embed metadata in downloaded files |     ✅      |      🗓️      | EPUB only                                                                                         |
| Convert between formats            |     ✅      |      ❌      | Send to Kindle accepts EPUB, and keeping a Calibre container around does not fit a serverless app |
| Import a Calibre library           |     ✅      |      🗓️      | Metadata, covers, files and custom columns from `metadata.db`                                     |

### Reading

| Feature                | Calibre-Web | This project | Notes                                                                                             |
| ---------------------- | :---------: | :----------: | ------------------------------------------------------------------------------------------------- |
| In-browser reader      |     ✅      |      🟡      | EPUB (including vertical writing), PDF and CBZ; TXT planned; CBR, CBT, DJVU and audio not planned |
| Read and unread status |     ✅      |      ✅      |                                                                                                   |
| Reading progress       |     ✅      |      ✅      | Resumes where you left off and estimates the reading time left                                    |
| Download books         |     ✅      |      ✅      |                                                                                                   |

### Devices and integrations

| Feature                          | Calibre-Web | This project | Notes                                                                                                                                                                               |
| -------------------------------- | :---------: | :----------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| OPDS catalog                     |     ✅      |      🟡      | All books and bookshelves, authorized per app through OAuth; search and author, series and tag feeds planned; publisher, language, rating, format and read-status feeds not planned |
| Send to e-reader by email        |     ✅      |      🗓️      |                                                                                                                                                                                     |
| Kobo sync                        |     ✅      |      ❌      | It mimics Kobo's undocumented store API; Kobo devices can read the OPDS catalog through KOReader                                                                                    |
| Magic link sign-in for e-readers |     ✅      |      ❌      | Devices use the OPDS catalog, authorized per app through OAuth                                                                                                                      |
| Send to Gemini Notebook          |      —      |      🗓️      | Formerly NotebookLM                                                                                                                                                                 |

### Accounts

| Feature                               | Calibre-Web | This project | Notes                                                                                                 |
| ------------------------------------- | :---------: | :----------: | ----------------------------------------------------------------------------------------------------- |
| Sign in and reset password            |     ✅      |      ✅      |                                                                                                       |
| Manage your account                   |     ✅      |      ✅      | Change the email and password; unlike Calibre-Web, also delete your own account with its library      |
| Users, roles and permissions          |     ✅      |      ❌      | Each account owns its own library, so there is no shared library to grant permissions on              |
| Public registration and guest access  |     ✅      |      ❌      | Whoever deploys it creates the accounts; open sign-up would let strangers add to their storage bill   |
| Social login                          |     ✅      |      🗓️      |                                                                                                       |
| LDAP and reverse-proxy authentication |     ✅      |      ❌      | Firebase Authentication has no LDAP, and nothing sits in front of Firebase Hosting to vouch for users |
| Two-factor authentication             |      —      |      🗓️      |                                                                                                       |
| Passkeys                              |      —      |      🗓️      | Waits for Firebase Authentication to support them                                                     |
| UI translations                       |     ✅      |      🗓️      | Japanese                                                                                              |

### Administration

| Feature                                                                           | Calibre-Web | This project | Notes                                                                                                                                              |
| --------------------------------------------------------------------------------- | :---------: | :----------: | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Admin settings, self-update, log viewer, scheduled tasks and Google Drive storage |     ✅      |      ❌      | Terraform holds the settings, CI deploys updates, Cloud Logging keeps the logs, Cloud Scheduler runs the tasks and Cloud Storage holds the library |

## License

[MIT](LICENSE)
