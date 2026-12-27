# What is this project?
This is a simple web app to showcase interesting projects with:
- ![Python](https://img.shields.io/badge/Python-yellow?logo=python)
- ![JavaScript](https://img.shields.io/badge/JavaScript-teal?logo=javascript)
### Frameworks 
* ![React](https://img.shields.io/badge/React-blue?logo=react)
* ![FastAPI](https://img.shields.io/badge/FastAPI-pink?logo=fastapi)
* ![Flask](https://img.shields.io/badge/Flask-green?logo=flask)
* ![Streamlit](https://img.shields.io/badge/Streamlit-white?logo=streamlit)

### AI Tools
- ![Openai](https://img.shields.io/badge/OpenAIAgentsSDK-red?logo=openai)

## GitHub Pages site

<https://ilyan146.github.io/my_portfolio/> is the static site in `static_html/`. Every push to `master` publishes it.

To preview it, open `static_html/index.html` in a browser.

- **Add a project:** in `static_html/more-projects.html`, copy an `<article class="project">` block in the relevant category and change the link, date, one-sentence highlight and tags. Keep the short preview in `static_html/index.html` representative of the collection.
- **Feature a project:** place an `<article class="post">` in `#projects` in `static_html/index.html` in display order, removing any duplicate from `more-projects.html`. Copy `single.html` to a new page in `static_html/` and update its metadata, walkthrough, diagram, design choices and tools. Put images in `static_html/images/`. Link the title, image and **How it works** button to the page; only link **Source code** to a public repository.
- **Update the profile:** edit `static_html/skills.html`, `static_html/about.html` or `static_html/contact.html`. Add skills as `<li>` items in the relevant group and link to a project that demonstrates them.
- **Change navigation:** keep the header links and slide-out menu in sync across all pages in `static_html/`. The site uses plain HTML without a build step.
- **Change the styling:** edit `assets/css/custom.css`. `main.css` is the original template.





