Deploying the **Dashboard Report** process plugin involves copying the process jar-file and configuring environment variables for the business process engine (BPE). Information of fixed issues and new features see [Release Notes v1.1.0.0](https://github.com/medizininformatik-initiative/dsf-plugin-numdashboard/releases/tag/v1.1.0.0).


## Prerequisites

- A DSF installation of version 1.0.0 or higher. An installation guide can be found [here](https://dsf.dev/operations/latest/install.html).


## Deployment

- Add the [num-process-dashboard-report-1.1.0.0.jar](https://github.com/medizininformatik-initiative/dsf-plugin-numdashboard/releases/download/v1.1.0.0/num-process-dashboard-report-1.1.0.0.jar) to the DSF BPE folder `/opt/bpe/process`:

  ```
   wget https://github.com/medizininformatik-initiative/dsf-plugin-numdashboard/releases/download/v1.1.0.0/num-process-dashboard-report-1.1.0.0.jar
  ```

- Make sure the process is readable by the bpe user or group, for example by executing:  
 
    ```
    sudo chmod 440 num-process-dashboard-report-1.1.0.0.jar
    sudo chown root:bpe num-process-dashboard-report-1.1.0.0.jar
    ```
    
- Modify the process exclude config in `/opt/bpe/docker-compose.yml`
    - **DIC:**
    ```diff
    @@ +45,1 @@
           DEV_DSF_BPE_PROCESS_EXCLUDED: |
    +        netzwerk-universitaetsmedizinde_reportReceive|1.1
    ```
    - **HRP:**
    ```diff
    @@ +45,2 @@
           DEV_DSF_BPE_PROCESS_EXCLUDED: |
    +        netzwerk-universitaetsmedizinde_reportAutostart|1.1
    +        netzwerk-universitaetsmedizinde_reportSend|1.1
    ```

    _Additional processes may be listed in your process exclude config._


## Configuration 

- How to configure the Dashboard Report processes is described [here](https://github.com/medizininformatik-initiative/dsf-plugin-numdashboard/wiki/Dashboard-Report-Configuration-v1.1.x.x).


## Preparations & Starting the Dashboard Report Autostart/Send Process

- How to start/stop the Dashboard Report DIC Autostart Process and to start Dashboard Report DIC Send Process is described [here](https://github.com/medizininformatik-initiative/dsf-plugin-numdashboard/wiki/Dashboard-Report-DIC-Process-Control-v1.1.x.x).