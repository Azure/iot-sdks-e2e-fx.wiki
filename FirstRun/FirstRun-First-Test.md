# Running your first test

## Step 1: Deploy containers and create azure objects needed for tests
Inside the `deploy-containers` directory on this repo, use the deploy.py script to deploy objects.  This creates docker containers with the code we're testing and it also creates Azure resources (e.g. IoTHub devices and modules) used by the tests.

We're going to use the node.js SDK for this example, you can replace the word "node" in the image name to test with a different SDK.

On Windows, run `python deploy.py iothub --image %IOTHUB_E2E_REPO_ADDRESS%/node-e2e-v3:lkg`
On Linux, run `python deploy.py iothub --image $IOTHUB_E2E_REPO_ADDRESS/node-e2e-v3:lkg`

```
F:\repos\e2e-fx\deploy-containers>python deploy.py iothub --image %IOTHUB_E2E_REPO_ADDRESS%/node-e2e-v3:lkg
Using new image: <REDACTED>/node-e2e-v3:lkg
clearing test_module object
clearing friend_module object
clearing iotedge object
clearing test_device object
clearing leaf_device object
Creating new device on hub bertk-edge.azure-devices.net
creating device BERTK_GRP_218_test_device
creating module BERTK_GRP_218_test_device/testMod
running [docker stop testMod]
Error response from daemon: No such container: testMod
Error spawning ['docker', 'stop', 'testMod']
Process returned 1
process output: b''
Ignoring failure
running [docker rm testMod]
Error: No such container: testMod
Error spawning ['docker', 'rm', 'testMod']
Process returned 1
process output: b''
Ignoring failure
running [docker run -d -p 8099:8080 -p 8199:22 -p 8140:8040 --name testMod --restart=on-failure:10 --cap-add NET_ADMIN --cap-add NET_RAW <REDACTED>/node-e2e-v3:lkg]
Unable to find image '<REDACTED>/node-e2e-v3:lkg' locally
lkg: Pulling from node-e2e-v3
c87736221ed0: Already exists
<<--SNIP-->>
5f21f226bc9b: Pull complete
Digest: sha256:7d08213ec82e0142a2b1f6b0574be67536b4c682f43b13ab995b654be6306b0c
Status: Downloaded newer image for <REDACTED>/node-e2e-v3:lkg
```

## Step 2: Verify deployment

You should be able to run `docker ps` and see the code you're testing running.  This will always be called testMod, even if you're not testing IoTHub or IoTEdge modules:

```
F:\repos\e2e-fx\deploy-containers>docker ps
CONTAINER ID        IMAGE                                  COMMAND                  CREATED             STATUS              PORTS                                                                            NAMES
1cab542767a8        <REDACTED>/node-e2e-v3:lkg             "/usr/local/bin/node…"   5 minutes ago       Up 5 minutes        9229/tcp, 0.0.0.0:8199->22/tcp, 0.0.0.0:8140->8040/tcp, 0.0.0.0:8099->8080/tcp   testMod
7f5236258e4a        registry:2                             "/entrypoint.sh /etc…"   52 minutes ago      Up 52 minutes       0.0.0.0:5000->5000/tcp                                                           registry

F:\repos\e2e-fx\deploy-containers>
```

## Step 3: Look at the test settings

This step is purely informational.  The test settings are stored in `_horton_settings.json` in the root of your clone.  At this point, you can see the names of devices and modules that Horton will use.

```
{
  "iothub": {
    "connection_string": "<REDACTED>"
  },
  "test_module": {
    "adapter_address": "http://localhost:8099",
    "connection_type": "connection_string",
    "container_name": "testMod",
    "container_port": 8080,
    "device_id": "BERTK_GRP_218_test_device",
    "host_port": 8099,
    "image": "<REDACTED>/node-e2e-v3:lkg",
    "language": "node",
    "module_id": "testMod"
  },
  "test_device": {
    "adapter_address": "http://localhost:8099",
    "connection_type": "connection_string",
    "container_name": "testMod",
    "container_port": 8080,
    "device_id": "BERTK_GRP_218_test_device",
    "host_port": 8099,
    "image": "<REDACTED>/node-e2e-v3:lkg",
    "language": "node"
  },
  "net_control": {
    "adapter_address": "http://localhost:8140",
    "container_port": 8040,
    "host_port": 8140,
    "test_destination": "<REDACTED>"
  },
  "horton": {
    "image": "<REDACTED>/node-e2e-v3:lkg"
  }
}
```

## Step 4: Get credentials

Run `python get_credentials.py` to add connection credentials to `_horton_settings.json`

```
F:\repos\e2e-fx\deploy-containers>python get_credentials.py
Added connection string for test_device device BERTK_GRP_218_test_device
Added connection string for test_module module BERTK_GRP_218_test_device,testMod

F:\repos\e2e-fx\deploy-containers>
```

After you do this, you should see connection strings inside your `_horton_settings.json` file.

```
<<--SNIP-->>
  "test_module": {
    "adapter_address": "http://localhost:8099",
    "connection_string": "HostName=<REDACTED>;DeviceId=BERTK_GRP_218_test_device;ModuleId=testMod;SharedAccessKey=<REDACTED>",
    "connection_type": "connection_string",
    "container_name": "testMod",
<<--SNIP-->>
```

## Step 5: Run the tests
To run the tests, run `pytest --scneario=iothub_module` in the `test-runner` directory.

The `invalid status code 'Not Found'` warnings are OK to ignore

```
F:\repos\e2e-fx\test-runner>pytest --scenario=iothub_module
============================= test session starts =============================
platform win32 -- Python 3.6.3, pytest-3.8.2, py-1.6.0, pluggy-0.7.1
rootdir: F:\repos\e2e-fx\test-runner, inifile: pytest.ini
plugins: timeout-1.3.2, testdox-1.1.1, repeat-0.7.0, mock-1.10.0, cov-2.6.0, asyncio-0.10.0
collecting 249 items
Using mqtt
Callng 'WrapperApi.get_capabilities_sync'(<adapters.rest.rest_wrapper_api.WrapperApi object at 0x0000020A123F1FD0>)
Function WrapperApi.get_capabilities_sync raised Operation returned an invalid status code 'Not Found'
Callng 'WrapperApi.get_capabilities_sync'(<adapters.rest.rest_wrapper_api.WrapperApi object at 0x0000020A12406198>)
Function WrapperApi.get_capabilities_sync raised Operation returned an invalid status code 'Not Found'
<<--snip-->>
HORTON: starting run: ['--testdox', '--showlocals', '--tb=short', '--scenario=iothub_module']
{
  "eventhub": {
<<--SNIP-->>
    "transport": "mqtt"
  }
}
collected 249 items

test_iothub_module.py
IoTHubModuleClient
 [x] Can connect and immediately disconnect
 [x] Can send telemetry directly to IoTHub
 >>> Can send telemetry directly to IoTHub using the new Horton HubEvent[1K character string]
 >>> Can send telemetry directly to IoTHub using the new Horton HubEvent[64k character string]
 >>> Can send telemetry directly to IoTHub using the new Horton HubEvent[object with 3 layers]
 >>> Can send 5 telemetry events directly to iothub
 [x] Can connect, enable twin, and disconnect
 [x] Can get the most recent twin from the service
 >>> Can get the most recent twin from the service 5 times
 [x] Can receive desired property patches as events
 [x] Can set reported properties which can be successfully retrieved by the service
 [x] Can set reported properties 5 times and retrieve them from the service
                                                                         [ 66%]
test_network_disconenct_mechanism.py
Network Disconnection Mechanism
 >>> Can disconnect and reconnect the network[use iptables DROP]
 >>> Can disconnect and reconnect the network[use iptables REJECT]
 >>> Fails with an invalid disconnection type
 >>> Does not fail if reconnecting without disconnecting
 >>> Does not fail if reconnecting twice[use iptables DROP]
 >>> Does not fail if reconnecting twice[use iptables REJECT]
                                                                         [100%]

==================== 7 passed, 11 skipped in 50.23 seconds ====================
```

## Some notes on this run:
1. If you're running on Linux, you should be able to test IoTEdge by replacing the word `iothub` with `iotedge` in the deploy.py command line.
2. If you want to see more output when running the tests, add `-s` to your pytest command line.
3. If you want to see full output from your SDK, open a new window and run `docker logs -f testMod`