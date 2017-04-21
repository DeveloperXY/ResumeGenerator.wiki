The projects' section is managed by the `@Projects` annotation, which accepts an optional `String` argument named **label** that represents the section's label to be displayed, & an array of `@Project`.

The `@Project` annotation takes 2 values:
1. **name**: the label of the project.
2. **description**: a description of the project.

# Usage example:

~~~~

import com.developerxy.resume.CV;
import com.developerxy.resume.section.exp.Experience;
import com.developerxy.resume.section.exp.Experiences;
import com.developerxy.resume.section.personal.PersonalInfo;
import com.developerxy.resume.section.proj.Project;
import com.developerxy.resume.section.proj.Projects;
import com.developerxy.resume.section.training.Training;
import com.developerxy.resume.section.training.Trainings;

@PersonalInfo(
        ...
)
@Experiences({
        ...
})
@Trainings({
        ...
})
@Projects(label = "My projects", value = {
        @Project(name = "Topik", description = "une application Android de messagerie instantanée réalisée avec Node.js, socket.io, OkHttp3, Picasso & MySQL."),
        @Project(name = "World Weather", description = "une application Android de météo géo-localisée avec l'API Google Maps V2 & Forecast.io"),
        @Project(name = "Spicasso", description = "une application Android de visualisation, téléchargement & upload des photos avec PHP, Retrofit2 & Picasso."),
        @Project(name = "Contacts", description = "une application de gestion des contacts avec SQLite qui suivie les recommandations du Material Design."),
        @Project(name = "Naval Battles", description = "un jeu 2D réalisé avec le langage C & les libraries SDL & FMOD."),
        @Project(name = "Tic-Swing-Toe", description = "un jeu de morpions avec intelligence artificielle, en Java Swing."),
        @Project(name = "TTT", description = "un jeu de morpions multijoueur en temps réel pour Android avec Socket.io"),
        @Project(name = "KivyWeatherApp", description = "une application météo cross-platforme réalisée avec Python2.x & le bibliothèque Kivy.")
})
public class MyResume extends CV {
    public static void main(String[] args) {
        new MyResume().build();
    }
}

~~~~