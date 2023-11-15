# Computer Networking Program Assignment #1
202235014 김다윤
***

## Overview
* Create your first network application - develop an Internet calculator program using Java
* Client sends an arithmetic expression to the server
* Server interprets the expression, executes the calculation, and sends the result back to the client

## Requirements
* The four basic arithmetic operations - addition, subtraction, multiplication and division
* The response from the server may be either answer for the expression or error message (and error type)
* The server can handle multiple clients at a time - Use ThreadPool & Runable interface
* Server information at a client is stored with a configuration text file (e.g., server_info.dat)
  * the client program read Server IP and port # from the file
  * 파일이 존재하지 않을 경우, default 정보 지정하여 처리 (예-localhost, port 1234)
  * create a separate Class for configuration

## Architecture Design Diagram
![design_diagram](https://github.com/Dayoon731/Network_Program_Assignment1/assets/112797078/d8ba1b06-a2f4-4aeb-be49-73001356a257)
* The communication flow is represented by the arrow labeled [1].
* The left side represents the client, and the right side represents the server.
* **'Socket Module'** handles communication between the client and server.
* **'ThreadPool Manager'** manages the pool of threads for handling multiple clients concurrently.
* **'Client Handler processes'** each client request in a separate thread.
* **'Protocol Interpreter'** interprets the messages according to the defined protocol.
* **'Calculation Logic'** performs arithmetic calculations on the server.

## Protocol
1. Format client-to-server request messages:
* "OPERATION OPERAND1 OPERAND2"
  * ex) "ADD 10 20", "SUB 5 3", "MUL 4 6", "DIV 8 2"

2. Format server-to-client response messages:
* "RESPONSE_TYPE RESPONSE_MESSAGE"
  * ex) "Answer: 30", "Error: divided by zero", "Error: too many or too few arguments"

## Source Code
* **Calculator Server**
``` java
import java.io.DataInputStream;
import java.io.DataOutputStream;
import java.io.IOException;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class CalculatorServer {
	
    private static final int PORT = 1234;
    private static final int THREAD_POOL_SIZE = 5;

    public static void main(String[] args) {
        try {
            ServerSocket serverSocket = new ServerSocket(PORT);
            System.out.println("Server is running and waiting for connections...");

            ExecutorService executorService = Executors.newFixedThreadPool(THREAD_POOL_SIZE);

            while (true) {
                Socket clientSocket = serverSocket.accept();
                System.out.println("Client connected: " + clientSocket.getInetAddress());

                // Create a new ClientHandler for each client and submit it to the thread pool
                executorService.execute(new ClientHandler(clientSocket));
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

class ClientHandler implements Runnable {
    private final Socket clientSocket;

    public ClientHandler(Socket clientSocket) {
        this.clientSocket = clientSocket;
    }

    @Override
    public void run() {
        try {
            DataInputStream input = new DataInputStream(clientSocket.getInputStream());
            DataOutputStream output = new DataOutputStream(clientSocket.getOutputStream());

            String expression = input.readUTF();
            System.out.println("Received expression from client: " + expression);

            // Calculate the result or handle errors
            String result = calculate(expression);

            // Send the result or error message back to the client
            output.writeUTF(result);

            // Close the connections
            input.close();
            output.close();
            clientSocket.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    private String calculate(String expression) {
        String[] tokens = expression.split(" ");

        if (tokens.length != 3) {
            return "Error: too many or too few arguments";
        }

        double operand1, operand2;
        try {
            operand1 = Double.parseDouble(tokens[1]);
            operand2 = Double.parseDouble(tokens[2]);
        } catch (NumberFormatException e) {
            return "Error: invalid operands";
        }

        switch (tokens[0].toUpperCase()) {
            case "ADD":
                return "Answer: " + (operand1 + operand2);
            case "SUB":
                return "Answer: " + (operand1 - operand2);
            case "MUL":
                return "Answer: " + (operand1 * operand2);
            case "DIV":
                if (operand2 != 0) {
                    return "Answer: " + (operand1 / operand2);
                } else {
                    return "Error: divided by zero";
                }
            default:
                return "Error: invalid operation";
        }
    }
}
```
* **Calculator Client**
``` java
import java.io.DataInputStream;
import java.io.DataOutputStream;
import java.io.IOException;
import java.net.Socket;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.List;
import java.util.Scanner;

public class CalculatorClient {
	
	public static void main(String[] args) {
        try {
            // Read server information from the configuration file
            String serverInfoFile = "server_info.dat";
            String serverAddress = "localhost";
            int serverPort = 1234;

            Path path = Paths.get(serverInfoFile);
            if (Files.exists(path)) {
                List<String> lines = Files.readAllLines(path);
                if (lines.size() >= 2) {
                    serverAddress = lines.get(0);
                    serverPort = Integer.parseInt(lines.get(1));
                }
            }

            // Connect to the server
            Socket socket = new Socket(serverAddress, serverPort);
            DataInputStream input = new DataInputStream(socket.getInputStream());
            DataOutputStream output = new DataOutputStream(socket.getOutputStream());

            // Get arithmetic expression from the user
            Scanner scanner = new Scanner(System.in);
            System.out.print("Enter an arithmetic expression (e.g., ADD 5 3): ");
            String expression = scanner.nextLine();
            System.out.println("Sending expression to the server: " + expression);

            // Send the expression to the server
            output.writeUTF(expression);

            // Receive the result or error message from the server
            String result = input.readUTF();
            System.out.println("Server response: " + result);

            // Close the connections
            input.close();
            output.close();
            socket.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

## Output (screenshots)
* **ADD 10 20**

![image](https://github.com/Dayoon731/Network_Program_Assignment1/assets/112797078/b08924af-9b46-43c5-834a-1dc6f952f95f)

* **DIV 25 0**

![image](https://github.com/Dayoon731/Network_Program_Assignment1/assets/112797078/c5f50527-aa0b-43e4-a210-7a08e2754ac3)

* **MIN 5 2 1**

![image](https://github.com/Dayoon731/Network_Program_Assignment1/assets/112797078/bb9bd0cb-3464-4eaa-b1f2-daec7deaa9ab)

* **Server**

![image](https://github.com/Dayoon731/Network_Program_Assignment1/assets/112797078/8a3986dc-52d7-45c7-b97a-1067249b99ce)



