Capture various Wi-Fi traffic as per the below instructions:

Analyse the given parameters for each of the traffic files captured.

a. Open Wi-Fi (No Password) - Personal

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/be312958-e74f-484f-ae68-66493017dc5f)

Risk:

Privacy issues, we were able to monitor all the users connected to the open source.

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/9f6a85e1-d551-4a2d-a862-84d9ec4a9740)

b. Wi-Fi with WPA2 – Personal (As an insider)

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

Probe Request

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/3c49edec-0fa3-454e-ad36-d6177a267c0a)

Probe Response

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/ceef4d0a-7ea2-4085-ab06-16f335061afe)

Authentication Request

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/285d110d-0dca-4471-a0aa-59e52751b594)

Authentication Response

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/a5b49d07-827a-412d-8699-9734badd8865)

Association Request

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/779acf9f-9f38-48fa-80eb-91ca31912f6a)

Association Response

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/ff6294cc-4c87-4c41-a4af-c81fde8894cd)

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

The below screenshot will give the information of 4 way handshake which has EAPOL protocol.

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/c9c8c595-3d75-4db1-b1ab-0b1c6c86b7c7)

c. Wi-Fi with WPA2 – Personal (As an outsider)

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

As we are an outsider we will not be able to capture the handshake process.

c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.

Beacon Frame:

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/246579f4-a549-4778-a464-85793178435c)

Probe Request

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/7cc45ca3-77a5-4141-8f5e-c0e9a0f087c0)

Probe Response

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/625dde10-1137-457d-a359-744836cfab90)

Acknowledgement

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/622c985e-f2c2-4d3f-bb28-ac9db89505ef)

Client making HTTPS request using Web Browser

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/cc385c7e-c534-43dc-b0d4-ebcdc674a2e8)

e. Wi-Fi with WPA2 – Enterprise

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

Beacon Frame

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/e04c6020-9b63-404d-b316-b1521b4a9322)

Probe Response

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/7bc7282f-06b3-4a0a-b8c0-50dbcc3f5bee)

Acknowledgement

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/eaf3118e-25c2-4f42-813a-19f8e1f7948a)

Authentication

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/a2359c2c-7a24-4fc5-aa77-2aa28ce03b4c)

Request Identity

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/41719be0-f251-42e4-957f-cb7fde5b0c73)

Response Identity

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/57c945ec-7584-4dba-a3f4-81884fe9f359)

4 Way handshake

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/9f2a320f-f465-420c-8719-120f04710cb8)

Start

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/1197b2a4-b349-41c3-ac2e-ce8356e4be00)

f. Mark your observations on the difference between wpa2 personal and wpa2 enterprise on the protocol level using the traffic captured.

The main difference between WPA2-Personal and WPA2-Enterprise is the credentials that are used.

WPA2-Personal

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/766ce573-a355-4183-b24e-4e439cd8ca71)

WPA2-Enterprise

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/7311b4ed-971e-4e7c-b71c-7509e4693746)

Perform wardriving using Wigile (Mobile application) and record your observations on various technical and sensitive details related to Wi-Fi which are available public.

[3. WigleWifi.CSV.csv](https://github.com/Nifalnasar/netwrk/files/13380294/3.WigleWifi.CSV.csv)

We are able to see the latitude and longitude location of the Access Point.
We are also able to see the Channel in which the Access Point is broadcasting the beacons.
We are able to see the AuthMode and MAC address of the Access Point.
The KML file was imported to Google Earth and the location of the different access points were seen in the map.

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/90adecff-3098-4218-9384-91fb528550b7)

 
