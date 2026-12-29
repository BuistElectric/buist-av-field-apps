# Buist AV Field Apps

Two web apps for Buist AV techs, published with GitHub Pages:

| App | Address | Used for |
|---|---|---|
| Start page | https://buistelectric.github.io/buist-av-field-apps/ | Links to both apps |
| Commissioning | https://buistelectric.github.io/buist-av-field-apps/commissioning/ | Equipment, tests and punch list for each room during install |
| Service Hub | https://buistelectric.github.io/buist-av-field-apps/service/ | Install and service history for every site, after handover |

The long-term plan is to merge these into one app.

## Where the data lives

**This repo is public and holds code only.** No customer or project data, and no tokens, belong here.

- **Project repos** (one private repo per job) hold the real data:
  - `project.json`, written by the Commissioning app
  - `service/site.json`, the site profile (address, contacts, network, warranty)
  - `service/log/*.md`, one file per service visit
  - `service/photos/`, photos from service visits
- **`BuistElectric/Buist-AV-Service-Hub-App`** (private) holds `data/index.json`, the saved site list the Service Hub opens with.

Each person signs in with their own GitHub token. It is stored only in their browser. Both apps share it because they are on the same address.

## How the Service Hub stays current

There are no GitHub Actions runs to pay for. When someone opens the Service Hub:

1. It shows the saved site list straight away.
2. It asks GitHub which repos changed since that list was saved, and rescans only those.
3. If the person has Write access to `Buist-AV-Service-Hub-App`, it saves the updated list back so the next person starts current.

Opening a site always loads that site's files live. **Settings → Rescan every repo** does a full check, which picks up things a push date doesn't show, such as a new `av-project` topic or a deleted repo.

A repo appears in the Service Hub when it has a commissioning file (`project.json`), `service/site.json`, or the `av-project` topic.

## Access a tech needs

- A GitHub token for BuistElectric (fine-grained with **All repositories** and Contents read/write, or a classic token with `repo`).
- Access to the project repos they work on.
- **Read** (or Write) on `Buist-AV-Service-Hub-App`. With Write, their browser also saves the refreshed site list for everyone.

## Starting a new project

- **Commissioning:** in the Commissioning app, Projects… → add the job's repo. The app creates `project.json` on the first push.
- **Service records:** `project-template/` has a sample `service/` folder (site profile, visit log template). The Service Hub's **Hand over to service** button creates `service/site.json` and the handover record for you, so copying the template is optional.
- **Sites that never went through commissioning:** in the Service Hub, **Add site** → pick the site's existing private repo and fill in what you know. It creates `service/site.json`, and you can log visits right away.
- **Changing site details later:** open the site → **Site info** or **Access and contacts** → **Edit site details**. It updates `service/site.json`. Sites still in commissioning are handed over first.
- **Issue form (optional):** to let techs log service calls as GitHub issues, copy `project-template/github-issue-template/service-call.yml` into the project repo at `.github/ISSUE_TEMPLATE/service-call.yml`.

## Publishing

GitHub Pages publishes this repo from the `main` branch (Settings → Pages → Deploy from a branch → `main`, `/ (root)`). Because the repo is public, publishing uses no paid Actions minutes. Changes are live a minute or two after you push.
