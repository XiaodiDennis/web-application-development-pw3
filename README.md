# Waymark · Practical Work 3

Web Application Development · Travel wishlist

Add, edit, delete and filter destinations. The summary counts visible places and days. The list is saved as JSON under `waymark.places` for this origin.

## Run

From this directory with Node.js and npm installed:

```sh
npx http-server . -p 8000 -c-1
```

Open [localhost:8000](http://localhost:8000/).

## Destination rules

Name: 2–80 characters. Country: 2–60. Both need a letter. Duration: 1–90 whole days. Stage: saved, planned or visited. A name and country together must be unique, ignoring case.
