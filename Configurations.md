There are 4 types in which configurations can be added to a project

 i)property files<br>
 ii)yaml files<br>
 iii)Environment Variables<br>
 iv)Command Line Arguments<br>

|Annotation| Usage|
|--|--|
|**@Value**|Set value to only 1 Variable|
|**@EnableConfigurationProperties**(in main class)<br>**@ConfigurationProperties**(in Pojo class)|Set value for entire POJO class|
|@ConfigurationProperties **(prefix="myconfig")**|Properties for this pojo class **starts with myconfig**.Ex:myconfig.userName,myconfig.lastName<br> Need to add **spring-boot-configuration-processor** jar for this change|
|@EnableAutoConfiguration|Its used to Enable AutoConfiguration,its by default present inside @SpringbootApplication annotation,so every Springboot Application has this by default|
|@EnableAutoConfiguration(exclude={DataSourceAutoConfiguration.class})|It will exclude the DataSourceAutoConfiguration from loading<br>This can be verified from  /META-INF/spring.factories <br> It will be displayed in AutoConfiguration reports,i.e add <br>--debug logs for autoconfiguration report|
 Here is an example of how the value is set into a variable using @Value annotation and how it can be loaded from different configuration files has been mentioned here

 @RestController<br>
 public class PageController{<br>
 **@Value("$(pageController.msg)")**<br>
 private String pageControllerMsg;<br>
 }<br>

   |Annotation|Setting Value| 
   |----------|--------------------------|
   |Application Properties file|pageController.msg="Hello from Application Properties"|
   |Setting Random Value from Application Proprties file|pageController.msg=${random.value}|
   |Using 1 property in another property in Application Properties|pageController.subMsg="Hello"<br> pageController.fullMsg=${pageController.subMsg} World |
   |Yaml file |pageController:<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;msg="Hello from Yaml file" |
   |Program Arguments|--pageController.msg="Hello from command Line"|

Profile:

@Component or @Configuration can be marked with a profile when it can be loaded.

|Profile Usage||
|--|--|
|**Profile Type1:Specifying Profile and Properties to load from Application Properties**<br>application.properties<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;spring.profiles.Active=dev<br> application-dev.properties<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;msg=Hello from Dev Properties|@value("${msg}")<br>private String msg;|
|**Profile Type2:Specifying Profile from Program Arguments and load properties from Application Properties** <br>--spring.profiles.active=production<br>application-production.properties<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;msg=Hello from Production Properties|@value("${msg}")<br>private String msg;|
|**Profile Type3:Specifying Profile in Program Arguments and load Properties from Configuration Class**<br> --spring.profiles.active=prod<br><br>@Configuration<br>public class DataSourceConfig{<br><br>@Bean(name="dataSource")<br>@Profile("dev")<br>DataSource devProperties(){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return new DataSource("devUrl",9191);<br>}<br><br>@Bean(name="dataSource")<br>@Profile("prod")<br>DataSource prodProperties(){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return new DataSource("prodUrl",9191);<br>}<br>}||