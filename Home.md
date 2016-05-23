
import java.io.FileReader;
/* Gul Rani*/
public class fileHandling {
    public static void main(String[] args)
    {
        String fName = "C:\\Users\\Gul Rani\\Desktop\\Java";
        String s = null;
        try{
            FileReader f = new  FileReader(fName);
            BufferReader b = new BufferReader(f);
            while (( s = b.readLine() )! = null)
            {
            System.out.println(s);
            }
        } 
        catch (Exception e)
        {
            
        }
    }
}

    class BufferReader {

        public BufferReader(FileReader f) {
        }

    String readLine() {
        throw new UnsupportedOperationException("Not supported yet."); //To change body of generated methods, choose Tools | Templates.
    }
    }
