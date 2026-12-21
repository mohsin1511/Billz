BILLZO - GST billing website (internship project)
=================================================
Files
  index.html      Landing page
  login.html      Demo login (email and password are pre-filled)
  dashboard.html  Billing, inventory and reports app with demo data
  logo.svg/png    Logo and browser-tab icon

It is a static website (HTML, CSS, JavaScript). No installation needed.
Keep all files in the same folder.

RUN ON LOCALHOST
  Option 1: Double-click index.html (opens in your browser).
  Option 2: Python (recommended)
            Open a terminal in this folder and run:
              python -m http.server 8000
            Then open http://localhost:8000
  Option 3: VS Code - install "Live Server", right-click index.html,
            choose "Open with Live Server".
  Option 4: Node.js - run: npx serve

RUN ONLINE (free)
  Netlify Drop: go to app.netlify.com/drop and drag this whole folder in.
                You get a public link in seconds.
  GitHub Pages: upload the files to a GitHub repository, then open
                Settings > Pages > choose the main branch > Save.
  Vercel:       import the repository, or run "npx vercel" in this folder.

DEMO LOGIN
  Email: demo@billbook.in   Password: demo1234
  (Any valid email and a password of 4+ characters also works.)

NOTES
  - Dashboard data is saved in the browser (localStorage), so localhost and
    the online site each keep their own data.
  - Use "Reset demo data" in the dashboard to restore the sample store.
  - Fonts load from Google Fonts, so internet is needed for the best look.
