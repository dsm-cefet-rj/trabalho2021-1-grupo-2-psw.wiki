
``*{``
    ``margin: 0;``
    ``padding: 0;``
    ``box-sizing: 0;``
    ``font-family: Helvetica;``
    ``color: #323232;``
    ``border: none;``

``}``

``body{``
    ``background-image: url('../img/acariciar-perro.jpg') ;``
    ``background-size: cover;``
``}``
 
``textarea:focus, input :focus{``
    ``outline: none;``
``}``

``a{``
    ``font-size: .8rem;``
``}``

``#login-container{``
    ``background-color: white;``
    ``width: 400px;``
    ``margin-left: auto;``
    ``margin-right: auto;``
    ``padding: 20px 30px;``
    ``margin-top: 10vh;``
    ``border-radius: 10px;``
    ``text-align: center;``
``}``

``form{``
    ``margin-top: 30px;``
    ``margin-bottom: 40px;``
``}``


``label, input{``
    ``display: block;``
    ``width: 100%;``
    ``text-align: left;``
``}``

``label{``
    ``font-weight: bold;``
``}``

``input{``
    ``border-bottom: 2px solid black;``
    ``padding: 10px;``
    ``font-size: 1rem;``
    ``margin-bottom: 20px;``
``}``


``input:focus{``
    ``border-bottom: 2px solid #08558b;``
``}``


``#forgot-pass{``
    ``text-align: right;``
    ``display: block;``
``}``


``input[type="submit"]{``
    ``text-align: center;``
    ``text-transform: uppercase;``
    ``font-weight: bold;``
    ``border: none;``
    ``height: 40px;``
    ``border-radius: 20px;``
    ``margin-top: 30px;``
    ``color: #fff;``
    ``background-color: #08558b;``

``}``

``#social-container, #social-container p {``
    ``margin-bottom: 20px;``
``}``

``#social-container i {``
    ``height: 40px;``
    ``width: 40px;``
    ``border-radius: 50%;``
    ``line-height: 40px;``
    ``color: #fff;``
    ``margin: 0 5px;``
``}``

``.fa-facebook-f{``
    ``background-color: #3b5998;``
``}``
``.fa-linkedin{``
    ``background-color: #0077b5 ;``
``}``
``#register-container p{``
    ``margin-bottom: 10px;``
``}``
``<!DOCTYPE html>``
``<html lang="en">``
``<head>``
    ``<meta charset="UTF-8">``
    ``<meta http-equiv="X-UA-Compatible" content="IE=edge">``
    ``<meta name="viewport" content="width=device-width, initial-scale=1.0">``
    ``<title>Document</title>``
    ``<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css">``
    ``<link rel="stylesheet" href="css/styles.css">``
``</head>``
``<body>``
    ``<div id= "login-container">``
        ``<h1> Login</h1>``
        ``<form action="">``
            ``<label for="email">Email</label>``
            ``<input type="email" name= "email" id="email" placeholder="Digite seu email:" autocomplete="off">``
            ``<label for="password">Senha</label>``
            ``<input type="password" name="password" id="password" placeholder="Digite sua senha">``
            ``<a href="#" id="forgot- pass">Esqueceu a senha?</a>``
            ``<input type="submit" value="Login">``
        ``</form>``
        ``<!--div id= "social container">``
            ``<p>Ou entre pelas suas redes sociais</p>``
            ``<i class="fa fa-facebook-f"></i>``
            ``<i class="fa fa-linkedin"></i>``
        ``</div>-->``
        ``<div id= "register-container">``
            ``<p>Ainda não tem uma conta?</p>``
            ``<a href="#">Registrar</a>``
        ``</div>``
    ``</div>``
``</body>``
``</html>``
