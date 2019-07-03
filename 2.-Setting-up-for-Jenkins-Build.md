This page will include instructions on how to get configure the gateway-developer-skeleton-repo to trigger Jenkins build.

## Introduction
The CI Pipeline depends mainly on Jenkins as an automation server, Nexus to hold docker images, and Git to provide the Jenkinsfile and Gateway policy configurations.

The _gateway-developer-skeleton-repo_ can either be a private or public repository depending on the need of Gateway with OTK or not. 

If you are using OTK, please set the repository to private and follow the instructions to configure Jenkinsfile properly for the private repository, otherwise follow the public repository instructions.

<br/>

## Using a Public Repository
Update Jenkinsfile configurations to use your public repository

1. Open Jenkinsfile from the `gateway-developer-skeleton-repo`

1. Change the _GIT_REPOSITORY_ to your repository link

    ```groovy
    GIT_REPOSITORY = 'https://github.com/<public git username>/gateway-developer-skeleton-repo.git'
    ```

1. Commit your changes to your public git

<br/>

## Using a Private Repository

Update Jenkinsfile configurations to use your private repository

1. Open Jenkinsfile from the private repository

1. Change the GIT_REPOSITORY to your forked repository link

    ```groovy
    GIT_REPOSITORY = 'git@github.com:<public git username>/gateway-developer-skeleton-repo.git'
    ```

1. In stage _Pull from Git_, change the git command to pull with the credential ID (from previous step), where _JenkinsKey_ is the Jenkins pod's private key
    ```groovy
    git credentialsId: 'JenkinsKey', url: "${env.GIT_REPOSITORY}"
    ```

1. Commit your changes to your private repository


