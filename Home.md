<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cloth Selection</title>
    <style>
        /* Reset body and full height */
        body {
            margin: 0;
            padding: 0;
            font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            text-shadow: #000000;
            justify-content: center;
            min-height: 110vh;
            background-color: #0000006c;
            background-image: url("file:///C:/Users/HP/Documents/Playground/20241125_130332.jpg");
            backdrop-filter: blur(20px);
        }

        /* Profile button */
        .profile-button {
            position: absolute;
            top: 50px;
            right: 10px;
            display: flex;
            align-items: center;
            padding: 10px 10px;
            background-color: #ff7b008a;
            color: #fff;
            font-size: 16px;
            font-weight: bold;
            text-decoration: none;
            text-shadow: #000000;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            cursor: hover;
            transition: background-color 0.3s ease;
        }
        .container {
	  position: relative;
	  background-image: url("file:///C:/Users/HP/Documents/Playground/20241125_130332.jpg");
	  background-position: center;
      background-repeat: no-repeat;
      background-size: cover;
	  height: 100vh;
	  width: 100%;

	}
	.blur {
	  text-align: center;
     
      width: 50%;
	  backdrop-filter: blur(30px); /* blur effect to the backdrop */
	  background-color: rgba(12, 12, 12, 0.021);
	  font-size: 30px;
	  height: 100vh;
	  width: 50%;
	}

        .profile-button:hover {
            background-color: #0056b3;
        }

        .profile-button img {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            margin-right: 10px;
        }

        /* Image container */
        .image-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
            max-width: 90%;
            margin-top: 50px;
        }

        /* Rounded images */
        .image-container img {
            width: 100%;
            height: auto;
            border-radius: 50%;
            border: 5px solid #fff;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .image-container img:hover {
            transform: scale(1.1);
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3);
        }

        /* Heading */
        .heading {
            font-size: 32px;
            font-weight: bold;
            color: #ffffff;
            margin-bottom: 20px;
        }
    </style>
</head>
<body>
    <!-- Profile button -->
    <a href="#" class="profile-button">
        <img src="C:\Users\HP\Downloads\20246636971665849676.svg" alt="Profile Image">
        Login/Sign Up First
    </a>

    <!-- Heading -->
    <highlight>
        <div class="heading">Our Finest Fabric</div>
    </highlight>    

    <!-- Image container -->
    <div class="image-container">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071453.jpg" alt="Image 1">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071516.jpg" alt="Image 2">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071536.jpg" alt="Image 3">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071411.jpg" alt="Image 4">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071551.jpg" alt="Image 5">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071608.jpg" alt="Image 6">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\20241109_1547012.jpg" alt="Image 7">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071435.jpg" alt="Image 8">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071624.jpg" alt="Image 9">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071721.jpg" alt="Image 10">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071759.jpg" alt="Image 11">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071636.jpg" alt="Image 12">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071646.jpg" alt="Image 13">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071705.jpg" alt="Image 14">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071713.jpg" alt="Image 15">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071726.jpg" alt="Image 16">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071738.jpg" alt="Image 17">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071744.jpg" alt="Image 18">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071836.jpg" alt="Image 19">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071819.jpg" alt="Image 20">
        <img src="C:\Users\HP\Documents\Playground\icon pics 4 cloth preview\Screenshot 2024-12-05 071809.jpg" alt="Image 21">
</body>
</html>
