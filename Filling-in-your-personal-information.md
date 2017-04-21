Every resume has a "personal info" section. After all, someone has to take possession of it, no ? xd
To fill in personal information, use the @PersonalInfo annotation that accepts 6 arguments:

* **_ownerName_**: the full name of the resume's owner.
* _**avatar**_: the path where to locate the profile image of the owner.
* _**ownerDescription**_: a small description about the owner's job.
* _**email**_: the owner's email
* **_website_**: the owner's personal website
* **_phoneNumber_**: the owner's phone number

# Usage example:

~~~~
import com.developerxy.resume.CV;
import com.developerxy.resume.section.personal.PersonalInfo;

@PersonalInfo(
        ownerName = "Mohammed Aouf ZOUAG",
        avatar = "images/avatar.jpg", // Must be placed within /generated/resources
        ownerDescription = "Développeur Java/Android",
        email = "mohammedaoufzouag@outlook.com",
        website = "www.developerxy.io",
        phoneNumber = "+212694363053"
)
public class MyResume extends CV {
    public static void main(String[] args) {
        new MyResume().build();
    }
}
~~~~

A few keynotes:
- The resume by default will be generated & put in the **/generated** directory. 
- The API looks by default under the **/generated/resources** directory for any resources to be used. So in order to use a profile image on the resume, it should be placed within the above mentionned directory; we will see afterwards how you can change this default behavior.
- The genrated resume file has a default name of **index.html**

![Output](images/personalInfo.PNG)


***

**P.S**: if you don't annotate your class with `@PersonalInfo`, an `IllegalArgumentException` will be thrown.