# Implementing MFA in Wireless IoT Authentication

A Grand Valley State University (College of Computing) project that explores stronger authentication for Internet of Things (IoT) devices. It combines multi-factor authentication (MFA), device fingerprinting and machine-learning anomaly detection, and prototypes both on Microsoft Azure.

**Authors:** Nate Sherman, Madelyn Wynn, Taylor Jager, Cody Visscher, Connor Buckley

## What the project does

Most IoT devices are too limited in power, memory and storage for strong cryptography, so many rely on single-factor authentication. This project asks three questions:

1. How can radio frequency (RF) signals, such as RFID tokens, be used for secure and reliable authentication, and what are the risks (signal range, interference, spoofing)?
2. How can MFA be implemented in a middleware architecture while protecting against data leakage?
3. How can that middleware resist DDoS attacks without hurting performance and availability?

## Approach

| Part | Idea |
|---|---|
| RF second factor | A password plus an RFID token that must be within scanner range. The paper discusses range, interference and security limits of RFID on small, low-power devices. |
| Device-based MFA | An allowed range of IP addresses filters out rogue devices. A hardware token (or a token signed by the device's hardware key) is the second factor, and the gateway checks that the key matches the IP address, which defeats spoofed IPs. |
| Device fingerprinting | Network characteristics of an IoT endpoint are predictable, so deviations can flag an anomaly. |
| DDoS defense | Redundancy of the cloud-hosted authentication functions, plus anomaly detection on wireless traffic captured by stations in monitor mode. |

## Prototype (simulated on Azure)

**1. Authentication check (Azure Functions, Python).** A small API-style function receives a JSON body with the device's hardware token and public IP address and compares them to a set of allowed values. It returns `true` if both are allowed and `false` if the device should be investigated. In a real deployment it would sit behind a database of approved devices and be called by the network's AAA server.

**2. Traffic anomaly model (Azure Machine Learning).** A dataset of device fingerprints (RSSI, packet type, IP address, detected OS type and MAC address) was generated from scratch, because no suitable public dataset was available. Several models were trained to predict whether traffic is malicious, with area under the ROC curve (AUC) as the main metric. The best model was an XGBoost classifier with an AUC of 0.57.

## Results and caveats

- The dataset has only 100 randomly generated instances. An AUC of 0.57 is only modestly above chance (0.5), so it shows the pipeline works but is not evidence of detection performance on real traffic.
- The functions were tested with sample data only and were not deployed in a real IoT network.
- The project assumes an existing IoT system can ingest the solution. Integration work is out of scope.

## Future work

Integrate the functions into an existing IoT network and study the results, collect real network-survey data to train and evaluate the model, and add the model to an Azure ML pipeline that updates it as traffic arrives.

## What's in this repository

- `Implementing_MFA_in_Wireless_IoT_Authentication.pdf`: the IEEE-format project paper (4 pages).

The paper (Section V) describes the Azure Function and the Azure ML pipeline. Add the function code, the generated dataset and the model notebook here when you want the repository to be runnable.
