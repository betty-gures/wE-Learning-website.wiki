# **AWS DEPLOYMENT:**

1- NOTE: The first thing after connecting via SSH is “`sudo su`”


2- Creating an EC2 instance + Connecting to EC2 via SSH + Setting up a Web server and checking it is running: https://medium.com/coder-life/how-to-build-a-website-by-using-aws-e3a5befac4de


3- Git install: “`yum install git`”


4- Let's delete the site content we made in the 2nd step with "`cd /var/www/html`" and "rm index.html". Our html file will be ready for pull this way.


5- Pulling the Git repo: Go to the directory with “`cd /var/www/html`” and pull is completed as “`git clone https://<git repo address>.git`”.


6- Before installing Docker, let's turn off the running apache service due to the 2nd stage so that docker can run from port 80. For this: “`service httpd stop`”


7- Docker download: “`yum install docker`”


8- Docker start: “`service docker start`”


9- Docker compose download: “`sudo curl -L https://github.com/docker/compose/releases/download/1.29.2/docker-compose-`uname -s`-`uname -m` | sudo tee /usr/local/bin/docker-compose > /dev/null`”


10- Additional commands for Docker compose:
a. “`sudo chmod +x /usr/local/bin/docker-compose`”
b. “`sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose`”


11- Then we go to the path where the docker-compose.yml file is with the cd command and we finish by running the following commands in order:

a. `docker-compose up -d --build`

b. `docker-compose run <application name> python manage.py migrate`

c. `docker-compose run <application name> python manage.py createsuperuser`

D. `docker-compose up`

E. to. TO STOP THE APP: `docker-compose down`

**RESOURCES:**

* https://medium.com/coder-life/how-to-build-a-website-by-using-aws-e3a5befac4de

* https://medium.com/coder-life/practice-2-host-your-website-on-github-pages-39229dc9bb1b

* https://medium.com/appgambit/part-1-running-docker-on-aws-ec2-cbcf0ec7c3f8

* https://medium.com/@umairnadeem/deploy-to-aws-using-docker-compose-simple-210d71f43e67

* https://www.youtube.com/watch?v=f52IOtTqcP8