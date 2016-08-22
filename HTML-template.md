We use [pug](http://jade-lang.com/) for HTML template. 

## Markdown
Markdown can be used in Jade via filter (`:marked`) with the support of [marked](https://github.com/chjj/marked) and [jstransformer](https://github.com/jstransformers/jstransformer-marked). 

```jade
:marked
  # runcheck
  This is a testing site for runcheck application
```

## server side template reuse

A template can be reused via `extend`, `include`, and `mixin`. `extend` is mainly to enforce structure like a layout. `include` allow you to use a segment of template in other templates. Therefore, you might want to put a common template segment in a pug file, and include it where you need it. `mixin` helps when you need a function that generates a segment of template according to a set of parameters. You can put the `mixin`s in a pug file, and `include` the file like a library where you need them. It is a good practice to have all the dependencies except pug native in a mixin's parameter list in order to reduce global dependencies like what we do in JavaScript.    

## client side template reuse

When you need to render a block of HTML on the client side like what the server side render from a template, you can **compile** the pug template to a JavaScript file, and use it on client side. A common scenario is that a representation is rendered on the server when first loaded, and then dynamically rendered on the client side when the representation (model) is changed without a refresh. This approach helps when you want to reuse the template on both server and client sides. A build task is required for such templates. The `grunt` task `template` will compile the pug files in `views/client-side` into JavaScript files in `public/javascripts/template`. In the task, the generated JS function will be named after the pug file, for example, `change.pug` will result in a function named `changeTemplate`. 
