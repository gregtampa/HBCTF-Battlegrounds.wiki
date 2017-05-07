## Table of Contents
[Clone the repository](#clone-the-repository)  
[Install the dependencies](#install-the-dependencies)  
[Run Bundler](#run-bundler)  
[Running HBCTF-Battlegrounds](#running-HBCTF-Battlegrounds)  
[More information](#more-information)  

## Clone the repository
The most active repository for HBCTF-Battlegrounds development is here at github.com/gregtampa/HBCTF-Battlegrounds and can be downloaded with:  
```
git clone https://github.com/gregtampa/HBCTF-Battlegrounds
```

## Install the dependencies
HBCTF-Battlegrounds requires the following pieces of software to run:  

Ruby: https://www.ruby-lang.org/en/  
Vagrant: http://www.vagrantup.com  
VirtualBox: https://www.virtualbox.org  
Nokogiri: http://nokogiri.org/tutorials/installing_nokogiri.html  
Puppet: http://puppet.com  

Example of an install on ubuntu:  
```
sudo apt-get install ruby-dev zlib1g-dev liblzma-dev build-essential patch vagrant virtualbox
```

## Run bundler

Some of the dependencies can be installed using ruby's bundler, a gem / version management tool. A full list of the ruby dependencies can be found in the [Gemfile](https://github.com/gregtampa/HBCTF-Battlegrounds/blob/master/Gemfile). Install and run bundler with the following commands:  
```
gem install bundler  
bundle install  
```

## Running HBCTF-Battlegrounds  
When all software prerequisites have been installed you can run HBCTF-Battlegrounds with the following command:  
```
ruby HBCTF-Battlegrounds.rb run
```

This will run HBCTF-Battlegrounds with the [default scenario](https://github.com/gregtampa/HBCTF-Battlegrounds/blob/master/scenarios/default_scenario.xml) and will generate a randomised virtual machine.

## More information
For more information on using HBCTF-Battlegrounds and its arguments visit the page [Command line arguments](https://github.com/gregtampa/HBCTF-Battlegrounds/wiki/Command-line-arguments).  
For information on how to generate new and custom scenarios please visit the page [HBCTF-Battlegrounds scenarios](https://github.com/gregtampa/HBCTF-Battlegrounds/wiki/HBCTF-Battlegrounds-scenarios).