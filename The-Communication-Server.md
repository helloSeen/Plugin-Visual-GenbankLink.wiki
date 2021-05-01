The Communication Server is the server that serves as the gateway between the Plugin Server and the Database Servers. The code for it can be found in [comm_server.py](https://github.com/helloSeen/Plugin-Visual-GenbankLink/tree/master/CommunicationServer) in the `CommunicationServer/` directory. This server consists of a class to keep track of active plugin queries, functions to get GenBank data from GenBank page Accession IDs, and API Endpoints for data transfer. Each of these are described in detail below.

### The `QueryTracker` class
This class keeps track of all active queries made to the Communication Server for FASTA files. It consists of 3 main objects:
1. `query_process_list`

   This is a list containing the IDs for each active process. Each entry in the list    represents an active process, and the ID in the list is used for data retrieval later. If there is available space, the list's entry is -1.

2. `query_process_queue`

   This is a queue (implemented via a list) containing any requests that exceed the maximum number of requests that can be serviced at once. Each entry in the queue is stored as a dict with the process's ID and the FASTA file to be processed. Once space is freed in the process list, requests from the queue will automatically be processed.

3. `query_process_results`

   This is a list of lists of the same size as the `query_process_list`. Each entry in the `query_process_list` has its results from the database servers stored in `query_process_results` at the same index as its id in the `query_process_list`.

It has many methods used to manipulate its entries that represent the process of adding new processes to the queue, storing the results, checking the status of a given process, etc. Please see the source code for all of the methods.

### API Endpoints
#### `http://<base_url>/status`
This is used to determine if the server is up and can be communicated with.

#### `http://<base_url>/plugin_request`
This is called by the Plugin Server with a POST request sending the raw FASTA file. This FASTA file is then passed on to each of the database servers via a POST request to each db server.

#### `http://<base_url>/node_data/<qid>`
This is called by a Database Server when it is finished processing data. <qid> is the qid of the data being received.

#### `http://<base_url>/plugin_poll/<qid>`
This is called by the HTML/Javascript page, and is used to check if the results are ready to be read. If they are ready to be read, the results are sent over as a response to this request, and that entry is removed from the QueryTracker instance.

### Configuration
There are two files used for configuration:

1. DBIPs.txt

   * This file stores each of the IP addresses of the database nodes. They should be separated by a newline (LF or CRLF is fine).
2. Entrez_User_Info.json

   * This file stores the user's email and Entrez API key. If you do not have/do not wish to provide these, they are technically optional, but highly recommended. To add them, simply add your email and API key as strings in their corresponding locations in the JSON file. For more information about Entrez API Keys, see [this link](https://ncbiinsights.ncbi.nlm.nih.gov/2017/11/02/new-api-keys-for-the-e-utilities/).

### See also
* [Architecture Overview](./Architecture-Overview)
* [The Plugin Server](./The-Plugin-Server)
* [The Database Server (WIP)](./The-Database-Server)