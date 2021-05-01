### GenBank Plugin Setup

NOTE 1: These instructions assume a Windows environement for the local computer running the plugin server, and a linux AWS EC2 environment for the Database and Communication servers.

**NOTE 2: AWS Instances can charge you money if you stray past the free-tier instances/limits. Please be aware of this if you choose to try this!**

#### Datbase Servers (AWS Instances)

**Perform the following for each Database Server**

1. Note the Public IP Address of the instance. This can be found by running

    `curl http://169.254.169.254/latest/meta-data/public-ipv4`

2. Enter `Final_Project_SynBioHubDBLinkPlugins/Code/GenBank_Plugin/` and run 
   
   `git clone https://github.com/watturkara/EC552_Project_DBLink_Plugin.git`

3. Enter `Final_Project_SynBioHubDBLinkPlugins/Code/GenBank_Plugin/` and run
    
    `pip3 install -r requirements.txt`
 
4. Enter `DatabaseServer/`

5. Run the following to get and extract the database (replace $1 with whatever partition of the database you wish to install):
   
    ```
    # Gets necessary packages
    yum install -y git, wget

    pip3 install -r "requirements.txt"

    # Sets up blast directories
    cd $HOME 
    sudo mkdir bin blastdb queries fasta results blastdb_custom

    # Pulls data fragment
    cd blastdb
    wget https://ftp.ncbi.nlm.nih.gov/blast/db/nt.00.tar.gz
    wget "https://ftp.ncbi.nlm.nih.gov/blast/db/nt.{$1}.tar.gz"
    tar -xvf *.tar.gz
    rm *.tar.gz

    echo "Installation complete"

    ```

#### Communication Server (AWS Instance)

1. Note the Public IP Address of the instance. This can be found by running

    `curl http://169.254.169.254/latest/meta-data/public-ipv4`

2. On your AWS instances, run 
   
   `git clone https://github.com/watturkara/EC552_Project_DBLink_Plugin.git`

3. Enter `Final_Project_SynBioHubDBLinkPlugins/Code/GenBank_Plugin/` and run
    
    `pip3 install -r requirements.txt`

4. Enter `CommunicationServer/`

5. Run `pip3 install -r requirements.txt` inside this folder
6. Edit `DBIPs.txt` and put a list of all Database Server Public IP addresses **separated by newlines and nothing else**
7. Edit `Entrez_User_Info.json` and enter your email and Entrez API key (if you have one, otherwise leave as is)
   

#### Plugin server (Local computer)
1. Run 
   
   `git clone https://github.com/watturkara/EC552_Project_DBLink_Plugin.git`

2. `Final_Project_SynBioHubDBLinkPlugins/Code/GenBank_Plugin/` and run 
 
   `pip3 install -r requirements.txt`

3. Enter `PluginServer/`
4. Edit `CommIP.txt` and enter the public IP address of the Communication Server found above



## Running the Plugins

### Adding a New Plugin
1. Log in to your SynBioHub Instance (`http://localhost:7777` by default)
2. Navigate to the admin page and select the Plugin tab
3. Under Rendering, enter a name for the plugin and the URL as 
   
   `http://<server_public_ip4v>:port/`

4. Click Save

#### Plugin Server

1. In the `GenBank_Plugin/PluginServer/` folder in the repo, run
   
   `python3 plugin_server.py`

#### Communication Server

1. In the `GenBank_Plugin/CommunicationServer/` folder in the repo, run
   
   `python3 comm_server.py`

#### Database Server (Do for each)

1. In the `GenBank_Plugin/DatabaseServer/` folder in the repo, run
   
   `python3 db_server.py`

#### After Doing the Above:
1. On your SynBioHub Instance, add the Plugin Server's IPv4 address followed by port 5050 (these are the default settings, if changed this may be different)
   
   ex: `http://192.168.1.2:5050/`

2. Navigate to a Component in your instance and look for the Plugin's tab
