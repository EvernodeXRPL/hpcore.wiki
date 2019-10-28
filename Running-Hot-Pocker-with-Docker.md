Hot Pocket can be run in a Docker container. This section assumes you have Docker installed in your dev system. For Ubuntu systems, follow the instructions [installation](https://docs.docker.com/install/linux/docker-ce/ubuntu/) and [sudo fix](https://docs.docker.com/install/linux/linux-postinstall/).
These instructions are for development purposes only.

1. In the Hot Pocket repo directory, run `make docker`. This will build hpcore and create a docker image named `hpcore:latest`.
2. For a simple test, run `docker run --rm -t -i hpcore version`

**For convenient testing, you can use the provided scripts to create and run a Hot Pocket cluster.**

_To run the scripts, you need to have [sudo fix](https://docs.docker.com/install/linux/linux-postinstall/) applied._

1. Make sure you have run `make docker` already.
2. Run `./cluster-create.sh 4` This will create a Hot Pocket cluster with 4 nodes hosting the sample echo contract.
3. To run each node in the cluster, run `./cluster-start.sh N` where N is the node number you want to start. For example, `./cluster-start.sh 1` will start the Node 1 of your cluster.
4. Press ctrl+C if you want to terminate the node while it's running.

**Running hpcore docker container with a custom contract directory:**

1. You can create an empty contract directory by running `docker run --rm -t -i hpcore new /mycontract`. However since Docker containers do not persist files, any contracts you create/modify will be lost when the container stops.

2. To provide persistent storage, you can mount a Docker volume. Like the following:

   `docker run --rm -t -i --mount source=~/contracts,target=/contracts hpcore new /contracts/mycontract`

   The above will mount the `~/contracts` directory in your host machine as `/contracts` in your Docker container filesystem.

3. After running step [4] command, update the `~/contracts/mycontract/cfg/hp.cfg` file with correct values for your contract.

4. Run `docker run --rm -t -i --mount source=~/contracts,target=/contracts hpcore run /contracts/mycontract`