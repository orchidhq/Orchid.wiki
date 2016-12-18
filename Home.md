Welcome to the Orchid wiki!

Features and Roadmap
- [x] Fully extensible Javadoc site generator
  - [x] This doesn't just create your Javadoc, it generates your entire project site
  - [x] Add static pages, blog posts (coming soon!), use custom templates, and much more
  - [x] All data is prefetched then rendered using Liquid, but also injected into the page as JSON so the same data can be accessed through Javascript
  - [x] All compilers, template engines, options, etc. are dynamically found and loaded at runtime. Create plugins and inject them into the tool's classpath to customize the build with your favorite tools. The core library actually does nothing in itself, as it requires a separate library to provide the compilers, which gives this tool amazing flexibility. See Orchid-Liquid for an Orchid implementation that feels very much like Jekyll. 
- [x] Fully customizable output
  - [x] Include custom assets to be injected into the final output. Assets are preprocessed with Liquid to inject configuration and data files, and then compiled with your favorite asset compiler like Sass
  - [x] Use custom layout templates and partials to make the site your own. Access all site data within and render with the Liquid templating language or Javascript
  - [x] Load configuration and data files to be sent to the renderer
  - [ ] Write your posts and pages in Markdown or HTML. You can even add custom syntax filters to enable content like the GFM tables.
- [x] Integrates well with Gradle Javadoc plugin
  - [x] Declare custom assets and content within a new Gradle sourceSet, add it to the Javadoc options, and it will automatically be compiled and included in the output. 
  - [ ] No configuration necessary. Orchid ships with a site template based on the Bootstrap documentation, but any files in your custom resources will override the defaults. Completely transform the output with very little effort, or leave it alone and use the default.
- [ ] It's like Jekyll for Javadoc
  - [x] Orchid was heavily influenced by Jekyll (commonly used to generate Github Pages sites). Many of the conventions used by Orchid can be understood by reading the Jekyll documentation.
  - [ ] Supports static pages and blog posts in the same manner as Jekyll. You can even copy your existing Jekyll pages and posts to your Orchid resources, and it will work just the same.
  - [ ] Liquid templates are rendered using variables that match and extend the standard Jekyll variables. In many cases, Jekyll layout files can be used directly in Orchid without changes.