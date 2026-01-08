# Container Integration on the Portenta X8 for IoT: Mosquitto, Node-RED, InfluxDB, and Grafana

## Summary

This project describes the implementation of containerized environments on the **Portenta X8** to integrate essential IoT tools such as **Mosquitto**, **Node-RED**, **InfluxDB**, and **Grafana**. The process involves the installation and configuration of individual containers and the integration of an **ESP32** module for seamless data transmission.

The implemented system demonstrates a scalable and efficient solution for IoT applications, enabling real-time data visualization and secure data storage. The key results demonstrate the capability of the **Portenta X8** as a robust and versatile platform for advanced IoT development.

## Introduction

The **Internet of Things (IoT)** has transformed the way we interact with the digital world, enabling the interconnection of devices through the Internet for real-time data collection and analysis. This advancement has generated a growing need for technological solutions that allow efficient integration and management of multiple systems and devices.

In this context, **containers** have emerged as a key tool for the implementation of modular and scalable applications. The use of containers allows different applications and services to run in isolation, simplifying their management, updating, and deployment. In addition, they offer great flexibility and efficiency in IoT environments, where connectivity and real-time data processing are crucial.

This report details the process of implementing containers on the **Portenta X8** microcontroller, a robust platform designed for advanced IoT applications. Through the use of tools such as **Mosquitto** for MQTT communication, **Node-RED** for automation, **InfluxDB** for time-series storage, and **Grafana** for visualization, an efficient architecture is built that enables the management and monitoring of data from IoT devices. The **Portenta X8**, with its processing capability and Docker support, provides an ideal foundation for running and coordinating these containers, achieving effective and scalable integration.

The main objective of this work is to present step by step how the container configuration was carried out, describing the commands used and the tools implemented, and finally to demonstrate how this solution can facilitate the development of high-performance IoT applications.

## Methodology

The implementation of containers on the **Portenta X8** was carried out following a systematic approach that involved several key steps. The stages of the container installation and configuration process, as well as the tools used, are described below. It should be noted that this process was performed in a **Windows** environment. The commands may vary if other operating systems are used.

## Portenta X8 Update

Before continuing, it is highly recommended to **update the operating system** of the **Portenta X8**. Older versions often present errors that can affect the overall performance of the device, especially in the execution and management of containers.

To perform the update to the latest version, visit the following official link: [https://docs.arduino.cc/tutorials/portenta-x8/image-flashing/](https://docs.arduino.cc/tutorials/portenta-x8/image-flashing/) (Marquínez, 2024), where you will find various methods to update your device.

Keeping the **Portenta X8** up to date is essential to ensure optimal operation, take advantage of the latest improvements, and apply bug fixes.

## 1. Downloading the Portenta X8 Library in Arduino IDE

The first step in setting up the environment to work with the **Portenta X8** was the installation of the appropriate library in the **Arduino IDE**. This library provides the necessary tools to program and use the **Portenta X8**, ensuring that the development environment recognizes and is compatible with this device. In addition to the specific library, the installation process includes the **ADB (Android Debug Bridge)** tool, which is used to establish communication with the **Portenta X8**. This tool is essential for data transfer and for managing the device configuration from the development environment.

To perform the download and configuration, follow the steps below:

- Open the **Arduino IDE**.
- **Tools > Board Manager > Portenta X8 > Arduino Mbed OS Portenta Boards**.

This process installs the necessary libraries along with the **ADB** tool, which facilitates communication with the device.

This process is illustrated in the following image:

![Installation of the library for the Portenta X8 in the Arduino IDE Board Manager](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/1.facility_of__adb.png)

*Installation of the library for the Portenta X8 in the Arduino IDE Board Manager.*


## 2. Accessing the ADB Tool

To access the **ADB** tool, it is necessary to navigate to the directory where the tool is installed. This is accomplished using the following command in the **Windows PowerShell** terminal:


```bash
cd C:\Users\USER\AppData\Local\Arduino15\packages\arduino\tools\adb\32.0.0
```

The previous command allows access to the folder where the **ADB** tool is located. It is important to note that the username (**USER** in this case) must be replaced with the corresponding one on each computer, as well as the **Arduino IDE** location, which may vary depending on the installation directory.

This process is based on the **Windows** operating system, so the commands may differ if another operating system is used.

This process is illustrated in the following image:

![Path to access the ADB tool](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/2.terminal_with_adb_directory.png)

*Path to access the ADB tool.*

## 3. Using the `.\adb shell` y `sudo su -` Commands

To access the device terminal and obtain superuser privileges, the following commands are used:

1. **Accessing the device terminal**: To start an interactive ADB session on the device, the following command is used:

```bash
.\adb shell
 ``` 

This command allows you to remotely access the operating system of the **Portenta X8**, from where you can execute various commands.

2. **Obtaining superuser privileges**: Once inside the device, to obtain administrator privileges, the following command is executed:


```bash  
sudo su -
```

This command switches the user to superuser, granting full access to all system functions. It is important to note that, by default, the user password is (`fio`). This is the default value on the **Portenta X8** and must be used to authenticate superuser access.

This process is illustrated in the following image:

![Use of the `.\adb shell` and `sudo su -` commands to access the terminal and obtain superuser privileges](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/3.connection_super_user_portentax8.png)

*Use of the `.\adb shell` and `sudo su -` commands to access the terminal and obtain superuser privileges.*

## 4. Checking Docker Status

To verify whether Docker is running on the system, the following command is used:


```bash
systemctl status docker
```

This command displays the current status of the Docker service on the device, indicating whether it is active and running correctly. If the service is running, a message indicating its status as `active (running)` will appear.

If Docker is not running, the service can be started with the following command:


```bash
systemctl start docker
```

This process is illustrated in the following image:

![Checking Docker status with the `systemctl status docker` command](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/4.verify_docker.png)

*Checking Docker status with the `systemctl status docker` command.*

## 5. Creating the Internal Network for Containers

To create an internal connection network for Docker containers, the following command is used:


```bash
docker network create --driver bridge --subnet=172.22.0.0/16 iot-network
```

This command creates a new internal network named `iot-network` using the `bridge` driver, which is the default driver for isolated networks in Docker. In addition, an IP address range is specified for the network with the option `--subnet=172.22.0.0/16`, ensuring that the containers connected to this network have IP addresses within that range.

To verify that the network has been created correctly, the following command can be used:


```bash
docker network ls
```

This command lists all existing Docker networks, including the newly created `iot-network`. If the network is correctly configured, it should appear in the list.

This process is illustrated in the following image:

![Creation and verification of the internal container network with `docker network create` and `docker network ls`](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/5.red_created.png)

*Creation and verification of the internal container network with `docker network create` and `docker network ls`.*

## 6. Connecting to the Wi-Fi Network

To connect the device to a Wi-Fi network, the following command is used:

```bash
nmcli device wifi connect "SSID" password "PASSWORD"
```

In this command, `SSID` must be replaced with the name of the Wi-Fi network you want to connect to, and `PASSWORD` with the corresponding password.

It is important to remember that the `SSID` and `PASSWORD` are specific values for each network, so you must adapt them to your configuration.

Subsequently, you can use the following command to check the status of network devices:

```bash
nmcli device status
```

This command displays the current status of network devices on the system, allowing you to verify whether the Wi-Fi connection has been established correctly.

This process is illustrated in the following image:

![Connecting to the Wi-Fi network using `nmcli`](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/6.Connect_wifi.png)

*Connecting to the Wi-Fi network using `nmcli`.*

## 7. Verifying the Assigned IP Address

To verify the IP address assigned by default to the network interface, the following command is used:


```bash
nmcli dev show wlan0
```

This command displays the current configuration of the `wlan0` network interface, including the IP address assigned to the device. On the line (`IP4.address [1]`), observe the IP address assigned to the device. It is important to verify the network class configured (in this case, it is a Class C network), as this information will be useful for configuring a static IP within the same network range.

Additionally, review the line (`IP4.GATEWAY`), as the gateway is required to configure a static IP, since it establishes the access point for communication with other networks.

Once (`IP4.address [1]`) and (`IP4.GATEWAY`) have been identified, you can proceed to configure a static IP on the device.

This process is illustrated in the following image:

![Verification of the IP address assigned to the device](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/7.%20assigned_ip.png)

*Verification of the IP address assigned to the device.*

## 8. Assigning a Static IP Address

To assign a static IP address to the device, the following commands are used:

```bash
nmcli con mod SSID ipv4.addresses 192.168.1.100/24
```
```bash    
nmcli con mod SSID ipv4.gateway 192.168.1.1
```
```bash    
nmcli con mod SSID ipv4.dns "8.8.8.8 8.8.4.4"
```
```bash    
nmcli con mod SSID ipv4.method manual
```

In these commands, the value `SSID` must be replaced with the name of the Wi-Fi network to which the device is connected. The first command assigns the IP address `192.168.1.100` with the subnet mask `/24`. This IP address was selected by modifying the last number of the previously assigned default IP address, which in the previous section was shown as `192.168.1.7`. The final number was changed to `100`, which is within the range of addresses allowed by the network, according to the `/24` subnet mask.

The second command sets the gateway as `192.168.1.1`, a value that was previously obtained by executing the command (`nmcli device show wlan0`) in the previous section, where `IP4.GATEWAY` was identified.

The third command configures the DNS servers as `8.8.8.8` and `8.8.4.4`, and the fourth command sets the IP method to `manual`, which means that the IP will be configured statically rather than dynamically.

After configuring the static IP, it is necessary to restart the connection for the changes to take effect. This can be done using the following commands:

```bash
nmcli con down SSID
```
```bash
nmcli con up SSID
```

It is important to note that, although assigning a static IP address on the device can prevent IP conflicts after a reboot, this does not guarantee that there will be no issues with IPs assigned by the `Access Point`. If a true point-to-point static IP is desired, the IP must be assigned directly from the `Access Point`, since the `Access Point` is responsible for managing IP addresses within the network.

Assigning a static IP address offers several benefits, such as avoiding IP conflicts when the device restarts, ensuring that the IP address does not change, and preventing the need to reconfigure the connection after a reboot. In addition, it improves connection stability and facilitates access to the device on a local network.

This process is illustrated in the following image:

![Assigning a static IP address using `nmcli`](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/8.new_ip.png)

*Assigning a static IP address using `nmcli`.*

**NOTE: If you want to revert the changes and configure the IP address automatically again, you can use the following commands:**


```bash
nmcli con mod SSID ipv4.method auto
```
```bash
nmcli con up SSID
```

## 9. Verifying the Static IP Configuration

To verify that the static IP configuration has been completed correctly, you can use the following command:


```bash
nmcli dev show wlan0
```

This command displays the configuration of the `wlan0` network interface, where you can verify whether the static IP address you assigned appears correctly. If the configuration was successful, you should see the IP address you previously assigned in the previous section.

This process is illustrated in the following image:

![Verifying the static IP configuration using `nmcli dev show wlan0`](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/9.new_assigned_ip.png)

*Verifying the static IP configuration using `nmcli dev show wlan0`.*

## 10. Mosquitto Configuration

This section details the process for configuring Mosquitto as a Docker container on the system.


```bash
mkdir -p /home/usuario/mosquitto/config
```
```bash
mkdir -p /home/usuario/mosquitto/data
```
```bash
mkdir -p /home/usuario/mosquitto/log
```

These commands create the necessary folders within the `/home/user` directory.

This process is illustrated in the following image:

![Creating directories for Mosquitto](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/10.permissions_installation_mosquitto.png)

*Creating directories for Mosquitto.*

### Editing the Configuration File

To modify the Mosquitto configuration file, use the following command:


```bash      
vi /home/usuario/mosquitto/config/mosquitto.conf
```

This command opens the Mosquitto configuration file in the `vi` editor. Inside the editor, press the `i` key to enable insert mode and paste the following configuration lines:


```bash
pid_file /mosquitto/mosquitto.pid
user mosquitto
listener 1883
persistence true
allow_anonymous true
persistence_location /mosquitto/data/
log_dest file /mosquitto/log/mosquitto.log
  ```

Once edited, press the `Esc` key, type `:wq`, and press `Enter` to save and exit.

The `pid_file` parameter defines the file where the process ID will be stored, `user` sets the user, `listener 1883` configures the port, `persistence` enables message persistence, `allow_anonymous` allows unauthenticated connections, `persistence_location` specifies the directory for persistent files, and `log_dest` defines the log file.

This process is illustrated in the following image:

![Editing the Mosquitto configuration file](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/11.Permissions_installation_mosquitto.png)

*Editing the Mosquitto configuration file.*

### Creating and Running the Mosquitto Container

To run Mosquitto as a Docker container, use the following command:


```bash
docker run -d --name mosquitto --network iot-network --ip 172.22.0.2 -p 1883:1883 -v /home/usuario/mosquitto/config:/mosquitto/config -v /home/usuario/mosquitto/data:/mosquitto/data -v /home/usuario/mosquitto/log:/mosquitto/log eclipse-mosquitto
```

This command creates and runs the `mosquitto` container in detached mode `-d` on the `iot-network` with a static IP `172.22.0.2`. Additionally, it maps port `1883` so that Mosquitto can be accessed from outside the container and mounts the local volumes for configuration, data, and logs.

To verify that the container is running correctly, use the following command:

```bash
docker logs mosquitto
```

This command displays the container logs and will help you verify that everything is working as expected.

If no output is generated when running the previous command, it means that everything is configured correctly.

This process is illustrated in the following image:

![Creating and running the Mosquitto container](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/12.permissions_installation_mosquitto.png)

*Creating and running the Mosquitto container.*

## 11. InfluxDB Configuration

This section details the process for configuring InfluxDB as a Docker container within the `iot-network`.

### Creating and Running the InfluxDB Container

To create and run a Docker container for InfluxDB, use the following command:

```bash
docker run -d --name influxdb --network iot-network --ip 172.22.0.3 -p 8086:8086 influxdb
```

Este comando crea y ejecuta el contenedor de InfluxDB en segundo plano `-d`, lo conecta a la red `iot-network` y le asigna la dirección IP estática `172.22.0.3`. Además, mapea el puerto `8086` para permitir que el contenedor sea accesible y reciba solicitudes a través de dicho puerto.

Este proceso se ilustra en la siguiente imagen:

![Creación y ejecución del contenedor de InfluxDB](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/13.influxdb_installation.png)

*Creación y ejecución del contenedor de InfluxDB.*

## 12. Configuración de Grafana

En esta sección se describen los pasos necesarios para configurar y ejecutar Grafana como un contenedor Docker dentro de la red `iot-network`.

### Creación y ejecución del contenedor

Para crear y ejecutar el contenedor de Grafana, utiliza el siguiente comando:

``` bash
docker run -d --name grafana --network iot-network --ip 172.22.0.4 -p 3000:3000 grafana/grafana
```

This command creates and runs the Grafana container in detached mode `-d`, connects it to the `iot-network`, and assigns it the static IP address `172.22.0.4`. Additionally, it maps port `3000` to allow the container to be accessible and receive requests through that port.

This process is illustrated in the following image:

![Creating and running the Grafana container](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/14.Grafana_installation.png)

*Creating and running the Grafana container.*

## 13. Node-RED Configuration

This section describes the steps necessary to configure and run Node-RED as a Docker container within the `iot-network`.

### Creating and Running the Container

To create and run the Node-RED container, use the following command:

```bash
docker run -d --name node-red --network iot-network --ip 172.22.0.5 -p 1880:1880 nodered/node-red
```

This command creates and runs the Node-RED container in detached mode `-d`, connects it to the `iot-network`, and assigns it the static IP address `172.22.0.5`. Additionally, it maps port `1880` from the container to the host so that the Node-RED web interface is accessible from the browser.

This process is illustrated in the following image:

![Running the Node-RED container](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/15.node-red_installation.png)

*Running the Node-RED container.*

## 14. Command to Verify Active Containers

This command allows you to verify that the Docker containers we just configured are running normally. Use the following command to obtain the names of the containers that are currently running:


```bash
docker ps --format '{{.Names}}'
```

This command displays the names of the active containers on the system, without showing additional information such as container ID, ports, or uptime. The `--format` option allows customizing the output, and in this case, `'{{.Names}}'` is used to show only the container names. This way, you can confirm that the containers you configured are running.

This process is illustrated in the following image:

![List of active containers using `docker ps`](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/16.container_list.png)

*List of active containers using `docker ps`.*

## 15. Command to Enable Automatic Container Startup

This command allows you to configure Docker containers to automatically restart if the system reboots, if there is a power outage on the device, or in any other case where the container stops unexpectedly.

```bash
docker update --restart unless-stopped mosquitto influxdb node-red grafana
```

This command updates the restart policy of the specified containers so that they automatically restart, except if the container is stopped manually. The `--restart unless-stopped` option ensures that containers automatically restart after a system reboot or a power outage, guaranteeing that services continue running without manual intervention.

This process is illustrated in the following image:

![Configuring automatic container restart](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/17.start_containers_with_portnetax8.png)

*Configuring automatic container restart.*

## 16. Command to Inspect the Network and Obtain Container IP Addresses

This command allows you to inspect the Docker `iot-network` and list the container names along with their IP addresses. Use the following command to obtain the information:

```bash
docker network inspect --format '{{range .Containers}}{{.Name}} - {{.IPv4Address}}{{"\n"}}{{end}}' iot-network | sort -t'_' -k2
```

This command inspects the Docker `iot-network`, iterates through all containers connected to the network, and displays their name followed by their IPv4 address.

Additionally, to obtain a list of the containers along with their associated ports, you can run the following command:

```bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
```

This command displays a table with the container names and their associated ports.

It is essential to verify that each container has its IP address correctly configured and its associated ports assigned before proceeding with the configurations in Node-RED, InfluxDB, and Grafana. This information is crucial to ensure that the containers can communicate properly with each other and with devices connected to the network.

This process is illustrated in the following image:

![List of containers and their IP addresses on the `iot-network`](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/36.ip_and_ports.png)

*List of containers and their IP addresses on the `iot-network`.*

## 17. InfluxDB Configuration

To start the InfluxDB configuration, first open your preferred browser and navigate to the following link:

```bash
http://192.168.1.100:8086
```

In this case, `192.168.1.100` is the static IP address we assigned to the Portenta X8, and `8086` is the port assigned to InfluxDB in the previous steps.

By accessing the URL, you will see the InfluxDB start screen. Here you can begin configuring your database.

This process is illustrated in the following image:

![InfluxDB start screen](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/19.influxdb.png)

*InfluxDB start screen.*

To continue with the registration, follow these steps:

In the registration section, you will be asked for the `Initial Organization Name`. In this field, enter a reference to your project or a specific organization. In my case, I used `MyIoTSystem`.

In the `Initial Bucket Name` field, enter a name for the bucket. In this case, I used `Date`, but you can choose another name or leave it empty if you prefer.

This process is illustrated in the following image:

![InfluxDB registration screen](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/20.register_influxdb.png)

*InfluxDB registration screen.*

Once registered, you will see the `Token`. It is not necessary to copy it at this moment, as the initial token is not recommended for container-to-container connections. Later, we will create another token dedicated to container connections.

Click the `Configure Later` button to continue.

This process is illustrated in the following image:

![InfluxDB token configuration screen](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/21.influxdb_Token.png)

*InfluxDB token configuration screen.*

Next, you will be on the InfluxDB main page. To create a database, follow these steps: click on the `Load Data` option and select `Buckets`. Then, press the `+ Create Bucket` button.

This process is illustrated in the following image:

![Screen to create a bucket in InfluxDB](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/23.create_database_1.png)

*Screen for creating a bucket in InfluxDB.*

Next, assign a name to your database. In my case, `IoT_Database`. Make sure to set the `Delete Data` option to `Never` to prevent data from being deleted periodically. Then, click the `Create` button to create the bucket.

This process is illustrated in the following image:

![Bucket configuration in InfluxDB](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/24.create_database_2.png)

*Bucket configuration in InfluxDB.*

In this way, you will have successfully created and configured your database in InfluxDB. You can now start storing and managing the data from your IoT system.

## 18. Getting Started in Node-RED

To start working in Node-RED, open your preferred browser and navigate to the following link:

```bash
http://192.168.1.100:1880
```

In this case, `192.168.1.100` corresponds to the static IP address assigned to the device, and `1880` is the Node-RED port.

By entering the URL, the Node-RED main screen will be displayed, where you can start the configuration.

This process is illustrated in the following image:

![Node-RED start screen](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/25.node_red.png)

*Node-RED start screen.*

1. Access Node-RED. In the top-right corner, click the three lines to open the dropdown menu and select `Manage Palette`.

This process is illustrated in the following image:

![Accessing the Manage Palette option](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/26.Node_RED_Manage_palette_1.png)

*Accessing the Manage Palette option.*

2. In the `Install` tab, search for the package by typing only `influxdb`: `@rcomanne/node-red-contrib-influxdb`, and install it. Finally, click `Close`.

This process is illustrated in the following image:

![Searching for and installing the InfluxDB package](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/28.Node_RED_Manage_palette_3.png)

*Searching for and installing the InfluxDB package.*

3. In the left menu, drag the nodes `InfluxDB Out`, `MQTT In`, and `Debug` to the workspace, and connect them as shown in the following image:

![Selecting nodes: InfluxDB Out, MQTT In, and Debug](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/34.Node_RED_Influx_Out_6.png)

*Selecting nodes: InfluxDB Out, MQTT In, and Debug.*

`InfluxDB Out`: Allows sending data to the InfluxDB database.

`MQTT In`: Receives messages from an MQTT server.

`Debug`: Displays debug messages on the right panel, confirming the connection with Mosquitto.

Configure the `MQTT In` node by clicking on it and then on the `+` button to add a new MQTT server.

This process is illustrated in the following image:

![Configuring the MQTT server](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/35.Node_RED_Influx_Out_7.png)

*Configuring the MQTT server.*

4. In the MQTT server configuration, complete the following fields:

`Name`: Assign a name of your choice.

`Server`: Enter the IP of the Mosquitto container `172.22.0.2`.

`Port`: Enter the Mosquitto server port `1883`.

`Protocol`: Select `MQTT V3.1.1`.

Keep the other fields with their default settings.

Click `Update` to save the changes.

This process is illustrated in the following image:

![MQTT server configuration in Node-RED](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/37.Node_RED_Influx_Out_8.png)

*MQTT server configuration in Node-RED.*

5. In the `MQTT In` node, configure the following options:

`Server`: Select the server configured previously.

`Action`: Choose `Subscribe to single topic`.

`Topic`: Specify the topic where you want to store the data. For example, `Sensor_data`.

`QoS`: Select `2`.

`Output`: Set to `Auto-detect (parsed JSON object, string or buffer)`.

`Name`: Assign a name of your choice, for example, `mqtt broker`.

Click `Done` to save the changes.

This process is illustrated in the following image:

![MQTT In node configuration](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/38.Node_RED_Influx_Out_9.png)

*MQTT In node configuration.*

6. Click `Deploy` to save the configuration. If everything is configured correctly, the status should show as `connected`.

This process is illustrated in the following image:

![Successful connection confirmation in Node-RED](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/39.Node_RED_Influx_Out_10.png)

*Successful connection confirmation in Node-RED.*

To configure the InfluxDB node, we need an access token. To do this, go to InfluxDB. Open its interface, access the `API Tokens` menu, and click `+GENERATE API TOKEN`. Select `All Access API Token`, assign a name, and save the token.

This process is illustrated in the following images:

![Generating a token in InfluxDB](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/44.Influxdb_creation_Token_2.png)

*Generating a token in InfluxDB.*

![Generating a token in InfluxDB](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/45.Influxdb_creation_Token_3.png)

*Generating a token in InfluxDB.*

Copy the token manually, as the `COPY TO CLIPBOARD` button may not work correctly.

This process is illustrated in the following image:

![Manually copying the token in InfluxDB](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/46.Influxdb_creation_Token_4.png)

*Manually copying the token in InfluxDB.*

7. Configure the `InfluxDB Out` node in Node-RED:

Configure the `InfluxDB Out` node by clicking on it and then on the `+` button to add the InfluxDB connection.

`Name`: Assign a name of your choice, for example, `InfluxDB_Database`.

`Version`: Select `2.0`.

`URL`: Enter the InfluxDB IP with its port `http://172.22.0.3:8086`.

`Token`: Paste the token created earlier.

`Verify Server Certificate`: Uncheck this option.

Click `Update` to save the changes.

This process is illustrated in the following image:

![Configuring the InfluxDB Out node](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/47.Node_RED_Influx_Out_14.png)

*Configuring the InfluxDB Out node.*

8. Next, perform the following steps:

`Name`: Assign a name of your choice, for example, `InfluxDB_Database`.

`Server`: Select the server configured previously.

`Organization`: Enter the name of the organization created during registration in InfluxDB, which you can verify by logging into InfluxDB at the top left under your username. In my case, it is `MyIoTSystem`.

`Bucket`: Specify the name of the database created earlier.

`Measurement`: Enter the `topic` created previously.

`Time Precision`: Select `milliseconds (ms)`.

Click `Done` to save the changes.

This process is illustrated in the following image:

![Configuring the InfluxDB Out node](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/48.Node_RED_Influx_Out_15.png)

*Configuring the InfluxDB Out node.*

If everything is configured correctly, Node-RED will be able to receive and store data in InfluxDB.

9. Click `Deploy` again to save everything. If everything was configured correctly, the flow should work without issues.

## 19. ESP32 Configuration

To configure the ESP32 and connect it with Node-RED and the Portenta X8, follow these steps:

`Library`: Install `ArduinoMqttClient` developed by Arduino from the Arduino IDE Library Manager.

`Code`: The code for the ESP32 is available at: https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Sending_MQTT_data_to_Portentax8/Sending_MQTT_data_to_Portentax8.ino

`Configuration`: In the code file, locate and modify the following variables according to your setup:

`SECRET_SSID`: Enter the name of your Wi-Fi network.

`SECRET_PASS`: Enter the password of your Wi-Fi network.

`MQTT_BROKER`: Change the IP address to the static value assigned to the Portenta X8 if it is different.

`TOPIC`: Change the topic to the one created previously in Node-RED.

It is important that the ESP32 is connected to the same Wi-Fi network as the Portenta X8.

This process is illustrated in the following image:

![Downloading the MQTT library and loading the code to the ESP32](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/50.code_esp32.png)

*Downloading the MQTT library and loading the code to the ESP32.*

`Serial Monitor`: Once the code is loaded onto the ESP32, open the `Serial Monitor` in the Arduino IDE. You should see the messages `Connected to Wi-Fi` and `Connected to MQTT broker`, which will confirm that the entire previous process was successful.

You can return to Node-RED and observe the previously configured `Debug` node to verify the data sent by the ESP32.

This process is illustrated in the following images:

![ESP32 Serial Monitor results](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/51.ESP32.CONNECTET.png)

*ESP32 Serial Monitor results.*

![Verifying data sent by the ESP32 in Node-RED](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/52.Node_RED_Influx_Out_17.png)

*Verifying data sent by the ESP32 in Node-RED.*

## 20. Grafana Configuration

To start working in Grafana, open your preferred browser and access the following link:

```bash
http://192.168.1.100:3000
```

In this case, `192.168.1.100` corresponds to the static IP assigned to the device, and `3000` is the default port configured earlier for Grafana.

When accessing the URL, the Grafana main screen will appear, where you will need to enter your username and password to log in. By default, the username is `admin` and the password is `admin`.

It is recommended to change these credentials during the first session to ensure greater security for system access. Once the credentials are entered, you can start configuring and customizing your Grafana instance to create and manage dashboards and visualizations of your data.

This process is illustrated in the following image:

![Grafana main screen](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/54.Influxdb_to_Grafana_2.png)

*Grafana main screen.*

1. Accessing connections in Grafana:

Open the menu on the right and select `Connections > Add New Connection`, as shown in the following image:

![Add a new connection in Grafana](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/55.Influxdb_to_Grafana_3.png)

*Add a new connection in Grafana.*

2. Selecting InfluxDB:

Search for and select the `InfluxDB` option, as shown in the following image:

![Selecting InfluxDB in Grafana](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/56.Influxdb_to_Grafana_4.png)

*Selecting InfluxDB in Grafana.*

Next, click `Add New Data Source`, as shown in the following image:

![Selecting InfluxDB in Grafana](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/57.Influxdb_to_Grafana_5.png)

*Selecting InfluxDB in Grafana.*

3. Connection configuration:

`Name:` Enter a name of your choice.

`Query Language:` Select `Flux`.

Next, configure the following fields in the `HTTP` section:

`URL:` Enter `http://172.22.0.3:8086`

In the `Auth:` section:

`Basic auth:` Disable this option.

`With Credentials:` Enable this option.

In the `InfluxDB Details:` section:

`Organization:` Enter the name of the organization created earlier.

`Token:` Paste the token used in Node-RED.

Finally, click `Save & Test`.

This process is illustrated in the following images:

![Initial connection configuration](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/58.Influxdb_to_Grafana_6.png)

*Initial connection configuration.*

![HTTP configuration of the connection](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/59.Influxdb_to_Grafana_7.png)

*HTTP configuration of the connection.*

![Successful connection test in Grafana](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/60.Influxdb_to_Grafana_8.png)

*Successful connection test in Grafana.*

4. Creating a New Dashboard:

In the main Grafana menu, click on `+` and select `New Dashboard`. Then, click `+ Add Visualization` and choose the previously configured InfluxDB connection.

Once the connection is selected, you can customize the chart by choosing the type that best fits your needs, such as line or bar charts. Additionally, you can configure details like the time range, refresh interval, and colors. Finally, click `Save Dashboard` to save the panel, giving it a representative name.

This process is illustrated in the following images:

![Create a new Dashboard in Grafana](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/61.Influxdb_to_Grafana_9.png)

*Create a new Dashboard in Grafana.*

![Add a visualization in Grafana](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/62.Influxdb_to_Grafana_10.png)

*Add a visualization in Grafana.*

![Select the configured database](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/63.Influxdb_to_Grafana_11.png)

*Select the configured database.*

5. Enter the Flux query:

At the bottom, enter the following query, making sure to replace `IoT_Database` with the name of the bucket you created previously:

```bash
from(bucket: "IoT_Database")
  |> range(start: 0)
```

Click `Refresh`. If the configuration is correct, the data sent by the ESP32 will be displayed, as shown in the following image. Finally, click `Save Dashboard` and give it a name of your choice.

![Flux query to visualize the data](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/64.Influxdb_to_Grafana_12.png)

*Flux query to visualize the data.*

6. Visualization Options:

In `Visualization`, you can change the chart type and, next to the `Refresh` button, adjust the data refresh interval, as shown in the following image:

![Visualization and refresh options in Grafana](https://github.com/StevenRangels/Container_Integration_on_Portenta_X8_for_IoT_Mosquitto_Node-RED_InfluxDB_and_Grafana/blob/main/Images/66.Influxdb_to_Grafana_14.png)

*Visualization and refresh options in Grafana.*

## Results and Discussion

### Obtained Results

This section presents the expected results after following the tutorial, along with a detailed interpretation to validate the environment's configuration and connection.

1. ESP32 and Node-RED Configuration:

   - When running the code on the ESP32, the `Serial Monitor` shows a successful connection to Wi-Fi and the MQTT broker. This confirms that the configured parameters (`SSID, password, broker, and topic`) are correct.
   
   - In Node-RED, the `Debug` node displays the data sent from the ESP32, allowing real-time validation of the data flow.

2. Grafana Configuration:

   - The custom dashboard allows selecting different types of graphical representation, adjusting the refresh interval, and analyzing data trends in real-time.

   - The visualization in Grafana shows the data stored in InfluxDB. This includes metrics sent by the ESP32, as observed when running the Flux query:

```bash
from(bucket: "IoT\_Database")
  |> range(start: 0)
```

### Discussion

The created environment stands out for its ease of implementation, thanks to the use of open-source tools such as Node-RED, InfluxDB, and Grafana, which offer seamless integration.

### Efficiency:

   - The connection between the ESP32 and the other services is reliable, demonstrating low latency in data transmission and visualization.
   
   - Grafana allows for customizable visualization, making real-time data analysis easier.

### Ease of Use:

   - The detailed instructions ensure that any user, regardless of technical level, can replicate the environment.

   - The ability to update and scale the configurations makes this system highly adaptable to different IoT projects.

## Conclusions

In this tutorial, an integrated environment was successfully established for capturing, transmitting, and visualizing IoT data using the ESP32, Node-RED, InfluxDB, and Grafana. The main achievements, potential improvements, and future applications are highlighted below:

### Achievements:

   - A reliable connection between the ESP32 and Node-RED was successfully implemented via the MQTT protocol, demonstrating the system’s ability to transmit data in real time.
   
   - Integration with InfluxDB allowed structured storage of the generated data, facilitating subsequent querying and analysis.
   
   - Grafana provided effective and customizable data visualization, enabling intuitive system monitoring.

   - The entire environment was documented with a step-by-step approach, ensuring replicability by other users.

### Possible Improvements:  

   - Implement more robust authentication methods, such as using SSL/TLS certificates, to enhance the security of data transmission.

   - Partially automate the initial setup using scripts to reduce the manual effort required to integrate the different components.

   - Expand system functionalities to include real-time automatic alerts for defined events, such as critical thresholds in monitored variables.

   - Incorporate Artificial Intelligence (AI) or Machine Learning algorithms for real-time analysis of collected data, detecting patterns, anomalies, or predicting future trends, optimizing decision-making.

   - Integrate intelligent dashboards that suggest actions or generate automatic reports based on AI-analyzed data, improving operational efficiency and responsiveness to critical situations.

### Future Applications: 

   - This environment can be used in industrial applications for predictive monitoring of processes in real-time, optimizing resources and anticipating failures through intelligent data analysis.

   - In the educational field, the system can be used as a teaching tool for IoT, databases, data visualization, and AI-based analysis, offering advanced practical experiences.

   - In research projects, this system can serve as a platform for experiments with smart sensors, where data is not only recorded but automatically processed to generate models, predictions, or detect anomalous behaviors.

   - In smart cities, the system could be integrated for monitoring urban infrastructure, traffic, energy consumption, or environmental quality, using AI to generate alerts and optimize real-time management.

## References

- **Arduino Software**
  Author: Arduino  
  Year: 2024  
  [Link: Arduino Software](https://www.arduino.cc/en/software)  
  Last accessed: 2024  

- **How To Update Your Portenta X8**  
  Author: Marquínez, Pablo  
  Year: 2024  
  [Link: How To Update Your Portenta X8](https://docs.arduino.cc/tutorials/portenta-x8/image-flashing/)  
  Last accessed: 11/29/2024  

