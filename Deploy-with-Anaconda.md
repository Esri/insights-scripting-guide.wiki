
## Instructions for ArcGIS Insights 2020.2, 2020.3 or 2021.1 versions

1) Install [Anaconda](https://www.anaconda.com/distribution/#download-section)
2) Create a folder named ```gateway```
3) Copy ```selfsign.py``` into ```gateway``` folder
4) Copy the ```insights-base.yml``` file into the ```gateway``` folder.
5) Open _Anaconda's command prompt_ and CD into the ```gateway``` folder
6) Run below commands

    ```shell
    conda env create -f insights-base.yml
    conda activate insights-base
    python selfsign.py
    ```

7) Start the Kernel Gateway:

* Run this command if using __Insights in ArcGIS Enterprise__

    ```shell
    jupyter kernelgateway --KernelGatewayApp.ip=0.0.0.0 --KernelGatewayApp.port=9999 --KernelGatewayApp.allow_origin='*' --KernelGatewayApp.allow_credentials='*' --KernelGatewayApp.allow_headers='*' --KernelGatewayApp.allow_methods='*' --JupyterWebsocketPersonality.list_kernels=True --certfile=./server.crt --keyfile=./server.key
    ```

* Run this command if using __Insights Desktop__

    ```shell
    jupyter kernelgateway --KernelGatewayApp.ip=0.0.0.0 --KernelGatewayApp.port=9999 --KernelGatewayApp.allow_origin='*' --KernelGatewayApp.allow_credentials='*' --KernelGatewayApp.allow_headers='*' --KernelGatewayApp.allow_methods='*' --JupyterWebsocketPersonality.list_kernels=True
    ```

9) Open the kernel gateway url (usually, it's ```https://machine_name.domain_name.com:9999/api```) in the browser before using it to connect in the Insights web application and bypass the security exceptions. Please refer to the [bypassing security exceptions](https://github.com/Esri/insights-scripting-guide/wiki/Bypassing-security-exceptions) for Chrome, Safari and Firefox browsers.


10) _Optional:_  Stop Kernel Gateway by pressing _Control-C_ in the running window or close the window

_Note:_ If you would like to access your data in the scripting environment, create a ```data``` folder within ```gateway``` folder and put your files in it. Then, activate your conda environment after CD'ng into the ```data``` folder and run the appropriate gateway command to start the gateway.

## Instructions for ArcGIS Insights 2021.2 or above versions

1) Install [Anaconda](https://www.anaconda.com/distribution/#download-section)
2) Create a folder named ```gateway```
3) Copy ```selfsign.py``` into ```gateway``` folder
4) Copy the ```insights-latest.yml``` file into the ```gateway``` folder.
5) Open _Anaconda's command prompt_ and CD into the ```gateway``` folder
6) Run below commands

    ```shell
    conda env create -f insights-latest.yml
    conda activate insights-latest
    python selfsign.py
    ```

7) Start the Kernel Gateway:

* Run this command if using __Insights in ArcGIS Enterprise__

    ```shell
    jupyter kernelgateway --KernelGatewayApp.ip=0.0.0.0 --KernelGatewayApp.port=9999 --KernelGatewayApp.allow_origin='*' --KernelGatewayApp.allow_credentials='*' --KernelGatewayApp.allow_headers='*' --KernelGatewayApp.allow_methods='*' --JupyterWebsocketPersonality.list_kernels=True --certfile=./server.crt --keyfile=./server.key
    ```

* Run this command if using __Insights Desktop__

    ```shell
    jupyter kernelgateway --KernelGatewayApp.ip=0.0.0.0 --KernelGatewayApp.port=9999 --KernelGatewayApp.allow_origin='*' --KernelGatewayApp.allow_credentials='*' --KernelGatewayApp.allow_headers='*' --KernelGatewayApp.allow_methods='*' --JupyterWebsocketPersonality.list_kernels=True
    ```

9) Open the kernel gateway url (usually, it's ```https://machine_name.domain_name.com:9999/api```) in the browser before using it to connect in the Insights web application and bypass the security exceptions. Please refer to the [bypassing security exceptions](https://github.com/Esri/insights-scripting-guide/wiki/Bypassing-security-exceptions) for Chrome, Safari and Firefox browsers.


10) _Optional:_  Stop Kernel Gateway by pressing _Control-C_ in the running window or close the window

_Note:_ If you would like to access your data in the scripting environment, create a ```data``` folder within ```gateway``` folder and put your files in it. Then, activate your conda environment after CD'ng into the ```data``` folder and run the appropriate gateway command to start the gateway.