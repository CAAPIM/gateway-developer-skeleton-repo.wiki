### Table of Contents

* [Preparing a repository for exporting policies](#a-preparing-a-repository-for-exporting-policies)
* [Exporting](#b-exporting)
* [Building and Booting](#c-building-and-booting)
* [Exporting, Building, Booting (Example End-to-end Workflow)](#d-exporting-building-booting-example-end-to-end-workflow)

<br/>

Follow the steps below to configure the single module repository:

### (A) Preparing a repository for exporting policies

1. Open _settings.gradle_ in `root directory/` and change the property `rootProject.name` to the project name of your choice.

    ```groovy
    rootProject.name = '<project name>'
    ```

1.  Open and configure _build.gradle_ based on if you are using Windows or Linux & Mac. Change `<project-folder>` to the folder you want to export.

    1. Windows

        ```groovy
        GatewayConnection {
            url = 'https://<gateway ip>:18443/restman'
        }

        GatewayExportConfig {
            folderPath = '/<project-folder>'
        }
        ```

        In our case, we will be using our existing Gateway container's IP from `demo-gateway` to replace _\<gateway ip>_. If you are using a Windows machine, you have to use your docker machine IP and can retrieve it using the following command:

        ```console
        $ docker-machine ip
        ```

    1. Linux & Mac

        ```groovy
        GatewayConnection {
            url = 'https://localhost:18443/restman'
        }

        GatewayExportConfig {
            folderPath = '/<project-folder>'
        }
        ```

<br/>

### (B) Exporting

1. Ensure your working directory is `root directory/`

1. Execute the following command to export your Gateway configurations:

    ```console
    $ ./gradlew export
    ```

<br/>

### (C) Building and Booting

1. Ensure your working directory is `root directory/`

1. Execute the following command to use the developer plugin to clean then build a gw7 package:

    ```console
    $ ./gradlew clean build
    ```

**Docker**

1. Boot up a Docker Gateway

    1. Copy an existing Gateway license as _license.xml_ inside `root directory/docker/`

    2. Open docker-compose.yml file. Replace _\<project name>_ with the project name chosen in step A-3

        ```yaml
        volumes:
        - /opt/SecureSpan/Gateway/node/default/etc/bootstrap/services/restman
        - ./build/gateway/_\<project name>_-1.0.0.gw7:/opt/docker/rc.d/deployment.gw7
        ```

    3. Execute the following command to deploy your Gateway container:

        ```console
        $ docker-compose up --force-recreate
        ```

    Note:
    `--force-recreate` is not required, but it's useful due to Docker caching the virtual filesystem it creates. When rebuilding the `gw7` package and restarting, sometimes the packages are not updated.

-------------------------------------------------------------------------------------------

### Following steps are specific to our Test Gateway policies. Follow these steps if you are using our (test Gateway) [https://github.com/CAAPIM/demo-gateway] as these steps describe Test Gateway policies. 

#### Verify the Docker Gateway
If you are using our [test gateway](https://github.com/CAAPIM/demo-gateway) then following these steps to verify if it is up or not

    1. Connect the Policy Manager using your Gateway credentials. The default values are `admin : password` and the IP is _\<gateway-ip>_:8080. Verify if the policies and services are created.
    
    1. Verify the service http://_\<gateway ip>_:8080/background is working in a browser. This is a sample service displaying a background colour. In this case, it will be blue.


<br/>

#### Modify BackgroundService policy and export and test

1. Modify the policy in Policy Manager. In `TestFolder1/BackgroundService`, edit `Return Template Response to Requestor` from the colour blue to red.

    ```CSS
    body {
        background-color: blue
    }
    ``` 

    Note: This step can also be done directly in a text editor by editing the policy directly. 

1. Execute `gradle export`

1. Verify changes in directory `TestFolder1/src/main/gateway/policy/TestFolder1/BackgroundService.xml`

1. Execute `gradle clean` and `gradle build`

1. Restart the Gateway

    1. Use `CTRL + C` to exit

    1. Execute the following command to bring the Gateway back up:

        ```console
        $ docker-compose up --force-recreate
        ```

1. Verify the service at the end point http://_\<gateway ip>_:8080/background. Colour should have changed from blue to red.