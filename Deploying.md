# Deploying topologies

Deploying a StormCV topology is not different from deploying any other Storm topology and requires a running Storm cluster (Zookeeper, Nimbus and Workers) you can use. Instructions on how to install such a cluster can be found in this [tutorial](http://storm.incubator.apache.org/documentation/Setting-up-a-Storm-cluster.html). There are multiple resources on this topic so feel free to search yourself as well (be aware of older versions since they might not be valid anymore)

**Step 1: build the topology and package it as a JAR file.**

Create your topology in some main method, see for example the section ‘Building computer vision topologies’, and put StormSubmitter.submitTopology(...) at the end to indicate it must be deployed remotely. Package the project as a jar file containing all libraries you need *except for the Storm ones!* Without a dependency manager / build tool this is a bit of a hassle so I advise you to use one (like Maven which is described [here](http://storm.incubator.apache.org/documentation/Maven.html)). Since all Storm dependencies are already present on the cluster you do not need to package those in the jar file. This can be accomplished by adding <scope>provided</scope> to your Storm dependency. Make sure that the native libraries required are packaged as well; it does not matter where they are in the jar file as long as they are present. Since these libraries are platform dependent you have to make sure that you include the right build for the platforms in your cluster. Note: this version of StormCV does not support multiple operating systems within the same cluster!

**Step 2: deploy the topology**

The packaged topology can be deployed on any cluster using the ‘jar’ option in storms command line tool (see the [command line documentation](http://storm.incubator.apache.org/documentation/Command-line-client.html)): storm jar topology-jar-path class …` `The topology is deployed on the nimbus node specified within the storm config.

## Deploying on Amazon EC2

This section provides some starting points if you want to run topologies on Amazon’s EC2. First of all you need a login at aws.amazon.com and be familiar with Amazon AWS (have an account, ec2 credentials, keys etc). If you have no idea what im talking about please [sign up](http://aws.amazon.com) first and read [this tutorial](http://docs.aws.amazon.com/gettingstarted/latest/awsgsg-intro/gsg-aws-intro.html).

In order to run a topology on Amazon AWS (or any other cloud) you need to install and configure Storm on the EC2 instances you want to run everything on. In order to get this done you can use the [storm-deploy-alternative](https://github.com/KasperMadsen/storm-deploy-alternative) developed by Kasper Madsen. This java program enables you to request EC2 instances of the type you want and install Storm 0.9.0.1 on them. Your EC2 credentials must be specified in credential.yaml.

The example configuration.yaml below configures a cluster of two g2.2xlarge servers running Ubuntu 12.04 within Amazons eu-west (Ireland) datacenter. The image type specifies what OS and configuration must be deployed on the servers which is important because you need to provide an OpenCV build for that specific OS. The linux OpenCV library provided with StormCV was works on this AMI. Note that each region has its own AMI’s so if you want to deploy a cluster somewhere else you need to specify the right image id you can find [here](http://cloud-images.ubuntu.com/locator/ec2/). 

storm:

    - provider "aws-ec2"
    - storm-version "0.9.0.1"
    - zk-version "3.4.5"	
    - image "eu-west-1/ami-7f08d908"		# Ubuntu 12.04 for g2.2xlarge 
    - region "eu-west-1"					# Region (Ireland)
    - g2.2xlarge {ZK, WORKER, MASTER, UI}	# Request service
    - g2.2xlarge {WORKER}					# Request service

Once the deploy script is done you have a running storm cluster which you can use to deploy your topologies on! Be patient when running the script since it might take 10 to 20 minutes to complete (depending on hardware).