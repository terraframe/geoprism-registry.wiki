# Deploying

TerraFrame uses Ansible scripts to deploy our platform. This allows us to automate all of the tedious tasks like installing Tomcat, Postgres, etc, and allows us to deploy production servers in predicable ways. Our Ansible scripts are open-source and can be found on our [geoprism-cloud](https://github.com/terraframe/geoprism-cloud) github repository.

Official releases of Geoprism are deployed by the TerraFrame team to our online Nexus repository (<http://nexus.terraframe.com>). You will need to obtain credentials to push to this Nexus server, however the public does have read-only access. By default our ansible scripts are set to use 'LATEST' (which is a Maven version keyword). When LATEST is sent to our nexus server, the server will send you the latest official release of Geoprism. We recommend, however, that you put a real version number so that you can keep track of what your current Geoprism version is, should there be any issues or incompatibilities with the latest Geoprism version.

If you want to do a Geoprism release from a local build you will have to modify the Ansible scripts yourself as this is not currently supported out-of-the box.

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
