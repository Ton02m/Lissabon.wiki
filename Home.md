<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Erinnerungen an Lissabon</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            height: 100vh;
            background-color: #f0e6d6; /* Eierschale Hintergrundfarbe */
            background-image: url("data:image/svg+xml,%3Csvg width='52' height='26' viewBox='0 0 52 26' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='%23d4c8b5' fill-opacity='0.2' fill-rule='evenodd'%3E%3Cpath d='M10 10c0-2.21-1.79-4-4-4-3.314 0-6-2.686-6-6h2c0 2.21 1.79 4 4 4 3.314 0 6 2.686 6 6 0 2.21 1.79 4 4 4 3.314 0 6 2.686 6 6 0 2.21 1.79 4 4 4v2c-3.314 0-6-2.686-6-6 0-2.21-1.79-4-4-4-3.314 0-6-2.686-6-6zm25.464-1.95l8.486 8.486-1.414 1.414-8.486-8.486 1.414-1.414z' /%3E%3C/g%3E%3C/svg%3E"); /* Subtiles Muster */
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            font-family: Arial, sans-serif;
            color: #333;
        }

        h1 {
            font-size: 24px;
            text-align: center;
            margin-bottom: 20px;
            padding: 0 20px;
        }

        .button-container {
            text-align: center;
            margin-bottom: 20px;
        }

        .button-container a {
            text-decoration: none;
            color: white;
            background-color: #ff6f61; /* Knopf Farbe */
            padding: 15px 30px;
            border-radius: 5px;
            font-size: 18px;
            transition: background-color 0.3s ease;
        }

        .button-container a:hover {
            background-color: #ff3b2f; /* Knopf Farbe beim Hover */
        }

        .contact-button {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: #333;
            color: white;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
            transition: background-color 0.3s ease;
        }

        .contact-button:hover {
            background-color: #555;
        }

        .contact-info {
            display: none;
            position: fixed;
            bottom: 60px;
            right: 20px;
            background-color: white;
            padding: 15px;
            border-radius: 5px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            font-size: 14px;
            color: #333;
        }

        .contact-info p {
            margin: 5px 0;
        }
    </style>
</head>
<body>
    <h1>Liebe Mitreisende, genießt die erfreulichen Bilder und erinnert euch zurück an die schöne Zeit in unserem gemeinsamen Urlaub!</h1>

    <div class="button-container">
        <a href="https://www.youtube.com/watch?v=Cq74Ct7sc3o&ab_channel=FettyWap1738" target="_blank">Pictures of Lisbon</a>
    </div>

    <div class="contact-button" onclick="toggleContactInfo()">Kontakt</div>
    <div class="contact-info" id="contactInfo">
        <p><strong>Ton Markaj</strong></p>
        <p>Mobil: 078 836 22 88</p>
        <p>E-Mail: ton02m@hotmail.com</p>
    </div>

    <script>
        // Funktion zum Ein- und Ausblenden der Kontaktinformationen
        function toggleContactInfo() {
            const contactInfo = document.getElementById('contactInfo');
            if (contactInfo.style.display === 'block') {
                contactInfo.style.display = 'none';
            } else {
                contactInfo.style.display = 'block';
            }
        }
    </script>
</body>
</html>