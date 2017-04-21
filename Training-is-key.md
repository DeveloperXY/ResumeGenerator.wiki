The training section is managed by the `@Trainings` annotation, which accepts an optional `String` argument named **label** that represents the section's label to be displayed, & an array of `@Training`; each annotation for each training. 

The `@Training` annotation takes 2 values:
1. **when**: when was this training acquired.
2. **description**: a small description of the training.

# Usage example:

~~~~

import com.developerxy.resume.CV;
import com.developerxy.resume.section.exp.Experience;
import com.developerxy.resume.section.exp.Experiences;
import com.developerxy.resume.section.personal.PersonalInfo;
import com.developerxy.resume.section.training.Training;
import com.developerxy.resume.section.training.Trainings;

@PersonalInfo(
        ...
)
@Experiences({
        ...
})
@Trainings({
        @Training(when = "2016-2018", description = "Master spécialisé Qualité du Logiciel à la Faculté des Sciences Dhar el Mahraz"),
        @Training(when = "2015-2016", description = "Licence professionnelle, filière Systèmes d'Information & Génie Logiciel mention Bien, à la Faculté des Sciences Dhar el Mahraz"),
        @Training(when = "2013-2015", description = "DUT informatique, option Administration des Bases de Données mention AB, à l'Ecole Supérieure de Technologie de Fès."),
        @Training(when = "2013", description = "Baccalauréat Sciences Mathématiques B, mention Assez Bien.")
})
public class MyResume extends CV {
    public static void main(String[] args) {
        new MyResume().build();
    }
}

~~~~

Generated resume:

![Output](images/trainings.PNG)