# Kagenti documentation using Hugo

This repo contains the [Kagenti](https://github.com/kagenti/kagenti) web site.  The site is a [Hugo](https://gohugo.io/) static site with the [Docsy](https://www.docsy.dev/) theme.

## Running the website locally

Building and running the site locally requires a recent `extended` version of
[Hugo](https://gohugo.io). You can find out more about how to install Hugo for
your environment in our
[Getting started](https://www.docsy.dev/docs/getting-started/#prerequisites-and-installation)
guide.

PostCSS will be needed to run.  Install with

```bash
npm install
```

Once you've made your working copy of the site repo, from the repo root folder, run:

```bash
hugo server
```

## Running a container locally (deprecated)

You can run this site inside a [Docker](https://docs.docker.com/) container,
the container runs with a volume bound to the `docsy-example` folder. This
approach doesn't require you to install any dependencies other than
[Docker Desktop](https://www.docker.com/products/docker-desktop) on Windows and
Mac, and [Docker Compose](https://docs.docker.com/compose/install/) on Linux.

1. Build the docker image

   ```bash
   docker-compose build
   ```

1. Run the built image

   ```bash
   docker-compose up
   ```

   > NOTE: You can run both commands at once with `docker-compose up --build`.

1. Verify that the service is working.

   Open your web browser and type `http://localhost:1313` in your navigation
   bar, This opens a local instance of the Kagenti homepage. You can now
   make changes to the Kagenti site and those changes will immediately show up
   in your browser after you save.

### Cleanup

To stop Docker Compose, on your terminal window, press **Ctrl + C**.

To remove the produced images run:

```bash
docker-compose rm
```

For more information see the [Docker Compose documentation][].

## Troubleshooting

## Credits

This site was created using https://github.com/google/docsy-example as a template.

<!-- cSpell:ignore hugo docsy TOCSS -->
