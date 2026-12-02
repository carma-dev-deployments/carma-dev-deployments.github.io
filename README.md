# carma-dev-deployments.github.io

Dashboard of the carma dev deployments: https://carma-dev-deployments.github.io/

A single static page (`index.html`) without build step or server. It reads two things in the browser:

- `deployments.json` from [carma-dev-deployments/.github](https://github.com/carma-dev-deployments/.github) via raw.githubusercontent.com: every app deployed to this organization, the carma commit it runs and its live target. The workflow `dev-deployment-overview.yml` in cismet/carma rewrites it, together with the table on the organization home page, after every Deployment run and once an hour. Reading it costs no GitHub API request.
- The latest runs of `deployment.yml` in cismet/carma from the GitHub API, one request per load.

`index.html` and `404.html` are the same files as in [carma-dev-playground-deployments.github.io](https://github.com/carma-dev-playground-deployments/carma-dev-playground-deployments.github.io); they take the organization from the host name and their texts from a small table at the top of the script. Change them in both repositories.

Other files:

- `404.html`: shown by GitHub Pages for every path without a repository behind it. When the first part of the path is the carma name of an app or the name of its live repository (for example `/stadtplan/` or `/xandride/`), it links to the dev deployment of that app.
- `fonts/`: Nunito Sans, SIL Open Font License 1.1 (`fonts/OFL.txt`)
- `vendor/qrcode.js`: QR Code Generator by Kazuhiko Arase, MIT license (header of the file)
- `cismet-wordmark-light.svg`, `cismet-wordmark-dark.svg`, `favicon.svg`: also used by the organization profile README and by the pages of [deployment_template](https://github.com/carma-dev-deployments/deployment_template), which load them root-relative from this site. Renaming them breaks those pages.

The same dashboard for pull request previews: https://carma-pr-deployments.github.io/
