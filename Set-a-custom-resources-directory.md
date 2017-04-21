To locate your resources, the API looks them up by default under the **/resources** directory, that **should** be located under the home directory. But as you may change it, you will have 2 options so as not to break the resources' lookup process:

1. Create a **/resources** directory under your new, custom home directory
2. Use the `@ResourceRepository` annotation to explicitly specify a custom resources directory

`@ResourceRepository` takes one `String` argument that specifies the path to the new resources directory.

# Usage Example

~~~~
import com.developerxy.resume.util.ResourceRepository;

@ResourceRepository("/custom/resources")
public class MyResume extends CV {
    public static void main(String[] args) {
        new MyResume().build();
    }
}
~~~~