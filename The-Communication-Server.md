The Communication Server is the server that serves as the gateway between the Plugin Server and the Database Servers. The code for it can be found in [app.py](https://github.com/helloSeen/Plugin-Visual-GenbankLink/blob/master/CommNode/app.py) in the `CommNode/` directory. This server consists of a class to keep track of active plugin queries, functions to get GenBank data from GenBank page Accession IDs, and API Endpoints for data transfer. Each of these are described in detail below.

### The `QueryTracker` class
This class keeps track of all active queries made to the Communication Server for FASTA files. It consists of 3 main objects:
1. `query_process_list`

   This is a list containing the IDs for each active process. Each entry in the list    represents an active process, and the ID in the list is used for data retrieval later. If there is available space, the list's entry is -1.

2. `query_process_queue`

   This is a queue (implemented via a list) containing any requests that exceed the maximum number of requests that can be serviced at once. Each entry in the queue is stored as a dict with the process's ID and the FASTA file to be processed. Once space is freed in the process list, requests from the queue will automatically be processed.

3. `query_process_results`
