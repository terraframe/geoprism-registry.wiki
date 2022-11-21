
This documentation targets setting up a local development environment for those wanting to contribute changes. 

# Hardware Requirements

We recommend using an r4.large server as Geoprism applications tend to be memory intensive. We are using io1 800 IOPS 100GB hard drives. If you decide to use different hardware make sure to tweak the settings in your inventory file to account for the different hardware.

# Docker

Our docker containers are pulled from our AWS ECS server. These containers automate for us all of the manual installation of Postgres, Tomcat, Ubuntu, etc. They also come pre-bundled with our SSL certificates. There is a public and a private flavour of our docker containers, the public contains a self-signed SSL certificate (which will display an SSL error when connecting, because its self-signed), and the private container comes with our private SSL geoprism.net wildcard certificate. The private docker container is only for usage on our Geoprism SAS® offering.

# The appcfg Directory
The appcfg directory contains configurations for your various Geoprism applications. For example, our appcfg directory looks like:

```
appcfg/
  demo1/
    geoprism/
      geoserver.properties
    runwaysdk/
      common.properties
      server.properties
    messages.properties
    project.json
  demo2/
    ... etc ...
```

These appcfg configuration files will override the default properties files that are included within Geoprism. This allows you to have lots of different deployments of Geoprism that are based on the same codebase, but configured differently.

# Deploying with Ansible
Here is how to deploy an existing Geoprism release to AWS using Ansible.

1. Clone the geoprism-cloud git repository.
2. Make sure that ports 5432 and 22 are properly forwarded from the Ansible deployment machine to your remote production cloud server.
3. Check your inventory file. Make sure the settings are correct (don't want to wipe the production database now do we?).
4. On that note, back up your server.
5. Make sure your inventory file's permissions path points to the correct .pem key. Otherwise the SSH won't connect.
6. Set your appcfg_dir to point to the root of your appcfg directory.
7. Here's what a deployment command looks like: `ansible-playbook -i /path/to/inventory/files/dev.ini demo.yml`. Execute this command from the geoprism-cloud/ansible directory on your deployment machine (not the server itself).
