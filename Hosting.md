## GitHub Pages

Our project is hosted on GitHub pages, which is a free service for users that have a GitHub account. The following steps were taken in order to create our website: 

1. We created a repository (mnix13.github.io) through one of our member's GitHub accounts. In order for GitHub to recognize that the repository will link to a GitHub Pages site, the repository must be named in the following format: 

    `username.github.io`

     (where 'username' is the GitHub username of the member creating the repository, in this case "mnix13")

2. We then cloned the project repository using the following command:  

    `$ git clone https://github.com/mnix13/mnix13.github.io.git`

3. After the repository was cloned to a local machine, an index.html file needed to be created within the project. This index.html file is the Splash page for our website, containing the title and table of contents with simple navigation.

4. Lastly, these changes were committed and pushed to the master repository. At this point in the process, visiting mnix13.github.io took us to our basic index.html page. 

## Adding the custom domain name

1. To create our custom URL, we first needed to obtain a domain name from [Namecheap](www.namecheap.com) and then create an account through Namecheap that would later have a connection to the GitHub account.

2. To add this custom URL to our GitHub Pages site, we followed the steps presented by Namecheap that made the connection between the customer URL and our GitHub repository for the site. By doing this, a CNAME text file was automatically created in our repository with our domain name: cs329e-food.me. This then allows <http://mnix13.github.io> to point to <http://cs329e-food.me>.

## Speaker Deck
Our presentation of our project is hosted on Speaker Deck, which is a free service for users that have a Speaker Deck account.

We simply created a power point presentation via google docs and then exported it as pdf. We then uploaded the pdf presentation to Speaker Deck and voila, our [presentation](https://speakerdeck.com/greyeyedpallas/cs329e-presentation-food-is-life)!

## Digital Ocean
We used Digital Ocean to host the web site project. We chose to use Digital Ocean to host our project because our client requested the hosting service. We used a droplet with 2 CPU cores, 2 gigabytes of ram, 40 gigabyte solid state disk storage, and 3 terabytes of transferring per month, with a cost of 20 dollars per month. The power was overkill for the project at this level, when we could have easily used a cheaper hosting option, such as the 5 dollars per month droplet with 512MB ram, 1 CPU core, 40GB of solid state disk storage, and 1 terabyte of transfer per month. Digital Ocean funding came from the GitHub student pack. We received 50 dollars of credit to fund our Digital Ocean expenditure.  
The Digital Ocean droplet is running Ubuntu 16.04, but any Linux distro would work for our purposes. By using Linux, we were able to leverage other technologies such as Apache for our web server. This is a version of the LAMP stack, but we’re missing the MySQL Database aspect. Our website does not require a database because there is no actual data modification in our application (in lieu of using a database, we have a JSON file to load data into our application). The simple, command line interface gives us a low overhead on the virtual machine.  On our droplet, we created a virtual environment using the python package “virtualenv”. With a virtual environment, we can create a separate environment to keep dependencies in different environments. We chose to host in a data center in New York, New York for lower latency, since New York, New York is the closest location to us. 

## Apache 
Apache is the web server we use to handle HTTP requests for our website. Our webserver is set to listen on port 80, but with no listeners on port 443 for HTTPS requests. We chose Apache due to the requirement from our client, along with the easy integration within our Linux and Python stack. 

## Virtualenva
To manage environments within our server, we use a package in Python called “virtualenv”. Virtualenv allows us to manage packages and versioning within different applications. This is somewhat overkill for our project due to the lack of other applications within the environment. We also don’t use any other python packages beyond the Flask application. In all reality, we could have done without the Virtualenv package.

