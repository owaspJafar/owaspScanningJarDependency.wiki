buildscript {
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath 'org.owasp:dependency-check-gradle:3.1.2'
    }
}


plugins {
    id 'java'
    id 'org.owasp.dependencycheck' version '6.2.2'
}
apply plugin: 'org.owasp.dependencycheck'



repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}
dependencyCheck {
    formats = ['HTML', 'XML','json']
    outputDirectory = file('build/jafar-report')


}
 
![wer](https://github.com/user-attachments/assets/81edc1f7-ad76-41f9-a9e8-82891ed28f62)

