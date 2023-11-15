Welcome to the computernetwork_hw1 wiki!
Sure, these Java programs create a basic client-server communication for simple arithmetic calculations.

The CalcServerEx program creates a server that listens for incoming connections on port 9999. Once a client connects, it reads arithmetic expressions (such as "24 + 42") and performs the calculation, then sends back the result to the client. It uses a basic protocol where the client sends an arithmetic expression, and the server evaluates and returns the result.

The CalcClientEx program reads server information from a file, connects to the server using the provided address and port, and allows users to input arithmetic expressions. It sends these expressions to the server and displays the calculated result received from the server.

Both programs use sockets for communication, with the server capable of handling multiple clients concurrently using threads.

In summary, the server listens for clients, performs basic arithmetic calculations, and returns the results to the connected clients, while the client connects to the server, sends arithmetic expressions, and displays the results received from the server.

import java.io.*;

import java.net.*;

import java.util.*;

public class CalcClientEx {
    public static void main(String[] args) {
        try {
            FileInputStream inner = new FileInputStream("server_info.dat");

            //파일 데이터를 저장할 배열 생성 (0으로 자동 초기화 됨)
            String OutputString = "";
            byte arr[] = new byte[16];
            while (true) {				
                int num = inner.read(arr);
                if (num < 0)					
                    break;				
                for (int cnt = 0; cnt < num; cnt++){
                    int value = arr[cnt] & 0xff; // 바이트를 int로 변환
                    char charact = (char) value;
                    OutputString += Character.toString(charact);
                }									
                
            }
            
            String[] array = OutputString.split(" ");
            array[0]=array[0].substring(1);

        BufferedReader in = null;
        BufferedWriter out = null;
        Socket socket = null;
        Scanner scanner = new Scanner(System.in);
        try {
            socket = new Socket(array[0], Integer.parseInt(array[2]));
            in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
            out = new BufferedWriter(new OutputStreamWriter(socket.getOutputStream()));
            while (true) {
                System.out.print("계산식(빈칸으로 띄어 입력,예:24 + 42)>>"); // 프롬프트
                String outputMessage = scanner.nextLine(); // 키보드에서 수식 읽기
                if (outputMessage.equalsIgnoreCase("bye")) {
                    out.write(outputMessage + "\n"); // "bye" 문자열 전송
                    out.flush();
                    break; // 사용자가 "bye"를 입력한 경우 서버로 전송 후 연결 종료
                }
                out.write(outputMessage + "\n"); // 키보드에서 읽은 수식 문자열 전송
                out.flush();
                String inputMessage = in.readLine(); // 서버로부터 계산 결과 수신
                System.out.println("계산 결과: " + inputMessage);
            }
        } catch (IOException e) {
            System.out.println(e.getMessage());
        } finally {
            try {
                scanner.close();
                if (socket != null)
                    socket.close(); // 클라이언트 소켓 닫기
            } catch (IOException e) {
                System.out.println("서버와 채팅 중 오류가 발생했습니다.");
            }
        }
            // 파일 입력 스트림 닫기
            // 파일 스트림 버퍼 해제, 프로세스와 OS 연결 해제
        inner.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

This is a client that requires a calculation

import java.io.*;
import java.net.*;
import java.util.*;

import java.io.*;
import java.net.*;
import java.util.*;

public class CalcServerEx {

    static class ClientHandler extends Thread {
        private Socket socket;

        public ClientHandler(Socket socket) {
            this.socket = socket;
        }

        public void run() {
            try (
                BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
                BufferedWriter out = new BufferedWriter(new OutputStreamWriter(socket.getOutputStream()));
            ) {
                while (true) {
                    String inputMessage = in.readLine();
                    if (inputMessage.equalsIgnoreCase("bye")) {
                        System.out.println("클라이언트에서 연결을 종료하였음");
                        break;
                    }
                    System.out.println(inputMessage);

                    String res = calc(inputMessage);
                    out.write(res + "\n");
                    out.flush();
                }
            } catch (IOException e) {
                System.out.println("클라이언트와 통신 중 오류가 발생했습니다.");
            } finally {
                try {
                    if (socket != null)
                        socket.close();
                } catch (IOException e) {
                    System.out.println("클라이언트 소켓 닫는 중 오류가 발생했습니다.");
                }
            }
        }
    }

    public static String calc(String exp) {
        StringTokenizer st = new StringTokenizer(exp, " ");
        if (st.countTokens() != 3)
            return "error : too many arguments";
        String res = "";
        int op1 = Integer.parseInt(st.nextToken());
        String opcode = st.nextToken();
        int op2 = Integer.parseInt(st.nextToken());
        switch (opcode) {
            case "+":
                res = Integer.toString(op1 + op2);
                break;
            case "-":
                res = Integer.toString(op1 - op2);
                break;
            case "*":
                res = Integer.toString(op1 * op2);
                break;
            case "/":
                if (op2 == 0){
                    res = "error : divided by zero";
                    break;
                }
                res = Integer.toString(op1 / op2);
                break;
            default:
                res = "error : wrong operator";
        }
        return res;
    }

    public static void main(String[] args) {
        ServerSocket listener = null;

        try {
            listener = new ServerSocket(9999);
            System.out.println("연결을 기다리고 있습니다.....");

            while (true) {
                Socket socket = listener.accept();
                System.out.println("연결되었습니다.");

                ClientHandler clientThread = new ClientHandler(socket);
                clientThread.start();
            }
        } catch (IOException e) {
            System.out.println("서버 실행 중 오류가 발생했습니다.");
        } finally {
            try {
                if (listener != null)
                    listener.close();
            } catch (IOException e) {
                System.out.println("서버 소켓 닫는 중 오류가 발생했습니다.");
            }
        }
    }
}


Server code that calculates based on the client's request

Message format
Protocols send and receive text messages between clients and servers.
Client → Server
Send a calculation request message from the client to the server. The request message consists of three tokens separated by spaces.
First Token: First operand to compute (integer)
Second token: operator (+, -, *, /)
Third token: the second operand to be calculated (integer)
Server → Client
Send a response message from the server to the client with the calculation results. The response message consists of a string containing the calculation results.
How it works
The client sends an operation request message to the server.
The server performs calculations by analyzing messages received.
Send a response message to the client with the calculation results.
Error handling
When a client sends a request in the wrong format, the server sends an error message such as "error: wrong format".
If an incorrect operation is requested, such as dividing by zero, the server handles the error and sends an error message such as "error: division by zero".