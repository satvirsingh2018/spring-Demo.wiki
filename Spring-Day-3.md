# Basic concept of Servlet and JSP from J2EE and Spring MVC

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