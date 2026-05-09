- Explain how source CSS, JavaScript, and static resources become browser-ready assets.
- Connect this page to the build system chapter.
- Even non-compiled static assets need copying to the web root.

## What gets compiled or copied

- SCSS or other stylesheet preprocessors.
- JavaScript source.
- Images and static resources.

## Development workflow

- Explain how WebEngine doesn't dictate a build tool.
- Defaults use npm to install sass, esbuild - but this is down to the developer to decide.
- Explain watch mode versus one-off builds.
- Explain how build output reaches the public web root.

## Production workflow

- Explain running builds as part of deployment.
- Encourage deterministic, repeatable asset preparation.
- Disable source maps for compiled languages in production.

*****

Next, let's learn about [[testing WebEngine applications]].
