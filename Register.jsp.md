<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1" errorPage="Error.jsp" isErrorPage="false"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>Insert title here</title>
</head>
<body  style="background:#80BFFF">
<center><h1><font color="#FF0000 " size="10">Register</font></h1></center>
<form action="RegInt.jsp">
<center> user  name :<input type="text" name="name"><br/></center>   
<center> user  email :<input type="text" name="email"><br/></center>
 <center> password :<input type="password" name="password"><br/></center>
<center>re password:<input type="password" name="repass"><br/></center>
<br><br/>
<center><input type="submit"></center>

</form>
<center>${message}</center>


</body>
</html>