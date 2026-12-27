package sa.sarah;

import java.io.*;
import java.net.Socket;
import java.util.*;

public class sclient implements Runnable {
    private final Scanner keyboard = new Scanner(System.in);

    // Repeat only the question whose answer failed.
    String ask(String label, String pattern) {
        while (true) {
            System.out.print(label + " > ");
            String answer = keyboard.nextLine().trim().toUpperCase(Locale.ROOT);
            if (answer.matches(pattern)) return answer;
            System.out.println("Incorrect format. Try again.");
        }
    }

    public void run() {
        System.out.println("===== SARAH TRAFFIC SYSTEM =====");
        String licence = ask("Driving licence (S204)", "S[0-9]{3}");
        String code = ask("Traffic offence (T24)", "T[0-9]{2}");

        try (Socket link = new Socket("127.0.0.1", 7098);
             DataOutputStream out = new DataOutputStream(link.getOutputStream());
             DataInputStream in = new DataInputStream(link.getInputStream())) {
            link.setSoTimeout(20000);
            // The worker reads the licence before the offence.
            out.writeUTF(licence);
            out.writeUTF(code);
            out.flush();
            System.out.println("\n===== ENQUIRY RESULT =====");
            System.out.println(in.readUTF());
        } catch (IOException e) {
            System.out.println("Cannot complete enquiry. Check server on port 7098.");
        }
    }

    public static void main(String[] args) {
        new Thread(new sclient()).start();
    }
}
