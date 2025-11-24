It's relatively easy to configure the plugin and connect it to the Aquarium Fish cluster after installation.

## Plugin config

1. Just go into `Manage Jenkins` --> `Clouds` --> `Create`, pick there a new name like "Aquarium-Fish" and chose `Aquarium` type.
2. There you will find a number fields mandatory to fill up:
   * **Aquarium Fish init address** - the initial node address which plugin will use to connect to cluster and fetch the nodes to use in case the initial node will fail. Example value: `https://test-fish-01.example.com:8001`
   * **User Basic Credentials** - user/password credential which contains the user to auth on the Fish cluster. I would recommend to create one using the Aquarium Fish Web UI.
   * **CA Certificate Credentials** - is needed to make sure you connecting to the right cluster, just take ca.crt from any Fish node or via connecting to the API port and create a secret file credential.
   * **Agent Connect Wait Minutes** - how much time Jenkins will wait for the worker to connect to a node after Allocation. Aquarium Fish is just allocating the resource and if it failed during boot or agent initialization it usually don't know about that. So if the timeout is reached the plugin will just send deallocate request and will retry to create another Application. 10-15 minutes value is usually works just fine for AWS (Mac machine starts up from scratch in ~7-8 minutes).
   * **Jenkins URL** - gets straight into Application metadata to give the agent some idea on where to connect back. Example value: `https://jenkins-server.example.com`
3. Additional fields could be useful if you have a use-case:
   * **Additional Metadata** - allows you to pass any extra metadata to the worker, for example if your jenkins has no trusted certificate (self-signed), then you can use `JENKINS_HTTPS_INSECURE=true` (supported within the [aquarium-bait jenkins_agent role](https://github.com/sparshev/aquarium-bait/blob/563ae7d9df05a485317e2d9c78b7b44ed5925332/playbooks/roles/jenkins_agent/files/lin/jenkins_agent.sh#L84-L89)).
   * **Label Filter** - specify regexp to see/allow only the subset of the Labels to use with this cloud configuration.
   * **Label Mappings** - was designed to add more labels to the nodes in case your jenkins tooling requiring that. For example it will allow to specify if the label is lin/mac or win to pick the right archive to unpack. Example:
      ```yaml
      labelMappings:
        - pattern: .*ubuntu.*
          labels: linux
        - pattern: .*mac.*
          labels: macos
        - pattern: .*win.*
          labels: windows
      ```
   * **Label Templates** - specifies templates to use in pipeline to create Labels on the cluster. Very useful for failed build capturing and reproducing by developer later. The beauty is that those labels will be automatically removed with the images if set to temporary. For example:
      ```yaml
      labelTemplates:
        - id: temp_ci_build
          name: Temporary CI Failed Build
          description: Temporary label for windows to reproduce the failed environment
          templateContent: |
            name: temp_win_^${name}-^${TIMESTAMP}
            version: 0
            visible_for:
              - group-jenkins
            remove_at: '^${NOW+3*HOUR}'
            definitions:
              - driver: aws
                images:
                  - name: '^${image}'
                options:
                  instance_type: c6a.xlarge
                  security_groups:
                    - common-services
                    - build-services
                    - ssh-debug
                  userdata_format: ps1
                resources:
                  cpu: 4
                  ram: 8
                  network: Name:build-vpc
                  lifetime: 4h
                authentication:
                  username: Administrator
      ```

## Pipeline configuration

Here is an example of how to run the jenkins pipeline with utilizing the features of Aquarium. Of course you will need to have infra and images & labels prepared for that in advance.

```groovy
// Is used for tracking of the ApplicationTask result
def task_uid = null
def result = null
def image_id = null

pipeline {
  agent none
  options {
    skipDefaultCheckout true
    buildDiscarder logRotator(numToKeepStr: '50', artifactNumToKeepStr: '50')
    timestamps()
  }
  stages {
    stage( 'Running worker' ) {
      agent { label "winserver2022-vs1712-ci_aws" }  // Here you using the Fish Label with the image build by Aqaurium-Bait
      stages {
        stage( 'Executing some workload' ) {
          steps {
            powershell 'pwd'
            powershell 'dir env:'
            powershell 'Get-Disk'
            powershell 'sleep 30'
            powershell 'Get-Disk | Get-Partition'
            powershell 'sleep 30'
            powershell 'mkdir D:\\ci\\gitws-0\\src -Force'
            powershell "echo test_was_here_build_${env.BUILD_NUMBER} > D:\\ci\\gitws-0\\src\\test.log"
          }
        }
        stage( 'Capturing the image' ) {
          steps {
            // Image will be taken when the instance will go to deallocate
            script {
              task_uid = aquariumCreateImage(when: 'DEALLOCATE', full: true)
            }
          }
        }
      }
    }
    stage( 'Wait for the image' ) {  // We waiting for the image outside of the `node` to trigger deallocation process
      steps {
        timeout(time: 2, unit: 'HOURS') {
          echo "Wait for results of ApplicationTask ${task_uid} ..."
          script {
            result = aquariumApplicationTask(taskUid: task_uid, wait: true)?.get('result')
            image_id = result?.get('image')
          }
          echo "Created image result: ${result}"
          echo "Creating temporary label with image: ${image_id}"
          script {
            result = aquariumCreateLabel(
              templateId: 'temp_ci_build',
              variables: [
                [key: 'name', value: 'demo-'+env.JOB_NAME+'-'+env.BUILD_NUMBER],
                [key: 'image', value: image_id],
              ]
            )
          }
          echo "Created label result: ${result}"
        }
      }
    }
  }
}
```

If everything went fine and your jenkins is having a User Group with the other users - those users will be able to see this new label in Aquarium Fish Web UI and spin-up the new Application with captured environment and then connect via SSH to the machine using one time password through ProxySSH Aquarium gate to see all the system logs and play with the environment.
