TASK 1 : Socket program for the communication between single client and single sever without in any encryption(one way)

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/00499210-5d18-449f-8999-9f8671b69fd3)

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/b90a2573-5120-4d15-a09c-980fa2a42c15)

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/24fdc21c-d9d5-4e75-afcb-5dfbae493d8e)

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/76987b45-02e8-48c2-86d8-472cde4bf353)

TASK 2 : Socket program for the communication between single client and single sever with rsa encryption (one way)

SOURCE CODE for server

rsaserver.py

import socket
import rsa  # Ensure you have the rsa package installed

# Generating the public key and the private key
public_key, private_key = rsa.newkeys(2048)

# Save the public key and private key to files
with open("public.pem", "wb") as f:
    f.write(public_key.save_pkcs1("PEM"))

with open("private.pem", "wb") as f:
    f.write(private_key.save_pkcs1("PEM"))

# Create a socket
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Bind the socket to a specific address and port
server_address = ('localhost', 12345)
server_socket.bind(server_address)

# Listen for incoming connections
server_socket.listen(1)

print("Waiting for a connection...")

# Accept a connection
client_socket, client_address = server_socket.accept()
print(f"Connection from {client_address}")

while True:
    # Receive data from the client
    data = client_socket.recv(1024)

    # Check if there is no more data
    if not data:
        break

    # Load the private key from file
    with open("private.pem", "rb") as f:
        private_key = rsa.PrivateKey.load_pkcs1(f.read())

    # Decrypt the received data using the private key
    plain_text = rsa.decrypt(data, private_key)

    # Print the decrypted message
    print(f"Received: {plain_text.decode()}")

# Close the client and server sockets
client_socket.close()
server_socket.close()

Source Code for client:

rsaclient.py

import socket
import rsa  # Make sure to have the rsa package installed

# Create a socket
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Server address and port
server_address = ('localhost', 12345)

# Connect to the server
client_socket.connect(server_address)

while True:
    # Get user input for the message
    message = input("Enter a message: ")
    
    # Store the original message to check for the 'exit' condition
    msg = message
    
    # Load the server's public key from the 'public.pem' file
    with open("public.pem", "rb") as f:
        public_key = rsa.PublicKey.load_pkcs1(f.read())
    
    # Encrypt the message using the server's public key
    encrypted_message = rsa.encrypt(message.encode(), public_key)
    
    # Send the encrypted message to the server
    client_socket.send(encrypted_message)
    
    # Check if the user entered 'exit' to exit the loop
    if msg == 'exit':
        break

# Close the client socket
client_socket.close()

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/ab0b935d-3285-4cb6-9a57-19738d416075)

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/4bbb2a72-e554-40ec-b1c2-909bdd2b686d)
