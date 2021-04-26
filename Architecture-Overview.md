The Plugin has three main back-end components and one main front-end component. The back-end components are the Plugin Server, the Communication Server, and the Database Server(s). These servers are interconnected to retrieve the FASTA file for the current Component the user is viewing, perform a BLAST search, and ready the returned results for the front-end. The front-end component is an HTML page with in-built Javascript functions to check for ready results from the back-end and visualize the results once retrieved.

## Architecture Diagram
![Architecture Diagram](https://github.com/helloSeen/Plugin-Visual-GenbankLink/blob/master/wiki/diagram.jpg)

In the above diagram, the SynBioHub image on the left side is the front-end, and the pink rectangle, green diamond, and blue rectangles represent the back-end components of the plugin server, communication server, and database server, respectively.

### Flow of Information
Using the above diagram as reference, an example of the information flow is provided below:
1. SynBioHub Loads a page which has a Component type, and informs the Plugin Server.
2. The Plugin Server gets the FASTA representation of the Component, and sends this to the Communication Server.
3. The Communication Server generates a request ID for the FASTA file and responds to the Plugin Server with this ID.
4. Simultaneously:
   
   a. The Plugin Server sends its received ID to the front-end HTML file, and loads the HTML file. The HTML file now routinely queries the Communication Server to check if the results have been received via the ID.
   
   b. The Communication Server passes the FASTA file to each of the Database Servers, and waits for an acknowledgement that the Database Servers received them.

5. Each Database Server performs a BLAST search on the fragment of the NT Database they hold, and sends the top 10 matches received back to the Communication Server
6. Upon receiving all results, the Communication Server determines the top 10 best results among all Database Server responses, and queries the Entrez Database to get information on each GenBank file.
7. The Communication Server makes this data available to be read by the front-end.
8. The front-end (which was checking for available data since step 4a) now receives this data from the Communication Server, stops requesting for information, and loads the data into Plugin's page.

NOTE: Steps 4a and 4b happen in parallel, as they are handled by different servers

## Detailed Back-end Information
* [The Plugin Server](./The-Plugin-Server)
* [The Communication Server](./The-Communication-Server)
* [The Database Server(s)](./The-Database-Server)