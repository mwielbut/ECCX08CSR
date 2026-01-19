# ECCX08CSR - Certificate Signing Request Generator

Utility for generating Certificate Signing Requests (CSR) using the ECCX08 crypto chip. Used to create certificates for authenticating with AWS IoT.

## Hardware

- **Board:** Arduino Nano 33 IoT
- **Platform:** atmelsam
- **Requires:** Built-in ECC508/ECC608 crypto chip

## Purpose

This utility generates a CSR that can be submitted to a Certificate Authority (CA) or used directly with AWS IoT to obtain a signed certificate. The private key is securely generated and stored in the ECCX08 crypto chip and never leaves the device.

## How to Use

1. Flash this sketch to your Arduino Nano 33 IoT
2. Open the serial monitor (9600 baud)
3. If the ECCX08 is not locked, you'll be prompted to configure and lock it
4. Enter the requested information:
   - Country Name (2 letter code)
   - State or Province Name
   - Locality Name (city)
   - Organization Name
   - Organizational Unit Name
   - Common Name (typically the device serial number or a unique identifier)
   - Slot number (0-4, default 0)
   - Whether to generate a new private key
5. The generated CSR will be printed to the serial monitor
6. Copy the CSR (including `-----BEGIN CERTIFICATE REQUEST-----` and `-----END CERTIFICATE REQUEST-----`) and use it to obtain a signed certificate

## AWS IoT Integration

To use the generated CSR with AWS IoT:

1. Run this utility and copy the generated CSR
2. In AWS IoT Console, go to Security > Certificates
3. Create a new certificate using the CSR
4. Download the signed certificate
5. Add the certificate content to your controller's `arduino_secrets.h` as `MQTT_PUBLIC_CERTIFICATE`

## Important Notes

- **Locking is permanent:** Once the ECCX08 is locked, it cannot be unlocked
- **Private key security:** The private key never leaves the crypto chip
- **One-time configuration:** The ECCX08 only needs to be configured and locked once per device
- **Slot selection:** Use different slots if you need multiple certificates on the same device

## Building and Flashing

```bash
# Build
pio run

# Upload
pio run --target upload

# Open serial monitor (9600 baud)
pio device monitor
```

## Dependencies

| Library | Version |
|---------|---------|
| arduino-libraries/ArduinoECCX08 | ^1.3.7 |

## Example Output

```
ECCX08 Serial Number = XXXXXXXXXXXX

Hi there, in order to generate a new CSR for your board, we'll need the following information ...

Country Name (2 letter code) []: US
State or Province Name (full name) []: California
Locality Name (eg, city) []: San Francisco
Organization Name (eg, company) []: My Company
Organizational Unit Name (eg, section) []: IoT Division
Common Name (e.g. server FQDN or YOUR name) [XXXXXXXXXXXX]: my-flappy-display
What slot would you like to use? (0 - 4) [0]: 0
Would you like to generate a new private key? (Y/n) [Y]: Y

Here's your CSR, enjoy!

-----BEGIN CERTIFICATE REQUEST-----
MIIBETCBuAIBADA...
-----END CERTIFICATE REQUEST-----
```
