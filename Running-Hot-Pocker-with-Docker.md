Hot Pocket can be run in a Docker container. This section assumes you have Docker installed in your dev system. For Ubuntu systems, follow the instructions: [this](https://docs.docker.com/install/linux/docker-ce/ubuntu/) and [this](https://docs.docker.com/install/linux/linux-postinstall/).
These instructions are for development purposes only.

1. In the Hot Pocket repo directory, run `make release`. This will create a docker image named `hpcore:latest`.

2. For a simple test, run `docker run --rm -t -i hpcore version`

3. You can create an empty contract directory by running `docker run --rm -t -i hpcore new /mycontract`. However since Docker containers do not persist files, any contracts you create/modify will be lost when the container goes away.

4. To provide persistent storage, you can mount a Docker volume. Like the following:

   `docker run --rm -t -i --mount source=~/contracts,target=/contracts hpcore new /contracts/mycontract`

   The above will mount the `~/contracts` directory in your host machine as `/contracts` in your Docker container filesystem.

5. After running step [4] command, update the `~/contracts/mycontract/cfg/hp.cfg` file with correct values for your contract.

6. Run `docker run --rm -t -i --mount source=~/contracts,target=/contracts hpcore run /contracts/mycontract`