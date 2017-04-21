To create the **Experiences** section, use the `@Experiences` annotation, which in turn accepts an optional `String` argument named **label** that represents the section's label to be displayed, & an array of `@Experience` annotations. 

The `@Experience` annotations takes 3 values:

1. **title**: the label for the experience.
2. **when**: the period of time when this experience was acquired.
3. **description**: a paragraph describing the experience.

# Usage example: 

~~~~

import com.developerxy.resume.CV;
import com.developerxy.resume.section.exp.Experience;
import com.developerxy.resume.section.exp.Experiences;
import com.developerxy.resume.section.personal.PersonalInfo;

@PersonalInfo(
        ...
)
@Experiences({
        @Experience(title = "Stage de fin d'études (LP) à OctaGen", when = "Avril - Juin 2016",
                description = "La création & la mise en place d'une plateforme pour la gestion & la commercialisation des articles.\nTechnologies utilisées: Android, Java, Gradle, PHP, MySQL"),
        @Experience(title = "Stage de fin d'études (DUT) à la FMPF", when = "Avril - Juin 2015",
                description = "La réalisation d'une application de gestion des préinscriptions.\nTechnologies utilisées: JavaEE, Struts2, jQuery, Java, Swing, MySQL"),
        @Experience(title = "Stage d'initiation", when = "Août 2014",
                description = "Le développement d'une application de gestion d'un stock virtuel.\nTechnologies utilisées: C++, Qt, QtCreator, MySQL")
})
public class MyResume extends CV {
    public static void main(String[] args) {
        new MyResume().build();
    }
}

~~~~

Generated resume:

![Output](images/experiences.PNG)