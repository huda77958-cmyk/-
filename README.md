<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>شبكة الكاس اللاسلكية</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Cairo',sans-serif;}

body{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:black;
    overflow:hidden;
}

body::before{
    content:"";
    position:absolute;
    width:200%;
    height:200%;
    background:conic-gradient(from 0deg,#00f7ff,#ff00f7,#ffdd00,#00ff88,#00f7ff);
    animation:rotate 12s linear infinite;
    z-index:-1;
}

@keyframes rotate{100%{transform:rotate(360deg);}}

.login-box{
    position:relative;
    width:380px;
    padding:45px;
    background:rgba(0,0,0,0.7);
    backdrop-filter:blur(25px);
    border-radius:25px;
    box-shadow:0 0 80px rgba(0,255,255,0.6);
    text-align:center;
    color:white;
    z-index:2;
    animation:fadeIn 1.5s ease;
}

@keyframes fadeIn{from{opacity:0;transform:translateY(30px);}to{opacity:1;transform:translateY(0);}}

.login-box h2{
    font-size:32px;
    margin-bottom:35px;
    background:linear-gradient(90deg,#00f7ff,#ff00f7,#ffdd00);
    -webkit-background-clip:text;
    -webkit-text-fill-color:transparent;
    font-weight:900;
}

.input-box{margin-bottom:25px;}
.input-box input{
    width:100%;
    padding:16px;
    border:none;
    outline:none;
    border-radius:30px;
    background:rgba(255,255,255,0.1);
    color:white;
    font-size:16px;
    transition:0.3s;
}

.input-box input:focus{
    box-shadow:0 0 20px #ff00f7;
    transform:scale(1.05);
}

.login-btn{
    width:100%;
    padding:16px;
    border:none;
    border-radius:30px;
    background:linear-gradient(45deg,#00f7ff,#ff00f7,#ffdd00);
    color:white;
    font-size:18px;
    cursor:pointer;
    transition:0.3s;
}

.login-btn:hover{
    transform:scale(1.08);
    box-shadow:0 0 35px #ffdd00;
}

.footer{
    margin-top:30px;
    font-size:14px;
    opacity:0.7;
}
</style>
</head>
<body>

<div class="login-box">
    <h2>شبكة الكاس اللاسلكية</h2>
    <form action="$(link-login-only)" method="post">
        <div class="input-box">
            <input type="text" name="username" placeholder="اسم المستخدم" required>
        </div>
        <div class="input-box">
            <input type="password" name="password" placeholder="كلمة المرور" required>
        </div>
        <button type="submit" class="login-btn">دخول الآن 🚀</button>
    </form>
    <div class="footer">
        🔥 تجربة إنترنت فائقة السرعة
    </div>
</div>

</body>
</html>
