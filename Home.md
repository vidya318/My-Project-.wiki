Client:
import java.io.*;
import java.net.*;

public class RCEclient
{
    public static void main(String a[])throws UnknownHostException,IOException
    {
        Socket c = new Socket("localhost",1000);
        System.out.println("Enter cmd:");
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        String s = br.readLine();
        PrintStream ps = new PrintStream(c.getOutputStream());
        ps.println(s);
    }
}

SERVER :
import java.io.*;
import java.net.*;
import java.lang.*;
class RCEserver
{
    public static void main(String a[])throws IOException, UnknownHostException, InterruptedException
    {
        ServerSocket ss = new ServerSocket(1000);
        Socket cs = ss.accept();
        Runtime r = Runtime.getRuntime();
        Process p = null;
        BufferedReader br = new BufferedReader(new InputStreamReader(cs.getInputStream()));
        String s = br.readLine();
        System.out.println(s);
        p = r.exec(s);
    }
}    