# Basic concept of Servlet and JSP from J2EE and Spring MVC
## Servlets - Life Cycle
A servlet life cycle can be defined as the entire process from its creation till the destruction. The following are the paths followed by a servlet.
1. The servlet is initialized by calling the init() method.
1. The servlet calls service() method to process a client's request.
1. The servlet is terminated by calling the destroy() method.

Finally, servlet is garbage collected by the garbage collector of the JVM.
### The web container maintains the life cycle of a servlet instance. Let's see the life cycle of the servlet
1. Servlet class is loaded.
1. Servlet instance is created.
1. init method is invoked.
1. service method is invoked.
1. destroy method is invoked.

![](https://www.javatpoint.com/images/servletlife.jpg)

### init() Method
The init method is called only once. It is called only when the servlet is created, and not called for any user requests afterwards. So, it is used for one-time initializations, just as with the init method of applets.

The servlet is normally created when a user first invokes a URL corresponding to the servlet, but you can also specify that the servlet be loaded when the server is first started.

When a user invokes a servlet, a single instance of each servlet gets created, with each user request resulting in a new thread that is handed off to doGet or doPost as appropriate. The init() method simply creates or loads some data that will be used throughout the life of the servlet.

The init method definition looks like this −

`public void init() throws ServletException {
   // Initialization code...
}`
### service() Method
The service() method is the main method to perform the actual task. The servlet container (i.e. web server) calls the service() method to handle requests coming from the client( browsers) and to write the formatted response back to the client.

Each time the server receives a request for a servlet, the server spawns a new thread and calls service. The service() method checks the HTTP request type (GET, POST, PUT, DELETE, etc.) and calls doGet, doPost, doPut, doDelete, etc. methods as appropriate.

Here is the signature of this method −

`public void service(ServletRequest request, ServletResponse response) 
   throws ServletException, IOException {
}`

The service () method is called by the container and service method invokes doGet, doPost, doPut, doDelete, etc. methods as appropriate. So you have nothing to do with service() method but you override either doGet() or doPost() depending on what type of request you receive from the client.

The doGet() and doPost() are most frequently used methods with in each service request. Here is the signature of these two methods.
### doGet() Method
A GET request results from a normal request for a URL or from an HTML form that has no METHOD specified and it should be handled by doGet() method.

`public void doGet(HttpServletRequest request, HttpServletResponse response)
   throws ServletException, IOException {
   // Servlet code
}`
### doPost() Method
A POST request results from an HTML form that specifically lists POST as the METHOD and it should be handled by doPost() method.

`public void doPost(HttpServletRequest request, HttpServletResponse response)
   throws ServletException, IOException {
   // Servlet code
}`
### destroy() Method
The destroy() method is called only once at the end of the life cycle of a servlet. This method gives your servlet a chance to close database connections, halt background threads, write cookie lists or hit counts to disk, and perform other such cleanup activities.

After the destroy() method is called, the servlet object is marked for garbage collection. The destroy method definition looks like this −

`public void destroy() {
   // Finalization code...
}`

![](https://www.tutorialspoint.com/servlets/images/servlet-lifecycle.jpg)
## Concept of Role and Principal
In security, there are 2 important concepts such as Principal and  Role.

### Role
**Role** is a set of permissions for an application.  
For simplicity, I give an example, the **ABC **application has 2 roles of "**EMPLOYEE**"  and "**MANAGER**". 
* The "**EMPLOYEE**" role is allowed to use sales functions and customer's information creation function.
* The "**MANAGER**" role is allowed to use employee management functions and see revenue reports.
### Principal
**Principal** can be temporarily understood as a "Subject" after logging into a system. It is entitled to do something in the system. An "Subject" can have one or more roles. This depends on the permissions of application for each different user account.
## Security with Servlet Filter
In the Java Servlet application, a  Servlet Filter is specially used to handle security. It is usually called Security Filter.
Below are the operation principles of the Security Filter.
When the user accesses a protected page, the Security Filter will test it. If the user is not logged in, the user's request will be redirected to the login page. ![](https://o7planning.org/en/11071/cache/images/i/11054914.png)

If the user has accessed successfully, a Principal object is created. It brings the user's information, including roles.![](https://o7planning.org/en/11071/cache/images/i/11055271.png)

If the user has successfully logged in before, and accessed to a protected page. The Security Filter will check if the user's roles are appropriate to access this page or not. If it is invalid, it will show the user a page informing Access denied.![](https://o7planning.org/en/11071/cache/images/i/11055664.png)

## Understanding of URL
![](https://o7planning.org/en/11071/cache/images/i/11103978.png)

## SecurityFilter
**SecurityFilter** is a  **Servlet Filter**, which does the duty of checking **requests **before allowing accessing the protected pages. 

**SecurityFilter** reads  "**security configurations**" declared in the SecurityConfig class![](https://o7planning.org/en/11071/cache/images/i/11093611.png)![](https://o7planning.org/en/11071/cache/images/i/11093775.png)