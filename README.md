# Misassembled Zine submissions

The static site lives in `docs/`. Run `python3 -m http.server 8731 --bind 127.0.0.1 --directory docs` from the project directory and visit `http://127.0.0.1:8731/`. The local page embeds the live Tally form, so submitting here creates a real entry.

## Publish updates

GitHub Pages serves the `docs/` folder from `main`. Use the personal GitHub CLI profile for this checkout.

```sh
unset GH_TOKEN GITHUB_TOKEN
export GH_CONFIG_DIR="$HOME/.config/gh-personal"
gh api user --jq .login
```

Verify that the command prints `maxballison` before pushing. Use the account’s GitHub no-reply email for public commits.

## Manage submissions

Contributors can upload one file up to 10 MB, share a link or paste text. Tally displays the confirmation in the embedded form. The page also links to the [standalone submission form](https://tally.so/r/aOdVYZ).

Sign in to the personal Tally account to review entries in **Submissions**. Under **Settings → Email notifications**, **Self email notifications** sends each response to the account owner. The recipient address is configured inside Tally. [Form dashboard](https://tally.so/forms/aOdVYZ/submissions)

Setup references are available in the [Tally embed guide](https://tally.so/help/embed-your-form) and the [GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
