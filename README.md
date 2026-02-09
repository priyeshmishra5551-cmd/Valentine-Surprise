# Valentine-Surprise
A special Valentine's Day message page with a heartfelt note and a surprise for my valentine.
<!DOCTYPE html>
<html>
<head>
    <title>Valentine's Day</title>
    <script>
        function handleResponse(response) {
            if (response === 'yes') {
                document.getElementById('message').innerHTML = 'Thank you so much, my Penguin! ❤️';
            } else if (response === 'no') {
                document.getElementById('message').innerHTML = 'Oh, please give it another thought! 😊';
            }
        }
    </script>
</head>
<body>
    <div id="message">
        <p>Happy Valentine’s Day! Will you be my Valentine?</p>
        <button onclick="handleResponse('yes')">Yes</button>
        <button onclick="handleResponse('no')">No</button>
    </div>
</body>
</html>
