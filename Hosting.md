## GitHub Pages

Our project is hosted on GitHub pages, which is a free service for users that have a GitHub account. The following steps were taken in order to create our website: 

1. We created a repository through one of our member's GitHub accounts. This repository (mnix13.github.io) was named with the standard [username].github.io format necessary. 

2. We then cloned the project repository using the following command: 
       $ git clone https://github.com/mnix13/mnix13.github.io.git

3. After the repository was cloned to a local machine, an index.html file needed to be created within the project. This index.html file is the Splash page for our website, containing the title and table of contents.

4. Lastly, these changes were committed and pushed to the master repository. At this point in the process, visiting mnix13.github.io took us to our basic index.html page. 

## Adding the custom domain name

1. To create our custom URL, we first needed to obtain a domain name from [Namecheap](www.namecheap.com). We decided on the URL: __cs329e-food.me__.

2. To add this custom URL to our GitHub Pages site, we created a text file into our repository named "CNAME". This file contains the name of our URL, and allows <http://mnix13.github.io> to point to <http://cs329e-food.me>.