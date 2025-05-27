Layout Paragraphs are a feature in active development. For background, you may wish to see [a recent session from Stanford Web Camp which went over some of the basic information about goals and early development](https://webcamp.stanford.edu/session/layout-paragraphs-answering-the-same-questions-differently).

I'm hoping to get a whole variety of contributors, testers, and new energy to help propel this forward from here.

## Dependency on core PR

Right now the functionality depends on a PR that is open for core:

 - [Allow to specify a Layout template type](https://github.com/backdrop/backdrop-issues/issues/6808)

At a minimum you will need to be testing with that PR pulled locally. If you are able, it would also be great to get additional eyes on that PR to see if it can be cleaned up, improved, and eventually merged into core before a formal release of Layout Paragraphs.

## Layout Paragraphs Code

While in heavy development and before the feature is released, work is being done on the [2.x-layout-paragraphs](https://github.com/backdrop-contrib/paragraphs/tree/2.x-layout-paragraphs) branch in this repo. That means that you are invited to: 

 - download and test that branch, 
 - file issues (add the [Layout Paragraphs](https://github.com/backdrop-contrib/paragraphs/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22Layout%20Paragraphs%22) label please), and 
 - file PRs to that same branch.

Alternatively, you can download the branch directly into a website using the `bee` command:
```bash
bee dl paragraphs:branch:1.x-layout-paragraphs
```