EJS Partials:

- Partials define a reusable bundle of code in a file and include it wherever you need it
- In EJS, any JavaScript or non-HTML syntax you include in your templates is always surrounded by <% %> delimiters
- The <%- %> tags allow us to output the unescaped content onto the page
- Use - when you do not want EJS to escape your content such as when you are using any include(), if/else statements, or loops.
- EJS partials are really good to use when you are going to have repeating bits of code. Such as the header or footer of a web page! Any content that will be the same across all your web pages is an ideal candidate for a partial.