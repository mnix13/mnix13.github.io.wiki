Numerous tools were utilized in order to create this website. 

## Front-End Tools 

### CSS
CSS was used to add styling to our static HTML pages. CSS was used largely in text/font formatting, table design, and image formatting. Our external stylesheet is added to every page in the website.

### Bootstrap 
A [Bootstrap](http://getbootstrap.com/) theme was used to create a uniform design to the entire website. Bootstrap was especially helpful in creating the navigation bar at the top of the site so that users can easily move between the different components of the webpage.

### Bootswatch
[Bootswatch](https://bootswatch.com) is a website that has pre-made, free themes for Bootstrap. For this project, we utilized the Bootswatch 'Sandstone' theme to give our webpage a uniform design without having to hard-code much CSS.

### JavaScript
JavaScript was used on the front-end of the Splash page in order to create a decorative slideshow of pictures relating to the theme of the site.

### jQuery
jQuery is a JavaScript library used for document traversal and event handling. Our primary use of jQuery is as a requirement for DataTables. JQuery is available under the Apache license, which allows us to use it on our project.    

### DataTables
[DataTables](https://datatables.net/) is a jQuery plug-in for table functionality. It adds searching, pagination, and sorting to any table as long as it is within the correct format. We use DataTables to achieve a bug-free and uniform UI. Our philosophy is to use available, tested tools rather than writing our own JavaScript. 
DataTables is licensed under the MIT license, so it is free to use in any project. It is also an open source project, with many add-ons.  

### Jinja Templating
Flask utilizes Jinja templates when returning HTML views, a rich way to utilize Pythonic syntax in order to render pages. By generalizing our model and pillar templates, we were able to completely rebuild our site using only five HTML files instead of the ~20 or so when we had a static site. By creating a `base.html` and extending each page off of that, making simple edits (such as changing a stylesheet) became trivial. Our new five pages are `base.html`, `index.html`, `about.html`, `itembase.html`, and `modelbase.html`. We only have two custom pages (`index` and `about`), and the rest of our pages are rendered using `itembase` and `modelbase`. Everything is extended from `base`.     

## Back-End Tools

### Flask
Flask is a powerful backend server tool written in Python. It allows you to route URLs to specific functions and use Python logic to render a template to return. It's a simple, but powerful, tool. While we didn't use Flask to monitor user state via cookies or HTTP headers, it would have been very simple to do so.

### Apache 
Apache is the web server we use to handle HTTP requests for our website. Our webserver is set to listen on port 80, but with no listeners on port 443 for HTTPS requests. We chose Apache due to the requirement from our client, along with the easy integration within our Linux and Python stack. 

### Virtualenva
To manage environments within our server, we use a package in Python called “virtualenv”. Virtualenv allows us to manage packages and versioning within different applications. This is somewhat overkill for our project due to the lack of other applications within the environment. We also don’t use any other python packages beyond the Flask application. In all reality, we could have done without the Virtualenv package. 

## Version Control 

### GitHub
Our team used [GitHub](www.github.com) for code collaboration and to host the HTML and CSS files of our webpage. GitHub allowed us to keep track of issues completed, and review code added or removed in each commit. 

### Git
[Git](https://git-scm.com/) is a version control system used with GitHub's hosting services. Our team used Git to individually make changes to the project within a dev branch and then properly merge these changes with the master repository.

## Communication

### Slack
[Slack](https://slack.com) is a team-collaboration tool. Our team used Slack for communication about the project, including task delegation and troubleshooting. Slack provided a convenient way to solve issues and share documents/files quickly. Slack is also connected to GitHub which is extremely helpful in alerting members of the team when others are making changes/commits. 

## Hosting 

### Namecheap
[Namecheap](www.namecheap.com) is a website that provides domain names for purchase. We used namecheap to acquire a URL to host our website on. 

### GitHub Pages
[GitHub Pages](https://pages.github.com/) is a site hosting service that allows users to create web pages directly from a GitHub repository. Our webpage, cs329e-food.me, is hosted by GitHub Pages through mnix13.github.io. For more information about how we set up our GitHub pages site, see [[Hosting|Hosting]]

### Digital Ocean 
Digital Ocean is a cloud infrastructure provider that we used to host our website. Our Digital Ocean server is connected to our GitHub repository. To learn more information about the configuration of our Digital Ocean server, see [[Hosting|Hosting]]

## User Stories

### Planning Poker
User stories are a primary component of Extreme Programming, and help us developers ensure each aspect of this project gets completed. Further, by breaking up the project into manageable pieces, we can more accurately estimate the time to completion. For this website, we created 6 user stories. For more details about the user stories for this project, see [[User Stories|User Stories]]