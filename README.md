# TrackExpenses


Node.js is an open source, cross platform, javascript runtime environment that allows developers to run javascript outside the browser.
It is built on Google's v8 Javascript engine.

Javascript runtime environment is nothing but the platform that provides everything for running javascript oustide the browser.

Traditionally javascript was designed to run on web browser.

By using node.js we can run javascript outside the browser, making path for nuilding full stack  applications with javscript.


Outside the browser in the sense, server side, command line tools, terminal.

Node.js comes with node package manager (npm), which is an ecosystem of open source libraries.

Do we need node.js for developing angular applications ? 

The answer is not yes always, but often we need.

angualr cli comes from the npm ecosystem. we use angular cli for creating applications, components, services etc. It makes our work easier by bundling all the things together.

also we node.js for running typescript compiler in angualr. We use for running unittests, running the development server.

For production we can host the build contents on any server like apache or nginx, then we don't need nodejs.

But if we use SSR ( server side rendering ) in our application, then we need node.js server to also run in production.

Broswer's doesn't have access to file systems due to security reasons.

Javascript running on the browser doesn't have access to file system, operating system information but nodejs has additional api's for this "fs", "http" etc.

To run the js file using node run node app.js in terminal

ng serve runs node powered dev server that compiles in memory and provides hot reload so changes reflect instantly in the browser.

If you are working around multiple projects and if you want to switch between multiple node versions use nvm ( node version  manager)

