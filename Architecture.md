Saibaba Vinayakaya Namaha!
------- ------------------

Building react components is one thing. Building applications that use react components is another thing. Since react is the `V`, it can be theoretically used in any UI architectural model. However, Facebook, the creators of react, have proposed a model to help build react applications. `Flux`. Flux in my opinion is a mental model. A way of answering questions such as:

* Where do i store application state (data)?
* How do the views get data and interact with the elements that store the application data?
* How to manage application state changes?

### The flux elements aka flux players

* Actions
* Action Creators
* Dispatcher
* Stores
* Views
* 

### To flux or not to flux - That is the question!

Since the flux documentation and examples are a little obscure, people have had a lot of issues understanding or mapping the mental model out clearly. The prescription does not have any rules, any constraints. It just demonstrates how data should flow and names its players.

As a result many have made attempts to redefine or atleast make this mental model simpler. Either by imposing certain constraints or by smoothing out the vocabulary. A great list of such thinkers and their models has resulted in confusion. Confusion as to whether use flux or one of these variants.

* Reflux
* Fluxxor
* Flummox
* NuclearJS
* Fluxible
* Redux

and the list grows. Many have since redux started appreciating its principles and have taken it as a defacto standard for building react based applications.

However it is important to note that all these variants are flux based. They are children to say the least of this mother.
