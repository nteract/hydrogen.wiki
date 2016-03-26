At the time of this writing, most of code in Hydrogen is undocumented.

This wiki page will collect some of the notes I write when I work on Hydrogen.

The notes are grouped by the Hydrogen version when they were written, since at this stage of rapid development, the notes are bound to become obsolete very quickly.

# v0.8.0

## Language and Kernel names

I have identified three sources of language and kernel names:
- `@editor.getGrammar().name`
- the `language` property in a kernel spec
- the `display_name` property in a kernel spec

Most of the code ensures the names are lower case.

KernelManager keeps a list of running kernel indexed the `language` in the kernel spec (as of v0.8.0 this language name is lower case).

## Kernel messages

One thing that complicates the interaction between Kernel and all the other classes is that Kernel transforms Jupyter messages into an intermediate object of the form:

```coffeescript
                result =
                    data:   'ok'
                    type:   'text'
                    stream: 'status'
```

In future PRs, I'm planning to get rid of these intermediate objects where possible.