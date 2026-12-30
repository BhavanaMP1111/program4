
import java.util.Scanner;

public class CRC1 {

    static int[] divide(String m, String g) {
        int[] d = new int[m.length()];

        for (int i = 0; i < m.length(); i++) {
            d[i] = m.charAt(i) - '0';
        }

        for (int i = 0; i <= m.length() - g.length(); i++) {
            if (d[i] == 1) {
                for (int j = 0; j < g.length(); j++) {
                    d[i + j] ^= g.charAt(j) - '0';
                }
            }
        }

        return d;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // Sender Side
        System.out.print("Enter message bits: ");
        String msg = sc.nextLine();

        System.out.print("Enter generator: ");
        String gen = sc.nextLine();

        String padded = msg + "0".repeat(gen.length() - 1);

        int[] d = divide(padded, gen);

        String code = msg;

        for (int i = msg.length(); i < padded.length(); i++) {
            code += d[i];
        }

        System.out.println("The checksum code is: " + code);

        // Receiver Side
        System.out.print("Enter checksum code: ");
        msg = sc.nextLine();

        System.out.print("Enter generator: ");
        gen = sc.nextLine();

        int[] r = divide(msg, gen);

        boolean valid = true;

        for (int bit : r) {
            if (bit == 1) {
                valid = false;
                break;
            }
        }

        if (valid) {
            System.out.println("Data stream is valid");
        } else {
            System.out.println("Data stream is invalid. CRC error occurred.");
        }

        sc.close();
    }
}
