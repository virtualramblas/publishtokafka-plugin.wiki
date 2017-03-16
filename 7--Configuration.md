## Global Configuration  
The following parameters can be configured for the plugin in the Jenkins global configuration area:  
* **Bootstrap Servers**: A list of comma separated host:port pairs to use for establishing the initial connection to the Kafka cluster. No need to specify all of the nodes of the cluster. You need to add more than one just in case the first one in the list should be down at connection time.  
* **Metadata Broker List**: A list of comma separated host:port pairs so that the producer can find one or more brokers to determine the leader for each topic. No need to specify the full set of brokers in the cluster. You need to include at least two in case the first in the list is not available.  
* **Acknowledge Number**: The number of acknowledgments the producer requires to have received before considering a request complete. Typical values are _0_ (wait for no acknowledgment), _1_ (the leader will write the record to its local log but will respond without awaiting full acknowledgement from all the followers), _all_ (the leader will wait for the full set of in-sync replicas to acknowledge the record).  
* **Topic Name**: The name of the topic where to publish the build job execution data.  
* **Exclude plugin**: When checked the execution of this step is skipped.  
* **Change build status**: When checked the build status is set to FAILED any time the plugin execution fails. When unchecked (default) it doesn't affect the build job status.  
  
**Any configuration set here will affect all of the build jobs using this plugin, skipping the values set for the correspondent properties in each single build job configuration.**  
  
## Plugin Configuration  
The following parameters can be configured for the plugin for each single build job using it: 
### Standard configuration  
* **Bootstrap Servers**: A list of comma separated host:port pairs to use for establishing the initial connection to the Kafka cluster. No need to specify all of the nodes of the cluster. You need to add more than one just in case the first one in the list should be down at connection time.  
* **Metadata Broker List**: A list of comma separated host:port pairs so that the producer can find one or more brokers to determine the leader for each topic. No need to specify the full set of brokers in the cluster. You need to include at least two in case the first in the list is not available.  
* **Acknowledge Number**: The number of acknowledgments the producer requires to have received before considering a request complete. Typical values are _0_ (wait for no acknowledgment), _1_ (the leader will write the record to its local log but will respond without awaiting full acknowledgement from all the followers), _all_ (the leader will wait for the full set of in-sync replicas to acknowledge the record).  
* **Topic Name**: The name of the topic where to publish the build job execution data.  
* **Exclude plugin**: When checked the execution of this step is skipped.  
* **Change build status**: When checked the build status is set to FAILED any time the plugin execution fails. When unchecked (default) it doesn't affect the build job status.  
### Advanced configuration   
* **Number of Retries**: The number of attempts the producer has to do when sending messages.  
* **Client Id**: A string id to pass to the Kafka server when making requests in order to be able then to track the source of requests beyond just ip/port.  
* **Max Idle Time**: Idle connections automatically close after the number of milliseconds specified in this field.  
[To be completed]