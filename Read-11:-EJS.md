Intro to EJS:

- Path is a built in module so it does not need to be installed in node
- Path concatenates two paths
- EJS is 'used' by your app 
- Set EJS up by using app.use()
- Request and response are objects
- Response.render takes 3 parameters: the file path as a string, an object of local variables and a callback.
- Use an ejs tag in your html to make objects render to the page
- EJS can iterate over arrays
- With EJS tags you can write for loops in your html
- Anytime a value in your html needs to be evaluated you will need to wrap it in ejs tags
- Don't use = sign in your ejs tags unless you are evaluating something. It should not be used when writing if/else statements or loops
- A partial is a bit of reusable text or code
- Layouts are not native to express
- Install layouts using npm install -S and require them in your server
- Once layouts are installed make sure to app.use(layouts)
- Layouts should be used for consistent design elements such as nav bars or footers