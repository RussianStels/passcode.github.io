# passcode.github.io

<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Защита паролем</title>
    <script>
        function checkPassword() {
            var password = document.getElementById("password").value;
            if (password === "ваш_пароль") {
                window.location.href = "protected_page.html"; // Замените на вашу защищенную страницу
            } else {
                alert("Неверный пароль!");
            }
        }
    </script>
</head>
<body>
    <h2>Введите пароль для доступа:</h2>
    <input type="password" id="password" placeholder="Пароль">
    <button onclick="checkPassword()">Войти</button>
</body>
</html>
