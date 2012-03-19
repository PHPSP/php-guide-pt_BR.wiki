## Workflow

In general, all development happens in master and topic branches. When changes are ready for publishing they are merged into gh-pages. GitHub processes new content and then automatically publishes it.

In order to contribute, please, do the following.

* [Fork the project](http://help.github.com/fork-a-repo/)
* Clone down your fork
* Create a topic branch to contain your change ( git checkout -b my_awesome_feature )
* Add some code
* Push the branch up ( git push origin my_awesome_feature )
* [Send a Pull Request](http://help.github.com/send-pull-requests/)

## Project layout and details

On the whole project follows standart [jekyll project layout](https://github.com/mojombo/jekyll/wiki/usage).

Each certification section is presented as category. Each subsection is a post (placed in _post directory).

Pygments is used for code highlighting.

Each post should have following variables in YAML Front Matter:

* title – post/page title
* permalink - uri of the page in the format "/:category/:title.html". Spaces a replaced with dashes "-".
* layout - usually it is "post"
* category - post category correlates with section of ZCE Exam

## Content

Original guide was structured in Google Docs and then published as [pdf](http://victimofbabylon.com/zce-php-53-study-guide). While the content transfer is happening, original doc is [available for anybody](https://docs.google.com/document/d/1GiLHFPV9dvLLsQfPj1f0WzYD1kBZ_EdAhspcxEEMWys/edit).

In order to help transfer contents from doc to this guide, please, do the following:

* Choose subsection to transfer
* Create an issue with subsection title in it and state that you are working on it.
* Format content using markdown as described earlier
* Send Pull Request
* Profit!