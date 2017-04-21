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

This will result in generating the resume to the **/home/resume.html** path. 
In this case, you should also consider using the `@ResourceRepository` annotation to specify the directory where to locate your resources, or create a **resources** directory under **/home** to be used by default.