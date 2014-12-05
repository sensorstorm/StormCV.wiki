# Deploying topologies

Deploying a StormCV topology is not different from deploying any other Storm topology and requires a running Storm cluster (Zookeeper, Nimbus and Workers) you can use. Instructions on how to install such a cluster can be found in this [tutorial](http://storm.incubator.apache.org/documentation/Setting-up-a-Storm-cluster.html). There are multiple resources on this topic so feel free to search yourself as well (be aware of older versions since they might not be valid anymore). 

**Step 1: build the topology and package it as a JAR file.**

The repository contains a Boilerplate project called *stormcv-deploy* that can be used to package topologies in such a way they can be deployed on a Storm cluster. It is a Maven project so Maven is needed to do the actual building and packaging, use for example the Eclips M2 plugin. The stormcv-deploy contains one class with a main method which contains the code to define and configure the topology. This code is almost the same as the code in the examples but should end with StormSubmitter  as shown below:

    // a single line does the actual topology deployment...
    StormSubmitter.submitTopology("Your_topology_name", conf, builder.createTopology());

Simply build the project using maven with goal 'package' (in Eclipse: right-click on the project --> Run as --> Maven build) to create the jar file that can be deployed. Any additional resources used by the topology like model files can be placed in the src/main/resources directory which will be included in the jar file. *Note, any opencv libraries build by yourself should also be put here so the platform can locate and load them!* Also see [this page](http://storm.incubator.apache.org/documentation/Maven.html) for more information on topology building using maven. The screenshot below shows the build process in eclipse, the jar file (including dependencies!) can be found in the target directory. 

![image alt text](maven_package.png)

**Step 2: deploy the topology**

Before you can deploy any topology you need to have a Storm build on your local machine. Download storm [here](https://storm.apache.org/downloads.html) and extract it wherever you want. The bin directory contains the storm executable needed to deploy topologies, also see the [command line documentation](http://storm.incubator.apache.org/documentation/Command-line-client.html)). To deploy the jar file generated in step 1 you have to execute the line below (the actual paths depends on your local setup!). 

    storm jar stormcv-deploy-0.0.1-SNAPSHOT-jar-with-dependencies.jar nl.tno.stormcv.deploy.DeploymentTopology

The topology is deployed on the nimbus node specified within the storm config file. Please note that the stormcv-deploy topology is intended to run on 16 cores. Please lower the number of specified streams and parallelism hints of spouts and bolts to deploy this on a smaller cluster!

Use the Storm Web UI to find the node that runs the streamer bolt and access this node on port 8558 to view the streamers webservice. Make sure there is not firewall blocing this port... The output should look like the screenshot below; six streams with SIFT and SURF points drawn into the frames.

![web service](deployed_output.png)

## Deploying on Amazon EC2

This section provides some starting points if you want to run topologies on Amazon’s EC2. First of all you need a login at aws.amazon.com and be familiar with Amazon AWS (have an account, ec2 credentials, keys etc). If you have no idea what is meant by this please [sign up](http://aws.amazon.com) first and read [this tutorial](http://docs.aws.amazon.com/gettingstarted/latest/awsgsg-intro/gsg-aws-intro.html).

In order to run a topology on Amazon AWS (or any other cloud) you need to install and configure Storm on the EC2 instances you want to run everything on. In order to get this done you can use the [storm-deploy-alternative](https://github.com/KasperMadsen/storm-deploy-alternative) developed by Kasper Madsen. This java program enables you to request EC2 instances of the type you want and install Storm 0.9.0.1 on them. Your EC2 credentials must be specified in credential.yaml.

The example configuration.yaml below configures a cluster of two g2.2xlarge servers running Ubuntu 12.04 within Amazons eu-west (Ireland) datacenter. The image type specifies what OS and configuration must be deployed on the servers which is important because you need to provide an OpenCV build for that specific OS. The linux OpenCV library provided with StormCV works on this specific image. Note that each region has its own AMI’s so if you want to deploy a cluster somewhere else you need to specify the right image id you can find [here](http://cloud-images.ubuntu.com/locator/ec2/). 

storm:

    - provider "aws-ec2"
    - storm-version "0.9.0.1"
    - zk-version "3.4.5"	
    - image "eu-west-1/ami-7f08d908"		# Ubuntu 12.04 for g2.2xlarge 
    - region "eu-west-1"					# Region (Ireland)
    - g2.2xlarge {ZK, WORKER, MASTER, UI}	# Request service
    - g2.2xlarge {WORKER}					# Request service

Once the deploy script is done you have a running storm cluster which you can use to deploy your topologies on! Be patient when running the script since it might take 10 to 20 minutes to complete (depending on hardware). This script automatically configures the IP address of the Nimbus node so you can execute step 2 as described above directly when the script has finished. 