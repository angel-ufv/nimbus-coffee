# Nimbus Coffee — Azure Static Web Apps demo

A tiny coffee-shop website used to demonstrate **Azure Static Web Apps** (Free plan).

## What it shows

| Feature | Where |
|---|---|
| Automatic deployment on every push (GitHub Actions) | Edit `src/index.html` and commit |
| Preview environment for every pull request | Open a PR from another branch |
| Built-in login with GitHub, no backend code | `/staff/` is protected in `staticwebapp.config.json` |
| Custom 404 page | Any unknown URL, e.g. `/hello` |

## Azure settings used when creating the resource

- Plan type: **Free**
- Source: **GitHub**, branch `main`
- Build presets: **Custom**
- App location: `/src`
- Api location: *(empty)*
- Output location: *(empty)*

## Folder structure

```
src/
  index.html                  Home page (edited live in the demo)
  styles.css                  Styles
  404.html                    Custom "not found" page
  staff/index.html            Protected page, greets the signed-in user via /.auth/me
  staticwebapp.config.json    Routes, login rule and 404 rule
```
