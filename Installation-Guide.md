Welcome to the hpclabUIfrontend wiki!

The first you need to know is how we build our project. To do that lets follow this steps.

You need to have this on you're computer ( Ubuntu or linux distro )
   1. Git
      * sudo apt-get install git
   2. nodejs (we use nodejs 4.* )
      * curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash - 
      * sudo apt-get install -y nodejs
   3. Clean the cache
      * npm cache clean rx
   4. Install gulp globally
      * sudo npm install  -g gulp
   5. Install bower globally
      * sudo npm install  -g bower

Now We can start building our project:
   1. Clone the repository
      * git clone https://github.com/IngenieriaDeSistemasUTB/hpclabUIfrontend.git

   2. Run bower & npm installations
      * bower install
      * npm install

The project will start at:
   http://localhost:3000
