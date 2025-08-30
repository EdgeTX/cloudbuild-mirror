# Cloudbuild Mirror

This project implements a simple Git mirror including a minimal Web frontend
aimed to be used with a local [Cloudbuild](https://github.com/EdgeTX/cloudbuild)
instance.

It uses:
- [gickup](https://github.com/cooperspencer/gickup) for Git mirroring
- [git-http-backend](https://git-scm.com/docs/git-http-backend) to serve the mirrored repositories
- [gitweb](https://git-scm.com/docs/gitweb) as a simplistic web frontend

## Usage

```console
$ git clone https://github.com/EdgeTX/cloudbuild-mirror
$ cd cloudbuild-mirror
$ docker compose up --build
```

