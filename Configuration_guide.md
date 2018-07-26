# Description
This pages introduce the configuration related files and operation.

# Function of files
The `Powte-Client` store the configuration in directory `config/`.
```bash
$ ls config/
# the blank configuration
drwxr-xr-x blank_conf

# machine configuration
drwxr-xr-x bypass_config
drwxr-xr-x dns_config
drwxr-xr-x kcp_config

# script for common operation
-rwxr-xr-x clean.sh
-rwxr-xr-x config-control
-rwxr-xr-x config.sh

# user configuration
-rw-r--r-- dnsserver.json
-rw-r--r-- vps.json
```

# Blank configuration
The directory `blank_conf` store the blank configuration.  
```bash
$ ls config/blank_conf/

# the blank machine configuration
drwxr-xr-x bypass_config
drwxr-xr-x dns_config
drwxr-xr-x kcp_config

# the blank user configuration
drwxr-xr-x user_conf
```

# user configuration
## 1. structure
```bash
config/
├── dnsserver.json
└── vps.json
```
Those configuration are the basic.

## 2. How to set
### dnsserver.json
```json
{
    "Server1" : {
        "IP" : "server1_ip",
        "PORT" : [ 
            "server1_port1", 
            "server1_port2", 
            "server1_port3" ]
    },
    "Server2" : {
        "IP" : "server2_ip",
        "PORT" : [ 
            "server2_port1", 
            "server2_port2", 
            "server2_port3" ]
    }
}
```
This configuration store the info of your dns server. Fill in your dns server ip and port that redirect dns request.

For example, you have one dns server with ip (`123.45.67.89`) and set port `16000-16005` as dns port. Then the configuration may set like below:
```json
{
    "Server1" : {
        "IP" : "123.45.67.89",
        "PORT" : [
            "16000",
            "16001",
            "16002",
            "16003",
            "16004",
            "16005"
        ]
    }
}
``` 
ps : you can add more port or more dns server in this configuration.

### vps.json
```json
{
    "Group1_VPS1" : {
        "IP" : "ip11",
        "Port1" : {
            "port" : "p1", 
            "kcp_key" : "kk111"
        },
        "Port2" : {
            "port" : "p2", 
            "kcp_key" : "kk112"
        },
        "Port3" : {
            "port" : "p3", 
            "kcp_key" : "kk113"
        },
        "Port4" : {
            "port" : "p4", 
            "kcp_key" : "kk114"
        },
        "ss_key" : "sk11"
    },
    "Group1_VPS2" : {
        ...
    },
    "Group2_VPS1" : {
        ...
    },
    "Group2_VPS2" : {
        ...
    }
}
```
`vps.json` store the info of ss-kcp server. According to the key name, fill in the value.
```
IP : the ip of your ss-kcp server
Port1 - Port4 : 
    port : the kcp port opened on server
    kcp_key : the password between kcp client and server
ss_key : the password between ss client and server
```

# Common operation
## generate machine configuration
After setting the user configuration, you need use them to generate the configuration that machine use.
```bash
./config.sh
```
This script help replace the keyword in related configuration. 

## Clean machine configuration
If you find typo on your user configuration or other scenario, you want to reset your machine configuration. You need do this action first.
```bash
./clean.sh
```



# Advance (todo)
## 1. bypass

## 2. dns

## 3. kcp
