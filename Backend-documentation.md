# DormRooms backend documentation
## Developer enviroment
The project is created with [Apache's Maven](https://maven.apache.org/) so the project is easy to import in any IDE with Maven support, but for the development I used [JetBrains's IntelliJ](https://www.jetbrains.com/idea/). The is written in Java and the target platform is JRE 11 and up. For sending http request I recomment [Postman](https://www.postman.com/).
### Settings for IntelliJ
Because of IntelliJ comes prepackaged with Maven when the project folder is imported every dependency is downloaded and configured using the pom.xml. If only one Java SDK version is installed then it will be selected automatically. The pom.xml marks the java version to 11, so if more SDK versions is installed and one of them is 11 then that will be selected. If two SDKs are installed with version 11 and one of them is Open-JDK then that will be prefered by default.
### Dependecies
* org.springframework.boot:spring-boot-starter-data-jpa
* org.springframework.boot:spring-boot-starter-web
* org.springframework.boot:spring-boot-starter-jdbc
* org.springframework.boot:spring-boot-devtools
* com.h2database:h2
* org.projectlombok:lombok
* org.springframework.boot:spring-boot-starter-security
* org.springframework.boot:spring-boot-starter-test (excluding org.junit.vintage:junit-vintage-engine)
## Database structure
This diagram shows the database structure, but keep in mind that this is what the database engine sees. In the application some of this is hidden as JPA abstractions (e.g. the LabelPersonJoinTable table is non-existant in code because it is used only to represent many-to-many connection to be complient with the [ISO/IEC 19505-2:2012](https://www.iso.org/standard/52854.html) standard).
![](https://github.com/SSBjY-Dave/ELTE-Alkfejl-KVOD/blob/master/docs/uml/database_layout.PNG)
## Directory structure
This is the directory stucture of the backend project's java sources:

	.
	|
	+---.gitignore
	|
	+---DormRooms.iml
	|
	+---mvnw
	|
	+---mvnw.cmd
	|
	+---pom.xml
	|
	+---README.md
	|
	+---data
	|	|
	|	+---database.mv.db
	|	|
	|	\---database.trace.db
	|
	+---docs
	|	\---uml
	|		|
	|		+---database_layout.PNG
	|		|
	|		+---enpoint_diagram.png
	|		|
	|		+---enpoint_diagram.pu
	|		|
	|		+---enpoint_query_sequence.png
	|		|
	|		+---enpoint_query_sequence.pu
	|		|
	|		\---backend
	|			|
	|			+---overview.png
	|			|
	|			+---package_controller.png
	|			|
	|			+---package_model.png
	|			|
	|			+---package_security.png
	|			|
	|			\---package_service.png
	|
	\---src
		+---main
		|	+---java
		|	|	\---hu
		|	|		\---elte
		|	|			\---alkfejl
		|	|				\---DormRooms
		|	|					|
		|	|					+---DormRoomsApplication.java
		|	|					|
		|	|					+---controller
		|	|					|	|
		|	|					|	+---AdminController.java
		|	|					|	|
		|	|					|	+---MainController.java
		|	|					|	|
		|	|					|	\---UserController.java
		|	|					|
		|	|					+---model
		|	|					|	|
		|	|					|	+---Gender.java
		|	|					|	|
		|	|					|	+---Label.java
		|	|					|	|
		|	|					|	+---LabelRepo.java
		|	|					|	|
		|	|					|	+---Layout.java
		|	|					|	|
		|	|					|	+---LayoutRepo.java
		|	|					|	|
		|	|					|	+---Person.java
		|	|					|	|
		|	|					|	+---PersonRepo.java
		|	|					|	|
		|	|					|	+---Role.java
		|	|					|	|
		|	|					|	+---Room.java
		|	|					|	|
		|	|					|	+---RoomRepo.java
		|	|					|	|
		|	|					|	+---RoomState.java
		|	|					|	|
		|	|					|	\---RoomType.java
		|	|					|
		|	|					+---security
		|	|					|	|
		|	|					|	+--AuthenticatedUser.java
		|	|					|	|
		|	|					|	+--CustomBasicAuthenticationEntryPoint.java
		|	|					|	|
		|	|					|	+--MyUserDetailsService.java
		|	|					|	|
		|	|					|	\--WebSecurityConfig.java
		|	|					|
		|	|					\---service
		|	|						|
		|	|						+---AdminModeService.java
		|	|						|
		|	|						\---UserModeService.java
		|	|
		|	\---resources
		|		|
		|		+---application.properties
		|		|
		|		\---import.sql
		|
		\---test
			\---java
				\---hu
					\---elte
						\---alkfejl
							\---DormRooms
								|
								\---DormRoomsApplicationTests.java
## UMLs
### Example endpoint query sequence
![](https://github.com/SSBjY-Dave/ELTE-Alkfejl-KVOD/blob/master/docs/uml/enpoint_query_sequence.png)
### Backend
#### Service package
![](https://github.com/SSBjY-Dave/ELTE-Alkfejl-KVOD/blob/master/docs/uml/backend/package_service.png)
#### Security package
![](https://github.com/SSBjY-Dave/ELTE-Alkfejl-KVOD/blob/master/docs/uml/backend/package_security.png)
#### Model package
![](https://github.com/SSBjY-Dave/ELTE-Alkfejl-KVOD/blob/master/docs/uml/backend/package_model.png)
#### Controller package
![](https://github.com/SSBjY-Dave/ELTE-Alkfejl-KVOD/blob/master/docs/uml/backend/package_controller.png)
#### Overview
![](https://github.com/SSBjY-Dave/ELTE-Alkfejl-KVOD/blob/master/docs/uml/backend/overview.png)