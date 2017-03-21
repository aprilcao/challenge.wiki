apply plugin: 'java'

sourceCompatibility = 1.8
targetCompatibility = 1.8

def nexusMavenCentralUrl = "https://dsnexus.uk.hibm.hsbc:8081/nexus/service/local/repositories/mavencentral/content/"
def nexusBdslReposUrl = "https://dsnexus.uk.hibm.hsbc:8081/nexus/service/local/repositories/bds-lrepos/content/"
def nexusCredentials = {
    username nexusUser
    password nexusPass
}

repositories {

    maven {
        name 'Nexus Good Stuff jars'
        url "http://gbl06216.systems.uk.hsbc:8082/nexus/content/repositories/jars"
    }
    maven {
        name 'Nexus Good Stuff'
        url "http://gbl06216.systems.uk.hsbc:8082/nexus/content/repositories/goodstuff-stp"
    }
    maven {
        name = 'Bds-lrepos repository in HSBC Nexus'
        url = nexusBdslReposUrl
        credentials nexusCredentials
    }
    maven {
        name = 'Maven central repository in HSBC Nexus'
        url = nexusMavenCentralUrl
        credentials nexusCredentials
    }

}

dependencies {
    compile group: 'junit', name: 'junit', version: '4.12'
    compile group: 'com.h2database', name: 'h2', version: '1.4.192'
    compile group: 'org.springframework', name: 'spring-core', version: '4.2.5.RELEASE'
    compile group: 'org.springframework', name: 'spring-context', version: '4.2.5.RELEASE'


}