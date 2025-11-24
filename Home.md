Aquarium Net Jenkins - is a plugin for Jenkins CI to get and use the resources from [Aquarium](https://github.com/sparshev/aquarium-fish/wiki/Aquarium) Cluster.

> CO: Net will allow you to catch the fish and release it after that

The plugin is a Cloud extension and following the dynamic model of "one workload - one agent". When the build was started the plugin requests Cluster to allocate the agent, which is using the sent metadata (like agent secret, jenkins url...) to run the JNLP agent - check the [processes](https://github.com/sparshev/aquarium-fish/wiki/Aquarium:-Internal-Processes) to find more info.

Examples of the CI images are stored in [Aquarium Bait](https://github.com/sparshev/aquarium-bait) repository and uses JNLP to connect back to Jenkins server.

Configuration is simple:

* Client name - will be used as identifier on the cluster
* Init Aquarium Fish API URL - plugin will use it as seed and get a list of other nodes to communicate
* Credentials - just user/token to get your limits and preferences on the resources cluster
* Jenkins URL - to tell Agent where to get the JNLP client & connect

When there is demand, plugin does the next things:

1. Creates new Agent node on Jenkins
2. Asks Aquarium cluster about the resource
3. Allocated resource Agent connects to the Jenkins
4. Jenkins runs workload on the Agent
5. When workload is completed - the Agent and resource goes to be destroyed
