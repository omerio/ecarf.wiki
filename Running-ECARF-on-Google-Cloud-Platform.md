# Setting up the processors disk image

Each ECARF processing node is created using a disk image that contains the dependencies needed to run the ecarf-evm.jar on startup. Once a processor node is created, it boots up then runs the code contained in the ecarf-evm project. This code continously checks the VM metadata for the ecarf-task metadata key. Once this key is set by the coordinator then the processing node will start executing the task provided as the value of the ecarf-task metadata key. To setup the processor node image follow these steps:
* Sign up for Google Compute Engine
* Create a project then a new VM instance, it doesn't matter which machine type to use, but using f1-micro will help to keep the cost down.
* Once the VM has booted up, connect to it using SSH.
* Setup Java: 

```bash
sudo yum install java-1.7.0-openjdk.x86_64
sudo yum install java-1.7.0-openjdk-devel.x86_64
```

verify Java is installed by running java -version

* If you are using a code repository to interactively checkout and compile the code when the VM is created then install Git and Maven, otherwise if the executable jar is created as part of the image then these steps can be skipped:
* Install Git:

``$ sudo yum install git.x86_64``

* Install Maven: 

```bash
wget http://mirror.catn.com/pub/apache/maven/maven-3/3.2.1/binaries/apache-maven-3.2.1-bin.tar.gz
gunzip apache-maven-3.2.1-bin.tar.gz
tar -vxf apache-maven-3.2.1-bin.tar
rm apache-maven-3.2.1-bin.tar
```

* Setup the path: 

```bash
cd
vim .bash_profile
```

Add the following lines: 

```bash
PATH=$PATH:$HOME/bin:$HOME/apache-maven-3.2.1/bin
export JAVA_HOME=/etc/alternatives/java_sdk_1.7.0
```

* Create an image of the current VM as outlined here. Once done copy the image to Cloud Storage and add it to the current project: 

```bash
sudo gcimagebundle -d /dev/sda -o /tmp/ --log_file=/tmp/abc.log 
```

Then copy the image to Cloud Storage:

```bash
gsutil cp /tmp/b3bf37f3543ecc7f62e435756de34294ed39d782.image.tar.gz gs://ecarf
```

Add the image to the project: 

```bash
gcutil --project="ecarf-1000" addimage ecarf-centos-6-v20140408 gs://ecarf/b3bf37f3543ecc7f62e435756de34294ed39d782.image.tar.gz
```

# Startup Script

A startup script is needed to run the ecarf-evm code once the VM is booted up, the startup script used will depend on how the code is installed on the image. For example if the executable jar is embedded in the image then a startup script to run java -jar ecarf-evm.jar should be sufficient.
The startup script can be set by updating the ecarf.io.vm.startup.script property in the /ecarf-core/src/main/resources/config.properties file. ECARF will then update the 'startup-script' metadata property. 

# ECARF Configurations

Update the ECARF configurations file (/ecarf-core/src/main/resources/config.properties) to reflect your configurations specially the path to the image created above, the Google Cloud Platform project id, the zone id and the startup script.

```properties
# Each node can handle up to 10% more than the largest term
ecarf.io.term.partition.new.bin.percentage=0.1
# Each node should only get a GByte of data 
ecarf.io.file.partition.new.bin.weight=1073741824
# The general delay in seconds when waiting for async API operations to complete
ecarf.io.api.check.delay.seconds=2
# The time to sleep between querying the data for reasoning in seconds
ecarf.io.reasoning.sleep.time=10
# Number of times to retry before assuming the reasoning is done
ecarf.io.reasoning.retry.times=12

# VM Config
# This is a custom image with Java, Git & Maven pre-installed
ecarf.io.vm.image.id=ecarf-1000/global/images/ecarf-centos-6-v20140408
ecarf.io.vm.network.id=default
ecarf.io.output.log.file=output.log
ecarf.io.output.log.folder=/home/omerio/
# f1-micro (1 vCPU, 0.6 GB memory)
# g1-small (1 vCPU, 1.7 GB memory)
# n1-standard-1 (1 vCPU, 3.8 GB memory)
ecarf.io.vm.type=g1-small
ecarf.io.vm.project.id=ecarf-1000
ecarf.io.vm.zone=us-central1-a
ecarf.io.vm.startup.script=su - omerio -c 'cd /home/omerio/ecarf && git pull && \
/home/omerio/apache-maven-3.2.1/bin/mvn -q clean compile install -Dmaven.test.skip=true && \
cd /home/omerio/ecarf/ecarf-evm && mvn -q exec:java > /home/omerio/output.log 2>&1 & exit 0' exit 0
    
ecarf.io.vm.access.scopes=https://www.googleapis.com/auth/userinfo.email;\
https://www.googleapis.com/auth/compute;\
https://www.googleapis.com/auth/devstorage.full_control;\
https://www.googleapis.com/auth/bigquery
```

# Running ECARF

To run ECARF:

1. start a new VM for the Coordinator component and SSH to it.
1. create a Google Cloud Storage bucket, compress all the ontology files using gzip and upload them to the bucket.
1. create a JSON file named job.json which contains the configurations for the current job to execute:

```json
{
    "bucket":"swetodblp",
    "schema":"opus_august2007_closure.nt",
    "table":"ontologies.swetodblp",
    "maxFileSizePerNode":83886080,
    "maxTriplesPerNode":5000000,
    "newNodePercentage":0.1,
    "vmType":"n1-standard-2",
    "platform":"google"
}
```

* **bucket**: the name of the Cloud Storage bucket where the N-Triple compressed ontology files are stored.
* **schema**: The name of the file containing the schema N-Triples.
* **table**: The name of the Bigquery table to use for reasoning.
* **maxFileSizePerNode**: The maximum file size that should be handled by a processor node, this will govern the number of processor nodes started for the loading task.
* **maxTriplesPerNode**: The maximum number of triples per processor node, this value will govern the number of processor nodes started for reasoning.
* **newNodePercentage**: The percentage of the maximum triples per node after which a new node is started.
* **vmType**: the VM machine type
* **platform**: Currently ECARF supports the Google Cloud Platform.

4. run the coordinator jar java -jar ecarf-ccvm.jar