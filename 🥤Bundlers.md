## What are bundlers?
A bundler is a development tool that combines many JavaScript code files into one file. That file is then ready for production and can be loaded into the browser.
This allows you to speed up the loading speed of an application because files do not all have to be loaded 1 by 1.

---

## Why use a bundler?
Within this project several CSS files are being used. This means that a total of several requests must be made to the server and that each request must load a CSS file separately before the page is ready. As a result, it takes longer to load the application.

You could solve this by manually combining each file into a bundle using a text editor. Then you run the bundle through a minifier service, such as [csscompressor.com](https://csscompressor.com/). But this is a tedious thing to continuously do in the development process.

A better solution would be to use a JavaScript bundler. The aim is to automate the bundling process and incorporate it into the project's development phase. The end goal is to have a readily usable bundle that is already scaled down and optimized for serving.

---

## Gulp vs Webpack
### Gulp
Gulp is a tool developed by the open source community to automate repetitive tasks in web development. In other words, Gulp is a task manager. With a single command, you can execute various tasks, such as bundling and minifying stylesheets.

![Gulp Banner](https://user-images.githubusercontent.com/89778503/161769168-807e75d1-bb06-495e-b37a-39dedb7600bc.png)

### Webpack
In short, Webpack is a bundling system. It takes all files that are somehow connected, such as CSS files, and bundles them into a single standard CSS file.

![Webpack Banner](https://user-images.githubusercontent.com/89778503/161769310-1ede48c7-f3f8-49b6-8eb3-e28cefc3bf97.png)

---

## Comparison
### Vergelijking
|Gulp	| Webpack | 
|-------|----------|
|It is not easy to redo tasks. Code needs to be written separately to redo tasks if something goes wrong the first time. |It is easy to redo tasks because all files are loaded, and it knows where it failed. |
|Configuring the Gulp application is easy because the functions are less and managed for a single application. |The configuration process is difficult because the functions are advanced. When not managed properly, the process becomes a mess. |
|Gulp manages tasks with less code and fewer plugins, handling the application in a better way. |More code and plugins are required for each task, making the system more complex. |
|The application is simple, and therefore the syntax is also simple. We can easily do the task in Gulp. Plugins are not used much, and therefore this application takes up less memory.  |The application is complex with complex processes in the system. This makes the task complicated, even if they are simple. All simple things are done using plugins, and therefore it takes time. |
|Gulp has good efficiency and faster performance because all tasks are handled and processed in memory. |Performance is not faster compared to other applications. But since it processes more applications within itself, it cannot keep tasks in memory. |
|Gulp is less used, and users do not often prefer the application. |Webpack is preferred by many users and has been around longer. The community support is also better. |
|The process flow is well managed in the system, giving the user more clarity about the processes. |The process flow is not well-controlled, and since the process is complex, the user will not easily understand the activities. |
|Gulp is a stable application and will not crash while working because it needs less memory and a smaller number of used plugins. |Webpack cannot be trusted in a stable application group because it can crash in between due to the heavy load of the application. |

---

## Conclusion
The biggest difference between Gulp and Webpack is that Gulp is primarily a task runner, while Webpack is primarily a bundler. We concluded that for our project, it would be best to use Gulp. This is because it is easier to apply and implement, and because it provides better visibility into the process. Webpack, on the other hand, was found to be more complex and harder to understand.

---

## Implementation
Now that we have chosen Gulp, our goal is to ensure that all CSS files are consolidated into one file. This will ensure faster loading times, since the server will only need to make one request. To do this, Gulp must be able to find all CSS files and then clean them up completely using `gulp-clean-css`. Then, using `gulp-concat`, the CSS will be concatenated into the smallest possible file. This file can then be called upon.
