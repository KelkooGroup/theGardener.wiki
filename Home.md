# the Gardener

## the Teaser

With BDD (Behavior Driven Development) : 
* the product owner and the developers really understand each other's
* the overall development time is faster
* the team is confident about its product and its development

The idea: what we want to do?

Several use cases are poorly addressed :
* Support the collaboration between Developers and Product Owner during the specification stage
* Give an easy access to the generated documentation

![](https://github.com/KelkooGroup/theGardener/blob/master/doc/images/bdd_worflow_without_the_gardener.png?raw=true)

Let's create a web application to address them:

![](https://github.com/KelkooGroup/theGardener/blob/master/doc/images/bdd_worflow_with_the_gardener.png?raw=true)


## the Name
  
the Gardener : he's taking care of your features

Why ? The technology behind the BDD features is mainly driven by https://cucumber.io/. So it's a joke, the gardener is taking care of the plants, is taking care of the cucumbers, is taking care of your features.

As the main purpose of the application is to do a workflow so that Product Owner and Developers can write and iterate on a feature with several scenarios we can see that as little cucumbers that are growing....

## the Plan

* Main planned features
   * Show features in a pretty way
      * the features themselves
      * be able to decorate features so that the presentation is more userfriendly
      * a map of the scenarios included in a feature based on annotations (abstraction level / nomal, limit, error cases)
   * Easy access to those features : 
      * several hierarchy to navigate to features : technical view, business view...
      * search based on annotation or on free text
   * Feature edition in collaboration
      * be able to create and edit features
      * be able to assign feature for review 
      * dasboard with draft features to be reviewed
