# Read file with BufferedReader

public void readFileWithBufferedReader(String fileName) 
{
    BufferedReader br = null;
    try {
        String sCurrentLine;
        br = new BufferedReader ( new FileReader( fileName ) );
        while ((sCurrentLine = br.readLine()) != null) 
        {
            System.out.println(sCurrentLine);
        }
    } catch (IOException e) {
        e.printStackTrace();
    } finally {
        try {
            //Do not forget to close the stream
            if (br != null)
                br.close();
        } catch (IOException ex) {
            ex.printStackTrace();
        }
    }
}


# Read file with try-with-resources

public void readFileWithTryWithResources(String fileName) 
{
    try (BufferedReader br = new BufferedReader(new FileReader("C:\\testing.txt")))
    {
        String sCurrentLine;
        while ((sCurrentLine = br.readLine()) != null) 
        {
            System.out.println(sCurrentLine);
        }
    } 
    //Stream is closed automatically
    catch (IOException e) 
    {
        e.printStackTrace();
    }   
}
