<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>Insert title here</title>
</head>
<body>
 <center><h1>Welcome</h1></center>
 <center><h3> ${user.email}</h3></center>
 <center><a href="openAddContactView.do">click here to add contact</a><br/></center>
 <center> <a href="openListContactView.do">click here to list contacts</a><br/></center>
 <center>  <a href="openSearchContactView.do">click here to search contact</a><br/></center>
  <center> <a href="openeditContactView.do">click here to edit contact</a><br/></center>
   <center><a href="opendeleteContactView.do">click here to delete contact</a><br/></center>
  <center> <a href="LogOut.do"> <button>LogOut </button></a></center>
 
 
 <center>${message}</center>

</body>

</html>