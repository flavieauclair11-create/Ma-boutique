
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Store</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            margin: 0;
            text-align: center;
        }

        header {
            background-color: #222;
            color: white;
            padding: 25px;
        }

        .boutique {
            padding: 30px;
        }

        .produit {
            background-color: white;
            padding: 25px;
            margin: 20px auto;
            border-radius: 15px;
            max-width: 300px;
        }

        button {
            background-color: black;
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 16px;
        }

        button:hover {
            background-color: #555;
        }

        .panier {
            position: fixed;
            top: 20px;
            right: 20px;
            background-color: white;
            color: black;
            padding: 15px;
            border-radius: 12px;
            border: 2px solid black;
            font-size: 25px;
        }

        #number {
            color: red;
            font-weight: bold;
        }

        .fleche {
            position: fixed;
            top: 25px;
            right: 100px;
            font-size: 35px;
        }

        #message {
            margin-top: 20px;
            font-weight: bold;
        }
    </style>
</head>

<body>

    <header>
        <h1>MY STORE</h1>
        <p>Welcome to my store!</p>
    </header>

    <div class="fleche">➡️</div>

    <button class="panier" onclick="openCart()">
        🛒 <span id="number"></span>
    </button>

    <div class="boutique">

        <h2>Our Product</h2>

        <div class="produit">
            <h3>Omni Pen</h3>
            <p>Discover the Omni Pen!</p>
            <p>$10</p>

            <button onclick="addToCart()">
                Add to Cart
            </button>
        </div>

        <p id="message"></p>

    </div>

    <script>
        let counter = 0;

        function addToCart() {
            counter++;

            document.getElementById("number").innerText = counter;

            document.getElementById("message").innerText =
                "Product added to cart!";
        }

        function openCart() {
            if (counter === 0) {
                alert("Your cart is empty!");
            } else {
                alert("You have " + counter + " item(s) in your cart!");
            }
        }
    </script>

</body>
</html>
