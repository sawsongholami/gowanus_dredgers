# Decisions

Decisions for this repo, newest first (rule 22 in the user manual). How the code works
lives in the [README](README.md); open items in [TODO.md](TODO.md). Entries dated before
2026-12-11 were moved here from the README, with the date each first appeared there.

## 2026-12-30: Urban Data Response should own the hosting accounts

- **Decision:** the plan is a full handover to Urban Data Response (UDR): the GitHub repo
  with its daily load, Supabase, Render and the Google sign-in project all move to UDR's
  accounts, with the app at `dredgers.urbandataresponse.org`. It still needs the project
  lead's agreement, and nothing moves before that.
- **Why:** UDR offered to host and maintain the dashboard. One clear owner, and it no
  longer depends on the maintainer's personal accounts.
- **Trade-off:** UDR will hold the Dredgers' unpublished Duro data and CWQT data that
  belongs to another organisation, which is why the project lead is asked first.
- **Turned down:** the Dredgers owning the accounts with UDR maintaining them, which
  TODO.md had recommended.
- The steps are in [TODO.md](TODO.md).

## 2026-12-11: The PyCharm `.idea/` folder stays out of git

- **Decision:** `.idea/` is no longer tracked, and `.gitignore` ignores it. Each computer
  keeps its own copy.
- **Why:** it names a Python interpreter set up in one PyCharm install ("Python 3.9
  (gowanus_dredgers)"), which another computer won't have. User manual rule 23 keeps
  local setup out of repos.
- **Side effect:** when a checkout that still tracks `.idea/` pulls this change, git
  deletes those files from its disk. PyCharm rebuilds the folder; pick the interpreter
  again once on each computer.

## 2026-11-11: Workflow files are edited on GitHub, not pushed

- **Decision:** the GitHub token agents use has no `workflow` scope, so a push touching
  `.github/workflows/` is rejected. Workflow changes are made by hand on GitHub instead
  (the steps are in the README's "Operating notes").
- **Why:** rather than give the token more rights. A security choice, made by the
  maintainer.

## 2026-11-11: Swim standards follow New York State's bathing-beach rules

- **Decision:** with the project lead: 10 NYCRR Subpart 6-2 (also NYC's). No single
  sample over 104 MPN, and a 30-day geometric mean of five or more samples no higher than
  35. Geometric means also get CWQT's rating: good (35 or less), advisory (up to 104) or
  poor (over 104), as on their charts page.
- **Replaced:** an earlier 110 MPN line labelled as EPA's Beach Action Value.
- All standards live once, in `app/standards.py`.

## 2026-11-11: The viewer list stays apart from the public Privacy page

- **Decision:** the "Who can see this" page stays admin-only; Privacy describes the list
  in general terms.
- **Why:** the viewer page shows real email addresses, while Privacy has to be open to
  anyone for Google sign-in.

## 2026-11-11: Every download retries

- **Decision:** loaders download through `data_import/web.py`, which retries timeouts
  and temporary server errors (waiting 0, 10, 20, 40 s) and gives each download a time
  limit.
- **Why:** an Open-Meteo timeout failed that day's weather step in the daily load.

## 2026-11-11: The Harbor Survey is always aqua

- **Decision:** DEP's Harbor Survey is always the third palette colour (aqua), on every
  chart, so it reads as the same source everywhere.

## 2026-11-10: The build swaps Streamlit's tab icon

- **Decision:** Render's build runs `app/install_tab_icon.py`, which copies the
  Dredgers' icon over Streamlit's own file in the installed package.
- **Why:** Streamlit's page arrives with its own icon and only switches to the app's
  `page_icon` once the app has run, so a slow start, or Safari, showed Streamlit's logo.
- **Trade-off:** editing an installed library is normally avoided, since an upgrade can
  quietly undo it. Here every build reruns the script, it fails the build if the file
  moves, and `tests/test_tab_icon.py` checks the same. The worst case is the old
  behaviour.

## 2026-11-10: Bacteria are summarised with the geometric mean

- **Decision:** Enterococcus is summarised with the geometric mean, not the median.
- **Why:** it's the convention for Enterococcus.

## 2026-11-03: One Streamlit app with Google sign-in, not a public and a private pair

- **Decision:** the plan was a public Streamlit app and a private one. What got built is
  one app in `app/`, where Google sign-in decides which pages a viewer sees. The static
  page in `dashboard/` is the public-page option; the app is the team dashboard.

## 2026-11-03: The public page is static

- **Decision:** the public dashboard is plain files (`dashboard/`), not a Streamlit app.
- **Why:** Streamlit is a server. To put it on the Urban Data Response site you'd host
  it elsewhere and embed it in an iframe: something to keep running, paid for and
  patched, and the free tier sleeps when idle. A static page drops into any CMS or web
  host, costs nothing, can't leak a credential, and has no runtime to maintain.
  Streamlit earns its server on the private side, where interactivity and per-viewer
  access matter. Hand-written D3 wasn't worth it for standard charts.

## 2026-11-03: The static page's data stays out of git until publishing is approved

- **Decision:** the generated `dashboard/data/` is git-ignored.
- **Why:** this repo is public, and those files summarise the Dredgers' unpublished Duro
  data and CWQT data that belongs to another organisation. They go in only once the
  project lead approves publishing.

## 2026-11-03: The team app is hosted on Render, not Streamlit Community Cloud

- **Decision:** Render, connected through a GitHub App installed on this one repo.
- **Why:** Community Cloud deploys only through a GitHub sign-in that grants it admin
  rights over webhooks on every repo the account administers, plus read access to its
  organisations, with no way to narrow it. On an account that also belongs to a work
  organisation, that reaches into the employer's repos. A security choice.
- **Trade-off:** Render's free tier sleeps after about 15 idle minutes, so the first
  visit after a quiet spell takes ~30 seconds.

## 2026-11-03: The access gate is in the app, not the host

- **Decision:** the app's own check is the only barrier in front of the data.
- **Why:** normally the host blocks strangers before they reach the app, and the app
  checks again. Here that host-level gate is either paid (Streamlit allows one private
  app, invite-only through its website) or needs a Google Workspace organisation (Cloud
  Run's IAP). A security choice; the README's "Who sees what" lists the safeguards this
  calls for.

## 2026-11-03: Google sign-in stays in Testing, not published

- **Decision:** the Google sign-in project stays in Testing.
- **Why:** Google then refuses sign-in to anyone not on its test-user list, a second
  lock in front of the app's own viewer list. A security choice.
- **Trade-off:** each viewer is added and removed in both places, and test users see a
  one-time "Google hasn't verified this app" screen. Publish only if the list outgrows
  hand upkeep (cap: 100 test users); the viewer list alone still guards the data.

## 2026-11-03: Duro is a finished dataset

- **Decision:** the sonde broke and no replacement is planned, so `duro` (Aug 21, 2023
  to Oct 18, 2024) is a finished historical dataset. One last check is in
  [TODO.md](TODO.md).

## 2026-09-16: The R scripts in Drive are retired

- **Decision:** the scripts in Drive's `R_scripts/` are no longer used. The Duro
  combine, label and filter script is fully superseded by `duro.py` and the
  `duro_filtered` view.
- **Not to revive:** the weather import script's manually pasted spreadsheet. Its
  wind-name to degrees mapping is worth porting (in [TODO.md](TODO.md)).

## 2026-09-16: Weather comes from Open-Meteo's ERA5 reanalysis

- **Decision:** hourly weather from Open-Meteo (free, no key), modelled on a grid, not
  measured at the canal (see the README's "Data quirks" for what that means).
- **If canal-local rain ever matters:** switch to gauge data (NOAA NCEI, Central Park,
  the gauge CWQT uses) rather than hunting a nearer grid cell: at ~9 km resolution a
  closer cell would feel better without being more local. Don't revive the KNYGOWAN6
  Weather Underground route: the API costs money and the old manual workflow was
  error-prone by its author's own admission.

## 2026-09-16: Rainfall accumulation is computed, never stored

- **Decision:** `weather` holds hourly rain only; the `rain_windows` view computes the
  24/48/72-hour totals.
- **Why:** the windows stay tunable, and no column can go stale.

## 2026-09-16: RTA1 turbidity loads from the GRT transcription, cautiously

- **Decision:** the RTA1-era PDFs can't be scraped (their tables are images), so RTA1
  loads from `GRT_Reports.xlsx`, someone's transcription of them, with
  `together_data.xlsx` filling its Feb to Mar 2024 hole. Only the two `together_data`
  columns that match the transcription exactly are loaded.
- **Not merged:** RTA1 `n_3sb` and RTA2 `n3sb` stay separate until someone confirms
  they're the same instrument.

## 2026-09-16: The database password was rotated after a near miss

- **What happened:** a commit once hardcoded the database password. It was amended before it
  was ever pushed, pushed history holds no secrets, and the Supabase password was
  rotated anyway, so the string in older local git objects is dead.
