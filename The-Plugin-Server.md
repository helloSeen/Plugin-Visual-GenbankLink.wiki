The Plugin Server is the server that serves as the gateway between the front-end and the back-end. The code for it can be found in [app.py](https://github.com/helloSeen/Plugin-Visual-GenbankLink/blob/master/app.py) in the root directory of the repo. It follows the configuration for a Visual Plugin from the [SynBioHub Plugin Wiki](https://wiki.synbiohub.org/plugins/#32-basic-structure), and as such has 3 main API Endpoints which the SynBioHub page uses, as explained below:

### API Endpoints
#### `http://<base_url>/status`
This is used to determine if the Plugin is up and can be communicated with. The SynBioHub page runs this method for each page the user views
#### `http://<base_url>/evaluate`
This is used to determine if the current page the user is viewing should render the plugin. The plugin is configured to only render when the user is viewing [Components](https://dissys.github.io/sbol-owl/sbol-owl.html#ComponentDefinition) on SynBioHub, as only these can be converted into FASTA files. 
#### `http://<base_url>/run`
This is used to actually perform the plugin's functions if the user is viewing the proper page. In the case of this plugin:
1. The current file is converted into FASTA format via an HTTP GET request from the [SynBioHub API](https://wiki.synbiohub.org/api-docs/#download-fasta).
2. This file is sent to the Communication Server via an HTTP POST request. If the file was successfully sent, an ID will be returned back to the plugin. 
3. The plugin then writes into the HTML file the ID and IP address of the Communication Server, then loads the HTML file.

### Configuration
The only configuration required for this server is to set the IP Address of the Communication Server. If a static IP address is used for the Communication Server, this need only be done once. This can be done by editing the variable `commNode_url` or by placing the IP Address in the CommNodeIP.txt file (WIP).

### See also
* [Architecture Overview](./Architecture-Overview)
* [The Communication Server (WIP)](./The-Communication-Server)
* [The Database Server (WIP)](./The-Database-Server)