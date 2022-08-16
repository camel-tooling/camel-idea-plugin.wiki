Textual debug for Camel routes also called _Camel Debugger_ allows to set breakpoints at Route definition.

This article will explain how it is possible to use it with the IntelliJ plugin and what are its limitations.

## REQUIREMENTS

* IntelliJ with Apache Camel IDEA Plugin 0.8.13+ installed
* Maven available on the system path
* Java 11+ installed
* Camel 3.15+, recommended version 3.18+

## SET A BREAKPOINT

On any type of file supported by the plugin (currently Java, XML, and YAML) in which you define your routes, you can simply click on the margin in front of the line where you want to set your breakpoint in a given route. A red dot then appears in the margin indicating that the breaking point has been added with success. 

In the case of a route defined in a Java class, when you click on the margin, the plugin proposes 2 types of breakpoint which are **_Java Line Breakpoint_** and **_Camel Breakpoint_** as shown in the following screenshot: 

<img width="266" alt="image" src="https://user-images.githubusercontent.com/1618116/184907832-0eeab027-039d-42ea-9aea-c36019338697.png">

The first one is a common Java Breakpoint that you can use for pure Java debugging while the second one is the special type of breakpoint supported by the Camel Debugger that you need to select.

## IDE CONFIGURATION

Depending on the Camel runtime used, you may have additional configuration steps to do. Indeed, for now, the plugin only supports the Standalone/Main, Spring Boot, and Quarkus runtimes and for each supported runtime, a dedicated Camel Runner is provided by the plugin. 
The Camel Runner is meant to launch a Camel application with the Camel Debugger enabled but, according to the Camel Runtime used, it could also be used to launch a test with the Camel Debugger enabled.

For the sake of clarity, one dedicated sub-section is proposed per Camel Runtime / Launch mode (test or application) to better describe the configuration steps to do in each particular use case.

### Configuration in case of an application using the Standalone/Main Runtime

In the case of the Standalone/Main Runtime, there are two ways to launch a Camel application with the Camel Debugger enabled, either seamlessly using directly the _Java Runner_ or by adding a new _Camel Application_ configuration.

* With the _Java Runner_ by clicking on the green arrow in front of the main method declaration or the declaration of the class holding the main method, then by selecting **Debug** as shown below:

![With the Java Runner](https://github.com/camel-idea-plugin/camel-idea-plugin/blob/main/img/42-camel-debugger-standalone-java-launcher.gif)

* With a _Camel Application_ configuration by going in the menu to _Run_ / _Edit Configurations..._, then _+_ (in the top left) to add a new configuration then finally _Camel Application_ to create a new _Camel Application_ configuration based on a template. Most of the time, the default parameters are good enough so you can click _OK_, the configuration then appears as selected _Run/Debug Configuration_ such that you can simply click on the **Debug** button to launch the application with the Camel Debugger enabled as shown below:

![With a Camel Application configuration](https://github.com/camel-idea-plugin/camel-idea-plugin/blob/main/img/41-camel-debugger-standalone-camel-launcher.gif)

### Configuration in case of a test using the Standalone/Main Runtime

In the case of the Standalone/Main Runtime, the only way to launch a test with the Camel Debugger enabled is seamlessly using directly the _JUnit Runner_.

With the _JUnit Runner_ by clicking on the green arrow in front of the declaration of a specific test method or the declaration of the JUnit test class, then selecting **Debug** as shown below:

![With the JUnit Runner](https://github.com/camel-idea-plugin/camel-idea-plugin/blob/main/img/43-camel-debugger-standalone-java-test-launcher.gif)

### Configuration in case of an application using the Spring Boot Runtime

In the case of the Spring Boot Runtime, there are two ways to launch a Camel application with the Camel Debugger enabled, either seamlessly using directly the _Java Runner_ or by adding a new _Camel SpringBoot Application_ configuration.

* With the _Java Runner_ by clicking on the green arrow in front of the main method declaration or the declaration of the class holding the main method, then by selecting **Debug** as shown below:

![With the Java Runner](https://github.com/camel-idea-plugin/camel-idea-plugin/blob/main/img/45-camel-debugger-springboot-java-launcher.gif)

* With a _Camel SpringBoot Application_ configuration by going in the menu to _Run_ / _Edit Configurations..._, then _+_ (in the top left) to add a new configuration then finally _Camel SpringBoot Application_ to create a new _Camel SpringBoot Application_ configuration based on a template. Most of the time, the default parameters are good enough so you can click _OK_, the configuration then appears as selected _Run/Debug Configuration_ such that you can simply click on the **Debug** button to launch the application with the Camel Debugger enabled as shown below:

![With a Camel SpringBoot Application configuration](https://github.com/camel-idea-plugin/camel-idea-plugin/blob/main/img/44-camel-debugger-springboot-camel-launcher.gif)

### Configuration in case of a test using the Spring Boot Runtime

In the case of the Spring Boot Runtime, the only way to launch a test with the Camel Debugger enabled is seamlessly using directly the _JUnit Runner_.

With the _JUnit Runner_ by clicking on the green arrow in front of the declaration of a specific test method or the declaration of the JUnit test class, then selecting **Debug** as shown below:

![With the JUnit Runner](https://github.com/camel-idea-plugin/camel-idea-plugin/blob/main/img/46-camel-debugger-springboot-java-test-launcher.gif)

### Configuration in case of an application using the Quarkus Runtime

In the case of the Quarkus Runtime, the only way to launch a Camel application with the Camel Debugger enabled is by adding a new _Camel Quarkus Application_ configuration.

With a _Camel Quarkus Application_ configuration by going in the menu to _Run_ / _Edit Configurations..._, then _+_ (in the top left) to add a new configuration then finally _Camel Quarkus Application_ to create a new _Camel Quarkus Application_ configuration based on a template. Most of the time, the default parameters are good enough so you can click _OK_, the configuration then appears as selected _Run/Debug Configuration_ such that you can simply click on the **Debug** button to launch the application with the Camel Debugger enabled as shown below:

![With a Camel Quarkus Application configuration](https://github.com/camel-idea-plugin/camel-idea-plugin/blob/main/img/47-camel-debugger-quarkus-camel-launcher.gif)

### Configuration in case of a test using the Quarkus Runtime

Not yet supported

