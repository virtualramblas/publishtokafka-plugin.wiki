## Global Configuration  
The following parameters can be configured for the plugin in the Jenkins global configuration area:  
* Bootstrap Servers: A list of comma separated host:port pairs to use for establishing the initial connection to the Kafka cluster. No need to specify all of the nodes of the cluster. You need to add more than one just in case the first one in the list should be down at connection time.  
* Metadata Broker List: A list of comma separated host:port pairs so that the producer can find one or more brokers to determine the leader for each topic. No need to specify the full set of brokers in the cluster. You need to include at least two in case the first in the list is not available.  
[To be completed]  
  
## Plugin Configuration  
[To be edited]