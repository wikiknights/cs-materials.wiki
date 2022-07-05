Right now, each document is written in a markdown file (making it both portable and easy to write). These markdown files are then converted to other formats via a build script. The primary tool used to convert is called pandoc, and it uses an extended version of markdown for this. So, while this is mostly markdown, you may notice some of the files have sections at the top that specify page margins and others that have `\newpage`s in there, as if it were LaTeX. This gives additional flexibility for documents where needed. Information on these extensions can be found [here](https://garrettgman.github.io/rmarkdown/authoring_pandoc_markdown.html).

*Note:* Code blocks (indicated by 3 back-ticks) can have line numbers added to the final output if the `numberLines` class is added. Notice the change in syntax if more than one class attribute is applied to a code block. (See https://pandoc.org/MANUAL.html#extension-fenced_code_attributes for more details.)

For example:
````
``` c
printf("This code block will not have line numbers.\n");
```

``` {.c .numberLines}
printf("This code block will have line numbers.\n");
```
````


When creating numbered lists of practice problems, use `@.` to number the lists. This allows new problems to be added later with automatic renumbering. (See https://pandoc.org/MANUAL.html#numbered-example-lists for more details.)

For example:
``` md
@. This is the first question.
@. This is the second question.
@. This is the third question.
```