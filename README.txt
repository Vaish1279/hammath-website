HAMMATH WEBSITE — UPDATED VERSION

This folder contains the redesigned static website for the existing HAMMATH website repository.

FILES
- index.html: main landing page
- how-to-play.html: gameplay explanation
- practice-guide.html: arithmetic refresher with worked examples and self-check questions
- about.html: project background
- faq.html: expanded frequently asked questions
- privacy.html, terms.html, rights.html: information and legal pages
- style.css, script.js, hammath-logo.png: shared design, interactions and logo
- robots.txt, sitemap.xml: search crawler files

GOOGLE SETUP — PRESERVED
The original Google AdSense script, Google Analytics 4 measurement ID and Google Search Console verification meta tag have been preserved exactly in index.html. The AdSense and Analytics scripts are also present in the other HTML pages. Do not delete or edit these codes unless you intentionally change the corresponding Google account setup.

PUBLISHING TO THE EXISTING GITHUB REPOSITORY
1. Download and keep a backup of the current repository before replacing files.
2. Open the existing hammath-website GitHub repository.
3. Upload the contents of this folder to the repository root (not the outer ZIP folder).
4. Replace same-name files and add the new HTML pages.
5. Commit the changes to the same branch currently connected to the existing Vercel project.
6. Wait for the existing Vercel deployment to finish, then test the home page and every navigation/footer link.

IMPORTANT CHECKS
- Game buttons still open https://hammath-game.vercel.app/
- sitemap.xml and robots.txt retain https://hammath-website.vercel.app/
- The contact email shown in the original footer has been retained: kthmcollege2@gmail.com. Confirm it is the address you want public before publishing.
- No gameplay screenshots were supplied, so this version uses the supplied logo and graphic design elements rather than invented gameplay screenshots.
- Privacy, terms and rights pages are practical website copy, not legal advice. Review them for your circumstances.
- AdSense approval is not guaranteed by a redesign. Review the live website and AdSense account status after deployment.

The HAMMATH game repository is separate. Do not upload these marketing website files into the game repository.
