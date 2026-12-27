# my-web-disigning-projects
#  CSS box model demonstration

<DOCTYPE html>
<html lang="en">
<head>
	<title>CSS Box model practical</title>
<style>
	/*page stying*/
	body{
		font-family: arial, sans-serif;
		background-color:#blue;
		margin: 0;
		padding: 30px;
	}
	/* main container */
	.container{
		width: 500px;
		margin: 0 auto;
		background-color: white;
		padding: 25px;
		border: 2px solid#333;
	}
	/* box model demonstration */
	.box{
		width: 400px;
		height: 200px;


	/* content area */
	background-color: #dff1ff;

	/* border */
	border: 5px solid #1976d2

	/* padding */
	padding: 30px auto;

	/* margin */
	margin: 30px auto;

	box-sizing: border-box;
}
.box h2 {
margin-top: 0;
}
.box p {
line-height: 1.6;
}

/* Information section*/
.info{
	background-color: #f8f9fa;
	border-left: 5px solid #28a745;
	padding: 15px;
	margin: 20px;
	}
	</style>
</head>
	
<body>
	<div class="container">
	
		<h1># CSS box model demonstration</h1>
		
	<p>
	   this practical demonstration the use of 
	   <strong>width, height, padding, border, and margin</strong>
	</p>
	<div class="Box">
	   <h2>css box model</h2>
	<P>
	   This box has a fixed width and height.
	   padding create space inside the border,
	   while margin creats space outside the border.
	</p>
	</div>
	<div class="info">
	   <strong>box model properties:</strong>
	   <ol>
		<ol type ="1">
		<li>width: 700px</li>
		<li>height: 300px</li>
		<li>padding: 30px</li>
		<li>border: 5px solid</li>
		<li>margin: 30px</li>
	</ol>
	</div>
	</div>
	</body>
    </html>
