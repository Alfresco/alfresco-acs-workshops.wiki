# Lab I


### Lab Overview:

This lab describes:
 *  Short Docker introduction, build custom image, start a docker container, kill a docker container, bash into a container, run commands inside a container, output container logs, all that is needed for customizing and troubleshooting personalized alfresco deployment.
 * Integration of maven fabric8 plugin into AMPs maven projects and how to properly configure the plugin.
 * Deploy a custom alfresco repository docker image using docker-compose.

### Before we start:
#### Prerequisites:
 * Git
 * Maven 3.5
 * OpenJDK 11.0.1
 * Docker
 * Docker-compose
##### Nice to have:
 * IDE (Intellij/Eclipse/etc)
 * Text Editor (Sublime Text/Notepad++/etc)

<details>

<summary><strong>You can validate that installed prerequisites by following the commands:</strong></summary>  

*Git:*
```
> git --version
git version 2.10.0.windows.1
```

*Maven:*
```
> mvn --version
Apache Maven 3.6.0
Maven home: C:\Program Files\apache-maven\bin\..
Java version: 11.0.1, vendor: Oracle Corporation,
```

*OpenJDK:*
```
> java -version
java version "1.8.0_191"
Java(TM) SE Runtime Environment (build 1.8.0_191-b12)
Java HotSpot(TM) 64-Bit Server VM (build 25.191-b12, mixed mode)
```

*Docker:*
```
> docker -v
Docker version 18.09.1, build 4c52b90
```

*Docker-compose:*
```
> docker-compose -v
docker-compose version 1.23.2, build 1110ad01
```
</details>

<details>

<summary><strong>Troubleshooting:</strong></summary>
<strong>Docker container suddenly dies:</strong>

This issue is common with MacOS and Windows, the problem is usually low RAM memory allocated to the docker daemon, this value can be modified by executing the following steps:

1. right click on the docker icon and go to "Setting" menu.

![](https://github.com/Alfresco/alfresco-acs-workshops/blob/feature/lab1_images/dockerDaemonRightClick.png)

2. select "Advanced" tab from the new windows

3. Increase memory capacity to at least 4gb.

![](https://github.com/Alfresco/alfresco-acs-workshops/blob/feature/lab1_images/dockerDaemonAdvancedTab.PNG)

</details>