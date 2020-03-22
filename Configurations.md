There are 4 types in which configurations can be added to a project

 i)property files 
 ii)yaml files
 iii)Environment Variables
 iv)Command Line Arguments

|Annotation|Application Property Value|Consuming| 
|-------------------------------------|---------|
|@Value |pageController.msg="Hello" |public class PageController{
                                      @Value("$(pageController.msg)")
                                      private String pageControllerMsg;
                                      }|