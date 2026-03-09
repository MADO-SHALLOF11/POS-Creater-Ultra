# POS-Creater-Ultra
POS Creater Ultra 
<!DOCTYPE html>
<html lang="ar">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>POS Creater Ultra</title>

<style>

body{
font-family: Arial;
background: linear-gradient(135deg,#0f172a,#1e293b);
margin:0;
height:100vh;
display:flex;
justify-content:center;
align-items:center;
color:white;
}

.container{
background:#111827;
padding:40px;
border-radius:15px;
width:90%;
max-width:650px;
box-shadow:0 15px 40px rgba(0,0,0,0.6);
}

.title{
font-size:32px;
font-weight:bold;
text-align:center;
background:linear-gradient(90deg,#38bdf8,#22c55e);
-webkit-background-clip:text;
color:transparent;
}

.subtitle{
text-align:center;
font-size:14px;
opacity:0.7;
margin-bottom:30px;
}

label{
display:block;
margin-top:15px;
margin-bottom:5px;
}

textarea,input,select{

width:100%;
padding:12px;
border-radius:8px;
border:none;
font-size:15px;

}

textarea{
height:120px;
resize:none;
}

button{

margin-top:25px;
width:100%;
padding:15px;
border:none;
border-radius:10px;
font-size:17px;
font-weight:bold;
cursor:pointer;
background:linear-gradient(90deg,#38bdf8,#22c55e);

}

button:hover{
opacity:0.9;
}

</style>

</head>

<body>

<div class="container">

<div class="title">POS Creater Ultra</div>
<div class="subtitle">Made by Mohammed shallof</div>

<form id="posForm">

<label>وصف المتجر</label>

<textarea placeholder="مثال: متجر ملابس يحتوي على باركود وكاشيرين ويحتاج تقارير يومية"></textarea>

<label>نوع المتجر</label>

<select>
<option>سوبرماركت</option>
<option>متجر ملابس</option>
<option>مطعم</option>
<option>صيدلية</option>
<option>مكتبة</option>
<option>اخرى</option>
</select>

<label>عدد الكاشيرات</label>

<input type="number" placeholder="مثال: 3">

<button type="submit">
إنشاء نظام POS
</button>

</form>

</div>

</body>

</html>
