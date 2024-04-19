The diagrams in this wiki are created with [Mermaid](https://mermaid.js.org/)

To create an image of the diagrams, Mermaid's [client tools](https://github.com/mermaid-js/mermaid-cli) can be used. For example, to create a png file of the [sequence diagram](https://github.com/CCTC-team/redcap_cypress/wiki/4.2-%E2%80%90-Sequence-diagram-of-process), do the following;

1. install [node](https://nodejs.org/en/download)
1. install Mermaid's client tools at the command line or in powershell with `npm install -g @mermaid-js/mermaid-cli`
1. clone the wiki
1. to create a png file of the diagram called output.png, run `mmdc -i sequencediagram.md -o output.png -t dark -b transparent` from path of the md file