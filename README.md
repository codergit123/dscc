<h3>Practical 1</h3>
1. To develop a program for multi-client chat server using Socket<br>
Solution:- 
Client Code:


```chatClient.java
        
    package pract1;
    import java.io.*;
    import java.net.*;
    import java.util.Scanner;
    
    public class ChatClient {
        public static void main(String[] args) {
         
        try (Socket socket = new Socket("localhost", 12345);
             Scanner sc = new Scanner(System.in);
             BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true)) {

            Thread listener = new Thread(() -> {
                String serverMsg;
                try {
                    while ((serverMsg = in.readLine()) != null) {
                        System.out.println(serverMsg);
                    }
                } catch (IOException e) {
                    System.out.println("Connection closed.");
                }
            });
            listener.start();

            while (true) {
                String msg = sc.nextLine();
                out.println(msg);
                if (msg.equalsIgnoreCase("exit")) break;
            }

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    }
```

```ChatServer.java
Server Code:
package pract1;

import java.io.*;
import java.net.*;
import java.util.*;

public class ChatServer {
    private static final int PORT = 12345;
    private static Set<ClientHandler> clientHandlers = new HashSet<>();

    public static void main(String[] args) {
         
        try (ServerSocket serverSocket = new ServerSocket(PORT)) {
            System.out.println("Chat Server started on port " + PORT);

            while (true) {
                Socket clientSocket = serverSocket.accept();
                System.out.println("New client connected: " + clientSocket);
                ClientHandler handler = new ClientHandler(clientSocket);
                clientHandlers.add(handler);
                new Thread(handler).start();
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    // Broadcast message to all clients
    public static synchronized void broadcast(String message, ClientHandler excludeUser) {
        for (ClientHandler client : clientHandlers) {
            if (client != excludeUser) {
                client.sendMessage(message);
            }
        }
    }

    // Remove a client
    public static synchronized void removeClient(ClientHandler client) {
        clientHandlers.remove(client);
    }
}

class ClientHandler implements Runnable {
    private Socket socket;
    private PrintWriter out;
    private BufferedReader in;
    private String name;

    public ClientHandler(Socket socket) {
        this.socket = socket;
    }

    public void run() {
        try {
            in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
            out = new PrintWriter(socket.getOutputStream(), true);

            out.println("Enter your name:");
            name = in.readLine();
            System.out.println(name + " joined the chat.");
            ChatServer.broadcast(name + " joined the chat.", this);

            String msg;
            while ((msg = in.readLine()) != null) {
                if (msg.equalsIgnoreCase("exit")) break;
                System.out.println(name + ": " + msg);
                ChatServer.broadcast(name + ": " + msg, this);
            }

            ChatServer.broadcast(name + " left the chat.", this);
            System.out.println(name + " disconnected.");
            ChatServer.removeClient(this);
            socket.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    void sendMessage(String message) {
        out.println(message);
    }
}
```
 
<h4>2. To implement a Server calculator using the RPC concept. (Make use of datagram)</h4><br>
Solution:- 
Client Code:


```CalculatorClient.java

        package pract1;
        import java.net.*; 
        import java.util.Scanner; 
        public class CalculatorClient { 
        	public static void main(String[] args) { 
        		try { 
        			  
        			DatagramSocket socket = new DatagramSocket(); 
        			InetAddress serverAddress = InetAddress.getByName("localhost"); 
        			Scanner sc = new Scanner(System.in); 
        			System.out.print("Enter request (e.g., ADD 5 3): "); 
        			String request = sc.nextLine(); 
        			byte[] sendData = request.getBytes(); 
        			DatagramPacket sendPacket = new DatagramPacket( 
        			sendData, sendData.length, serverAddress, 9876); 
        			socket.send(sendPacket); 
        			byte[] buffer = new byte[1024]; 
        			DatagramPacket receivePacket = new DatagramPacket(buffer, buffer.length); 
        			socket.receive(receivePacket); 
        			String response = new String(receivePacket.getData(), 0, receivePacket.getLength()); 
        			System.out.println("Server says: " + response); 
        			sc.close(); 
        			socket.close(); 
        			} catch (Exception e) { 
        				e.printStackTrace(); 
        				} 
        		} 
        }

```
Server Code:


```CalculatorServer.java


package pract1;

import java.net.*; 
public class CalculatorServer { 
	public static void main(String[] args) { 
		try { 
			DatagramSocket socket = new DatagramSocket(9876); 
			byte[] buffer = new byte[1024]; 
			System.out.println("Server started. Waiting for requests..."); 
			while (true) { 
			DatagramPacket packet = new DatagramPacket(buffer, buffer.length); 
			socket.receive(packet); 
			String request = new String(packet.getData(), 0, packet.getLength()); 
			String response = calculate(request); 
			byte[] sendData = response.getBytes();
			DatagramPacket sendPacket = new DatagramPacket( 
			sendData, sendData.length, packet.getAddress(), packet.getPort()); 
			socket.send(sendPacket); 
			}
			} catch (Exception e) { 
				e.printStackTrace(); 
			}
} 

private static String calculate(String request) { 
	// request format: "ADD 5 3" 
	String[] parts = request.trim().split("\\s+"); 
	if (parts.length != 3) return "Error: Invalid format"; 
	String op = parts[0].toUpperCase(); 
	double a = Double.parseDouble(parts[1]); 
	double b = Double.parseDouble(parts[2]); 
	double result; 
	switch (op)  
	{ 
		case "ADD": result = a + b; break; 
		case "SUB": result = a - b; break; 
		case "MUL": result = a * b; break; 
		case "DIV":  
			if (b == 0) return "Error: Divide by zero"; 
			result = a / b;  
			break; 
		default: return "Error: Unknown operation"; 
	} 
	return "Result: " + result; 
	} 
}
```


Second Solution
Client Code:

```CalClient.java
package pract1;

import java.net.*;
import java.nio.charset.StandardCharsets; 
import java.util.Scanner; 
public class CalClient  
{ 
	public static final int SERVER_PORT = 9876; 
    public static final int BUFFER_SIZE = 1024; 
    public static final int TIMEOUT = 2000; // ms 
    public static final int MAX_RETRIES = 3; 
 
    public static void main(String[] args) {
    	Scanner scanner = new Scanner(System.in); 
    	  
        try (DatagramSocket socket = new DatagramSocket()) {
        	 socket.setSoTimeout(TIMEOUT); 
             System.out.print("Enter operation (ADD, SUB, MUL, DIV, MOD): "); 
             String op = scanner.nextLine().trim().toUpperCase(); 
             System.out.print("Enter first number: "); 
             String a = scanner.nextLine().trim(); 
             System.out.print("Enter second number: "); 
             String b = scanner.nextLine().trim(); 
             // Format request string 
             String request = op + " " + a + " " + b; 
             byte[] requestBytes = request.getBytes(StandardCharsets.UTF_8); 
             InetAddress serverAddress = InetAddress.getByName("localhost"); 
             DatagramPacket requestPacket = new DatagramPacket(requestBytes, 
 requestBytes.length, serverAddress, SERVER_PORT); 
             byte[] buffer = new byte[BUFFER_SIZE]; 
             DatagramPacket responsePacket = new DatagramPacket(buffer, buffer.length); 
             boolean receivedResponse = false; 
             int attempts = 0; 
             while (!receivedResponse && attempts < MAX_RETRIES) {
            	 try { 
            		 attempts++; 
                     System.out.println("Sending request (try " + attempts + "): " + request); 
                     socket.send(requestPacket); 
                     socket.receive(responsePacket); // wait for server response 
                     String response = new String(responsePacket.getData(), 0, 
 responsePacket.getLength(), StandardCharsets.UTF_8); 
                     System.out.println("Response from server: " + response); 
                     receivedResponse = true; 
                 } catch (SocketTimeoutException e) { 
                     System.out.println("No response, timeout after " + TIMEOUT + "ms."); 
                     if (attempts == MAX_RETRIES) { 
                         System.out.println("Max retries reached. Giving up."); 
                     } else { 
                         System.out.println("Retrying..."); 
                     }
                 }
             }
             
        }catch (Exception e) { 
            e.printStackTrace(); 
        } finally { 
            scanner.close(); 
        } 
    }
    }
```
Server Code:


```CalServer.java
package pract1;

import java.net.*; 
import java.nio.charset.StandardCharsets; 
 
public class CalServer { 
    public static final int PORT = 9876; 
    public static final int BUFFER_SIZE = 1024; 
    public static void main(String[] args) { 
        DatagramSocket socket = null; 
        try { 
        	  
            socket = new DatagramSocket(PORT); 
            System.out.println("Calculator RPC Server started on port " + PORT); 
            byte[] buffer = new byte[BUFFER_SIZE]; 
            while (true) { 
                DatagramPacket requestPacket = new DatagramPacket(buffer, buffer.length); 
                socket.receive(requestPacket); 
                String request = new String(requestPacket.getData(), 0, requestPacket.getLength(), 
StandardCharsets.UTF_8).trim(); 
                System.out.println("Received: " + request); 
                String response = processRequest(request); 
                byte[] responseBytes = response.getBytes(StandardCharsets.UTF_8); 
                DatagramPacket responsePacket = new DatagramPacket(responseBytes, 
responseBytes.length, 
                        requestPacket.getAddress(), requestPacket.getPort()); 
                socket.send(responsePacket); 
                System.out.println("Sent response: " + response); 
            } 
        } catch (Exception e) { 
            e.printStackTrace(); 
        } finally { 
            if (socket != null && !socket.isClosed()) 
                socket.close(); 
        } 
    } 
 
    private static String processRequest(String req)  
    {
    	String[] parts = req.split("\\s+"); 
    	if (parts.length != 3) { 
    	return "ERR Invalid request format"; 
    	} 
    	String op = parts[0].toUpperCase(); 
    	double a, b; 
    	try { 
    	a = Double.parseDouble(parts[1]); 
    	b = Double.parseDouble(parts[2]); 
    	} catch (NumberFormatException e) { 
    	return "ERR Operands must be numbers"; 
    	} 
    	double result; 
    	switch (op)  
    	{ 
    	case "ADD": result = a + b; break; 
    	case "SUB": result = a - b; break; 
    	case "MUL": result = a * b; break; 
    	case "DIV": 
    	if (b == 0) return "ERR Division by zero"; 
    	result = a / b; 
    	break; 
    	case "MOD": 
    	if (b == 0) return "ERR Division by zero for MOD"; 
    	result = a % b; 
    	break; 
    	default: 
    	return "ERR Unknown operation"; 
    	} 
    	return "OK " + result; 
    	} 
    } 
```

3. To implement a Date Time Server using RPC concept. (Make use of datagram)
Client Code:
```DateTimeClientDatagram.java
package pract1;

import java.net.*;
import java.nio.charset.StandardCharsets;
import java.util.Scanner;

public class DateTimeClientDatagram {
    public static final int SERVER_PORT = 9877;

    public static void main(String[] args) {
         
        try (DatagramSocket socket = new DatagramSocket();
             Scanner sc = new Scanner(System.in)) {

            System.out.print("Enter request (DATE or TIME): ");
            String req = sc.nextLine();

            byte[] sendData = req.getBytes(StandardCharsets.UTF_8);
            InetAddress serverAddr = InetAddress.getByName("localhost");

            DatagramPacket packet = new DatagramPacket(sendData, sendData.length, serverAddr, SERVER_PORT);
            socket.send(packet);

            byte[] buffer = new byte[1024];
            DatagramPacket response = new DatagramPacket(buffer, buffer.length);
            socket.receive(response);

            String reply = new String(response.getData(), 0, response.getLength(), StandardCharsets.UTF_8);
            System.out.println("Server says: " + reply);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}

```
Server Code: 
```DateTimeServerDatagram.java
package pract1;

import java.net.*;
import java.time.*;
import java.nio.charset.StandardCharsets;

public class DateTimeServerDatagram {
    public static final int PORT = 9877;
    public static final int BUFFER_SIZE = 1024;

    public static void main(String[] args) {

    	try (DatagramSocket socket = new DatagramSocket(PORT)) {
            System.out.println("Date-Time RPC Server started on port " + PORT);

            byte[] buffer = new byte[BUFFER_SIZE];
            while (true) {
                DatagramPacket request = new DatagramPacket(buffer, buffer.length);
                socket.receive(request);

                String reqMsg = new String(request.getData(), 0, request.getLength(), StandardCharsets.UTF_8);
                System.out.println("Received: " + reqMsg);

                String response = "";
                switch (reqMsg.trim().toUpperCase()) {
                    case "DATE":
                        response = "Date: " + LocalDate.now();
                        break;
                    case "TIME":
                        response = "Time: " + LocalTime.now();
                        break;
                    default:
                        response = "Invalid request. Use DATE or TIME.";
                }

                byte[] respBytes = response.getBytes(StandardCharsets.UTF_8);
                DatagramPacket reply = new DatagramPacket(respBytes, respBytes.length,
                        request.getAddress(), request.getPort());
                socket.send(reply);
            }

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
4. To implement a Server calculator using RPC concept. (Make use of Server Socket)
Server Code:

```CalcServerSocket.java
package pract1;

import java.io.*;
import java.net.*;

public class CalcServerSocket {
    public static void main(String[] args) {
         
        try (ServerSocket serverSocket = new ServerSocket(9878)) {
            System.out.println("Calculator RPC Server (ServerSocket) started on port 9878");

            while (true) {
                Socket socket = serverSocket.accept();
                new Thread(new CalcHandler(socket)).start();
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

class CalcHandler implements Runnable {
    private Socket socket;

    CalcHandler(Socket socket) {
        this.socket = socket;
    }

    public void run() {
        try (BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true)) {

            String request = in.readLine();
            System.out.println("Received: " + request);

            String[] parts = request.trim().split("\\s+");
            if (parts.length != 3) {
                out.println("ERR Invalid format");
                return;
            }

            double a = Double.parseDouble(parts[1]);
            double b = Double.parseDouble(parts[2]);
            String op = parts[0].toUpperCase();
            double result;

            switch (op) {
                case "ADD": result = a + b; break;
                case "SUB": result = a - b; break;
                case "MUL": result = a * b; break;
                case "DIV":
                    if (b == 0) { out.println("ERR Divide by zero"); return; }
                    result = a / b; break;
                default: out.println("ERR Unknown operation"); return;
            }

            out.println("Result: " + result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```


Client Code:
```CalcClientSocket.java
package pract1;

import java.io.*;
import java.net.*;
import java.util.Scanner;

public class CalcClientSocket {
    public static void main(String[] args) {
         
        try (Socket socket = new Socket("localhost", 9878);
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
             BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             Scanner sc = new Scanner(System.in)) {

            System.out.print("Enter request (ADD 5 3): ");
            String req = sc.nextLine();
            out.println(req);

            String response = in.readLine();
            System.out.println("Server says: " + response);

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

5. To implement a Date Time Server using RPC concept. (Make use of Server Socket)
Client Code:

```DateTimeClientSocket.java
package pract1;

import java.io.*;
import java.net.*;
import java.util.Scanner;

public class DateTimeClientSocket {
    public static void main(String[] args) {
         
        try (Socket socket = new Socket("localhost", 9879);
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
             BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             Scanner sc = new Scanner(System.in)) {

            System.out.print("Enter request (DATE or TIME): ");
            String req = sc.nextLine();
            out.println(req);

            String response = in.readLine();
            System.out.println("Server says: " + response);

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Server Code:
```DateTimeServerSocket.java
package pract1;

import java.io.*;
import java.net.*;
import java.time.*;

public class DateTimeServerSocket {
    public static void main(String[] args) {
         
        try (ServerSocket serverSocket = new ServerSocket(9879)) {
            System.out.println("Date-Time RPC Server (ServerSocket) started on port 9879");

            while (true) {
                Socket socket = serverSocket.accept();
                new Thread(new DateHandler(socket)).start();
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

class DateHandler implements Runnable {
    private Socket socket;

    DateHandler(Socket socket) {
        this.socket = socket;
    }

    public void run() {
        try (BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true)) {

            String request = in.readLine();
            System.out.println("Received: " + request);

            switch (request.trim().toUpperCase()) {
                case "DATE": out.println("Date: " + LocalDate.now()); break;
                case "TIME": out.println("Time: " + LocalTime.now()); break;
                default: out.println("Invalid Request. Use DATE or TIME."); break;
            }

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

<h3>Practical 2</h3><br>
Remote Procedure Call:<br>
a)	Implement a Server calculator containing ADD (), MUL (), SUB () etc.<br>
Server Code:

```CalcServer.java

package pract2;

import java.net.*;
import java.nio.charset.StandardCharsets;

public class CalcServer {
    public static final int PORT = 9901;

    public static void main(String[] args) throws Exception {
         
        DatagramSocket sock = new DatagramSocket(PORT);
        byte[] buf = new byte[256];
        System.out.println("CalcServer listening on " + PORT);

        while (true) {
            DatagramPacket p = new DatagramPacket(buf, buf.length);
            sock.receive(p);
            String req = new String(p.getData(), 0, p.getLength(), StandardCharsets.UTF_8).trim();
            System.out.println("Received request: " + req);

            String out;
            try {
                String[] parts = req.split("\\s+");
                if (parts.length < 3) {
                    out = "ERR: Format → <OP> <num1> <num2>";
                } else {
                    double a = Double.parseDouble(parts[1]);
                    double b = Double.parseDouble(parts[2]);
                    double r;
                    switch (parts[0].toUpperCase()) {
                        case "ADD": r = a + b; out = "Result = " + r; break;
                        case "SUB": r = a - b; out = "Result = " + r; break;
                        case "MUL": r = a * b; out = "Result = " + r; break;
                        case "DIV":
                            if (b == 0) out = "ERR: Divide by zero";
                            else out = "Result = " + (a / b);
                            break;
                        default: out = "ERR: Unknown operation";
                    }
                }
            } catch (Exception e) {
                out = "ERR: Bad format";
            }

            byte[] resp = out.getBytes(StandardCharsets.UTF_8);
            DatagramPacket respPacket = new DatagramPacket(resp, resp.length, p.getAddress(), p.getPort());
            sock.send(respPacket);
        }
    }
}
```
Client Code:

```CalcClient.java
package pract2;
import java.net.*;
import java.nio.charset.StandardCharsets;
import java.util.Scanner;

public class CalcClient {
    public static final int PORT = 9901;
    public static void main(String[] args) throws Exception {
         
        try(DatagramSocket sock = new DatagramSocket(); Scanner sc=new Scanner(System.in)) {
            System.out.print("Enter request (e.g. ADD 5 3): ");
            String req = sc.nextLine().trim();
            byte[] b = req.getBytes(StandardCharsets.UTF_8);
            InetAddress localhost = InetAddress.getByName("localhost");
            sock.send(new DatagramPacket(b, b.length, localhost, PORT));
            byte[] buf = new byte[256];
            DatagramPacket p = new DatagramPacket(buf, buf.length);
            sock.receive(p);
            System.out.println("Server says: " + new String(p.getData(),0,p.getLength(),StandardCharsets.UTF_8));
        }
    }
}
```

2. Implement a Date Time Server containing date() and time()<br>
Solution <br>
Client Code:-

```DateTimeClient.java
package pract2;
import java.net.*;
import java.nio.charset.StandardCharsets;
public class DateTimeClient {
	public static final int SERVER_PORT=9876;
	public static final int BUFFER_SIZE=1024;
	public static final int TIMEOUT=2000;//ms
	public static final int MAX_RETRIES=3;
	public static void main(String[] args) {
		  
		try (DatagramSocket socket = new DatagramSocket()) {
			socket.setSoTimeout(TIMEOUT);
			InetAddress serverAddress=InetAddress.getByName("localhost");
			String request="GET_DATETIME";
			byte[] reqBytes=request.getBytes(StandardCharsets.UTF_8);
			DatagramPacket requestPacket=new DatagramPacket(reqBytes,reqBytes.length,serverAddress,SERVER_PORT);
			byte[] buffer=new byte[BUFFER_SIZE];
			DatagramPacket responsePacket=new DatagramPacket(buffer,buffer.length);
			boolean receivedResponse=false;
			int attempts=0;
			while(!receivedResponse && attempts < MAX_RETRIES) {
				try {
					attempts++;
					System.out.println("Sending request to server(try "+attempts+")");
					socket.send(requestPacket);
					socket.receive(responsePacket);
					String response=new String(responsePacket.getData(),0,responsePacket.getLength(),StandardCharsets.UTF_8);
					System.out.println("Response from server:"+response);
					receivedResponse=true;
				}catch(SocketTimeoutException e) {
					System.out.println("No response from server,timeout.");
					if(attempts==MAX_RETRIES) {
						System.out.println("Max retries reached, giving up.");
					}
				}
			}
		}catch(Exception e) {
			e.printStackTrace();
		}
	}
}
```

Server Code:

```DateTimeServer.java
package pract2;

import java.net.*; 
import java.nio.charset.StandardCharsets; 
import java.time.LocalDateTime; 
import java.time.format.DateTimeFormatter; 
public class DateTimeServer { 
	public static final int PORT = 9876; 
	public static final int BUFFER_SIZE = 1024;
	public static void main(String[] args) {
		try (DatagramSocket socket = new DatagramSocket(PORT)) {
			  
			System.out.println("DateTime Server started on port " + PORT); 
			byte[] buffer = new byte[BUFFER_SIZE]; 
			while (true) { 
				DatagramPacket requestPacket = new DatagramPacket(buffer, buffer.length); 
				socket.receive(requestPacket);  // wait for request 
				String request = new String(requestPacket.getData(), 0, requestPacket.getLength(), 
				StandardCharsets.UTF_8).trim(); 
				System.out.println("Received request: " + request); 
				// Simple protocol: If request is "GET_DATETIME", reply with current datetime 
				String response; 
				if ("GET_DATETIME".equalsIgnoreCase(request)) { 
				LocalDateTime now = LocalDateTime.now(); 
				DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"); 
				response = "OK " + now.format(formatter); 
				} else { 
					response = "ERR Unknown request"; 
				} 
				byte[] respBytes = response.getBytes(StandardCharsets.UTF_8); 
				DatagramPacket responsePacket = new DatagramPacket( 
				respBytes, respBytes.length, 
				requestPacket.getAddress(), 
				requestPacket.getPort() 
				); 
				socket.send(responsePacket); 
				System.out.println("Sent response: " + response); 
			}
		}catch (Exception e) { 
			e.printStackTrace(); 
		}
	}
}
```

c) Implement a Server to do the following <br>
1.	User will enter two values in hours and minutes from the client (Eg: 3 hour 40 minutes and 2 hour 50 minutes) <br>
2.	Server will add hour and minute components separately. The client side receives the result and display the value <br>
•	only in hours(Eg: 06:30 Hours) <br>
•	only in minutes(Eg:390 Minutes)<br>
Solution:

Server Code:
```TimeAddServer.java

package pract2;

import java.net.*;
import java.nio.charset.StandardCharsets;

public class TimeAddServer {
    public static final int PORT = 9902;

    public static void main(String[] args) throws Exception {
         
        DatagramSocket socket = new DatagramSocket(PORT);
        byte[] buf = new byte[256];
        System.out.println("TimeAddServer listening on port " + PORT);

        while (true) {
            DatagramPacket packet = new DatagramPacket(buf, buf.length);
            socket.receive(packet);

            String req = new String(packet.getData(), 0, packet.getLength(), StandardCharsets.UTF_8).trim();
            System.out.println("Received: " + req);

            try {
                // Expected format: h1 m1 h2 m2
                String[] parts = req.split("\\s+");
                int h1 = Integer.parseInt(parts[0]);
                int m1 = Integer.parseInt(parts[1]);
                int h2 = Integer.parseInt(parts[2]);
                int m2 = Integer.parseInt(parts[3]);

                int totalMin = (h1 + h2) * 60 + (m1 + m2);
                int finalH = totalMin / 60;
                int finalM = totalMin % 60;

                String res = String.format("%02d:%02d Hours , %d Minutes", finalH, finalM, totalMin);

                byte[] out = res.getBytes(StandardCharsets.UTF_8);
                DatagramPacket reply = new DatagramPacket(out, out.length, packet.getAddress(), packet.getPort());
                socket.send(reply);

            } catch (Exception e) {
                String err = "Invalid input! Format: <h1> <m1> <h2> <m2>";
                byte[] out = err.getBytes(StandardCharsets.UTF_8);
                DatagramPacket reply = new DatagramPacket(out, out.length, packet.getAddress(), packet.getPort());
                socket.send(reply);
            }
        }
    }
}
```

Client Code:

```TimeAddClient.java
package pract2;

import java.net.*;
import java.nio.charset.StandardCharsets;
import java.util.Scanner;

public class TimeAddClient {
    public static final int SERVER_PORT = 9902;

    public static void main(String[] args) throws Exception {
         
        Scanner sc = new Scanner(System.in);
        DatagramSocket socket = new DatagramSocket();

        System.out.print("Enter first time (hours minutes): ");
        int h1 = sc.nextInt(), m1 = sc.nextInt();
        System.out.print("Enter second time (hours minutes): ");
        int h2 = sc.nextInt(), m2 = sc.nextInt();
        sc.nextLine(); // consume newline

        String req = h1 + " " + m1 + " " + h2 + " " + m2;
        byte[] data = req.getBytes(StandardCharsets.UTF_8);
        InetAddress addr = InetAddress.getByName("localhost");
        DatagramPacket packet = new DatagramPacket(data, data.length, addr, SERVER_PORT);
        socket.send(packet);

        byte[] buf = new byte[256];
        DatagramPacket reply = new DatagramPacket(buf, buf.length);
        socket.receive(reply);

        String res = new String(reply.getData(), 0, reply.getLength(), StandardCharsets.UTF_8);
        System.out.println("Server says: " + res);

        socket.close();
    }
}
```

d) Implement a Server to do the following: <br>
•	Get two numbers from the client. <br>
•	Server processing the multiplication of the above two numbers <br> 
•	Server sends the processed data to the client and client checks whether the multiplication is greater than 250 or not <br>
Solution:
Server Code:

```MulCheckServer.java
package pract2;

import java.net.*;
import java.nio.charset.StandardCharsets;

public class MulCheckServer {
    public static final int PORT = 9903;

    public static void main(String[] args) throws Exception {
         
        DatagramSocket socket = new DatagramSocket(PORT);
        byte[] buf = new byte[256];
        System.out.println("MulCheckServer listening on port " + PORT);

        while (true) {
            DatagramPacket packet = new DatagramPacket(buf, buf.length);
            socket.receive(packet);

            String req = new String(packet.getData(), 0, packet.getLength(), StandardCharsets.UTF_8).trim();
            System.out.println("Received: " + req);

            try {
                String[] parts = req.split("\\s+");
                int a = Integer.parseInt(parts[0]);
                int b = Integer.parseInt(parts[1]);
                int result = a * b;

                String res = "Multiplication = " + result;
                byte[] out = res.getBytes(StandardCharsets.UTF_8);
                DatagramPacket reply = new DatagramPacket(out, out.length, packet.getAddress(), packet.getPort());
                socket.send(reply);

            } catch (Exception e) {
                String err = "Invalid input! Format: <num1> <num2>";
                byte[] out = err.getBytes(StandardCharsets.UTF_8);
                DatagramPacket reply = new DatagramPacket(out, out.length, packet.getAddress(), packet.getPort());
                socket.send(reply);
            }
        }
    }
}
```

Client Code:

```MulCheckClient.java
package pract2;

import java.net.*;
import java.nio.charset.StandardCharsets;
import java.util.Scanner;

public class MulCheckClient {
    public static final int SERVER_PORT = 9903;

    public static void main(String[] args) throws Exception {
         
        Scanner sc = new Scanner(System.in);
        DatagramSocket socket = new DatagramSocket();

        System.out.print("Enter two numbers: ");
        int a = sc.nextInt();
        int b = sc.nextInt();
        sc.nextLine();

        String req = a + " " + b;
        byte[] data = req.getBytes(StandardCharsets.UTF_8);
        InetAddress addr = InetAddress.getByName("localhost");
        DatagramPacket packet = new DatagramPacket(data, data.length, addr, SERVER_PORT);
        socket.send(packet);

        byte[] buf = new byte[256];
        DatagramPacket reply = new DatagramPacket(buf, buf.length);
        socket.receive(reply);

        String res = new String(reply.getData(), 0, reply.getLength(), StandardCharsets.UTF_8);
        System.out.println("Server says: " + res);

        // Check condition
        try {
            int result = Integer.parseInt(res.replaceAll("\\D+", ""));
            if (result > 250)
                System.out.println("Result is greater than 250.");
            else
                System.out.println("Result is less than or equal to 250.");
        } catch (Exception e) {
            System.out.println("Error: " + res);
        }

        socket.close();
    }
}
```

e) Implement a Server to do the following <br>
•	Get a string from the client.  <br>
•	Find the reverse of the string at the server side<br>  
•	The client side receives the reversed string and verifying whether it is Palindrome <br> 

Server Code:

```ReverseServer.java
package pract2;

import java.net.*;
import java.nio.charset.StandardCharsets;

public class ReverseServer {
    public static final int PORT = 9904;

    public static void main(String[] args) throws Exception {
         
        DatagramSocket socket = new DatagramSocket(PORT);
        byte[] buf = new byte[256];
        System.out.println("ReverseServer listening on port " + PORT);

        while (true) {
            DatagramPacket packet = new DatagramPacket(buf, buf.length);
            socket.receive(packet);

            String str = new String(packet.getData(), 0, packet.getLength(), StandardCharsets.UTF_8).trim();
            System.out.println("Received: " + str);

            String reversed = new StringBuilder(str).reverse().toString();
            String reply = "Reversed: " + reversed;

            byte[] resp = reply.getBytes(StandardCharsets.UTF_8);
            DatagramPacket response = new DatagramPacket(resp, resp.length, packet.getAddress(), packet.getPort());
            socket.send(response);
        }
    }
}
```
Client Code:

```ReverseClient.java
package pract2;

import java.net.*;
import java.nio.charset.StandardCharsets;
import java.util.Scanner;

public class ReverseClient {
    public static final int SERVER_PORT = 9904;

    public static void main(String[] args) throws Exception {
         
        Scanner sc = new Scanner(System.in);
        DatagramSocket socket = new DatagramSocket();

        System.out.print("Enter a string: ");
        String input = sc.nextLine();

        byte[] sendData = input.getBytes(StandardCharsets.UTF_8);
        InetAddress serverAddr = InetAddress.getByName("localhost");
        DatagramPacket packet = new DatagramPacket(sendData, sendData.length, serverAddr, SERVER_PORT);
        socket.send(packet);

        byte[] buf = new byte[256];
        DatagramPacket response = new DatagramPacket(buf, buf.length);
        socket.receive(response);

        String reply = new String(response.getData(), 0, response.getLength(), StandardCharsets.UTF_8);
        System.out.println("Server says: " + reply);

        // Extract reversed string for palindrome check
        String reversed = reply.replace("Reversed: ", "").trim();

        if (input.equalsIgnoreCase(reversed))
            System.out.println("The string is a palindrome!");
        else
            System.out.println("The string is not a palindrome!");

        socket.close();
        sc.close();
    }
}
```
 
f) Implement a Server to do the following <br>
•	Get one number from the client. <br>
•	Server will find whether the number from client is odd or even <br>
•	After receiving the result from server client displays the message <br>
•	If the number is even client will calculate the table of the number<br>
Server Code:

```ReverseClient.java
package pract2;

import java.io.*;
import java.net.*;

public class NumberServer {
    public static void main(String[] args) {
        try (ServerSocket server = new ServerSocket(5000)) {
            System.out.println("Server is running...");
            Socket socket = server.accept();

            DataInputStream dis = new DataInputStream(socket.getInputStream());
            DataOutputStream dos = new DataOutputStream(socket.getOutputStream());

            int num = dis.readInt();
            String result = (num % 2 == 0) ? "Even" : "Odd";

            dos.writeUTF(result); // send result to client

            dis.close();
            dos.close();
            socket.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```
Client Code:

```NumberClient.java
package pract2;

import java.io.*;
import java.net.*;
import java.util.Scanner;

public class NumberClient {
    public static void main(String[] args) {
         

        try (Socket socket = new Socket("localhost", 5000)) {
            DataOutputStream dos = new DataOutputStream(socket.getOutputStream());
            DataInputStream dis = new DataInputStream(socket.getInputStream());
            Scanner sc = new Scanner(System.in);

            System.out.print("Enter a number: ");
            int num = sc.nextInt();
            dos.writeInt(num); // send number to server

            String result = dis.readUTF(); // receive odd/even
            System.out.println("Number is " + result);

            if (result.equals("Even")) {
                System.out.println("Table of " + num + ":");
                for (int i = 1; i <= 10; i++) {
                    System.out.println(num + " x " + i + " = " + (num * i));
                }
            }

            sc.close();
            dis.close();
            dos.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

<h3>Practical 3</h3>
Remote Method Invocation <br>
1.	Calculate addition of two numbers and send it to the client using RMI. <br>

```AdditionInterface.java
package prac3;

import java.rmi.Remote;
import java.rmi.RemoteException;

public interface AdditionInterface extends Remote {
    int add(int a, int b) throws RemoteException;
}
```
Client Code:

```AdditionClient.java
package prac3;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.Scanner;

public class AdditionClient {
    public static void main(String[] args) {
     
        try {
            Registry reg = LocateRegistry.getRegistry("localhost", 1099);
            AdditionInterface stub = (AdditionInterface) reg.lookup("AddService");

            Scanner sc = new Scanner(System.in);
            System.out.print("Enter first number: ");
            int a = sc.nextInt();
            System.out.print("Enter second number: ");
            int b = sc.nextInt();

            int result = stub.add(a, b);
            System.out.println("Result from Server: " + result);

            sc.close();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

Server Code:

```AdditionServer.java
package prac3;

import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.rmi.server.UnicastRemoteObject;

public class AdditionServer extends UnicastRemoteObject implements AdditionInterface {

    protected AdditionServer() throws java.rmi.RemoteException {
        super();
    }

    public int add(int a, int b) {
        int sum = a + b;
        System.out.println("Server received numbers: " + a + " and " + b);
        System.out.println("Server sending result: " + sum);
        return sum;
    }

    public static void main(String[] args) {
          
        try {
            Registry reg = LocateRegistry.createRegistry(1099);
            reg.rebind("AddService", new AdditionServer());
            System.out.println("Server is ready...");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

2. Retrieve time and date function from server to client. This program should display server date and time by implementing RMI Equation Solver: <br>

```TimeInterface.java:
package prac3;
import java.rmi.Remote;
import java.rmi.RemoteException;

public interface TimeInterface extends Remote {
    String getDateTime() throws RemoteException;
}
```

Client Code:

```TimeClient.java
package prac3;

import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class TimeClient {
    public static void main(String[] args) {
          
        try {
            Registry reg = LocateRegistry.getRegistry("localhost", 1099);
            TimeInterface stub = (TimeInterface) reg.lookup("TimeService");

            String response = stub.getDateTime();
            System.out.println("Date and Time from Server: " + response);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

Server Code:

```TimeServer.java
package prac3;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.rmi.server.UnicastRemoteObject;
import java.util.Date;

public class TimeServer extends UnicastRemoteObject implements TimeInterface {

    protected TimeServer() throws java.rmi.RemoteException {
        super();
    }

    public String getDateTime() {
        String time = new Date().toString();
        System.out.println("Server sending current date & time: " + time);
        return time;
    }

    public static void main(String[] args) {
          
        try {
            Registry reg = LocateRegistry.createRegistry(1099);
            reg.rebind("TimeService", new TimeServer());
            System.out.println("Server is ready...");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
3. The client should provide the values of a and b. The server will solve the equation (a+b)2=a2+2ab+b2 and will give back the value of equation using RMI.<br>

```EquationInterface.java:
package prac3;

import java.rmi.Remote;
import java.rmi.RemoteException;

public interface EquationInterface extends Remote {
    int solve(int a, int b) throws RemoteException;
}
```

Client Code:

```EquationClient.java
package prac3;

import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.Scanner;

public class EquationClient {
    public static void main(String[] args) {
          
        try {
            Registry reg = LocateRegistry.getRegistry("localhost", 1099);
            EquationInterface stub = (EquationInterface) reg.lookup("EquationService");

            Scanner sc = new Scanner(System.in);
            System.out.print("Enter value of a: ");
            int a = sc.nextInt();
            System.out.print("Enter value of b: ");
            int b = sc.nextInt();

            int result = stub.solve(a, b);
            System.out.println("Result from Server: (a+b)² = " + result);

            sc.close();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

Server Code:

```EquationServer.java
package prac3;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.rmi.server.UnicastRemoteObject;

public class EquationServer extends UnicastRemoteObject implements EquationInterface {

    protected EquationServer() throws java.rmi.RemoteException {
        super();
    }

    public int solve(int a, int b) {
        int result = (a * a) + (2 * a * b) + (b * b);
        System.out.println("Server received a=" + a + " b=" + b);
        System.out.println("Server sending result: " + result);
        return result;
    }

    public static void main(String[] args) {
          
        try {
            Registry reg = LocateRegistry.createRegistry(1099);
            reg.rebind("EquationService", new EquationServer());
            System.out.println("Server is ready...");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
``` 
4. The client should provide the values of a and b. The server will solve the equation (a+b)2=a2+2ab+b2 and (a-b)2=a2+2ab+b2 and will give back the value of equation (Use RMI)<br>
```Equation2Interface.java:
package prac3;

import java.rmi.Remote;
import java.rmi.RemoteException;

public interface Equation2Interface extends Remote {
    String solveBoth(int a, int b) throws RemoteException;
}
```


Client Code:
```Equation2Client.java
package prac3;

import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.Scanner;

public class Equation2Client {
    public static void main(String[] args) {
          
        try {
            Registry reg = LocateRegistry.getRegistry("localhost", 1099);
            Equation2Interface stub = (Equation2Interface) reg.lookup("Equation2Service");

            Scanner sc = new Scanner(System.in);
            System.out.print("Enter value of a: ");
            int a = sc.nextInt();
            System.out.print("Enter value of b: ");
            int b = sc.nextInt();

            String result = stub.solveBoth(a, b);
            System.out.println("Result from Server: " + result);

            sc.close();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
Server Code:

```Equation2Server.java
package prac3;

 import java.rmi.registry.LocateRegistry;
 import java.rmi.registry.Registry;
 import java.rmi.server.UnicastRemoteObject;

 public class Equation2Server extends UnicastRemoteObject implements Equation2Interface {

     protected Equation2Server() throws java.rmi.RemoteException {
         super();
     }

     public String solveBoth(int a, int b) {
         int plus = (a * a) + (2 * a * b) + (b * b);
         int minus = (a * a) - (2 * a * b) + (b * b);
         System.out.println("Server received a=" + a + " b=" + b);
         System.out.println("Server sending results: (a+b)²=" + plus + ", (a−b)²=" + minus);
         return "(a+b)² = " + plus + ", (a−b)² = " + minus;
     }

     public static void main(String[] args) {
           
         try {
             Registry reg = LocateRegistry.createRegistry(1099);
             reg.rebind("Equation2Service", new Equation2Server());
             System.out.println("Server is ready...");
         } catch (Exception e) {
             e.printStackTrace();
         }
     }
 }
```

<h3>Practical 4</h3>
Remote Method Invocation (Graphical User Interface) <br>
1.	Design a Graphical User Interface for addition of two numbers. Implement using RMI <br>

Solution 

REMOTE INTERFACE

```Adservice.java
package pract5;

import java.rmi.Remote;
import java.rmi.RemoteException;

public interface AddService extends Remote {
    int add(int a, int b) throws RemoteException;
}
```

REMOTE IMPLEMENTATION + SERVER MAIN

```AddServiceImpl.java
package pract5;

import java.rmi.RemoteException;
import java.rmi.server.UnicastRemoteObject;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.rmi.Naming;

public class AddServiceImpl extends UnicastRemoteObject implements AddService {

    private static final long serialVersionUID = 1L;

    protected AddServiceImpl() throws RemoteException {
        super();
    }

    @Override
    public int add(int a, int b) throws RemoteException {
        return a + b;
    }

    public static void main(String[] args) {
        try {
            // Create service instance
            AddServiceImpl service = new AddServiceImpl();

            // Create registry programmatically (avoids running rmiregistry manually)
            Registry registry = LocateRegistry.createRegistry(1099);

            // Bind the service with a name
            String name = "AddService";
            Naming.rebind("rmi://localhost:1099/" + name, service);

            System.out.println("AddService bound and ready on rmi://localhost:1099/" + name);
        } 
        catch (Exception e) {
            System.err.println("Server exception: " + e.toString());
            e.printStackTrace();
        }
    }
}
```
SWING-BASED CLIENT THAT LOOKS UP THE REMOTE SERVICE

```AddClientGUI.java
package pract5;

import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.rmi.Naming;

public class AddClientGUI extends JFrame {

    private JTextField tfNum1;
    private JTextField tfNum2;
    private JButton btnAdd;
    private JLabel lblResult;

    private AddService addService;

    public AddClientGUI() {
        super("RMI Add Client");

        // Try to look up remote service
        try {
            String url = "rmi://localhost:1099/AddService";
            addService = (AddService) Naming.lookup(url);
        } catch (Exception e) {
            JOptionPane.showMessageDialog(
                this,
                "Could not locate remote service:\n" + e.getMessage(),
                "RMI Lookup Error",
                JOptionPane.ERROR_MESSAGE
            );
            // Allow GUI to open for local testing, but disable the button
        }

        initUI();
    }

    private void initUI() {
        tfNum1 = new JTextField(10);
        tfNum2 = new JTextField(10);
        btnAdd = new JButton("Add");
        lblResult = new JLabel("Result: ");

        JPanel inputPanel = new JPanel(new FlowLayout(FlowLayout.CENTER, 10, 10));
        inputPanel.add(new JLabel("Number 1:"));
        inputPanel.add(tfNum1);
        inputPanel.add(new JLabel("Number 2:"));
        inputPanel.add(tfNum2);
        inputPanel.add(btnAdd);

        this.setLayout(new BorderLayout(10, 10));
        this.add(inputPanel, BorderLayout.CENTER);

        JPanel resultPanel = new JPanel(new FlowLayout(FlowLayout.CENTER));
        resultPanel.add(lblResult);
        this.add(resultPanel, BorderLayout.SOUTH);

        btnAdd.addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                doAdd();
            }
        });

        // If service wasn't found, disable the button
        if (addService == null) {
            btnAdd.setEnabled(false);
        }

        this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        this.pack();
        this.setLocationRelativeTo(null); // Center window
        this.setVisible(true);
    }

    private void doAdd() {
        try {
            int a = Integer.parseInt(tfNum1.getText().trim());
            int b = Integer.parseInt(tfNum2.getText().trim());

            // Remote call
            int res = addService.add(a, b);
            lblResult.setText("Result: " + res);
        } 
        catch (NumberFormatException nfe) {
            JOptionPane.showMessageDialog(
                this,
                "Please enter valid integers.",
                "Input Error",
                JOptionPane.WARNING_MESSAGE
            );
        } 
        catch (Exception ex) {
            JOptionPane.showMessageDialog(
                this,
                "Remote error: " + ex.getMessage(),
                "RMI Error",
                JOptionPane.ERROR_MESSAGE
            );
            ex.printStackTrace();
        }
    }

    public static void main(String[] args) {
        // Run on Event Dispatch Thread (EDT)
        SwingUtilities.invokeLater(() -> new AddClientGUI());
    }
}
```

2.	Design a Graphical User Interface (GUI) to find factorial of a given numbers. Implement using RMI <br>
Solution:
``` FactorialService.java
package prac4;

import java.rmi.Remote;
import java.rmi.RemoteException;

public interface FactorialService extends Remote {
    long factorial(int n) throws RemoteException;
}

```

Client Code :
```FactorialClientGUI.java
package prac4;

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.rmi.Naming;

public class FactorialClientGUI extends JFrame {

    private JTextField tfNumber;
    private JLabel lblResult;
    private FactorialService factorialService;

    public FactorialClientGUI() {
        super("RMI Factorial Calculator");
        try {
            factorialService = (FactorialService) Naming.lookup("rmi://localhost:1099/FactorialService");
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "Could not connect to RMI Server:\n" + e.getMessage());
        }
        initUI();
    }

    private void initUI() {
        tfNumber = new JTextField(10);
        JButton btnCalc = new JButton("Find Factorial");
        lblResult = new JLabel("Result: ");

        JPanel panel = new JPanel();
        panel.add(new JLabel("Enter Number:"));
        panel.add(tfNumber);
        panel.add(btnCalc);

        add(panel, BorderLayout.CENTER);
        add(lblResult, BorderLayout.SOUTH);

        btnCalc.addActionListener(e -> doFactorial());

        setSize(350, 150);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        setVisible(true);
    }

    private void doFactorial() {
        try {
            int n = Integer.parseInt(tfNumber.getText().trim());
            long res = factorialService.factorial(n);
            lblResult.setText("Result: " + res);
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "Error: " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new FactorialClientGUI());
    }
}
```

Server Code:

```FactorialServer.java
package prac4;

import java.rmi.Naming;
import java.rmi.registry.LocateRegistry;
import java.rmi.server.UnicastRemoteObject;

public class FactorialServer extends UnicastRemoteObject implements FactorialService {

    protected FactorialServer() throws java.rmi.RemoteException {
        super();
    }

    public long factorial(int n) throws java.rmi.RemoteException {
        long fact = 1;
        for (int i = 1; i <= n; i++) fact *= i;
        System.out.println("Server received: " + n + ", returning factorial: " + fact);
        return fact;
    }

    public static void main(String[] args) {
        try {
            LocateRegistry.createRegistry(1099);
            FactorialServer service = new FactorialServer();
            Naming.rebind("rmi://localhost:1099/FactorialService", service);
            System.out.println("FactorialService ready at rmi://localhost:1099/FactorialService");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

3.	Design a Graphical User Interface (GUI) based Basic calculator by implementing RMI<br>
Solution:
``` CalculatorService.java
package prac4;

import java.rmi.Remote;
import java.rmi.RemoteException;

public interface CalculatorService extends Remote {
    double add(double a, double b) throws RemoteException;
    double subtract(double a, double b) throws RemoteException;
    double multiply(double a, double b) throws RemoteException;
    double divide(double a, double b) throws RemoteException;
}
```

Client Code:
```CalculatorClientGUI.java
package prac4;

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.rmi.Naming;

public class CalculatorClientGUI extends JFrame {

    private JTextField tfNum1, tfNum2;
    private JLabel lblResult;
    private CalculatorService calcService;

    public CalculatorClientGUI() {
        super("RMI Basic Calculator");

        try {
            // Connect to RMI service
            calcService = (CalculatorService) Naming.lookup("rmi://localhost:1099/CalculatorService");
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "Error connecting to RMI Server:\n" + e.getMessage());
        }

        initUI();
    }

    private void initUI() {
        tfNum1 = new JTextField(10);
        tfNum2 = new JTextField(10);
        lblResult = new JLabel("Result: ");

        JButton btnAdd = new JButton("+");
        JButton btnSub = new JButton("-");
        JButton btnMul = new JButton("*");
        JButton btnDiv = new JButton("/");

        JPanel inputPanel = new JPanel();
        inputPanel.add(new JLabel("Number 1:"));
        inputPanel.add(tfNum1);
        inputPanel.add(new JLabel("Number 2:"));
        inputPanel.add(tfNum2);

        JPanel buttonPanel = new JPanel();
        buttonPanel.add(btnAdd);
        buttonPanel.add(btnSub);
        buttonPanel.add(btnMul);
        buttonPanel.add(btnDiv);

        JPanel resultPanel = new JPanel();
        resultPanel.add(lblResult);

        setLayout(new BorderLayout(10, 10));
        add(inputPanel, BorderLayout.NORTH);
        add(buttonPanel, BorderLayout.CENTER);
        add(resultPanel, BorderLayout.SOUTH);

        // Event handling for each operation
        btnAdd.addActionListener(e -> doOperation("ADD"));
        btnSub.addActionListener(e -> doOperation("SUB"));
        btnMul.addActionListener(e -> doOperation("MUL"));
        btnDiv.addActionListener(e -> doOperation("DIV"));

        setSize(400, 200);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        setVisible(true);
    }

    private void doOperation(String op) {
        try {
            double a = Double.parseDouble(tfNum1.getText().trim());
            double b = Double.parseDouble(tfNum2.getText().trim());
            double result = 0;

            switch (op) {
                case "ADD":
                    result = calcService.add(a, b);
                    break;
                case "SUB":
                    result = calcService.subtract(a, b);
                    break;
                case "MUL":
                    result = calcService.multiply(a, b);
                    break;
                case "DIV":
                    result = calcService.divide(a, b);
                    break;
            }

            lblResult.setText("Result: " + result);

        } catch (NumberFormatException nfe) {
            JOptionPane.showMessageDialog(this, "Enter valid numbers!");
        } catch (ArithmeticException ae) {
            JOptionPane.showMessageDialog(this, "Error: " + ae.getMessage());
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "RMI Error: " + e.getMessage());
            e.printStackTrace();
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new CalculatorClientGUI());
    }
}
```

Server Code:

```CalculatorServer.java
package prac4;

import java.rmi.Naming;
import java.rmi.registry.LocateRegistry;
import java.rmi.server.UnicastRemoteObject;

public class CalculatorServer extends UnicastRemoteObject implements CalculatorService {

    protected CalculatorServer() throws java.rmi.RemoteException {
        super();
    }

    @Override
    public double add(double a, double b) throws java.rmi.RemoteException {
        System.out.println("Server received: " + a + " + " + b);
        return a + b;
    }

    @Override
    public double subtract(double a, double b) throws java.rmi.RemoteException {
        System.out.println("Server received: " + a + " - " + b);
        return a - b;
    }

    @Override
    public double multiply(double a, double b) throws java.rmi.RemoteException {
        System.out.println("Server received: " + a + " * " + b);
        return a * b;
    }

    @Override
    public double divide(double a, double b) throws java.rmi.RemoteException {
        System.out.println("Server received: " + a + " / " + b);
        if (b == 0) throw new ArithmeticException("Division by zero");
        return a / b;
    }

    public static void main(String[] args) {
        try {
            // Create RMI registry programmatically
            LocateRegistry.createRegistry(1099);
            CalculatorServer service = new CalculatorServer();

            // Bind the service
            Naming.rebind("rmi://localhost:1099/CalculatorService", service);

            System.out.println("CalculatorService bound and ready on rmi://localhost:1099/CalculatorService");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

4.	Design a Graphical User Interface (GUI) to find greatest of two numbers. Implement using RMI <br>
```GreatestService.java
package prac4;

import java.rmi.Remote;
import java.rmi.RemoteException;

public interface GreatestService extends Remote {
    int greatest(int a, int b) throws RemoteException;
}
```

Client Code :

```GreatestClientGUI.java
package prac4;

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.rmi.Naming;

public class GreatestClientGUI extends JFrame {

    private JTextField tfNum1, tfNum2;
    private JLabel lblResult;
    private GreatestService greatestService;

    public GreatestClientGUI() {
        super("RMI Greatest of Two Numbers");
        try {
            greatestService = (GreatestService) Naming.lookup("rmi://localhost:1099/GreatestService");
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "Could not connect to RMI Server:\n" + e.getMessage());
        }
        initUI();
    }

    private void initUI() {
        tfNum1 = new JTextField(10);
        tfNum2 = new JTextField(10);
        JButton btnFind = new JButton("Find Greatest");
        lblResult = new JLabel("Result: ");

        JPanel panel = new JPanel();
        panel.add(new JLabel("Number 1:"));
        panel.add(tfNum1);
        panel.add(new JLabel("Number 2:"));
        panel.add(tfNum2);
        panel.add(btnFind);

        add(panel, BorderLayout.CENTER);
        add(lblResult, BorderLayout.SOUTH);

        btnFind.addActionListener(e -> doFind());

        setSize(400, 150);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        setVisible(true);
    }

    private void doFind() {
        try {
            int a = Integer.parseInt(tfNum1.getText().trim());
            int b = Integer.parseInt(tfNum2.getText().trim());
            int res = greatestService.greatest(a, b);
            lblResult.setText("Result: Greatest is " + res);
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "Error: " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new GreatestClientGUI());
    }
}
```

Server Code:

```GreatestServer.java
package prac4;

import java.rmi.Naming;
import java.rmi.registry.LocateRegistry;
import java.rmi.server.UnicastRemoteObject;

public class GreatestServer extends UnicastRemoteObject implements GreatestService {

    protected GreatestServer() throws java.rmi.RemoteException {
        super();
    }

    @Override
    public int greatest(int a, int b) throws java.rmi.RemoteException {
        int result = (a > b) ? a : b;
        System.out.println("Server received: a=" + a + ", b=" + b + ", returning greatest: " + result);
        return result;
    }

    public static void main(String[] args) {
        try {
            LocateRegistry.createRegistry(1099);
            GreatestServer service = new GreatestServer();
            Naming.rebind("rmi://localhost:1099/GreatestService", service);
            System.out.println("GreatestService ready at rmi://localhost:1099/GreatestService");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

5.	Design a Graphical User Interface (GUI) which accepts a numerical value from the client. Convert the number in to words .Implement using RMI<br>
Solution:
```NumberToWordsService.java
package prac4;

import java.rmi.Remote;
import java.rmi.RemoteException;

public interface NumberToWordsService extends Remote {
    String convert(int n) throws RemoteException;
}
```
Client Code :

```NumberToWordsClientGUI.java
package prac4;

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.rmi.Naming;

public class NumberToWordsClientGUI extends JFrame {

    private JTextField tfNumber;
    private JLabel lblResult;
    private NumberToWordsService wordsService;

    public NumberToWordsClientGUI() {
        super("RMI Number to Words Converter");
        try {
            wordsService = (NumberToWordsService) Naming.lookup("rmi://localhost:1099/NumberToWordsService");
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "Could not connect to RMI Server:\n" + e.getMessage());
        }
        initUI();
    }

    private void initUI() {
        tfNumber = new JTextField(10);
        JButton btnConvert = new JButton("Convert to Words");
        lblResult = new JLabel("Result: ");

        JPanel panel = new JPanel();
        panel.add(new JLabel("Enter Number:"));
        panel.add(tfNumber);
        panel.add(btnConvert);

        add(panel, BorderLayout.CENTER);
        add(lblResult, BorderLayout.SOUTH);

        btnConvert.addActionListener(e -> doConvert());

        setSize(400, 150);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        setVisible(true);
    }

    private void doConvert() {
        try {
            int n = Integer.parseInt(tfNumber.getText().trim());
            String res = wordsService.convert(n);
            lblResult.setText("Result: " + res);
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "Error: " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new NumberToWordsClientGUI());
    }
}
```
Server Code:

```NumberToWordsServer.java
package prac4;

import java.rmi.Naming;
import java.rmi.registry.LocateRegistry;
import java.rmi.server.UnicastRemoteObject;

public class NumberToWordsServer extends UnicastRemoteObject implements NumberToWordsService {

    protected NumberToWordsServer() throws java.rmi.RemoteException {
        super();
    }

    private static final String[] units = {
        "", "One", "Two", "Three", "Four", "Five", "Six",
        "Seven", "Eight", "Nine", "Ten", "Eleven", "Twelve",
        "Thirteen", "Fourteen", "Fifteen", "Sixteen", "Seventeen",
        "Eighteen", "Nineteen"
    };
    private static final String[] tens = {
        "", "", "Twenty", "Thirty", "Forty", "Fifty",
        "Sixty", "Seventy", "Eighty", "Ninety"
    };

    @Override
    public String convert(int n) throws java.rmi.RemoteException {
        System.out.println("Server received number: " + n);
        if (n == 0) return "Zero";
        if (n < 0) return "Minus " + convert(-n);
        return numToWords(n).trim();
    }

    private String numToWords(int n) {
        if (n < 20) return units[n];
        if (n < 100) return tens[n / 10] + " " + units[n % 10];
        if (n < 1000) return units[n / 100] + " Hundred " + numToWords(n % 100);
        if (n < 1000000) return numToWords(n / 1000) + " Thousand " + numToWords(n % 1000);
        return "Number too large";
    }

    public static void main(String[] args) {
        try {
            LocateRegistry.createRegistry(1099);
            NumberToWordsServer service = new NumberToWordsServer();
            Naming.rebind("rmi://localhost:1099/NumberToWordsService", service);
            System.out.println("NumberToWordsService ready at rmi://localhost:1099/NumberToWordsService");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

<h3>Practical 5</h3>
JDBC and RMI 
Using MySQL create a Library database. Create table Book (Book_id, Book_name, Book_author) and retrieve the Book information from the Library database using the Remote Object Communication concept.

Solution
```sql

Create A Database
CREATE DATABASE Library;
USE Library;
Create Tale Book
INSERT INTO Book (Book_id, Book_name, Book_author) VALUES (1, 'Distributed System ', 'Robert C. Martin'), (2, 'Effective Java', 'Joshua Bloch'),(3, 'cloude Computing', 'Peter Bloch') ON DUPLICATE KEY UPDATE Book_name = VALUES(Book_name),
Book_author = VALUES(Book_author);
```

Basic DAO
```Book.java

package DAO;
import java.io.Serializable;

public class Book implements Serializable {
    private static final long serialVersionUID = 1L;

    private int bookId;
    private String bookName;
    private String bookAuthor;

    public Book() {}

    public Book(int bookId, String bookName, String bookAuthor) {
        this.bookId = bookId;
        this.bookName = bookName;
        this.bookAuthor = bookAuthor;
    }

    public int getBookId() {
        return bookId;
    }

    public String getBookName() {
        return bookName;
    }

    public String getBookAuthor() {
        return bookAuthor;
    }

    public void setBookId(int bookId) {
        this.bookId = bookId;
    }

    public void setBookName(String bookName) {
        this.bookName = bookName;
    }

    public void setBookAuthor(String bookAuthor) {
        this.bookAuthor = bookAuthor;
    }

    @Override
    public String toString() {
        return "Book{id=" + bookId + ", name='" + bookName + "', author='" + bookAuthor + "'}";
    }
}
```
Create a Library Service RMIInterface

```LibraryService.java
package RMI;

import java.rmi.Remote;
import java.rmi.RemoteException;
import java.util.List;
import DAO.Book;

public interface LibraryService extends Remote {
    boolean addBook(Book book) throws RemoteException;
    Book getBookById(int id) throws RemoteException;
    List<Book> getAllBooks() throws RemoteException;
}
```

Create Databse Services
```DBUtil.java
package DataBase;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DBUtil {

    // Adjust these for your MySQL setup
    private static final String URL =
        "jdbc:mysql://localhost:3306/Library?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC";
    private static final String USER = "root";
    private static final String PASS = "root123"; // change accordingly

    static {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver"); // MySQL 8+ driver
        } catch (ClassNotFoundException e) {
            throw new RuntimeException("MySQL Driver not found in classpath", e);
        }
    }

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASS);
    }
}
```
RMI Implementation

```LibraryServiceImpl.java
package RMI;

import java.rmi.server.UnicastRemoteObject;
import java.rmi.RemoteException;
import java.sql.*;
import java.util.ArrayList;
import java.util.List;

import DAO.Book;
import DataBase.DBUtil;

@SuppressWarnings("serial")
public class LibraryServiceImpl extends UnicastRemoteObject implements LibraryService {

    public LibraryServiceImpl() throws RemoteException {
        super();
    }

    @Override
    public boolean addBook(Book book) throws RemoteException {
        String sql = "INSERT INTO Book (Book_id, Book_name, Book_author) VALUES (?, ?, ?) "
                   + "ON DUPLICATE KEY UPDATE Book_name = VALUES(Book_name), "
                   + "Book_author = VALUES(Book_author)";
        try (Connection conn = DBUtil.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {

            ps.setInt(1, book.getBookId());
            ps.setString(2, book.getBookName());
            ps.setString(3, book.getBookAuthor());
            ps.executeUpdate();
            return true;

        } catch (SQLException e) {
            e.printStackTrace();
            throw new RemoteException("DB error in addBook", e);
        }
    }

    @Override
    public Book getBookById(int id) throws RemoteException {
        String sql = "SELECT Book_id, Book_name, Book_author FROM Book WHERE Book_id = ?";
        try (Connection conn = DBUtil.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {

            ps.setInt(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                if (rs.next()) {
                    return new Book(
                        rs.getInt("Book_id"),
                        rs.getString("Book_name"),
                        rs.getString("Book_author")
                    );
                }
                return null;
            }

        } catch (SQLException e) {
            e.printStackTrace();
            throw new RemoteException("DB error in getBookById", e);
        }
    }

    @Override
    public List<Book> getAllBooks() throws RemoteException {
        String sql = "SELECT Book_id, Book_name, Book_author FROM Book ORDER BY Book_id";
        List<Book> list = new ArrayList<>();

        try (Connection conn = DBUtil.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql);
             ResultSet rs = ps.executeQuery()) {

            while (rs.next()) {
                list.add(new Book(
                    rs.getInt("Book_id"),
                    rs.getString("Book_name"),
                    rs.getString("Book_author")
                ));
            }
            return list;

        } catch (SQLException e) {
            e.printStackTrace();
            throw new RemoteException("DB error in getAllBooks", e);
        }
    }
}
```
Library Server Implementation

```LibraryServer.java
package Server;

import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import RMI.LibraryService;
import RMI.LibraryServiceImpl;

public class LibraryServer {
    public static void main(String[] args) {
        try {
            try {
                LocateRegistry.createRegistry(1099);
                System.out.println("RMI registry started on port 1099");
            } catch (Exception e) {
                System.out.println("RMI registry may already be running.");
            }

            LibraryService service = new LibraryServiceImpl();
            Registry registry = LocateRegistry.getRegistry();
            registry.rebind("LibraryService", service);

            System.out.println("LibraryService bound. Server is ready.");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
Library Client Implementation

```LibraryClient.java
package Client;

import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.List;

import DAO.Book;
import RMI.LibraryService;

public class LibraryClient {
    public static void main(String[] args) {
        try {
            Registry registry = LocateRegistry.getRegistry("localhost", 1099);
            LibraryService service = (LibraryService) registry.lookup("LibraryService");

            // Optional: add a book remotely
            service.addBook(new Book(4, "Design Patterns", "Gamma, Vlissides"));

            // Fetch by ID
            Book b = service.getBookById(4);
            System.out.println("getBookById() => " + b);

            // Fetch all
            List<Book> all = service.getAllBooks();
            System.out.println("All books:");
            for (Book bk : all) {
                System.out.println("  " + bk);
            }

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
<h3>Practical 6</h3>
Using MySQL create a Student database. Create table student_data(ID ,NAME , BRANCH ,PERCENTAGE ,EMAIL ) and retrieve the student_data information from Student database using Remote Object Communication concept.
Solution

```sql
Create Database
CREATE DATABASE Student;
USE Student;
Create Table
CREATE TABLE student_data(
  ID INT PRIMARY KEY,
  NAME VARCHAR(50),
  BRANCH VARCHAR(50),
  PERCENTAGE DOUBLE,
  EMAIL VARCHAR(50)
);

Insert Data
INSERT INTO student_data VALUES 
(1,'Anant','CSE',85.65,'anant@gmail.com'),
(2,'Rohit','IT',78.34,'rohit@gmail.com'),
(3,'Sneha','ECE',91.20,'sneha@gmail.com')ON DUPLICATE KEY UPDATE
NAME=VALUES(NAME),
BRANCH=VALUES(BRANCH),
PERCENTAGE=VALUES(PERCENTAGE),
EMAIL=VALUES(EMAIL);
```


```Student.java
package dscc_prac6;

import java.io.Serializable;

public class Student implements Serializable {
private static final long serialVersionUID = 1L;

private int id;
private String name;
private String branch;
private double percentage;
private String email;

public Student(){}

public Student(int id, String name, String branch, double percentage, String email){
this.id=id;
this.name=name;
this.branch=branch;
this.percentage=percentage;
this.email=email;
}

public int getId(){ return id; }
public String getName(){ return name; }
public String getBranch(){ return branch; }
public double getPercentage(){ return percentage; }
public String getEmail(){ return email; }

public void setId(int id){ this.id=id; }
public void setName(String name){ this.name=name; }
public void setBranch(String branch){ this.branch=branch; }
public void setPercentage(double percentage){ this.percentage=percentage; }
public void setEmail(String email){ this.email=email; }

@Override
public String toString(){
return id+" "+name+" "+branch+" "+percentage+" "+email;
}
}
```
Create a studentService RMIInterface

```StudentService.java
package dscc_prac6;

import java.rmi.*;
import java.util.List;
import dscc_prac6.Student;

public interface StudentService extends Remote {

boolean addStudent(Student s) throws RemoteException;
Student getStudentById(int id) throws RemoteException;
List<Student> getAllStudents() throws RemoteException;

}
```

Create Databse Services

```DBUtil.java
package dscc_prac6;

import java.sql.*;

public class DBUtil {
private static final String URL ="jdbc:mysql://localhost:3306/Student";
private static final String USER="root";
private static final String PASS="root";

static{
try{ Class.forName("com.mysql.cj.jdbc.Driver"); }
catch(Exception e){ e.printStackTrace(); }
}
public static Connection getConnection() throws SQLException{
return DriverManager.getConnection(URL,USER,PASS);
}
}
```
RMI Implementation

```StudentServiceImpl.java
package dscc_prac6;
import java.rmi.server.UnicastRemoteObject;
import java.rmi.RemoteException;
import java.sql.*;
import java.util.ArrayList;
import java.util.List;
import dscc_prac6.Student;
import dscc_prac6.DBUtil;

public class StudentServiceImpl extends UnicastRemoteObject implements StudentService {

public StudentServiceImpl() throws RemoteException { super(); }

@Override
public boolean addStudent(Student s) throws RemoteException {
String sql="INSERT INTO student_data VALUES(?,?,?,?,?) ON DUPLICATE KEY UPDATE NAME=?,BRANCH=?,PERCENTAGE=?,EMAIL=?";
try(Connection con=DBUtil.getConnection(); PreparedStatement ps=con.prepareStatement(sql)){
ps.setInt(1,s.getId());
ps.setString(2,s.getName());
ps.setString(3,s.getBranch());
ps.setDouble(4,s.getPercentage());
ps.setString(5,s.getEmail());

ps.setString(6,s.getName());
ps.setString(7,s.getBranch());
ps.setDouble(8,s.getPercentage());
ps.setString(9,s.getEmail());
ps.executeUpdate();
return true;
}catch(Exception e){ throw new RemoteException("error addStudent",e); }
}

@Override
public Student getStudentById(int id) throws RemoteException {
String sql="SELECT * FROM student_data WHERE ID=?";
try(Connection con=DBUtil.getConnection(); PreparedStatement ps=con.prepareStatement(sql)){
ps.setInt(1,id);
try(ResultSet rs=ps.executeQuery()){
if(rs.next()){
return new Student(rs.getInt(1),rs.getString(2),rs.getString(3),rs.getDouble(4),rs.getString(5));
}
}
return null;
}catch(Exception e){ throw new RemoteException("error getStudent",e); }
}

@Override
public List<Student> getAllStudents() throws RemoteException {
List<Student> list=new ArrayList<>();
try(Connection con=DBUtil.getConnection(); PreparedStatement ps=con.prepareStatement("SELECT * FROM student_data"); ResultSet rs=ps.executeQuery()){
while(rs.next()){
list.add(new Student(rs.getInt(1),rs.getString(2),rs.getString(3),rs.getDouble(4),rs.getString(5)));
}
}catch(Exception e){ throw new RemoteException("error allStudents",e); }
return list;
}
}
```

Student Server Implementation

```StudentServer.java
package dscc_prac6;

import java.rmi.registry.*;
import dscc_prac6.StudentService;
import dscc_prac6.StudentServiceImpl;

public class StudentServer {
public static void main(String[] args) {
try{
LocateRegistry.createRegistry(1099);
StudentService service=new StudentServiceImpl();
Registry reg=LocateRegistry.getRegistry();
reg.rebind("StudentService",service);
System.out.println("StudentService Server Ready");
}catch(Exception e){ e.printStackTrace(); }
}
}
```

Student Client Implementation

```StudentClient.java
package dscc_prac6;


import java.rmi.registry.*;
import java.util.List;
import dscc_prac6.Student;
import dscc_prac6.StudentService;

public class StudentClient {
public static void main(String[] args) {
try{
Registry reg=LocateRegistry.getRegistry("localhost",1099);
StudentService service=(StudentService)reg.lookup("StudentService");

service.addStudent(new Student(4,"Kunal","CSE",88.23,"kunal@gmail.com"));

Student s=service.getStudentById(4);
System.out.println("Student fetched: "+s);

List<Student> all=service.getAllStudents();
for(Student st:all){ System.out.println(st); }

}catch(Exception e){ e.printStackTrace(); }
}
}
```

<h3>Practical 7</h3>
Using MySQL create ElecrticBill database. Create table Bill(consumer_name, bill_due_date, bill_amount) and retrieve the Bill information from the ElecrticBill database using Remote Object Communication concept.
Create Database

```sql


CREATE DATABASE ElecrticBill;
USE ElecrticBill;
Create Table
CREATE TABLE Bill(
  consumer_name VARCHAR(50) PRIMARY KEY,
  bill_due_date DATE,
  bill_amount DOUBLE
);
Insert Data
INSERT INTO Bill VALUES
('Anant','2025-03-15',1200.50),
('Rohit','2025-03-16',2400.00),
('Sneha','2025-03-18',1800.75)ON DUPLICATE KEY UPDATE
bill_due_date=VALUES(bill_due_date),
bill_amount=VALUES(bill_amount);
```

```Bill.java
package dscc_prac7;

import java.io.Serializable;
import java.util.Date;

public class Bill implements Serializable {
private static final long serialVersionUID=1L;

private String consumerName;
private Date billDueDate;
private double billAmount;

public Bill(){}

public Bill(String cn, Date due, double amt){
this.consumerName=cn;
this.billDueDate=due;
this.billAmount=amt;
}

public String getConsumerName(){ return consumerName; }
public Date getBillDueDate(){ return billDueDate; }
public double getBillAmount(){ return billAmount; }

public void setConsumerName(String n){ consumerName=n; }
public void setBillDueDate(Date d){ billDueDate=d; }
public void setBillAmount(double a){ billAmount=a; }

@Override
public String toString(){
return consumerName+" "+billDueDate+" "+billAmount;
}
}
```
BillService interface

```BillService.java
package dscc_prac7;


import java.rmi.Remote;
import java.rmi.RemoteException;
import java.util.List;
import dscc_prac7.Bill;

public interface BillService extends Remote {
boolean addBill(Bill b) throws RemoteException;
Bill getBill(String consumerName) throws RemoteException;
List<Bill> getAllBills() throws RemoteException;
}
```

```DBUtil.java
package dscc_prac7;

import java.sql.*;

public class DBUtil {
private static final String URL="jdbc:mysql://localhost:3306/ElecrticBill";
private static final String USER="root";
private static final String PASS="root";

static{
try{ Class.forName("com.mysql.cj.jdbc.Driver"); }
catch(Exception e){ e.printStackTrace(); }
}

public static Connection getConnection() throws SQLException{
return DriverManager.getConnection(URL,USER,PASS);
}
}
```

```BillServiceImpl.java
package dscc_prac7;


import java.rmi.server.UnicastRemoteObject;
import java.rmi.RemoteException;
import java.sql.*;
import java.util.*;
import dscc_prac7.Bill;
import dscc_prac7.DBUtil;

public class BillServiceImpl extends UnicastRemoteObject implements BillService{
public BillServiceImpl() throws RemoteException { super(); }

@Override
public boolean addBill(Bill b) throws RemoteException {
String sql="INSERT INTO Bill VALUES(?,?,?) ON DUPLICATE KEY UPDATE bill_due_date=?, bill_amount=?";
try(Connection con=DBUtil.getConnection(); PreparedStatement ps=con.prepareStatement(sql)){
ps.setString(1,b.getConsumerName());
ps.setDate(2,new java.sql.Date(b.getBillDueDate().getTime()));
ps.setDouble(3,b.getBillAmount());
ps.setDate(4,new java.sql.Date(b.getBillDueDate().getTime()));
ps.setDouble(5,b.getBillAmount());
ps.executeUpdate();
return true;
}catch(Exception e){ throw new RemoteException("addBill error",e); }
}

@Override
public Bill getBill(String consumerName) throws RemoteException {
String sql="SELECT * FROM Bill WHERE consumer_name=?";
try(Connection con=DBUtil.getConnection(); PreparedStatement ps=con.prepareStatement(sql)){
ps.setString(1,consumerName);
try(ResultSet rs=ps.executeQuery()){
if(rs.next()){
return new Bill(rs.getString(1),rs.getDate(2),rs.getDouble(3));
}
}
}catch(Exception e){ throw new RemoteException("getBill error",e); }
return null;
}

@Override
public List<Bill> getAllBills() throws RemoteException {
List<Bill> list=new ArrayList<>();
try(Connection con=DBUtil.getConnection(); PreparedStatement ps=con.prepareStatement("SELECT * FROM Bill"); ResultSet rs=ps.executeQuery()){
while(rs.next()){
list.add(new Bill(rs.getString(1),rs.getDate(2),rs.getDouble(3)));
}
}catch(Exception e){ throw new RemoteException("getAllBills error",e); }
return list;
}
}
```

```BillServer.java
package dscc_prac7;


import java.rmi.registry.*;
import dscc_prac7.BillService;
import dscc_prac7.BillServiceImpl;

public class BillServer {
public static void main(String[] args) {
try{
LocateRegistry.createRegistry(1099);
Registry reg=LocateRegistry.getRegistry();
reg.rebind("BillService", new BillServiceImpl());
System.out.println("BillService Server Ready");
}catch(Exception e){ e.printStackTrace(); }
}
}
```

```BillClient.java
package dscc_prac7;

import java.rmi.registry.*;
import java.text.SimpleDateFormat;
import java.util.List;
import dscc_prac7.Bill;
import dscc_prac7.BillService;

public class BillClient {
public static void main(String[] args) {
try{
Registry reg=LocateRegistry.getRegistry("localhost",1099);
BillService service=(BillService)reg.lookup("BillService");

SimpleDateFormat sdf=new SimpleDateFormat("yyyy-MM-dd");
service.addBill(new Bill("Mohan",sdf.parse("2025-03-25"),3000.00));

Bill b=service.getBill("Mohan");
System.out.println("Fetched : "+b);

List<Bill> all=service.getAllBills();
System.out.println("All Bills:");
for(Bill bb:all){ System.out.println(bb); }

}catch(Exception e){ e.printStackTrace(); }
}
}
```

<h3>Practical 8</h3>
Implementation of mutual exclusion using Token ring algorithm.<br>
Solution:

```TokenRingEclipse.java
package pract9;

import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.Random;
import java.util.Scanner;

public class TokenRingEclipse {
    // Simple serializable-like Token (no actual serialization needed here)
    static class Token {
        private int passCount;

        Token(int init) {
            this.passCount = init;
        }

        int getPassCount() {
            return passCount;
        }

        void increment() {
            passCount++;
        }

        @Override
        public String toString() {
            return "Token(pass=" + passCount + ")";
        }
    }

    // Node thread
    static class Node implements Runnable {
        private final int id;
        private final BlockingQueue<Token> myQueue;
        private final BlockingQueue<Token> nextQueue;
        private final AtomicInteger globalPassCounter;
        private final int maxPasses;
        private final Random rnd = new Random();
        private final AtomicBoolean shutdownRequested;

        Node(int id, BlockingQueue<Token> myQueue, BlockingQueue<Token> nextQueue,
             AtomicInteger globalPassCounter, int maxPasses, AtomicBoolean shutdownRequested) {
            this.id = id;
            this.myQueue = myQueue;
            this.nextQueue = nextQueue;
            this.globalPassCounter = globalPassCounter;
            this.maxPasses = maxPasses;
            this.shutdownRequested = shutdownRequested;
        }

        @Override
        public void run() {
            try {
                while (!Thread.currentThread().isInterrupted() && !shutdownRequested.get()) {
                    // Wait for token
                    Token token = myQueue.take(); // blocks here until token arrives
                    token.increment();
                    int pass = token.getPassCount();
                    globalPassCounter.set(pass);
                    System.out.printf("[Pass %3d] Node-%d: received %s%n", pass, id, token);

                    // Decide to enter critical section (40% chance)
                    boolean enterCS = rnd.nextInt(100) < 40;
                    if (enterCS) {
                        enterCriticalSection(pass);
                        // simulate some work inside CS
                        try {
                            Thread.sleep(80 + rnd.nextInt(200));
                        } catch (InterruptedException e) {
                            Thread.currentThread().interrupt();
                        }
                        exitCriticalSection(pass);
                    } else {
                        System.out.printf("[Pass %3d] Node-%d: skipping CS.%n", pass, id);
                    }

                    // Check for termination condition
                    if (pass >= maxPasses) {
                        System.out.printf("[Pass %3d] Node-%d: reached max passes (%d). Passing once and requesting shutdown.%n",
                                pass, id, maxPasses);
                        // pass token so next node won't block
                        nextQueue.put(token);
                        // initiate graceful shutdown (single flag)
                        shutdownRequested.set(true);
                        break;
                    }

                    // Forward token to next node
                    nextQueue.put(token);
                }
            } catch (InterruptedException ie) {
                Thread.currentThread().interrupt();
                System.out.printf("Node-%d: interrupted and exiting.%n", id);
            } catch (Exception ex) {
                System.err.printf("Node-%d: unexpected error: %s%n", id, ex.getMessage());
                ex.printStackTrace();
            } finally {
                // Optionally log exit
                System.out.printf("Node-%d: thread terminating.%n", id);
            }
        }

        private void enterCriticalSection(int pass) {
            System.out.printf("[Pass %3d] Node-%d >>> ENTERING CRITICAL SECTION <<<%n", pass, id);
        }

        private void exitCriticalSection(int pass) {
            System.out.printf("[Pass %3d] Node-%d <<< EXITING CRITICAL SECTION >>>%n", pass, id);
        }
    }

    // Main: create queues, nodes and start simulation
    public static void main(String[] args) throws Exception {
    	
        Scanner sc = new Scanner(System.in);
        System.out.println("Token Ring Mutual Exclusion (Single-JVM Eclipse-friendly)");

        System.out.print("Enter number of processes (N) [default 5]: ");
        String nStr = sc.nextLine().trim();
        int N = nStr.isEmpty() ? 5 : Integer.parseInt(nStr);

        System.out.print("Enter maximum token passes before termination [default 30]: ");
        String mStr = sc.nextLine().trim();
        int maxPasses = mStr.isEmpty() ? 30 : Integer.parseInt(mStr);

        System.out.printf("Starting simulation with %d processes, maxPasses=%d%n", N, maxPasses);

        @SuppressWarnings("unchecked")
        BlockingQueue<Token>[] queues = new LinkedBlockingQueue[N];
        for (int i = 0; i < N; i++) {
            queues[i] = new LinkedBlockingQueue<>(1); // capacity 1 ensures only one token
        }

        AtomicInteger globalPassCounter = new AtomicInteger(0);
        AtomicBoolean shutdownRequested = new AtomicBoolean(false);
        ExecutorService exec = Executors.newFixedThreadPool(N);

        // Create and start nodes
        for (int i = 0; i < N; i++) {
            BlockingQueue<Token> myQ = queues[i];
            BlockingQueue<Token> nextQ = queues[(i + 1) % N];

            Node node = new Node(i + 1, myQ, nextQ, globalPassCounter, maxPasses, shutdownRequested);
            exec.submit(node);
        }

        // Inject initial token into node 1
        Token initial = new Token(0);
        queues[0].put(initial);
        System.out.println("Initial token injected into Node-1.");

        // Monitor thread to observe shutdownRequested
        while (!shutdownRequested.get()) {
            try {
                Thread.sleep(200);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                break;
            }
        }

        // Graceful shutdown
        System.out.println("Shutdown requested — waiting for threads to finish...");
        exec.shutdown();
        if (!exec.awaitTermination(3, TimeUnit.SECONDS)) {
            System.out.println("Forcing shutdown of executor...");
            exec.shutdownNow();
        }

        System.out.println("Simulation finished. Total token passes = " + globalPassCounter.get());
        sc.close();
    }
}
```

<h3>Practical 9</h3>
Implementation of Election Algorithm using Ring Algorithm.

```RingElectionEclipse.java
package pract9;
import java.util.concurrent.*;
import java.util.*;
import java.util.stream.Collectors;

public class RingElectionEclipse {
	
    // Message types used in the protocol
    enum MsgType { ELECTION, COORDINATOR }

    static class Message {
        final MsgType type;
        final int id; // carries candidate id or coordinator id

        Message(MsgType type, int id) {
            this.type = type;
            this.id = id;
        }

        @Override
        public String toString() {
            return type + "(" + id + ")";
        }
    }

    // Each process is a Runnable with its own input queue
    static class ProcessNode implements Runnable {
        final int id;
        final BlockingQueue<Message> inbox;
        List<ProcessNode> ring; // reference to ring to find next alive
        volatile Integer coordinator = null;
        volatile boolean alive;
        volatile boolean electionInProgress = false;

        ProcessNode(int id, boolean alive, List<ProcessNode> ring) {
            this.id = id;
            this.inbox = new LinkedBlockingQueue<>();
            this.alive = alive;
            this.ring = ring;
        }

        // helper: find next alive node index clockwise
        private ProcessNode findNextAlive() {
            int n = ring.size();
            int idx = (id % n); // since ids are 1..N, map to 0..n-1 by id % n
            // start from next process
            for (int step = 1; step < n; step++) {
                int candidateIndex = (idx + step) % n;
                ProcessNode p = ring.get(candidateIndex);
                if (p.alive) return p;
            }
            return null; // no other alive node
        }

        // send message to next alive node
        private void sendToNext(Message m) {
            ProcessNode next = findNextAlive();
            if (next == null) {
                System.out.printf("P%d: No other alive nodes to send %s%n", id, m);
                return;
            }
            System.out.printf("P%d -> P%d : %s%n", id, next.id, m);
            try {
                next.inbox.put(m);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }

        // initiate election from this process
        void initiateElection() {
            if (!alive) {
                System.out.printf("P%d is down and cannot initiate election.%n", id);
                return;
            }
            System.out.printf("P%d: Initiating election with ELECTION(%d)%n", id, id);
            electionInProgress = true;
            sendToNext(new Message(MsgType.ELECTION, id));
        }

        @Override
        public void run() {
            try {
                while (true) {
                    Message m = inbox.take(); // blocks until message arrives
                    if (!alive) {
                        // If we are down we ignore incoming messages (simulate crash)
                        System.out.printf("P%d (DOWN): ignoring message %s%n", id, m);
                        continue;
                    }

                    switch (m.type) {
                        case ELECTION:
                            handleElectionMessage(m.id);
                            break;
                        case COORDINATOR:
                            handleCoordinatorMessage(m.id);
                            break;
                    }
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                System.out.printf("P%d: terminating thread.%n", id);
            }
        }

        private void handleElectionMessage(int candidateId) {
            System.out.printf("P%d: received ELECTION(%d)%n", id, candidateId);
            if (candidateId == this.id) {
                // message returned to originator -> I am coordinator
                System.out.printf("P%d: my id returned -> I am COORDINATOR%n", id);
                this.coordinator = id;
                // announce coordinator around the ring
                sendToNext(new Message(MsgType.COORDINATOR, id));
            } else if (candidateId > this.id) {
                // forward candidate unchanged
                System.out.printf("P%d: forwarding ELECTION(%d)%n", id, candidateId);
                sendToNext(new Message(MsgType.ELECTION, candidateId));
            } else {
                // candidateId < this.id
                System.out.printf("P%d: replacing candidate %d with my id %d and forwarding%n",
                        id, candidateId, id);
                sendToNext(new Message(MsgType.ELECTION, this.id));
            }
        }

        private void handleCoordinatorMessage(int coordId) {
            System.out.printf("P%d: received COORDINATOR(%d) -> setting coordinator%n", id, coordId);
            this.coordinator = coordId;
            // if coordinator message hasn't completed a full circle, forward
            if (coordId != this.id) {
                sendToNext(new Message(MsgType.COORDINATOR, coordId));
            } else {
                // coordinator message returned to coordinator: election finished
                System.out.printf("P%d: coordinator announcement completed around ring.%n", id);
            }
        }
    }

    // Utility to build ring with processes numbered 1..N in list index order
    private static List<ProcessNode> buildRing(int N, Set<Integer> aliveSet) {
        List<ProcessNode> ring = new ArrayList<>(Collections.nCopies(N, null));
        // Create placeholder nodes first so references are consistent
        for (int i = 1; i <= N; i++) {
            ring.set(i - 1, new ProcessNode(i, aliveSet.contains(i), null));
        }
        // set ring reference for each node
        for (int i = 0; i < N; i++) {
            ring.get(i).ring = ring;
        }
        return ring;
    }

    public static void main(String[] args) throws Exception {
    	
        Scanner sc = new Scanner(System.in);
        System.out.println("Ring Election Algorithm Simulation (Chang–Roberts) — Single JVM");

        System.out.print("Enter number of processes N [default 6]: ");
        String nLine = sc.nextLine().trim();
        int N = nLine.isEmpty() ? 6 : Integer.parseInt(nLine);

        System.out.print("Enter alive process IDs (comma-separated) [default all alive]: ");
        String aliveLine = sc.nextLine().trim();
        Set<Integer> aliveSet;
        if (aliveLine.isEmpty()) {
            aliveSet = new HashSet<>();
            for (int i = 1; i <= N; i++) aliveSet.add(i);
        } else {
            aliveSet = Arrays.stream(aliveLine.split(","))
                    .map(String::trim)
                    .filter(s -> !s.isEmpty())
                    .map(Integer::parseInt)
                    .collect(Collectors.toSet());
        }

        System.out.print("Enter initiator process id (must be alive) [default 1]: ");
        String initLine = sc.nextLine().trim();
        int initiator = initLine.isEmpty() ? 1 : Integer.parseInt(initLine);
        if (!aliveSet.contains(initiator)) {
            System.out.printf("Initiator %d is not alive. Changing initiator to smallest alive: %d%n",
                    initiator, Collections.min(aliveSet));
            initiator = Collections.min(aliveSet);
        }

        // build ring
        List<ProcessNode> ring = new ArrayList<>();
        for (int i = 1; i <= N; i++) {
            boolean isAlive = aliveSet.contains(i);
            ring.add(new ProcessNode(i, isAlive, null));
        }

        // now assign ring reference
        for (ProcessNode p : ring) p.ring = ring;

        // start threads for all nodes (alive or down; down nodes just ignore)
        ExecutorService exec = Executors.newFixedThreadPool(N);
        for (ProcessNode p : ring) {
            exec.submit(p);
            System.out.printf("P%d: %s%n", p.id, p.alive ? "ALIVE" : "DOWN");
        }

        // short sleep to let threads start
        Thread.sleep(500);

        // start election from initiator
        System.out.printf("%n--- Initiator P%d starting election --- %n%n", initiator);
        ProcessNode starter = ring.get(initiator - 1);
        starter.initiateElection();

        // Wait for election to conclude: poll until all alive nodes have coordinator set
        int waitSecs = 20;
        long deadline = System.currentTimeMillis() + waitSecs * 1000L;
        while (System.currentTimeMillis() < deadline) {
            boolean allSet = true;
            Integer coord = null;
            for (ProcessNode p : ring) {
                if (!p.alive) continue;
                if (p.coordinator == null) {
                    allSet = false;
                    break;
                }
                if (coord == null) coord = p.coordinator;
                else if (!coord.equals(p.coordinator)) {
                    allSet = false;
                    break;
                }
            }
            if (allSet && coord != null) {
                System.out.printf("%nElection completed. Coordinator is P%d%n", coord);
                break;
            }
            Thread.sleep(300);
        }

        System.out.println("\nShutting down simulation...");
        exec.shutdownNow();
        sc.close();
    }
}
```
 
