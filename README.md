# CN-SLA-01

Chosen Topic: OSI Model in Computer Networks


Article Summary (300–400 words): Summary

OSI Model in Computer Networks
The OSI (Open Systems Interconnection) Model is one of the most important concepts in computer networks. It is a reference model that explains how data is transferred from one computer to another over a network. It was developed by the International Organization for Standardization (ISO) to standardize network communication and make it easier to understand.
The OSI model consists of seven layers, and each layer performs a specific function during data transmission. All seven layers work together to ensure that data is transferred correctly from the sender to the receiver.
Seven Layers of the OSI Model
1.	Physical Layer: It is the lowest layer of the OSI model. It is responsible for transmitting raw bits (0s and 1s) through physical media such as cables, connectors, and wireless signals. It also deals with data transmission speed and signal types.
2.	Data Link Layer: This layer provides node-to-node data transfer. It is responsible for framing, physical addressing (MAC address), and error detection. It ensures that data is transferred properly between directly connected devices.
3.	Network Layer: It is responsible for logical addressing and routing. It selects the best path for transferring data from the source to the destination. IP addresses are used at this layer. Routers mainly operate at this layer.
4.	Transport Layer: This layer ensures proper data delivery between devices. It performs segmentation, error recovery, and flow control. TCP and UDP are examples of transport layer protocols. It helps in delivering data accurately.
5.	Session Layer: It establishes, manages, and terminates communication sessions between two devices. It controls the beginning and ending of communication and maintains connections 
during data exchange.
6.	Presentation Layer: It is responsible for data translation, encryption, decryption, and compression. It converts data into a format that the receiving device can understand and helps maintain data security.
7.	Application Layer: It is the topmost layer of the OSI model. It provides network services directly to users and applications. Examples include HTTP, FTP, and SMTP, which are used for web browsing, file transfer, and email communication.
Working of the OSI Model
When a user sends data, it travels from the Application Layer (Layer 7) down to the Physical Layer (Layer 1). Each layer adds the necessary information before passing the data to the next layer. At the receiver's end, the data travels from the Physical Layer back up to the Application Layer. Each layer removes and processes the information added by the corresponding sender-side layer. This process is called encapsulation and decapsulation.
Advantages of the OSI Model
•	It makes network communication easier to understand.
•	It helps in identifying and troubleshooting network problems.
•	It supports communication between different types of devices.
•	It divides complex networking tasks into seven manageable layers.
•	It helps developers design and maintain network protocols.
Conclusion
The OSI model is an essential part of computer networking because it explains how data travels between devices through seven different layers. Each layer performs a specific function and works with other layers to ensure successful communication. It provides a standard framework for understanding, designing, and troubleshooting computer networks.
