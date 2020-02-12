Running SummTriver will depend of which version was downloaded. However, in all the cases, in order to run SummTriver it is necessary to create a configuration xml file, such as the one included in the Example folder.

# GitHub

If the version of SummTriver was downloaded using GitHub, it is necessary to go to the folder SummTriver_src and type on the console `perl summTriver_Exp.perl [ABSOLUTE PATH TO CONFIG FILE]`.

In the example folder, there is a file called `example.xml`, which can be used to test SummTriver. For example, if the example file is located in the path `/home/adrian/SummTriver/Example/example.xml`, then the way to call SummTriver is the following one:

`perl summTriver_Exp.perl /home/adrian/SummTriver/Example/example.xml`

# Docker

In the case you're using Docker to run SummTriver, you need to mount (described below) a folder into SummTriver docker container and create a configuration file, where the paths are relative to a folder in the container. We have added some configuration examples in the Example folder. In `example_docker1.xml` the data uses the examples found in the docker container (not accesible from the outside), but creates a result folder in the mounted folder. In `example_docker2.xml`, the data is located in the mounted folder. In all the cases, the paths for the input and output files are absolute but considering that the root is the folder `/DataInDocker/`.

Thus, in order to run SummTriver through Docker, you need to type:
```
docker run --rm -t -v [ABSOLUTE PATH OF DIRECTORY TO MOUNT]:/DataInDocker summtriver /DataInDocker/[NAME OF THE CONFIGURATION FILE]
```

So for example, if we have our data in `/home/adrian/SummTriver/Example/` and use the configuration file `example_docker2.xml` then we need to do:
```
docker run --rm -t -v /home/adrian/SummTriver/Example/:/DataInDocker summtriver /DataInDocker/example_docker2.xml
```
