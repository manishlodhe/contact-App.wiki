<jsp:useBean id="re" class="com.manish.LoginBean" scope="request">
<jsp:setProperty name="re" property="*"/>

</jsp:useBean>
<jsp:forward page="Login.do"/>