# brucelane-apex

https://brucelane.fr on GitHub Pages: every page sends the visitor to the same path on https://www.brucelane.fr
(the site itself is an Azure Static Web App). GitHub Pages holds the bare name only because it gives it a free
certificate while the DNS stays at IONOS (A/AAAA records of `@` to GitHub Pages; mail records untouched).
`404.html` is the same page, so deep links redirect too.
