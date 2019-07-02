## Single Module Repository

### Preparing a repository for exporting policies
1. Begin by downloading the [Gateway Developer Skeleton Repository (Single-Module)](https://github.com/CAAPIM/gateway-developer-skeleton-repo)

The skeleton repository contains all the essential files to begin using the plugin. The main components of this repository are the gradle files, they are configured to use the plugin. The docker-compose file serves as a testing container for any local changes. 

2. Open this project in IntelliJ IDEA (Any text editor will work, but terminal use is required) by selecting the `build.gradle` file from the repository.
    1. Select it using "Open as project".
    2. Select the option to use gradle auto-import
    3. Select to use default gradle wrapper

3. Open your `settings.gradle` file and change the property `rootProject.name` to any name of your choice.
```groovy
rootProject.name = '<project.name>'
```

4. Open `build.gradle` and change the gateway access properties.
   - Change the url to _https://your-gateway-ip:8443/restman_ in `GatewayConnection` field
    ```groovy
    GatewayConnection {
        url = 'https://localhost:8443/restman'
    }
    ```
   - Change the folder path in `folderPath` under `GatewayExportConfig`
    ```groovy
    GatewayExportConfig {
        folderPath = '/<project-folder>'
    }
    ```
### Exporting
**IntelliJ Instruction**
1. Open up the gradle project on the right side of the screen
2. Select your root project and execute `export` under `other`

**Terminal + Text Editor**
1. Execute
```console
$ ./gradlew export
```
### Building and Booting
**IntelliJ Instruction**
1. Open up the gradle project on the right side of the screen
2. Select your root project and execute `clean` and `build` under the `build` module

**Terminal + Text Editor**
1. Execute the following command in your base directory of repository.
```console
$ ./gradlew clean build
```

**Docker**
1. Boot up a Docker Gateway`
    1. Execute the following command in your base directory of the repository.
    ```console
    $ docker-compose up --force-recreate
    ```
Note:
`--force-recreate` is not required, but it's useful due to Docker caching the virtual filesystem it creates. When rebuilding the `gw7` package and restarting, sometimes the packages are not updated.

2. Verify the Docker Gateway
    1. Connect the Policy Manager to it using the credentials `admin : password` and verify if the policies and services are created.
    2. Verify the service http://localhost:8080/background is working in a browser. This is a sample service displaying a background colour. In this case, it will be blue.

### Exporting, Building, Booting (Example End-to-end Workflow)
1. Modify the policy in Policy Manager. In `TestFolder1/BackgroundService`, edit `Return Template Response to Requestor` from the colour blue to red.
```CSS
body {
    background-color: blue
}
``` 
Note: This step can also be done directly in IntelliJ by editing the policy directly. 

2. Go to IntelliJ and execute the `export` task
3. Verify changes in directory `TestFolder1/src/main/gateway/policy/TestFolder1/BackgroundService.xml`
4. Execute `clean` and `build`.
5. Restart the Gateway
    1. Use `CTRL + C` to exit
    2. Execute the following command to bring the Gateway back up.
    ```console
    $ docker-compose up --force-recreate
    ```
6. Verify the service at the end point http://localhost:8080/background. Colour should have changed from blue to red.

You have successfully worked through the Single Module repository. The next step is working with Multi-Modules repository. 
