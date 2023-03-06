The official Gemini documentation is written in asciidoc and parsed into html using asciidoctor. The html is parsed from the .asciidoc files in the docs folder, and is updated using a GitHub action that runs automatically when there is a commit to the repository. There are separate branches for development ('dev') and released ('main').

The html is served using github pages, as follows:
* dev: https://agiorguk.github.io/gemini-dev/
* main: https://agiorguk.github.io/gemini/

# File structure

The file structure within the docs folder is as follows:

* Root docs folder: contains the main .asciidoc (or .adoc) files
* snippets: contains the xml snippets used for code examples
* partials: contains the pages for individual elements that are used to generate the overall datasets and services pages
* includes: contains a global asciidoc configuration file (note there's an includes sub-folder in the partials folder too, for more specific configuration)
* assets: contains fonts and css

## Specifics on datasets and services

These are built from the individual files in the partials folder using the `include::` directive. Where content differs between datasets and services, an asciidoctor conditional pre-processor is used to determine which content to use, based on the directive `ifdef::variant-dataset[]` or `ifdef::variant-service[]` and the corresponding processing attribute `-a variant-dataset` or `-a variant-service`.

# How to Update

There are two approaches to updating the documentation, depending on whether you wish to edit the files on your local machine or whether you wish to edit the files on GitHub.

## Editing locally

### Prerequisites

* Git and docker on your local computer
* Access to a command prompt
* A GitHub account

Clone this repository and switch (checkout) the dev branch. Navigate to the docs folder and make your changes. Save your file and preview your changes by running the following docker command, which will generate the dataset version of the html:
```
docker run --rm -v $(pwd):/documents/ asciidoctor/docker-asciidoctor asciidoctor -a docinfo1 -a stylesheet=./assets/gemini.css -a variant-dataset *.adoc
```

Note that the first time you run this command it will take a while because it will need to download the asciidoctor docker container. Subsequent runs will be much quicker. Note also that any problems (such as syntax errors) will be output to your command line.

If you need to see a change to the services version then run the same command but substituting `-a variant-service`.

You can now see your changes by opening the generated html files in a web browser. Once you are happy with your changes:

* Stage the changed files (using `git add`),
* Commit them (using `git commit -m"your commit message"`),
* Push them to the dev branch (using `git push origin dev`)

It will take a few minutes for the github action to run, but then your changes should be visible at https://agiorguk.github.io/gemini-dev/

## Editing on GitHub

### Prerequisites

* A GitHub account

Log in to GitHub with your GitHub account and switch to the dev branch of this repository:
![image](https://user-images.githubusercontent.com/1544849/212674734-b2e9d710-3c40-4aac-8d43-70532a8fe306.png)

Navigate to the docs folder and select the file you wish to change. Then select the pencil icon to start editing it:
![image](https://user-images.githubusercontent.com/1544849/212675189-5eafd071-dce9-47e2-ac65-e9df2111f2bb.png)

The editing interface shows the file in unparsed asciidoc format for you to edit, plus a preview tab and a button to cancel changes. Note that the preview tab will not include the full styling:
![image](https://user-images.githubusercontent.com/1544849/212675639-6112a285-9028-40fc-a5bf-ff8c5018a5a7.png)

When you have finished making your changes and have previewed them to ensure there are no obvious errors, scroll to the bottom of the page and provide an informative title and description for the change. Choose the option to commit directly to the dev branch.
![image](https://user-images.githubusercontent.com/1544849/212676408-2c8c5d46-ca81-4ee2-8fa1-d1657b53df13.png)

It will take a few minutes for the github action to run, but then your changes should be visible at https://agiorguk.github.io/gemini-dev/

## Styling

The global styling is included in the css, then the text is marked up to show the elements that need styling. There's a good reference to the syntax at https://docs.asciidoctor.org/asciidoc/latest/syntax-quick-reference/ otherwise have a look at the raw version of a page like https://raw.githubusercontent.com/agiorguk/gemini/dev/docs/partials/keyword.asciidoc to see the markup conventions that we're using in this repository.

## Reconciling the live branch from the dev branch

The live (main) branch is protected from accidental commits. To push changes to it, you need to submit a pull request from the dev branch that will need to be reviewed by another member of the team before it can be merged. You can assign a reviewer as part of the submission process.
(To be completed)

## Information on security keys used in GitHub actions

Since it's not possible to re-use deploy keys, there are different ways of authenticating the live and dev workflows:

### Live

* Uses a deploy key referenced as "secrets.ACTIONS_DEPLOY_KEY"
* Uses an ssh private/public key pair
* See repository settings -> deploy keys for the public key and repository settings -> secrets and variables setting for the private key

### Dev

* Uses a personal access token referenced as "secrets.API_TOKEN_GITHUB"
* API tokens are generated in a user's personal profile -> settings -> developer settings -> personal access tokens (classic)
* Generate one without an expiry date!
* See repository settings -> secrets and variables





