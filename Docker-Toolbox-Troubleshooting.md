### Best practices
- Run `docker compose down -v` when you're done working on a project. (note: some projects may refresh the database on docker-compose down -v)
- Run `docker-machine stop` before shutting down your computer (not applicable to Docker Desktop)
- Some operating systems cause issues if your containers are running when they go to sleep. Try stop containers if you can before your computer goes to sleep (e.g. hit `CTRL C` on terminal running container)
- If running Docker Desktop for Mac, make sure that cloud sync is not turned on for the folders where your code lives, cloud sync can cause issues with the link between volumes and the local file system.

### Things you'll need
- These instructions are for Docker Toolbox, not Docker. 
- **Container name:** called containter_name below
    - See docker-compose.yml file. This can be specified there via `containter_name: zzzz` in a service
- **Volume name:** called volume_name below
    - See docker-compose file. The volume name can be specified and then docker adds the folder name to the begining of it for some reason

### Trouble Shooting

#### General maintenance and upkeep

Many problems using docker result from not properly shutting down your containers (`docker-compose down -v;`) after you're done using them, as well as shutting down your docker machine before you shutdown your computer (e.g. `docker-machine stop`). 

In addition, I highly recommend cleaning up dangling and old images/containers/volumes from time to time. The commands to do this are below.

#### Unexplained errors: increase the memory of your docker-machine
- If you've tried everything below and you just can't get it to work, the problem is sometimes that your VM is running out of memory
- Increase your memory with these commands
    1. remove your default machine `docker-machine rm -f default`
    1. add a new, larger machine than the default one `docker-machine create --virtualbox-memory "8000" --virtualbox-disk-size "30000" --virtualbox-cpu-count "4" --driver virtualbox default`
        - Note: these steps haven't been tested and these sizes haven't either
    1. the numbers you use in the previous step may need to be altered based on the resources available on your machine, but I recommend giving the VM as many resources as you can spare. That said, I don't know the negative concequenses of giving the VM too much.
- Important: deleting your docker machine may cause you to lose data stored in named volumes. It may also cause your images to re-build
- Note: This should only be needed in very difficult issues. If you find yourself following these steps often, then you ought to look into other ways to solve your problem.

#### If you see `SSL error: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed`

1. Run `docker-machine restart`
2. Then `docker-machine env`
   - You should see something like the following: 
   `Error checking TLS connection: Error checking and/or regenerating the certs: There was an error validating certificates for host "192.168.99.100:2376": x509: certificate has expired or is not yet valid
You can attempt to regenerate them using 'docker-machine regenerate-certs [name]'.`
3. Run `docker-machine regenerate-certs` and confirm Y to regenerate SSL certificates.
5. Run `docker-machine env` to confirm everything looks good.

#### If you see `Couldn't connect to Docker daemon`

1. Try `docker-machine start default`
1. Run `eval "$(docker-machine env default)"`

#### If you see `Temporary failure resolving 'archive.ubuntu.com'` OR `E: Failed to fetch http://archive.ubuntu.com` OR any other network error

These errors pop up for several different reasons so hopefully one of the solutions below will work. 

1. Try to re-run the build command, sometimes the servers just let us connect
1. Try restarting the docker machine `docker-machine restart`
1. Try running the command `dockerCleanAll` found below in helpful commands
1. Try restarting your computer. Sometimes the networks get messed and just need to be restarted. 
1. Try again later. Sometimes this is just a mirror online that is temporarily down and you just have to try again later.
1. If nothing works, you may need to increase the memory of your docker-machine (see steps above)

#### If you see `Cannot start service [your_service]: driver failed programming external connectivity on endpoint [container_name]` or `Bind for 0.0.0.0:8000 failed`

1. Make sure you run `docker-compose down -v;` on all other containers that could still be open

#### If you see `IOError: [Errno 13] Permission denied:`

The cause of this for me was that a file I had downloaded didn't have the right permissions set for some reason. I had to delete the file in question and re-download it. You could probably change the owner of the file as well. 


#### If you see `file not found` or `directory not found` errors

These errors probably mean that a folder is not mounting correctly. 

1. make sure that the folder that your files are in is shared with your virtualbox machine
  1. See VirtualBox > settings > shared folders
  1. Restart the machine `docker-machine restart`
1. Make sure VirtualBox is running the latest version
  1. If not, make sure to stop all running machines, upgrade VirtualBox, and then try again.


#### To update your `node_modules` and/or `bower_components` folder in docker
1. Run `docker-compose down -v; docker-compose up --build`
    - This will only work if the bower.json or package.json has changed. Docker will see the change and update the packages
    - Note: sometimes this doesn't work, so you may have to move on to later steps
1. First try to start the container_name container 
    1. Open the Docker Quick Start Terminal 
    1. Navigate to where this code is located on your computer
    1. Start container_name by running `docker-compose up`
1. If the container doesn't exit (i.e. if the terminal just stops and doesn't let you type)
    1. Open a new Docker Quickstart Terminal
    1. Connect to the running container `docker exec -it container_name bash`
    1. Run `npm install` and/or `bower install --allow-root`
1. If the docker container doesn't keep running
    1. Delete the volume holding your node_modules 
        1. Run `docker volume rm [volume_name]` e.g. `docker volume rm foldername_node_modules`
            - Note: to find your volume name, list all volumes on your machine with the `docker volume ls`
            - Note: if you get this error `Unable to remove volume, volume still in use:` you may need to run `docker-compose down`
    1. Delete the volume holding your bower_components
        1. See instructions to delete volume for node_modules, just change the [volume name]
    1. Run `docker-compose up --build`

#### If you run out of space on the device

You'll sometimes see errors like "No space left on device"

1. Clean up all dangling images, containers, and volumes 

- `docker rmi $(docker images -a --filter=dangling=true -q)`
    - Clean up all dangling (unused) docker images
- `docker rm $(docker ps --filter=status=exited --filter=status=created -q)`
    - Clean up all exited containers
- `docker volume rm $(docker volume ls -q -f dangling=true)`
    - Clean up all dangling (unused) volumes

#### To see what is inside a running container
- run `docker exec -it [container_name] bash` (e.g.  `docker exec -it container_name bash`)

#### To see what is inside a built docker image
- run `docker run -t -i [image_name] bash` (e.g.  `docker run -t -i image_name bash`)

### Trouble with Docker Desktop for Mac

#### If when first building from a repo you see errors appearing to stem from missing files e.g. 
`PHP Fatal error:  Uncaught Error: Class 'Illuminate\Foundation\Application' not found`

-or-

`Module build failed: Error: ENOENT: no such file or directory, open '/var/www/html/node_modules/...`

1. Make sure that you do not have cloud sync turned on for the folder containing the code or one of its parent folders. If you did, turn off cloud sync, or relocate the code to a folder not using cloud sync.
2. Restart Docker Desktop and reattempt building by running `docker-compose down -v` followed by `docker-compose up --build`

### Helpful Commands

The following can be added to your .bash_profile file or just used as a reference. 

```
alias dockerCleanImages='docker rmi $(docker images -a --filter=dangling=true -q)'
alias dockerCleanPs='docker rm $(docker ps --filter=status=exited --filter=status=created -q)'
alias dockerCleanVolumes='docker volume rm $(docker volume ls -q -f dangling=true)'
alias dockerCleanAll='dockerCleanPs; dockerCleanImages; dockerCleanVolumes'
alias dockerCleanExited='docker rm -v $(docker ps -a -q -f status=exited)'
dockerConnectPs(){
	docker exec -it $1 bash
}
dockerConnectImage(){
	docker run --rm -it $1
}
alias dockerUp="docker-compose down -v; docker-compose up --build"
alias dockerDown="docker-compose down -v;"
alias dockerStop="docker-compose down -v; docker-machine stop"
```