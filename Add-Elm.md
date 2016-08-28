# Setup Elm

This page explain how Elm Programming language has been setup inside the Phoenix Application. 

Elm is a frontend functional programming language which compiles to javascript,html and css. 

Navigate inside the *web/* directory and create a new directory called *elm* for our Elm project folder

```bash
$ mkdir web/elm
$ cd web/elm
$ touch Main.elm
```
The following instruction installs the core and html Elm Package (leave off the -y if you want to see what is happening)

```bash
elm package install -y
```

This page contents have been compiled from the following sources:

* [Phoenix Elm Part 2](http://www.cultivatehq.com/posts/phoenix-elm-2/)
* [Walkthrough introducing elm to a js web app](http://tech.noredink.com/post/126978281075/walkthrough-introducing-elm-to-a-js-web-app)
