## My Recipe for a Simple, Static Blog
*December 6, 2026*

With all that is happening at the moment in the mathematics community, the voice of professional and amateurs mathematician has never been stronger online. Moreover, I had an urge to do something "with my hands" or "in the traditional way", without relying on LLMs. I then decided to do a small project that would remind me of when I got into programming in the first place, when I was a teenager. By combining the two aforementioned situations, I got into doing a simple, minimalistic blog for my website. The blog is a _static_ website, meaning everything is client-side (HTML/CSS/JS). This allows only for limited user-interactivity, but I wanted the project to be short, and also GitHub pages are limited to static websites.

The recipe calls only for simple ingredients. Also, feel free to look at the source code available on [my Github](https://github.com/paluneau/paluneau.github.io), or by inspecting (F12) the page.

Visually, I wanted a simple page with a list of published blog posts. I have recently seen multiple websites with a _retro_/early web aesthetic ([this YouTube video](https://www.youtube.com/watch?v=RjKi64rX8w8) is a good intro to this community) and found it so refreshing that to me, having a minimalistic/early internet vibe was a must. For the body of the blog post itself, the possibility to format text/render images easily, and mostly, to render $\LaTeX$ was a necessity. I decided to opt for Markdown as it is pretty much the standard for text formatting at this point.

Each blog post consists of a single Markdown file (.md) that is hosted on the GitHub repo. Using the [marked.js](https://marked.js.org/) library, the .md file is rendered on the fly when a blog post is opened. To render $\LaTeX$ in the .md, the [KaTeX](https://katex.org/) library is used. Using a [MutationObserver](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver), every time the body of the post is updated (e.g., when a new post is loaded), KaTeX is called to compile the $\LaTeX$.

Since the .md is loaded dynamically with a user interaction, the URL is not modified when a blog post is opened. I added a button to generate a shareable link for the post. When the page is loaded, a query is passed in the URL, and is parsed to load the corresponding post. I admit that for this part, I did not know how to do this "securely", i.e., to remove the possibility for an external .md with potentially unwanted HTML in it to be loaded in the page. I asked Claude about the classical ways to do this, and I finally opted to adopt the _slug_ format for the query; everything passed in the URL must be a string composed of letters, numbers, or hyphens (using a [regex](https://ihateregex.io/)). The slug is then processed to reconstruct the path to load the right blog post.

Anyway, that's pretty much the logic behind this minimalistic blog. Feel free to give me feedback if anything comes to mind.

-- Philippe-André





