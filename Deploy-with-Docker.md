### Instructions for Docker

1) Install [Docker](https://www.docker.com/products/docker-desktop)
2) Create a folder named ```gateway```
3) Copy ```selfsign.py``` and ```Dockerfile``` into ```gateway``` folder
4) Run ```selfsign.py``` to create certificates in the ```gateway``` folder

    ```shell
    python selfsign.py
    ```

5) Create a ```data``` folder within ```gateway``` and put your data files there
6) Run this command to create the Kernel Gateway Docker image

    ```shell
    docker build -t insights-gateway .
    ```

7) Start the Kernel Gateway

    ```shell
    docker run -p 9999:9999 insights-gateway
    ```

_Note: We highly recommend deployment with Anaconda because of its ease of use._