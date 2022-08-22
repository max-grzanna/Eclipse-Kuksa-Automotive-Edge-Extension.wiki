Kanto, the container management system sets up and installs the containers that then use and forward the data. 
A can dumpfile is used as the data source. A virtual CAN interface is created and a canplayer is used to replay the dumbfile data. The DBC-Feeder reads the data and parses it according to a DBC-file. A mapping-file is used to match each DBC signal with the according part in the VSS tree. Thus, the respective data point can be sent to the Kuksa.val Server. The data is then forwarded via the kuksa-bridge application to the Suite Connector (CloudEdge) which consists of hono and ditto. Hono is a data broker that connects the Kuksa.val Server with the influxdb, which collects and stores the data via the AMQP 1.0 connector. Ditto creates a digital twin that allows the tracking of live changes via the transfer of messages. Finally the data is read by the canplayer that also gives access to grafana a vizualization tool, that allows the visualization of the data through a dashboard.  

![image](https://user-images.githubusercontent.com/65714030/184686826-d95a5676-f7f5-4641-aa1f-5b9ede7444e9.png)

Communication Diagram: 
![Sketch](https://user-images.githubusercontent.com/50780911/185958929-d24750fc-38ec-47db-8609-58612b80c1cc.PNG)

