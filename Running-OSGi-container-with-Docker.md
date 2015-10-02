The server side can be run in a docker container. The `caao/osgi/CAAOOSGiBundle` directory provides Docker file, which will provide CentOS with java 7 and Apache Felix in it. You will need about 500MG for this image.

To run the container following commands are necessary:
```bash
docker build -t felix-centos .
docker run -ti felix-centos
```
This will bring up the container with running felix in it.
TODO: finish the installing web console and deployment of the bundle.