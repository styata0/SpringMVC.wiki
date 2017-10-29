Welcome to the SpringMVC wiki!

http://localhost:8080/spring-mvc/login

spring-mvc
DispatcherServlet -> Front Controller


/login -> LoginController (Handler)
Hello World

View Resolve
login -> /WEB-INF/views/login.jsp
//Code Example below
/*
@Controller
public class LoginController {
	
	@RequestMapping(value = "/login")
	public String sayHello(){
		return "login";
	}
}
*/

login.jsp -> View