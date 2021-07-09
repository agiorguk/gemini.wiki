# HTML preview
You can preview an HTML page by giving it to https://htmlpreview.github.io/?

e.g. https://htmlpreview.github.io/?https://github.com/agiorguk/gemini/blob/main/pending/datasets.htm

Of course, this can't locate the AGI stylesheets, so it doesn't look as it will do once embedded in their site. It's OK with a 'local' external CSS (e.g Gemini.css at the same place in the repository).

Except, the 'gemini-expander' & 'readmore' effects don't work - presumably they're in the https://ajax.googleapis.com/ajax/libs/jquery/1.12.4/jquery.min.js file & this preview doesn't like that?

Note: on the AGI site, BlueStar actually use their CMS to embed "Gemini.css" in each page - but leave the link to try & import it as well (which it can't, because it's not there!)