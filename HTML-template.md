We use [jade](http://jade-lang.com/) for HTML template. 

Markdown can be used in Jade via filter (`:marked`) with the support of [marked](https://github.com/chjj/marked) and [jstransformer](https://github.com/jstransformers/jstransformer-marked). 

```jade
:marked
  # runcheck
  This is a testing site for runcheck application
```