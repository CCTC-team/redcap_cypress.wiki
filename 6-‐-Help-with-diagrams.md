The diagrams in this wiki are created with [Mermaid](https://mermaid.js.org/)

To create an image of the diagrams, Mermaid's [client tools](https://github.com/mermaid-js/mermaid-cli) can be used. For example, to create a svg file of the [sequence diagram](https://github.com/CCTC-team/redcap_cypress/wiki/4.2-%E2%80%90-Sequence-diagram-of-process), do the following;

1. install [node](https://nodejs.org/en/download)
1. install Mermaid's client tools at the command line or in powershell with `npm install -g @mermaid-js/mermaid-cli`
1. clone the wiki
1. to create a svg file of the diagram called output.svg, run 

`mmdc -i sequencediagram.md -o output.svg -t default -b transparent` 

from the folder containing the md file. Using an svg is preferable as you can zoom in without losing detail.

The sequence diagram is large and is difficult to read in github. To create a better, more usable version that can be zoomed:

1. use `git pull` to make sure you have the latest version of the wiki
1. run `mmdc -i sequencediagram.md -o output.svg -t default -b transparent` to make a local svg version of the diagram.
1. open the generated output.svg file with a browser and zoom in an out as required