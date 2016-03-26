To all collaborators, :tada: welcome to the nteract party! :tada: @willwhitney has transferred ownership of hydrogen to the collective code constructors of nteract.

We've got a lot of packages within the nteract org that are being used to [build a new version of the notebook](https://github.com/nteract/nteract). These same packages can and should be used by Hydrogen. In order to get there, we're going to want to make some targeted refactorings, namely:

* [ ] write tests and aim for stability
* [ ] switching to async by default where possible
      * [ ] use promises
      * [ ] use observables
      * [ ] use [enchannel-zmq-backend](https://github.com/nteract/enchannel-zmq-backend) for the kernel messaging
* [ ] pure javascript, no reliance on jupyter tooling 
      * [ ] only protocols, formats, and paths - we want it to work by installing straight from Atom and never have to tell people to run `atom .` from the terminal again
      * [ ] rely on other npm packages within nteract (or elsewhere) to reduce code duplication and keep things as simple as possible
      * [x] ~~use [jmp](https://github.com/n-riesco/jmp) for the kernel messaging~~
      * [x] ~~use [transformime](https://github.com/nteract/transformime)~~
      * [ ] use [kernelspecs](https://github.com/nteract/kernelspecs)


Please, update this wiki page if you intend to work on any of the above items.

# Some Ideas

* Add a console to make execution request to the running kernel.
* Add the ability to define code cells similar to the jupyter notebook.

# Will's branches

There are three branches with Will's work to add some features to Hydrogen:

* [x] ~~[jmp](https://github.com/nteract/hydrogen/tree/jmp)~~ (already implemented)
* [ ] [rich-completions](https://github.com/nteract/hydrogen/tree/rich-completions) (See also https://github.com/jupyter/jupyter_client/issues/51 )
* [ ] [plugin-api](https://github.com/nteract/hydrogen/tree/plugin-api)
