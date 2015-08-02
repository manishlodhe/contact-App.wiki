<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>Insert title here</title>
</head>
 <body style="background:#80BFFF">
 	<center> <h1> <font color="green" dir="ltr" > Login  </font> </h1></center>	
	<form action="IntLogin.jsp">
<center>	   <samp > enter email:  <input type="text" name="email"/><br/></samp></center>	
<center>	<samp>enter password:  <input type="text" name="password"/><br/></samp></center>	
<center>	<input type="submit"></center>	
							
							
</form>
<center>${message}</center>

</body>
</html>