The server side can be run in a docker container. The `caao/osgi/CAAOOSGiBundle` directory provides Docker file, which will provide CentOS with java 7 and Apache Felix in it.

To run the container following commands are necessary:
```bash
docker build .
docker run -ti
```