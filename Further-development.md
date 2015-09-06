## Some ideas for further development

### Refactor module to provider more flexibility

Clean interfaces between sampling, storing, visualization, and control shall help with faster setup of experiments.

The structure is already present in form of the modules, but I'm aiming for a more 'formal' structure allowing transparent replacement and addition of components. For example it should be easy to replace mongodb as data store with e.g. a csv file writer, or to simply use both data stores.

Some sort of workflow comes to mind. The components shall take data as input and work on it, or provide data as output based on some sort of configuration.

### Example

One module retrieves data from Think Gear Connector and provides it an a specified format as output. A store module takes this data and writes it into a database, another module visualizes the data stream, while a third one provides some kind of statistics.
A second workflow could start with a module retrieving data from a database and feed it into analysis and visualization modules. 
An application module could control the flows and may allow to select which data to display, or to add comments to the data.