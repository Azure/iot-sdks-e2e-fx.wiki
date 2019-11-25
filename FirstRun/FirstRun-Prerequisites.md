# Prerequisites for running Horton (Linux and Windows)

Tested on Ubuntu 16.04, 18.04, and Windows 10.

## If running on an Azure Linux VM:
Follow this link to [create VM](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/quick-create-portal) directly on the azure portal

Recommended minimum configuration: `Standard B2s`

Recommend image: [Ubuntu Server 18.04 LTS](https://ms.portal.azure.com/#create/Canonical.UbuntuServer1804LTS-ARM)

Recommend region: `South Central US` (primarily for proximity to the private Docker container repository that we use)

## If running a Linux VM on your desktop under HyperV:

When you create your VM under Hyper-V, make sure your VM is connected to a Virtual Switch with `Connection type` set to `External network`.  For instructions, on how to do this, look [here](https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-switch-for-hyper-v-virtual-machines).

If you use the `Hyper-V Quick Create` app to create your VM, you should be aware that the size of the virutal disk on your VM may be limited to a small number (4 GB), which is not enough to run this framework.  You should be prepared to expand your VM storage, or you should create a VM and install Linux manually.

By default, Hyper-V creates VMs with a single virtual CPU.  You should increase this number.  While you're in the settings page, you should also increase the available memory (4 GB+ recommended).

Make sure your virtual disk is big enough.  Because this framework relies heavily on Docker and a local image repository, 100 GB+ is a good size.

[Desktop Ubuntu 18.04](https://www.ubuntu.com/download/desktop/thank-you?country=US&version=18.04.2&architecture=amd64) is recommended.  This framework also been tested on Ubuntu 16.04

## Python 3.6+
Verify this by running `python --version`:
```
(Python-3.7.5) bertk@bertk-newvm-1:~$ python --version
Python 3.7.5
```

Also make sure you have pip installed correctly.  Make sure the python version at the end is correct.
```
(Python-3.7.5) bertk@bertk-newvm-1:~$ pip --version
pip 19.3.1 from /home/bertk/env/Python-3.7.5/lib/python3.7/site-packages/pip (python 3.7)
```

One possible route is to install python via the `scripts/setup/install_python.sh` script in this repo.

## Docker
Run `docker -v` to make sure you have this:
```
(Python-3.7.5) bertk@bertk-newvm-1:~/repos/e2e-fx/scripts/setup$ docker -v
Docker version 3.0.5, build ba9934d4
```

On Linux one possible route is to install the Moby engine via `scripts/setup/install_moby.sh` script in this repo.  Be careful if you do this because Docker and Moby cannot live side-by-side.

## Local docker container repository
In some scenarios, Horton uses a local container repository.  YOu can set this up by running `docker run -d -p 5000:5000 --restart=always --name registry registry:2`

```
F:\>docker run -d -p 5000:5000 --restart=always --name registry registry:2
Unable to find image 'registry:2' locally
2: Pulling from library/registry
c87736221ed0: Pull complete
1cc8e0bb44df: Pull complete
54d33bcb37f5: Pull complete
e8afc091c171: Pull complete
b4541f6d3db6: Pull complete
Digest: sha256:8004747f1e8cd820a148fb7499d71a76d45ff66bac6a29129bfdbfdc0154d146
Status: Downloaded newer image for registry:2
7f5236258e4a58b855789bf0540ad00d0fa3ebe77989892d111afe93c87b8347
```

And you can verify it by running `docker ps` and looking for a container named `registry`
```
F:\>docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
7f5236258e4a        registry:2          "/entrypoint.sh /etc…"   5 seconds ago       Up 3 seconds        0.0.0.0:5000->5000/tcp   registry
```

## IoTEdge (currently Linux only in Horton)
To test against IoTEdge, you need IoTEdge installed.

One route to install this is to run `scripts/setup/setup-iotedge.sh/`:
```
(Python-3.7.5) bertk@bertk-newvm-1:~/repos/e2e-fx/scripts/setup$ ./setup-iotedge.sh
Checking for Microsoft APT repo registration
Microsoft APT repa already registered.  Done.
Reading package lists... Done
Building dependency tree
Reading state information... Done
iotedge is already the newest version (1.0.8-2).
```

## Python libraries

Step 1: Run `pip install -r requirements.txt` in the `test-runner` directory.

```
F:\repos\e2e-fx\test-runner>pip install -r requirements.txt
Requirement already satisfied: setuptools==40.4.3 in c:\python36\lib\site-packages (from -r requirements.txt (line 1)) (40.4.3)
<<-- SNIP -->>
Successfully installed future-0.18.2 junitparser-1.4.0 pytest-3.8.2 six-1.11.0 urllib3-1.24.2
F:\repos\e2e-fx\test-runner>
```

Step 2: Run `pip install -e horton_helpers` in the root of this repo:
```
F:\repos\e2e-fx>pip install -e horton_helpers
Obtaining file:///F:/repos/e2e-fx/horton_helpers
Installing collected packages: horton-helpers
  Running setup.py develop for horton-helpers
Successfully installed horton-helpers

F:\repos\e2e-fx>
```
__This is only needed to debug the Python SDK.  It is not needed for debugging any other SDKs.___

Step 3: If you are debugging the Python SDK, you need to install the Python glue.  To do this, run `pip install -e python_glue` in the
`docker_images/pythonv2/wrapper` directory in this repo:


```
F:\repos\e2e-fx\docker_images\pythonv2\wrapper>pip install -e python_glue
Obtaining file:///F:/repos/e2e-fx/docker_images/pythonv2/wrapper/python_glue
Installing collected packages: python-glue
  Running setup.py develop for python-glue
Successfully installed python-glue

F:\repos\e2e-fx\docker_images\pythonv2\wrapper>
```

## Environment variables
You need the following environment variables set.  The connection string is your IoTHub connection string.  The E2E_REPO variables are for the Docker container repository that Horton uses.  You can get these form the sdkbld keyvault or from a coworker.  Make sure these are set whenever you run Horton.  Put them in your `.bashrc` or something like that.

* `IOTHUB_E2E_CONNECTION_STRING`
* `IOTHUB_E2E_REPO_ADDRESS`
* `IOTHUB_E2E_REPO_PASSWORD`
* `IOTHUB_E2E_REPO_USER`

## Login to container repository
To run Horton, you need to be connected to our container repository.
* On Windows, run `docker login -u %IOTHUB_E2E_REPO_USER% -p %IOTHUB_E2E_REPO_PASSWORD% %IOTHUB_E2E_REPO_ADDRESS%`
* On Linux, run `docker login -u $IOTHUB_E2E_REPO_USER -p $IOTHUB_E2E_REPO_PASSWORD $IOTHUB_E2E_REPO_ADDRESS`

```
F:\>docker login -u %IOTHUB_E2E_REPO_USER% -p %IOTHUB_E2E_REPO_PASSWORD% %IOTHUB_E2E_REPO_ADDRESS%
WARNING! Using --password via the CLI is insecure. Use --password-stdin.
Login Succeeded
F:\>
```