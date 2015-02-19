# Spacelift Gradle Plugin new DSL proposal

## Roadmap

* [x] Improved inheritance - **added in 1.0.0-alpha-6**
* [ ] Dependency context
* [ ] Reporting
* [ ] Support for tools other than CommandTool
* [ ] Improved installations
* [ ] Improved lifecycle
* [ ] External extensions management

## Improved inheritance

Profiles, installations and tests can now inherit not just from other profiles, installations and tests, but also from classes.

```
class DownloadUnzipMavenInstallation extends Installation {
    
    String url
        
    def configure() {
        dependencies << {
            tool maven
        }
    }
       
    def install() {
        Tasks.prepare(DownloadTool.class)
            .then(UnzipTool.class)
            .then(maven)
            .execute().await()
    }
    
}

installations {
    drone(from: DownloadUnzipMavenInstallation) {
        url 'https://github.com/drone.zip'
        dependencies {
            bind mvn, to: maven
        }
    }
    
    eap6(from: EapInstallation) {
        output {
            bind jbossHome
        }
    }
}
```

## Improved installations

* `postActions` should only be run when the installation installs
* Each installation would declare its steps in `steps` closure. These steps would be calling the tools defined in `tools` block (+ those defined by Spacelift itself) and Spacelift Gradle will ensure passing the inputs and outputs between the tasks.

```
tools {
    // there are more tools automatically added by the spacelift gradle plugin, but you can override them in this block
    mvn { command { "mvn" } }
}

installations {
    drone {
        steps {
            download {
                url 'https://github.com/arquillian/arquillian-spacelift.zip'
            }
            install {
                goals 'clean', 'install'
            }
        }
    }
}
```

## Reporting

```
reporting {
    console info
    file fine
    additional: new MyExtraReporter()
}
```

More to be provided by @kpiwko   

## Dependency context

* Dependencies has to have unique name - applies to properties, tools and installations
* Each installation is a dependency itself
* Tests cannot have outputs
* Nothing can depend on a test
* When a property doesn't have `description`, log a warning
* When external properties are entered by user into std.in, print the whole command for user to later use
* Add `--non-interactive`/`-B` to fail instantly when external property is not set

### Properties block

Used for declaration of properties that can be overriden by user or a profile. Installations and tests can then depend on these properties. When the property is overridden externally, it is marked as exclusive (more in [conflict resolution](#Conflict Resolution))

```
properties {
    // v--- name
    jbossHome type: File, 
        description: "Path to existing jboss location",
        defaultValue: new File(project.workspace, 'jboss-wildfly-8.1')
    openshiftUsername type: String, description: "Your OpenShift username"
    testModel type: UserDefinedModel, description: "...", converter: UserDefinedModelConverter
}
```

#### Converters

Spacelift Gradle Plugin comes with a few converters for standard Java/Groovy types. You can however add support for new types by implementing interface `PropertyConverter` and either registering it into Spacelift's registry or by supplying it as a `converter:` parameter in the property definition.

Converter interface:

```
interface PropertyConverter<CONVERTED_TYPE> {
    
    /**
     * Asks the user for values you need to construct the type.
     */
    CONVERTED_TYPE fromStdIn();
    
    /**
     * Tries to convert the string value into the type. If the string is malformed, ConversionException is thrown.
     */
    CONVERTED_TYPE fromString(String value) throws ConversionException;
    
    /**
     * Converts the type instance into string. This method has to be consistent with #fromString() and calling:
     * <code>
     * CONVERTED_TYPE instance1 = << instance of the type with some state >>
     * CONVERTED_TYPE instance2 = fromString(toString(instance1))
     * </code>
     * will result in instance2 having the same state as instance1.
     */
    String toString(CONVERTED_TYPE value);

    /**
     * Returns a format validator, which will be used to validate the input and output of this converter.
     */
    FormatValidator getFormatValidator();
}
```

### Installation and test block

#### Dependencies block

Used for declaration of dependencies of the given installation/task.

```
dependencies {
    installation eap6
    property jbossHome, type: File
}
```

#### Output block (only available to installations)

Used for declaration of outputs of the given installation/task.

Possible named parameters:

* `type:`  
    **default**: `Object.class`  
    Type of the output. It will be forced when the output value is being set. In init phase all properties and installations are scanned for output properties and types are matched. If types does not match for all declared properties (applies to disabled installations and tests as well), init phase fails. This ensures consistent behavior which will not depend on which installations are enabled.
    
* `defaultValue:` (can be omitted with the default value being the last parameter)  
    Default value can be specified right in the output block and will be used as the output value unless it is set in the `#install`

```
output {
    // name ----v
    property syntax1, type: File, defaultValue: new File()
    property closureSyntax1, type: String, defaultValue: {
        "lazily evaluated"
    }
    property syntax2, type: File, new File()
    property closureSyntax2, type: String, {
        "lazily evaluated"
    }
}
```

#### Bindings

When your installation or test inherits a type, it can have dependencies and and outputs as well. To prevent inconsistency, Spacelift Gradle keeps your properties separate from the installation's. To satisfy the installation's dependencies and to get your hands on its outputs, you need to provide bindings.

```
dependencies {
    bind eap6, to: eapInstallation
}

output {
    bind wildFlyHome, to: jbossHome
}
```

It might also happen that the type does not match the type you need. You can convert the value inline like so:

```
output {
    bind wildFlyHome, to: jbossHome, type: File, convertUsing: { value -> new File(value) }
}
```

Parameters:

* first parameter **required**
    In `dependencies` block it specifies a property defined in your build script.
    In `output` block it specifies an output of the Installation
    
* `to:`
    **default**: same as original property
    In `dependencies` block it specifies a dependency of the Installation.
    In `output` block it specifies a property in your build script.
    
* `type:`  
    **default**: same as original property
    Type of the new property. If you provide different type than the original property, you have to provide closure to `convertUsing:` to convert the type.

* `convertUsing:`
    **default**: { value -> value }
    Closure used to convert the value of the property. It is required if you specify `type:` different than the original property.
    
If you don't want to keep the old property hanging around, simply use `replace` instead of `alias` and the old property will not be visible.

#### Open questions

* When should be output default value evaluated?
    * Possibly at the end of Installation#install, because we need to ensure it returns the correct type declared.
* Do we want syntax **1** or **2** or both?
    * Tadeas: I prefer syntax **1** over **2** as it is more self-describing.
* Other types of dependency/output
    * Possibly `tool`
* Do we want to implement optional exclusivity?

### Conflict resolution

Possible scenarios:

1. **Property**
    * **has no** default value
    * **was not** overridden by a user
    * **is not** defined as an output of any enabled installation
    
    In this scenario, the init phase will ask the user to type in the value of the property. When it's run in non-interactive mode (`--non-interactive` or `-B`), the init phase will fail.

2. **Property**
    * **might have** a default value
    * **was not** overridden by a user
    * **is** defined as an output of any enabled installation

    In this scenario, the init phase will succeed and the value will be supplied by the installation. If the property has a default value, Spacelift will log an info message into the console that it will be ignored.

3. **Property**
    * **might have** a default value
    * **was** overridden by a user
    * **is** defined as an output of any enabled installation
    
    In this scenario, the init phase will fail, because there are two providers of a single property.

4. **Property**
    * **might have** a default value
    * **was** overridden by a user
    * **is not** defined as an output of any enabled installation    
    
    In this scenario, the init phase will succeed and the value passed by a user will be used. If the property has a default value, Spacelift will log an info message into the console that it will be ignored.
    
5. **Property**
    * **has** a default value
    * **was not** overridden by a user
    * **is not** defined as an output of any enabled installation
    
    In this scenario, the init phase will succeed and the default value will be used.
    
6. **Property**
    * **might have** a default value
    * **was not** overridden by a user
    * **is** defined by **two or more** enabled installations
    
    In this scenario, the init phase will fail, because there are multiple providers of a single property, resulting in ambiguity and possible inconsistent behavior.

## Improved lifecycle

Configuration blocks should be run later, not right when the definition is called. For example, when profile is defined like that: 

```
profiles {
    foobar {
        enabledInstallations foo, bar
        tests fooTest
    }
}
```
There is no way to ensure the `foo`, `bar` and `fooTest` exists in that stage, because `installations` and `tests` block were not processed yet. That leads to just converting the name to string. 

Instead we could save the configuration closure and run it a bit later, when we do the same for installations and tests. Then we would be able to fetch the installation directly and also verify that it exists.

## External extensions management

Implementation might be similar to CocoaPods, meaning one public github repository with extensions and when new extension wants to be added, a PR is sent to that repository.

This feature would allow us to easily extend the spacelift gradle with custom extensions and would reduce duplicated code because it would not have to be released into maven central.

## Example build script after all features are implemented

```
dependencies {
    spacelift name: 'android', version: '5.0.1'
    spacelift name: 'unifiedPushServer', version: '1.0.3', revision: '3'
    spacelift git: 'http://internal.repository/extension.git', tag: '1.0.0'
}

spacelift {
    reporting {
        console info
        file fine
        additional: new MyExtraReporter()
    }
    tools { 
        rhc(from: CommandTool) { 
            command "rhc" 
        } 
        mvn(from: CommandTool) { 
            command "mvn" 
        }
    }
    properties {
        unifiedPushServerCommit type: String,
            description: "Commit SHA1, tag or branch to download",
            defaultValue: "master"
            
        unifiedPushServerUrl type: URL,
            description: "URL of the runnint UnifiedPush Server instance"

        jbossHome type: File,
            description: "Location of EAP/AS/WildFly",
            defaultValue: new File(System.getProperty("JBOSS_HOME"))
    }
    profiles {
        template unifiedPushServerProfile {
            enabledInstallations unifiedPushServerTestingExtension, unifiedPushServer, unifiedPushServerIntegrationTests
            tests runUnifiedPushServerUnitTests, runUnifiedPushServerIntegrationTests
        }
        unifiedPushServerOnEap(from: unifiedPushServerProfile) {
            enabledInstallations << eap6
        }
        unifiedPushServerOnWildfly(from: unifiedPushServerProfile) {
            enabledInstallations << wildFly8
        }
        unifiedPushServerOnRunningInstance(from: unifiedPushServerProfile) {
            enabledInstallations unifiedPushServerIntegrationTests
            tests runUnifiedPushServerIntegrationTests
        }
    }
    installations {
        eap6(from: EAPInstallation) {
            version '6.3.0'
            output {
                bind jbossHome
                bind jbossManager
                property containerType, ContainerType.EAP
            }
        }
        wildFly8(from: WildFlyInstallation) {
            version '8.1.0'
            output {
                bind wildFlyHome, to: jbossHome
                bind wildFlyManager, to: wildFlyManager
                property containerType, ContainerType.WILDFLY
            }
        }
        unifiedPushServerTestExtension {
            dependencies {
                installation unifiedPushServer
                tool mvn
                tool jbossManager
            }
            steps {
                download { 
                    url: 'https://github.com/aerogear/aerogear-testing-tools/master.zip'
                    target: 'aerogear-testing-tools.zip'
                }
                unzip
                mvn goals: ['clean', 'install'], pom: 'unifiedpush-test-extension/pom.xml'
                jbossManager action: start
                jbossManager action: deploy, file: 'unifiedpush-test-extension/unifiedpush-test-extension-server/target/unifiedpush-test-extension-server.war'
                configureKeycloak {
                    Awaitility.waitForUrl('http://localhost:8080/unifiedpush-test-extension-server/status')
                    << access http://localhost:8080/unifiedpush-test-extension-server/keycloak >>
                }
                jbossManager action: stop
            }
            output {
                property unifiedPushTestExtensionUrl, type: String, { "http://localhost:8080/unifiedpush-test-extension-server" }
            }
        }
        unifiedPushServerIntegrationTests {
            dependencies {
                steps {
                    download {
                        url: 'https://github.com/aerogear/aerogear-unfiedpush-server-integration-tests.zip'
                    }
                    unzip
                }
            }
        }
        unifiedPushServer {
            dependencies {
                tool mvn
                tool jbossManager
                property unifiedPushServerCommit
                property containerType
            }
            steps {
                download { 
                    url: 'https://github.com/aerogear/aerogear-unifiedpush-server/master.zip'
                    target: 'aerogear-unifiedpush-server.zip'
                }
                unzip
                mvn goals: ['clean', 'install']
                jbossManager action: start
                jbossManager action: deploy {
                    file 'target/unifiedpush-authserver.war'
                    if(containerType == ContainerType.WILDFLY) {
                        file 'target/unifiedpush-server-wildfly.war'
                    } else {
                        file 'target/unifiedpush-server-as7.war'
                    }
                }
                jbossManager action: stop
            }
            output {
                // TODO use binding address to specify the url
                property unifiedPushServerUrl, type: String, { "http://localhost:8080/ag-push" }
                property unifiedPushAuthServerUrl, type: String, { "http://localhost:8080/auth" }
            }
        }
    }
    tests {
        runUnifiedPushServerUnitTests {
            dependencies {
                installation unifiedPushServer
                tool mvn
            }
            execute {
                mvn goals: ['clean', 'test'], pom: unifiedPushServer.home
            }
        }
        runUnifiedPushServerIntegrationTests {
            dependencies {
                installation unifiedPushServerIntegrationTests
                tool jbossManager
                property unifiedPushServerUrl, type: String
                property unifiedPushAuthServerUrl, type: String
                property unifiedPushTestExtensionUrl, type: String
            }
            execute {
                <# execute gradlew to run the tests #>
            }
        }
    }
}
```