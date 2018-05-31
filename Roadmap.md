The release cycle will be more quicker than before, when between 5 to 10 bugs are ready to ship, i will submit a new patch version.

The list of features wanted by users is [here](https://github.com/compodoc/compodoc/issues?q=is%3Aissue+is%3Aopen+label%3A%22Type%3A+Enhancement%22)

Here are notes about next minor releases :

- [1.1.0](https://github.com/compodoc/compodoc/milestone/2) : better menu for components and modules, see discussion here : https://github.com/compodoc/compodoc/issues/145 https://github.com/compodoc/compodoc/issues/233
[features](https://github.com/compodoc/compodoc/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20-label%3A%22Type%3A%20Enhancement%22%20milestone%3A%221.1.0%22) and [bugs](https://github.com/compodoc/compodoc/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20-label%3A%22Type%3A%20Bug%22%20milestone%3A%221.1.0%22)
- [1.2.0](https://github.com/compodoc/compodoc/milestone/3) : better main graph with rewrite using d3.js + dagre
[features](https://github.com/compodoc/compodoc/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20-label%3A%22Type%3A%20Enhancement%22%20milestone%3A%221.2.0%22) and [bugs](https://github.com/compodoc/compodoc/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20-label%3A%22Type%3A%20Bug%22%20milestone%3A%221.2.0%22)
- [1.3.0](https://github.com/compodoc/compodoc/milestone/9) : PDF export | UML support
[features](https://github.com/compodoc/compodoc/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20-label%3A%22Type%3A%20Enhancement%22%20milestone%3A%221.3.0%22) and [bugs](https://github.com/compodoc/compodoc/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20-label%3A%22Type%3A%20Bug%22%20milestone%3A%221.3.0%22)

Here is a list of issues grouped by main source of problem : 

- Compodoc doesn't support imports, so dynamic variable inside metadatas could break the generation :
Metadatas
~~https://github.com/compodoc/compodoc/issues/320~~
~~https://github.com/compodoc/compodoc/issues/94~~
~~https://github.com/compodoc/compodoc/issues/298~~
Routes
~~https://github.com/compodoc/compodoc/issues/216~~
~~https://github.com/compodoc/compodoc/issues/51~~
Ok for dynamic import on routes configuration simple keys like path, redirectTo, outlet.
Others routes configuration like children etc has to be analysed to find dynamic imports too.
- Modules graph is hard to read, or breaks with a huge list of modules and components :
https://github.com/compodoc/compodoc/issues/234
- Typescript parsing issue with @ 
https://github.com/compodoc/compodoc/issues/304
https://github.com/compodoc/compodoc/issues/391
https://github.com/compodoc/compodoc/issues/270