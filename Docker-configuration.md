# Running Verify via SMS with Docker

The application is suited to execution under Docker as it is a basic Apache2 and PHP application. 

The docker file for Verify Via SMS is located in the docs folder https://github.com/teepeeoz/verifyviasms/blob/master/docs/Dockerfile 

You can build the Docker image yourself or download it from [Docker Hub](https://hub.docker.com/r/teepeeoz/verifyviasms/)

    docker pull teepeeoz/verifyviasms

You will need to set your Twilio account details before execution in the sample below

     docker run -d --name="vvs" -e TWILIO_SID="yourSID" -e TWILIO_TOKEN="yourToken" -e TWILIO_NUMBER="+yourNumber" -p 80:80 teepeeoz/verifyviasms