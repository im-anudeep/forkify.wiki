When ubuntu os is restarted, we need to restart all backend setup for selfcare ui to function properly

There are 3 levels of backend services that need to be restarted:
- Network chaincode (most internal)
- Network api (handles network chaincode communication)
- Apiserver (handles 3rd party integrations & talks to network api)

Start with most internal Network chaincode restart

**Step 1:**
open normal ubuntu terminal in maximise mode and check status of exited state docker container of chaincode by typing following command in terminal.

`docker ps -a`

we can see the docker containers are **exited** then we need to restart the exited docker containers without loosing the data.
(keep this ubuntu terminal open for us to recheck later)

**Step 2:**
to restart all the docker containers again
- open realmeds project in vs code and in vs code terminal navigate to following path.

`cd realmeds/network/setup`

**Step 3:**
run the following command in vs code terminal. 

`docker-compose -f docker-compose.yml up -d ca.realmeds.io orderer.realmeds.io peer0.org1.realmeds.io couchdb cli`

**The above command will restart ca, orderer, peer, couchdb and cli**.

We can check this back in normal ubuntu terminal that we left open to recheck updated status (docker ps -a).

**Step 4:**
But the chaincode version docker container will still be in exited state which also needs to be restarted.

We can do that using upgrade script provided in realmeds project
Navigate to following path in vs code terminal

`cd ../../scripts/network`

To update version of chaincode run following

`./upgrade.sh`

It will take sometime to finish. 

**Step 5:**
After this is done. Recheck status to confirm in ubuntu terminal (docker ps -a).
We can see new higher version in running state and earlier version in exited state hanging. We can remove hanging unused exited state containers with following command

`docker container prune`

If we check status now, we have all containers in running state. We can close ubuntu terminal now

**Step 6:**
We have restarted network chaincode and moving onto next level is network api

Start this by clicking on run (or keyboard shortcut Ctrl+Shift+d) and clicking play icon at top beside launch program

We can see in vs code terminal area, debug console tab becomes active and status of network api is shown as something like below





