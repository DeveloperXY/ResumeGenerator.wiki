By default, the resume is generated under to the **/generated** home directory, & named **index.html**.

You can alter this default behavior & specify a custom home directory & a custom file name for the generated HTML file by using the `@OutputLocation` annotation:

~~~~
import com.developerxy.resume.util.OutputLocation;

@OutputLocation(directory = "home", fileName = "resume.html")
public class MyResume extends CV {
    public static void main(String[] args) {
        new MyResume().build();
    }
}

~~~~

This will result in generating the resume to the following path: **/home/resume.html**